# LAB 02: Build a Secure 2-Tier App

**Goal:** put a web server on the internet while keeping the database server private.

**Time:** 60 minutes | **Cost:** about $0.04 an hour | **Built with:** Azure portal, Virtual Network, NSGs, Linux VMs

## Video walkthrough

Watch the 4-minute video walkthrough [here](https://www.loom.com/share/f6ffba0c1bf541deb4ca3fdaeb760608).

## Why it matters

An ecommerce business needs customers to reach its website, but never its customer database. Separating the two keeps the database off the internet, even if the web server is attacked.

## Key services

| Service | What it is | Why it keeps us secure |
| --- | --- | --- |
| Virtual network (VNet) | A private, isolated network in Azure | The internet cannot reach resources inside it unless you allow it |
| Subnet | A smaller segment of the VNet | Separates the public web server from the private database server |
| Network security group (NSG) | A list of inbound and outbound firewall rules | Controls who can reach each server and who is denied |

## Architecture

![A subscription holds a resource group and a virtual network with two subnets. The public subnet has a web server with a public IP. The private subnet has a database server with no public IP that accepts traffic only from the web subnet.](images/architecture.png)

For each server I asked two questions: **who needs to reach it, and who must not?**

**Key decision:** Azure lets everything inside a virtual network talk by default. Allowing the web subnet was not enough, so I also denied everything else.

*The VMs stand in for each tier. This lab covers network design, so no web or database software is installed.*

## Build it

1. **Create the network.** In `rg-lab02-jr2tierwebapp` (East US), create `vnet-lab02` (10.0.0.0/16) with subnets `snet-web` (10.0.1.0/24) and `snet-db` (10.0.2.0/24).
   *Why: separate subnets let each tier have its own rules.*

2. **Deploy the web server.** Create `vm-web-01` (Ubuntu 24.04, `Standard_B1s`) in `snet-web` with a public IP. Allow HTTP and SSH.
   *Why: this is the only server the internet should see.*

3. **Deploy the database server.** Create `vm-db-01` in `snet-db` with the same image, size and SSH key. Set **Public IP** and **Public inbound ports** to **None**.
   *Why: with no public IP, there is no direct path from the internet.*

4. **Test the connection.** Connect to the web server over SSH, a secure command line for Linux servers, then ping the database server.

   ```bash
   ssh -i key-lab02.pem azureuser@<web-public-ip>
   ping -c 4 10.0.2.4
   ```

   *Why: replies prove the two servers are connected inside the VNet.*

5. **Lock down the database firewall.** Add two inbound rules to `vm-db-01-nsg`, for any port and protocol.

   | Priority | Name | Source | Action |
   | --- | --- | --- | --- |
   | 100 | `Allow-Web-Subnet` | 10.0.1.0/24 | Allow |
   | 200 | `Deny-All-Other` | Any | Deny |

   *Why: the lowest number is checked first, so the web tier gets in and everything else is refused.*

## Prove it works

**The finished build.** Only `vm-web-01` has a public IP:

![Azure Resource visualizer showing both virtual machines, their network interfaces and security groups, the virtual network, and one public IP attached to vm-web-01](images/build.png)

**The database firewall.** Web subnet allowed, everything else denied:

![Inbound rules on vm-db-01-nsg: priority 100 allows 10.0.1.0/24, priority 200 denies any other source](images/firewall-rules.png)

**After the lockdown.** The web server still reaches the database server:

![Terminal on vm-web-01 showing four ping replies from 10.0.2.4 with no packet loss](images/ping.png)

## Clean up

Delete the resource group `rg-lab02-jr2tierwebapp`. This permanently removes everything. Stopping the VMs is not enough, because disks and the public IP are still charged (about $30 a month if the lab is left running).

---

## In the real world

| In this lab | In production | Approx. cost a month |
| --- | --- | --- |
| SSH to a public IP | Azure Bastion, with no public SSH. At the very least, allow only your own IP as the source | $140 |
| HTTP straight to the web server | HTTPS through an Application Gateway with a web application firewall | $430 |
| One small web server | Two larger web servers in separate zones | $150 |
| A VM standing in for the database | Managed PostgreSQL with a standby copy | $290 |
| No internet access for database updates | Not needed for a managed database. A NAT gateway gives the web servers a safe way out | $35 |
| Any port from web to database | Only the database port, such as 5432 | Free |
| Built by hand | Terraform and a pipeline with approvals | Free tools |
| **Total** | | **About $1,050** |

A smaller business could start for far less by using one web server and no standby database.

*Estimates in US dollars for East US, checked December 2026, before traffic, backups and monitoring. Check current prices in the [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/).*

---

*Based on "Lab 02: Building a Secure 2-Tier Web Application".*
