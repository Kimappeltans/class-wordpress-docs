---
title: Types of servers
---

# Types of servers

Kim Appeltans
{: .byline }

A website always runs on a **server**: a computer that is always on, connected to the internet, and answers requests from browsers. What changes between hosting types is **who owns that computer, who manages each layer of software on it, and how you pay for it**. This page explains each type in turn, then compares them side by side.

!!! abstract "In short"
    The further down this page you go (from shared hosting towards cloud virtual machines), the more you control and the more you must maintain. This platform uses a **cloud virtual machine** because the course is about learning to run one.

## The six types at a glance

<div class="grid cards" markdown>

-   :lucide-users: **[Shared web hosting](#1-shared-web-hosting)**

    ---

    Many sites on one machine, managed for you. Cheapest; no server access.

    *Bluehost, SiteGround, Hostinger*

-   :lucide-sparkles: **[Managed WordPress](#2-managed-wordpress-hosting)**

    ---

    WordPress run, updated and backed up for you. Priced per site.

    *WordPress.com, WP Engine, Kinsta*

-   :lucide-box: **[Virtual private server](#3-virtual-private-server-vps)**

    ---

    Your own virtual machine for one flat monthly price.

    *Lightsail, DigitalOcean, Linode, Hetzner*

-   :lucide-cloud: **[Cloud virtual machine](#4-cloud-virtual-machine-iaas)**

    ---

    A virtual machine built from separate resources, billed per second. **Used here.**

    *Amazon EC2, Azure VMs, Google Compute Engine*

-   :lucide-server: **[Dedicated server](#5-dedicated-bare-metal-server)**

    ---

    A whole physical machine for one customer.

    *OVHcloud, Hetzner, Liquid Web*

-   :lucide-container: **[Containers and serverless](#6-containers-and-serverless)**

    ---

    You ship the application; the platform runs and scales it.

    *AWS Fargate, AWS Lambda, Google Cloud Run*

</div>

## The layers of a website

Every hosted website sits on the same stack of layers. Each hosting type below differs only in **which layers the provider runs for you**.

| Layer | What it is | Example in this platform |
|---|---|---|
| **Hardware** | The physical machine: processors, memory, disks, network | A server in an AWS data center in Oregon |
| **Virtualization** | Software (a **hypervisor**) that splits one physical machine into several isolated virtual machines | The AWS Nitro hypervisor |
| **Operating system** | The base software that runs programs and manages files and users | Ubuntu Server 26.04 LTS |
| **Web stack** | The web server, programming language and database | Apache, PHP, MariaDB |
| **Application** | The software that makes the website | WordPress Multisite |
| **Content** | Pages, posts, images, users | Each student's site |

## 1. Shared web hosting

**What it is.** The provider puts hundreds of customer websites on one physical server. You get a folder, a control panel (usually **cPanel**) and a database; the provider runs everything else.

**How it works.** All customers share the same operating system, web server and memory. The control panel lets you upload files, create a database and install WordPress with one click.

**Vendors.** Bluehost, SiteGround, HostGator, Hostinger, GoDaddy, Namecheap.

**What you manage.** Only your website files and content.

**Typical cost.** A few dollars a month, often discounted for the first year.

| Strengths | Limitations |
|---|---|
| Cheapest way to publish a site | No root access: you cannot install software or change the server |
| Nothing to maintain below the website | A busy neighbour slows your site down (the **noisy neighbour** problem) |
| Email and domain often bundled | Skills do not transfer to cloud jobs |

**Choose it when** you need one simple website and do not want to learn servers.

## 2. Managed WordPress hosting

**What it is.** Hosting built only for WordPress. The provider installs, updates, backs up and speeds up WordPress for you. Examples: WordPress.com, WP Engine, Kinsta.

**How it works.** Each site runs in an environment tuned for WordPress, with caching, a content delivery network and automatic backups. You log in to WordPress and the provider's dashboard; there is usually no server access at all.

**Vendors.** WordPress.com, WP Engine, Kinsta, Pressable, Flywheel.

**What you manage.** Your content, theme and allowed plugins.

**Typical cost.** Priced per site, from a few dollars to tens of dollars a month; costs multiply with the number of sites.

| Strengths | Limitations |
|---|---|
| WordPress stays fast, updated and backed up | Students learn WordPress, not hosting |
| Expert WordPress support | Plugin restrictions on cheaper plans |
| No server to secure | Per-site pricing multiplies with every student |

**Choose it when** the site matters more than the infrastructure, such as a business or department website.

## 3. Virtual private server (VPS)

**What it is.** Your own **virtual machine**: a slice of a physical server with its own operating system, memory and disk, isolated from other customers by a hypervisor. You get **root access** (full administrator rights). Examples: Amazon Lightsail, DigitalOcean Droplets, Akamai (Linode), Hetzner.

**How it works.** You pick a plan, a bundle of CPU, memory, disk and monthly traffic for one flat price, and an operating system image. Within a minute you can log in over **SSH** (an encrypted terminal connection) and install whatever you want.

**Vendors.** Amazon Lightsail, DigitalOcean, Akamai (Linode), Vultr, Hetzner, OVHcloud.

**What you manage.** The operating system, security updates, web stack, application and content.

**Typical cost.** About $5 to $24 a month for 1 to 4 GB of memory, with the IP address, disk and traffic included. See [Comparing cloud providers](cloud-providers.md).

| Strengths | Limitations |
|---|---|
| Full control at a predictable price | You are the system administrator: updates and security are yours |
| Simple dashboards; good for learning Linux | Fewer services around the server than a hyperscaler |
| One price includes IP, disk and traffic | On several providers a stopped server is still billed |

**Choose it when** you want a real server with a simple, fixed monthly bill.

## 4. Cloud virtual machine (IaaS)

**What it is.** Also a virtual machine with root access, but sold as **infrastructure as a service (IaaS)** by a **hyperscaler**, one of the very large cloud providers: Amazon Web Services (**EC2**), Microsoft Azure (Virtual Machines) and Google Cloud (Compute Engine). Every part of the server is a separate resource you choose and pay for.

**How it works.** You assemble the server from parts:

- an **instance type** (how many vCPUs and how much memory; see [EC2 instance types](ec2-instance-types.md)),
- a **machine image** (the operating system to boot from),
- a **disk** (an EBS volume on AWS),
- a **network and firewall** (a VPC and a security group),
- a **public IP address** (temporary, or fixed with an Elastic IP).

Each is billed separately, per second, and can be changed independently: resize the server, grow the disk, or tighten the firewall without rebuilding.

**Vendors.** Amazon EC2, Microsoft Azure Virtual Machines, Google Compute Engine, Oracle Cloud Infrastructure, IBM Cloud Virtual Servers.

**What you manage.** The same layers as a VPS, plus the cloud resources around it.

**Typical cost.** About $8 to $20 a month for 1 to 2 GiB of memory once the IP address and disk are added. Stopping the server stops the compute charge.

| Strengths | Limitations |
|---|---|
| The skills employers and cloud certifications ask for | More concepts to learn before the first website appears |
| Pay per second; stopped servers stop the compute bill | Bills have several line items and need watching |
| Hundreds of services in the same account: databases, backups, CDN, load balancers | Easy to leave something running and pay for it |

**Choose it when** the goal is to learn or run real cloud infrastructure, or when the site may grow into more than one server. **This platform uses this type.**

## 5. Dedicated (bare-metal) server

**What it is.** A whole physical machine rented to one customer, with no virtualization layer shared with anyone else.

**How it works.** The provider racks and powers the hardware; you install and run everything on it. Some clouds also offer bare-metal instances.

**Vendors.** OVHcloud, Hetzner dedicated servers, Liquid Web, IBM Cloud Bare Metal, Amazon EC2 bare-metal instances.

**What you manage.** Everything above the hardware.

**Typical cost.** Tens to hundreds of dollars a month.

| Strengths | Limitations |
|---|---|
| All the machine's power, no noisy neighbours | Far more capacity than a class needs |
| Meets some licensing and isolation rules | Slow to scale: more capacity means more hardware |

**Choose it when** a workload is heavy and steady all year, or rules require physical isolation.

## 6. Containers and serverless

**What it is.** Instead of managing a server, you package the application and let a platform run it. A **container** bundles an application with everything it needs (Docker is the common format) and runs on services such as Amazon ECS or Kubernetes. **Serverless** platforms such as AWS Lambda run small pieces of code only when a request arrives.

**How it works.** The platform starts, stops and scales copies of your application automatically; you never log in to a machine.

**Vendors.** Amazon ECS and AWS Fargate, AWS Lambda, Google Cloud Run, Azure Container Apps, managed Kubernetes (Amazon EKS, Azure AKS, Google GKE).

**What you manage.** The application package and its configuration; the platform manages the servers.

**Typical cost.** Pay per second of running time or per request; can be very low for quiet sites and grows with traffic.

| Strengths | Limitations |
|---|---|
| Scales automatically with traffic | More moving parts: images, registries, orchestration |
| No operating system to patch | WordPress expects a traditional server with a local disk |

**Choose it when** building modern applications that must scale up and down, not for a classroom WordPress platform.

## Side-by-side comparison

| | Shared hosting | Managed WordPress | VPS | Cloud VM (IaaS) | Dedicated | Containers / serverless |
|---|---|---|---|---|---|---|
| Vendors | Bluehost, SiteGround, Hostinger, GoDaddy | WordPress.com, WP Engine, Kinsta | Lightsail, DigitalOcean, Linode, Vultr, Hetzner | **Amazon EC2**, Azure VMs, Google Compute Engine, Oracle Cloud | OVHcloud, Hetzner, Liquid Web | AWS Fargate, AWS Lambda, Google Cloud Run |
| Root access | No | No | Yes | Yes | Yes | Inside the container |
| Operating system managed by | Provider | Provider | **You** | **You** | **You** | Provider |
| Web stack managed by | Provider | Provider | **You** | **You** | **You** | **You** (in the container) |
| Pricing model | Flat monthly | Per site, monthly | Flat monthly bundle | Per second, per resource | Flat monthly, high | Per request or per second |
| Scales by | Upgrading the plan | Upgrading the plan | Upgrading the bundle | Resizing or adding instances in minutes | Buying hardware | Automatically |
| Skills transfer to cloud jobs | Low | Low | Medium | **High** | Medium | High |
| Fit for a class server | Poor | Poor (cost per student) | Good | **Best** | Poor | Poor |

## Why this platform uses a cloud virtual machine

- **It teaches the real thing.** Launching an EC2 instance covers regions, machine images, instance types, firewalls, public IP addresses and SSH: the concepts used in industry and in cloud certifications.
- **Full control.** We install exactly the stack we want (Ubuntu, Apache, PHP, MariaDB) and configure Multisite, HTTPS and limits ourselves.
- **Pay only for what runs.** EC2 bills per second; a stopped server pays only for its disk and IP address.
- **Room to grow.** Resizing takes one stop and start; backups, a managed database or a CDN can be added in the same account later.

The trade-off: we are responsible for operating system and WordPress updates. [Troubleshooting](../operations/troubleshooting.md#useful-commands) lists the update commands.

## Related pages

- [EC2 instance types](ec2-instance-types.md): choosing the size and family of the virtual machine
- [Comparing WordPress platforms](wordpress-platforms.md): university WordPress, education vendors and managed hosts compared
- [Comparing cloud providers](cloud-providers.md): prices and trade-offs across AWS, Azure, Google Cloud and VPS providers
- [Glossary](../reference/glossary.md): definitions of every term used here

---

*Last updated December 17, 2026*
{: .updated }
