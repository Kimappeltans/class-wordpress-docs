---
title: Types of servers
---

# Types of servers

A website always runs on a server somewhere. The types differ in **who manages what**: the more you manage yourself, the more control you get and the more you must maintain.

## Who manages what

| | Shared web hosting | Managed WordPress hosting | Virtual private server (VPS) | Cloud virtual machine (IaaS) | Dedicated (bare-metal) server | Containers and serverless |
|---|---|---|---|---|---|---|
| Example | cPanel hosting plans | WordPress.com, WP Engine | Amazon Lightsail, DigitalOcean | **Amazon EC2**, Azure VMs, Google Compute Engine | A rented physical machine | Amazon ECS, AWS Lambda |
| Physical hardware | Provider | Provider | Provider | Provider | Provider (you rent all of it) | Provider |
| Operating system | Provider | Provider | **You** | **You** | **You** | Provider |
| Web server, PHP, database | Provider | Provider | **You** | **You** | **You** | **You** (in the container) |
| WordPress updates | **You** | Provider | **You** | **You** | **You** | **You** |
| Your content | **You** | **You** | **You** | **You** | **You** | **You** |
| Root (administrator) access | No | No | Yes | Yes | Yes | Inside the container |
| Pricing model | Flat monthly | Flat monthly per site | Flat monthly bundle | Per second, per resource | Flat monthly, high | Per request or per second |
| Scales by | Upgrading plan | Upgrading plan | Upgrading bundle | Resizing or adding instances in minutes | Buying hardware | Automatically |

## What each type is for

**Shared web hosting.** Hundreds of customers share one machine. It is the cheapest way to put up a site, but you cannot install software or change the server, and a noisy neighbour slows you down. Good for a personal site; poor for teaching how servers work.

**Managed WordPress hosting.** The provider runs WordPress for you, including updates, backups and caching. Students would learn WordPress, not infrastructure, and per-site pricing multiplies by the size of the class.

**Virtual private server (VPS).** A slice of a physical machine with its own operating system and root access, sold as a fixed monthly bundle of CPU, memory, disk and traffic. **Amazon Lightsail** is AWS's VPS product: simple and predictable, with fewer options than EC2.

**Cloud virtual machine (IaaS, infrastructure as a service).** Like a VPS, but every part is a separate, programmable resource: you choose the instance type, disk, network, firewall and IP address, and pay per second for each. **Amazon EC2** is the most widely used example. This is what employers mean by "cloud skills".

**Dedicated server.** A whole physical machine for one customer. Justified for steady heavy workloads, licensing rules or strict isolation; far more than a class needs.

**Containers and serverless.** The application is packaged and run by a platform that handles the machines. Excellent for modern applications that scale up and down; more moving parts than a single WordPress site needs, and WordPress was designed for a traditional server.

## Why this platform uses a cloud virtual machine

- **It teaches the real thing.** Launching an EC2 instance covers regions, machine images, instance types, firewalls, public IP addresses and SSH, the same concepts used in industry.
- **Full control.** We install exactly the stack we want (Ubuntu, Apache, PHP, MariaDB) and configure Multisite, HTTPS and limits ourselves.
- **Pay only for what runs.** EC2 bills per second; a stopped server pays only for its disk and IP address.
- **Room to grow.** Resizing from `t3.micro` to `t3.small` takes one stop and start; adding a load balancer, a managed database (Amazon RDS) or backups later uses the same account and console.

The trade-off: we are responsible for the operating system and WordPress updates. The [Troubleshooting](../operations/troubleshooting.md#useful-commands) page lists the update commands.
