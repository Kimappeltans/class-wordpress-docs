---
title: Overview
---

# Classroom Cloud Platform

Kim Appeltans
{: .byline }

This documentation describes a shared class server for student websites: one Ubuntu server on Amazon EC2 runs WordPress Multisite, with a separate site for each student. It covers planning, setup, day-to-day running and costs.

## Start here

| You are | Go to | What you'll find |
|---|---|---|
| **The instructor** setting up a class | [Instructor guide](instructor/index.md) | Four steps, about 30 minutes, every command given |
| **A student** with a login | [Student guide](students/getting-started.md) | Sign in, pick a theme, publish pages |
| **Evaluating the design** | [Servers guide](choosing/index.md) | Why one shared server, the architecture, the alternatives |
| **Running the class** during term | [Run the class](operations/index.md) | Costs, fixes for common problems, end-of-term shutdown |

<div class="grid cards" markdown>

-   :lucide-scale: **1 Servers guide**

    ---

    Why one shared server, how a request reaches a student site, and WordPress platforms, cloud providers and server types compared.

    [:lucide-arrow-right: Why this setup](choosing/index.md)

-   :lucide-terminal: **2 Instructor guide**

    ---

    Launch the server, fix its address, install WordPress and add students in about 30 minutes.

    [:lucide-arrow-right: Start the four steps](instructor/index.md)

-   :lucide-graduation-cap: **3 Student guide**

    ---

    Sign in, choose a theme, and publish pages from the browser.

    [:lucide-arrow-right: Get started](students/getting-started.md)

-   :lucide-wallet: **4 Run the class**

    ---

    Monthly costs, troubleshooting and shutting down at the end of term.

    [:lucide-arrow-right: Run it](operations/index.md)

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

A server per student costs about twenty times as much and asks every student to manage Linux. A single WordPress Multisite server gives each student an isolated website and dashboard, while the instructor keeps one machine, one set of updates and one bill. The [Servers guide](choosing/index.md) compares WordPress platforms, cloud providers, server types and EC2 instance types, and explains each choice.

!!! info "Reference deployment"
    Every screenshot in this documentation comes from a working reference server, instance `i-063d1012272d684cb` in `us-west-2`, with network address `https://100-23-240-250.sslip.io`. Your server will have a different IP address and therefore different site addresses.

---

*Last updated December 17, 2026*
{: .updated }
