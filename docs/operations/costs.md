---
title: Costs
---

# Costs

Kim Appeltans
{: .byline }

A shared class server on `t3.micro` costs about **$12 a month** always on, or **under $5 a month** when it is stopped outside class hours. For larger classes and other approaches, see [Class sizes compared](../choosing/class-sizes.md).

Prices are AWS on-demand list prices for `us-west-2` as of December 2026. Check the [EC2 pricing page](https://aws.amazon.com/ec2/pricing/on-demand/) before you budget.

## Unit prices

| Item | Price |
|---|---|
| `t3.micro` (2 vCPU, 1 GiB) | $0.0104 per hour |
| `t3.small` (2 vCPU, 2 GiB) | $0.0208 per hour |
| `t3.medium` (2 vCPU, 4 GiB) | $0.0416 per hour |
| `t3.large` (2 vCPU, 8 GiB) | $0.0832 per hour |
| Elastic IP (public IPv4) | $0.005 per hour, running or stopped ([AWS](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/)) |
| EBS gp3 storage | about $0.08 per GB per month ([AWS](https://aws.amazon.com/ebs/pricing/)) |

## Monthly cost of one shared server

| Scenario | Compute | Elastic IP | 8 GB disk | Total per month |
|---|---|---|---|---|
| `t3.micro`, always on (730 h) | $7.59 | $3.65 | $0.64 | **$11.88** |
| `t3.small`, always on (730 h) | $15.18 | $3.65 | $0.64 | **$19.47** |
| `t3.micro`, on 40 h (class hours only) | $0.42 | $3.65 | $0.64 | **$4.71** |
| Stopped all month | $0 | $3.65 | $0.64 | **$4.29** |

For comparison, a separate `t3.micro` for each student costs about $11.88 per student per month always on, or $1.26 at 40 hours a month.

The AWS Free Tier, where your account still has it, covers 750 hours a month of `t3.micro` and of public IPv4, which is this whole server.

## Change the server size

Switch to `t3.small` before a class where every student edits at once. The Elastic IP keeps the address, so no site address changes.

1. **Instances** → select the server → **Instance state → Stop instance**.
2. When it shows *Stopped*: **Actions → Instance settings → Change instance type** → `t3.small` → **Change**.
3. **Instance state → Start instance**.

## Keep costs under control

- [ ] Create a monthly budget with email alerts in **AWS Budgets**.
- [ ] Stop the server outside class if students do not need their sites online all week.
- [ ] Release the Elastic IP and terminate the server at the end of the term; see [Shut down](shutdown.md).

---

*Last updated December 17, 2026*
{: .updated }
