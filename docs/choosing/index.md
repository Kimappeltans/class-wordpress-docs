---
title: Compare options
---

# Compare options

Kim Appeltans
{: .byline }

This platform runs on **one shared Amazon EC2 `t3.micro` server** because it gives every student a working website for about **$12 a month for the whole class**, while still teaching real cloud infrastructure. This section explains the alternatives and why they lost.

![Monthly cost for a class of 20: one shared server costs 12 to 20 dollars, a server per student costs 140 to 238 dollars](../assets/images/class-cost-comparison.svg)

## The decision in one table

| Question | Our answer | Consequence |
|---|---|---|
| Use a university or vendor WordPress platform instead? | **No, for this course**: it teaches hosting, so students need to see the server | The university's WordPress service or Domain of One's Own fit courses that only publish. See [Comparing WordPress platforms](wordpress-platforms.md). |
| Hosting model? | A **cloud virtual machine** (IaaS) | We control the operating system and stack; we also patch it. See [Types of servers](server-types.md). |
| One server or one per student? | **One shared server** | About a twentieth of the cost; students get a site, not a server. See [Comparing cloud providers](cloud-providers.md). |
| Which AWS service? | **EC2**, not Lightsail | Same price at this size, but EC2 teaches the concepts industry uses: instance types, security groups, Elastic IPs. |
| Which instance family? | **T (burstable)** | A class site is idle most of the time and busy in short bursts, which is exactly what burstable instances are priced for. See [EC2 instance types](ec2-instance-types.md). |
| Which size? | **`t3.micro`** (1 GiB), moving to **`t3.small`** (2 GiB) for full-class sessions | Enough memory for WordPress with swap; one click to resize. |
| Which processor? | **Intel x86 (`t3`)** | Matches the default Ubuntu image and every tutorial. Graviton (`t4g`) is cheaper per GiB and a sound next step. |

## How to choose for your own project

Answer these in order. Each answer narrows the next.

1. **Do you need to manage the server at all?** If students only need a website, managed WordPress hosting is simpler. If the course teaches servers, Linux or the cloud, you need a virtual machine.
2. **How many separate machines do you need?** One per learner only if each must have root access. Otherwise share one and separate the users in software.
3. **How busy is it, and how steady?** Mostly idle with bursts: a burstable T instance. Busy all day: a general-purpose M instance.
4. **What runs out first, CPU or memory?** WordPress and databases run out of memory first; pick by GiB, not by vCPU.
5. **What does it cost per month, all in?** Add the server, the public IPv4 address and the disk. A stopped EC2 server still pays for the last two.

!!! info "Prices"
    All prices in this section are AWS on-demand list prices for Linux in US West (Oregon), `us-west-2`, as of December 2026, and assume 730 hours a month. Prices differ by region and change over time; check the [EC2 pricing page](https://aws.amazon.com/ec2/pricing/on-demand/) and the [Lightsail pricing page](https://aws.amazon.com/lightsail/pricing/) before you budget.

---

*Last updated December 17, 2026*
{: .updated }
