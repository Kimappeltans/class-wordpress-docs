---
title: Glossary
---

# Glossary

Kim Appeltans
{: .byline }

Cloud and web hosting are full of jargon, and people who use it daily forget that others don't. Every term used in this documentation is defined here in plain language, in alphabetical order.

Amazon Machine Image (AMI)
:   The saved disk image an EC2 server boots from: an operating system plus any preinstalled software. This platform uses Canonical's Ubuntu Server 26.04 LTS image.

Apache (HTTP Server)
:   The web server program. It receives requests from browsers, handles HTTPS and passes `.php` pages to PHP.

Availability Zone
:   One or more separate data centers inside an AWS region, with their own power and network. `us-west-2a` is one zone in the Oregon region.

Burstable instance
:   An instance type (the EC2 **T** family) that runs at a low baseline CPU level, earns **CPU credits** while idle, and spends them to run faster for short periods. Suited to websites that are quiet most of the time.

Certbot
:   The free tool that requests and renews HTTPS certificates from **Let's Encrypt**.

Cloud provider
:   A company that rents computing resources over the internet. The three largest, the **hyperscalers**, are Amazon Web Services, Microsoft Azure and Google Cloud.

CPU credit
:   The unit a burstable instance earns when it runs below its baseline and spends when it runs above it. One credit equals one vCPU running at 100% for one minute.

DNS (Domain Name System)
:   The internet's address book: it turns a name such as `student01.100-23-240-250.sslip.io` into an IP address such as `100.23.240.250`.

EBS (Elastic Block Store) volume
:   The virtual hard disk attached to an EC2 server. It keeps its data when the server is stopped and is deleted when the server is terminated, unless set otherwise.

EC2 (Elastic Compute Cloud)
:   Amazon's service for renting virtual servers, called **instances**, billed per second.

EC2 Instance Connect
:   A way to open an SSH terminal to an EC2 server from the browser. AWS pushes a short-lived key for each session, so no key file is needed.

Elastic IP
:   A public IPv4 address that belongs to your AWS account and stays the same when the server is stopped and started. Billed at $0.005 per hour.

gp3
:   The current general-purpose SSD type for EBS volumes, with 3,000 IOPS included.

HTTPS
:   The encrypted version of HTTP, shown as a padlock in the browser. Requires a **certificate** that proves the site's name.

Hypervisor
:   Software that divides one physical machine into several isolated **virtual machines**.

IaaS (infrastructure as a service)
:   Renting servers, storage and networks as separate, programmable resources, as with Amazon EC2. Compare **VPS**, **PaaS** and **SaaS**.

Instance
:   One virtual server on EC2.

Instance type
:   The size and family of an EC2 instance, such as `t3.micro`: it sets the number of vCPUs, the memory and the price. See [EC2 instance types](../choosing/ec2-instance-types.md).

IOPS
:   Input/output operations per second: how many separate reads and writes a disk can handle each second.

IP address (IPv4)
:   The numeric address of a machine on the internet, such as `100.23.240.250`. AWS charges for every public IPv4 address.

LAMP stack
:   **L**inux, **A**pache, **M**ySQL or **M**ariaDB, and **P**HP: the classic set of software for running dynamic websites, and the one this platform uses.

Let's Encrypt
:   A free, non-profit certificate authority that issues the HTTPS certificates this platform uses. Certificates last 90 days and renew automatically.

MariaDB
:   A free, open-source relational database that works like MySQL. WordPress stores all posts, pages, users and settings in it.

Multisite (WordPress)
:   A WordPress feature that runs many separate sites from one installation and one database, managed by a **network administrator**.

On-demand pricing
:   Paying by the second or hour with no commitment. Reserved Instances and Savings Plans cost less in exchange for a one- or three-year commitment.

PaaS (platform as a service)
:   A service that runs your application for you without exposing the server, such as AWS Elastic Beanstalk or Heroku.

PHP
:   The programming language WordPress is written in. Apache runs it on every page request.

Region
:   A geographic area where a cloud provider has data centers, such as US West (Oregon), `us-west-2`. Resources live in one region.

Root access
:   Full administrator rights on a server: you can install software and change any setting. Available on a VPS or cloud VM, not on shared hosting.

SaaS (software as a service)
:   Finished software used through the browser, such as WordPress.com or Google Docs.

Security group
:   The virtual firewall around an EC2 instance. Its **inbound rules** list which ports accept traffic and from where.

sslip.io
:   A free DNS service that answers any name containing an IP address with that address, giving each site a working name without buying a domain.

SSH (Secure Shell)
:   An encrypted connection for typing commands on a remote server, normally on port 22.

Swap
:   Disk space the operating system uses as overflow memory when RAM is full. Slower than RAM, but prevents crashes on small servers.

Ubuntu Server LTS
:   A free Linux operating system. **LTS** (long-term support) releases receive security updates for five years.

vCPU
:   A virtual CPU: one processing thread available to a virtual machine.

Virtual machine (VM)
:   A software-defined computer with its own operating system, running alongside others on shared physical hardware.

VPC (Virtual Private Cloud)
:   Your private, isolated network inside AWS. Every account has a default VPC in each region.

VPS (virtual private server)
:   A virtual machine sold as a flat monthly bundle of CPU, memory, disk and traffic, such as Amazon Lightsail or a DigitalOcean Droplet.

WP-CLI
:   The command-line tool for managing WordPress: creating sites and users, installing plugins, updating, searching and replacing.

!!! question "Missing a term?"
    If a word in this documentation is not explained here, open an issue in the [documentation repository](https://github.com/Kimappeltans/class-wordpress-docs/issues) and it will be added.

---

*Last updated December 17, 2026*
{: .updated }
