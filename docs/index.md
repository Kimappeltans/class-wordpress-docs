---
title: Overview
---

# Classroom Cloud Platform

Kim Appeltans
{: .byline }

<div class="hero" markdown>

<p class="hero-kicker">Deploying and managing student websites on AWS</p>

<p class="hero-title">One server. Twenty student websites. About $12 a month.</p>

<p class="hero-text">An Ubuntu server on Amazon EC2 runs a separate WordPress site for every student. Students build in the browser; the instructor manages one machine.</p>

[Start the instructor guide](instructor/index.md){ .md-button .md-button--primary }
[See why this setup](choosing/index.md){ .md-button }

</div>

<div class="grid cards" markdown>

-   :lucide-scale: **Choosing a server**

    ---

    Server types, EC2 instance families and seven cloud providers compared on price and fit.

    [:lucide-arrow-right: Compare the options](choosing/index.md)

-   :lucide-network: **Architecture**

    ---

    How a request reaches a student site, and every AWS resource explained.

    [:lucide-arrow-right: See the design](architecture.md)

-   :lucide-terminal: **Instructor guide**

    ---

    Launch the server, fix its address, install WordPress and add students in about 30 minutes.

    [:lucide-arrow-right: Set it up](instructor/index.md)

-   :lucide-graduation-cap: **Student guide**

    ---

    Sign in, choose a theme, and publish pages from the browser.

    [:lucide-arrow-right: Get started](students/getting-started.md)

-   :lucide-wallet: **Costs and operations**

    ---

    Monthly costs, resizing, troubleshooting and shutting down at the end of term.

    [:lucide-arrow-right: Run it](operations/costs.md)

-   :lucide-book-open: **Reference**

    ---

    The full setup script and a plain-language glossary of every term.

    [:lucide-arrow-right: Look it up](reference/glossary.md)

</div>

![A student's WordPress site served from the class server](assets/images/student-site.jpg){ loading=lazy .shot }

## At a glance

| Item | Value |
|---|---|
| Cloud provider | Amazon Web Services (AWS), region US West (Oregon) `us-west-2` |
| Server | One EC2 virtual machine, `t3.micro` (2 vCPU, 1 GiB memory) |
| Operating system | Ubuntu Server 26.04 LTS |
| Web stack | Apache 2, PHP 8.5, MariaDB |
| Application | WordPress Multisite, one site per student |
| Student addresses | `https://studentNN.100-23-240-250.sslip.io` (free, no domain to buy) |
| HTTPS | Free Let's Encrypt certificate, renewed automatically |
| Running cost | About $12 a month for the whole class, server always on |

## Why one shared server

A server per student costs about twenty times as much and asks every student to manage Linux. A single WordPress Multisite server gives each student an isolated website and dashboard, while the instructor keeps one machine, one set of updates and one bill. [Choosing a server](choosing/index.md) compares server types, EC2 instance types and cloud providers, and explains each choice.

!!! info "Reference deployment"
    Every screenshot in this documentation comes from a working reference server, instance `i-063d1012272d684cb` in `us-west-2`, with network address `https://100-23-240-250.sslip.io`. Your server will have a different IP address and therefore different site addresses.
