---
title: Compare options
---

# Compare options

Kim Appeltans
{: .byline }

This section explains the choices behind a class web server: which approach suits which class size, which hosting platform, which cloud provider and which server size. Each page compares the options side by side and says when each one wins.

## Start with two questions

1. **What should students learn?** Publishing a website, or how hosting and servers work?
2. **How many students, and how many at the same time?** Enrolment decides the budget; simultaneous editing decides the server size.

| If the course... | Consider | Read |
|---|---|---|
| Teaches servers, Linux or the cloud, and is small | A server per student | [Class sizes compared](class-sizes.md) |
| Teaches web publishing with real hosting, any size up to about 100 | One shared WordPress Multisite server | [Class sizes compared](class-sizes.md) |
| Only needs students to publish, or needs university sign-in | The university's WordPress service | [WordPress platforms compared](wordpress-platforms.md) |
| Wants every student to keep a site after the course | An education hosting vendor | [WordPress platforms compared](wordpress-platforms.md) |

## The pages in this section

| Page | Answers |
|---|---|
| [Class sizes compared](class-sizes.md) | What each approach costs for 15, 40, 100 and 300 students, and how big a shared server must be |
| [How it works](../architecture.md) | How a request reaches a student site, and what each AWS resource does |
| [WordPress platforms compared](wordpress-platforms.md) | The university service, education vendors, WordPress.com, Lightsail and EC2 |
| [Types of servers](server-types.md) | Shared hosting, managed WordPress, VPS, cloud virtual machines, dedicated servers and serverless |
| [Cloud providers compared](cloud-providers.md) | AWS, Azure, Google Cloud, DigitalOcean, Linode, Hetzner and Oracle on price and fit |
| [EC2 instance types](ec2-instance-types.md) | What `t3.micro` means, and which family and size to pick |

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
