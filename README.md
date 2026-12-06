# Wazuh cluster on AWS EC2

This guide installs Wazuh on **three Ubuntu 24.04 LTS EC2 instances** using the Wazuh 4.14 assisted installer. Each instance runs an indexer and a Wazuh server (one manager master and two workers). The dashboard runs on `wazuh-3`.

This gives you a real three-node indexer cluster and a manager cluster. With exactly three EC2 instances, the dashboard is a single point of failure; the manager master is also a single logical control point. For higher availability, see [When to add instances](#when-to-add-instances).

## Architecture

| EC2 host | Wazuh roles | Private IP example |
|---|---|---|
| `wazuh-1` | Indexer node 1, manager master | `10.0.10.11` |
| `wazuh-2` | Indexer node 2, manager worker | `10.0.20.12` |
| `wazuh-3` | Indexer node 3, manager worker, dashboard | `10.0.30.13` |

Use fixed private IPs or private DNS names that resolve consistently. The sample addresses are placeholders; replace them everywhere. Place instances in separate Availability Zones in one VPC where practical. Keep Wazuh traffic on private subnets. Use a VPN, a bastion/SSM, or a private access path to administer the hosts.

## EC2 sizing and storage

Wazuh's published recommendation for an **indexer by itself** is 8 CPU cores and 16 GB RAM. Because this layout co-locates the indexer and manager, start with the following per node for a small or medium production deployment:

| Resource | Starting size per instance |
|---|---|
| Instance | `m7i.2xlarge` (8 vCPU, 32 GiB RAM; x86_64) |
| Root/data EBS | 500 GiB `gp3` per host as a starting point; encrypted, delete protection as appropriate |
| Network | 1 Gbps or better; same region and VPC |

This is a baseline, not a capacity guarantee. Event rate, enabled decoders/rules, agent count, and retention drive actual CPU, memory, and storage. Calculate indexer disk from your alert volume and retention period before production; Wazuh's current estimate for 90 days is about 1.5 GB per workstation, 3.7 GB per server, and 7.4 GB per network device. Add OS/log space and free-space headroom. Increase EBS size/throughput and instance size based on measured ingest and heap pressure. Keep indexer data on persistent EBS volumes and take tested snapshots/backups.

For a small lab, smaller instances can work, but they do not meet the indexer's published recommended size and are not the production baseline in this guide.

## AWS network and security groups

Create a security group for the Wazuh nodes. Restrict all component ports to the Wazuh security group or trusted endpoint/VPN security groups. Do not expose indexer or manager API ports to the public internet. AWS recommends least-privilege security-group rules and restricting SSH to trusted sources.

| Port/protocol | Source | Purpose |
|---|---|---|
| TCP 22 | Admin VPN/bastion IP or use SSM | SSH administration (omit inbound SSH when using SSM) |
| TCP 443 | Admin VPN/trusted client range; optionally an ALB security group | Dashboard HTTPS |
| TCP 1514 | Wazuh agents or agent-facing load balancer | Agent event traffic |
| TCP 1515 | Agent enrollment sources, if using enrollment service | Agent registration |
| TCP 1516 | Wazuh node security group only | Manager cluster synchronization |
| TCP 9200 | Wazuh node security group only; dashboard/manager hosts | Indexer HTTPS/API |
| TCP 9300 | Wazuh node security group only | Indexer cluster transport |
| TCP 55000 | Admin/API clients only, usually private | Wazuh server API |

Allow required outbound DNS, NTP, OS/Wazuh package repository, and AWS service traffic. Do not add `0.0.0.0/0` inbound rules for SSH, 1514/1515, 1516, 9200, 9300, or 55000. Restrict 443 too, or publish it through an HTTPS load balancer/WAF with appropriate access controls.

## Before you install

1. Create the VPC/subnets, route tables, security groups, and three EC2 instances. Assign stable private addresses/DNS names and encrypted EBS volumes.
2. Use the same supported Linux distribution and architecture on all three hosts. This procedure uses Ubuntu 24.04 LTS x86_64.
3. Set hostnames (`wazuh-1`, `wazuh-2`, `wazuh-3`) and verify that each host can resolve/reach the other two over private networking.
4. Ensure time synchronization is active. Log in with an account that can run `sudo`.
5. Choose a secure administrative workstation or a temporary installation host that can reach all three EC2 private addresses. The generated certificate/password archive is sensitive: transfer it securely, restrict file permissions, and remove extra copies after installation.

## Install the cluster

The Wazuh assistant creates the shared cluster key, component certificates, and generated passwords. Run the following from the installation host. Use private addresses in `config.yml` that match the stable addresses/DNS names the nodes use.

### 1. Generate shared install files

```bash
sudo apt-get update
sudo apt-get install -y curl
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
curl -sO https://packages.wazuh.com/4.14/config.yml
```

Edit `config.yml` to include all three indexer nodes, all three Wazuh server nodes, and one dashboard node. Use this shape and replace the example IPs:

```yaml
nodes:
  indexer:
    - name: node-1
      ip: "10.0.10.11"
    - name: node-2
      ip: "10.0.20.12"
    - name: node-3
      ip: "10.0.30.13"
  server:
    - name: wazuh-1
      ip: "10.0.10.11"
      node_type: master
    - name: wazuh-2
      ip: "10.0.20.12"
      node_type: worker
    - name: wazuh-3
      ip: "10.0.30.13"
      node_type: worker
  dashboard:
    - name: dashboard
      ip: "10.0.30.13"
```

Generate the shared package and certificate archive:

```bash
sudo bash wazuh-install.sh --generate-config-files
```

Copy both `wazuh-install.sh` and `wazuh-install-files.tar` to **all three** EC2 instances using a secure method (for example, `scp` over your private admin path or SSM). Do not put this archive in a public bucket or source repository.

### 2. Install the indexer on all three hosts

On each host, from the directory containing the assistant and archive, run the command for that host:

```bash
# On wazuh-1
sudo bash wazuh-install.sh --wazuh-indexer node-1

# On wazuh-2
sudo bash wazuh-install.sh --wazuh-indexer node-2

# On wazuh-3
sudo bash wazuh-install.sh --wazuh-indexer node-3
```

After all three indexer packages are installed, initialize the cluster **once**, on any one indexer host:

```bash
sudo bash wazuh-install.sh --start-cluster
```

### 3. Install the Wazuh manager/server on all three hosts

```bash
# On wazuh-1
sudo bash wazuh-install.sh --wazuh-server wazuh-1

# On wazuh-2
sudo bash wazuh-install.sh --wazuh-server wazuh-2

# On wazuh-3
sudo bash wazuh-install.sh --wazuh-server wazuh-3
```

The assisted installer uses the `node_type` values in the generated configuration to set up the master and workers. Confirm that every Wazuh server can reach the manager master on TCP 1516 and that manager-agent traffic is permitted as designed.

### 4. Install the dashboard

On `wazuh-3`, run:

```bash
sudo bash wazuh-install.sh --wazuh-dashboard dashboard
```

The dashboard is served on HTTPS TCP 443 by default. Use a trusted DNS name and a certificate from a trusted certificate authority for regular users; the generated install certificate may produce a browser trust warning.

### 5. Retrieve credentials and lock them down

On a host holding the install archive:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
```

Store the generated credentials in an approved secrets manager, restrict access, and change the default dashboard/indexer admin credentials following Wazuh's password guidance. Never commit the archive or password file. After all components are installed, disable the Wazuh package repository on each node as Wazuh recommends, then use a controlled maintenance process for upgrades.

## Access the Wazuh dashboard

From a machine allowed by the dashboard security group, open:

```text
https://<wazuh-3-private-ip-or-dns-name>/
```

If using a public-facing Application Load Balancer, use its HTTPS DNS name instead and keep the EC2 dashboard listener reachable only from the ALB security group. Sign in as `admin` with the generated password from `wazuh-passwords.txt`. Do not expose the dashboard EC2 instance directly to all internet clients.

## Verify the cluster

On any manager node:

```bash
sudo /var/ossec/bin/cluster_control -l
sudo systemctl status wazuh-manager
```

On any indexer node, use the admin password when prompted:

```bash
curl -k -u admin https://127.0.0.1:9200/_cat/nodes?v
```

Expect three indexer nodes and one manager master plus two workers. In normal operation, configure agents to send to an agent-facing TCP 1514 load balancer or a documented failover strategy; configure enrollment against the manager master (TCP 1515) as appropriate. Use Wazuh's agent load-balancer guidance for a production design.

## When to add instances

The three-instance setup clusters the indexer and managers, but it has one dashboard and one manager master. For a more resilient production topology, add:

1. **A fourth EC2 instance for a second dashboard.** Put both dashboards behind an HTTPS Application Load Balancer. This removes the dashboard host as a single point of failure.
2. **A fifth EC2 instance for an additional Wazuh manager worker** (or use it for a second dashboard if that is the immediate priority). A manager cluster has one master; adding workers improves capacity but does not make the master role active-active. Build and document a tested recovery/failover procedure for the master.
3. For clean component isolation and easier independent scaling, plan a larger deployment: **three dedicated indexer instances, at least two dedicated manager instances (one master and one worker), and two dashboard instances** (seven EC2 instances total), plus an ALB if desired. Add manager workers as event volume grows. This is the recommended next step when resources allow; size each role according to its own Wazuh hardware requirements and observed load.

To add an indexer node later, add its name and private IP to `config.yml`, regenerate/copy the certificates and install archive according to Wazuh's node expansion procedure, install with `--wazuh-indexer <new-node-name>`, then join the existing cluster. **Do not run `--start-cluster` again on an existing cluster.** To add a Wazuh server worker, add it as `node_type: worker` in the installation config, regenerate and securely distribute the necessary install files, install it with `--wazuh-server <new-server-name>`, and confirm it joins using `cluster_control -l`. For a second dashboard, define its node in the dashboard list, generate/distribute the certificates, install with `--wazuh-dashboard <new-dashboard-name>`, and register it behind the HTTPS load balancer. Follow the linked Wazuh node-addition instructions before changing an existing live cluster.

## Operations checklist

- Monitor CPU, memory, disk free space, EBS throughput/queue, ingest delays, and cluster health.
- Snapshot/backup indexer storage and back up Wazuh configuration, keys, and secrets using an encrypted, tested process.
- Test restore and node replacement in a non-production environment.
- Keep all nodes on the same Wazuh version; schedule and test upgrades rather than allowing unattended component upgrades.
- Review AWS security-group rules and Wazuh accounts regularly. Restrict dashboard and API access to the people and networks that need it.

## References

- [Wazuh indexer assisted installation](https://documentation.wazuh.com/current/installation-guide/wazuh-indexer/installation-assistant.html)
- [Wazuh server assisted installation](https://documentation.wazuh.com/current/installation-guide/wazuh-server/installation-assistant.html)
- [Wazuh dashboard assisted installation](https://documentation.wazuh.com/current/installation-guide/wazuh-dashboard/installation-assistant.html)
- [Wazuh indexer hardware requirements and storage estimates](https://documentation.wazuh.com/current/installation-guide/wazuh-indexer/index.html)
- [Adding Wazuh server nodes](https://documentation.wazuh.com/current/user-manual/wazuh-server-cluster/adding-new-wazuh-server-nodes.html)
- [Adding Wazuh indexer nodes](https://documentation.wazuh.com/current/user-manual/wazuh-indexer-cluster/add-wazuh-indexer-nodes.html)
- [Wazuh server load balancers](https://documentation.wazuh.com/current/user-manual/wazuh-server-cluster/load-balancers.html)
- [AWS EC2 infrastructure security](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/infrastructure-security.html)
