---
title: EC2 instance types
---

# EC2 instance types

Kim Appeltans
{: .byline }

An **instance type** sets how much CPU and memory an EC2 server gets, and therefore its price. AWS offers hundreds; for a web server you only need to understand four families and how to read the name.

## Reading an instance name

`t3.micro` and `m7i.large` follow the same pattern:

| Part | `t3.micro` | `m7i.large` | Meaning |
|---|---|---|---|
| Family | `t` | `m` | What the instance is balanced for (table below) |
| Generation | `3` | `7` | Higher is newer, usually faster per dollar |
| Processor (optional) | none = Intel | `i` = Intel | `g` = AWS Graviton (Arm), `a` = AMD, `i` = Intel |
| Size | `micro` | `large` | `nano`, `micro`, `small`, `medium`, `large`, `xlarge`, `2xlarge` … each step roughly doubles CPU, memory and price |

## The four families that matter for websites

| Family | Optimized for | Memory per vCPU | Typical use | For class websites? |
|---|---|---|---|---|
| **T** (burstable): `t3`, `t4g` | Low average CPU with short bursts | 0.25 to 4 GiB | Small websites, development, classes | **Yes.** Idle most of the time, busy in bursts. |
| **M** (general purpose): `m7i`, `m7g` | Steady, balanced work | 4 GiB | Busy production websites and applications | Only for a large, always-busy site |
| **C** (compute optimized): `c7i`, `c7g` | High sustained CPU | 2 GiB | Video encoding, batch jobs, game servers | No: WordPress waits on memory and disk, not CPU |
| **R** (memory optimized): `r7i`, `r7g` | Large amounts of memory | 8 GiB | Large databases, in-memory caches | No: far more memory than student sites use |

### How burstable (T) instances work

A T instance earns **CPU credits** every hour it runs below its baseline (10% of each vCPU for `t3.micro`, 20% for `t3.small`) and spends them when it needs more. A class site spends most of the day idle, saving credits, then uses them while students edit. If an instance ran flat out for long periods, the default *unlimited* mode would bill the extra CPU at $0.05 per vCPU-hour (`t3`) or $0.04 (`t4g`). Watch the **CPU credit balance** metric under **Monitoring**; if it stays near zero, move to a larger size or an M instance.

## Prices for the sizes a web server would use

On-demand Linux prices in `us-west-2`, December 2026. Monthly = hourly × 730, server only (add about $3.65 for the public IPv4 address and $0.64 for an 8 GB disk).

| Instance | Family | Processor | vCPU | Memory | Per hour | Per month |
|---|---|---|---|---|---|---|
| `t4g.micro` | Burstable | Graviton (Arm) | 2 | 1 GiB | $0.0084 | $6.13 |
| **`t3.micro`** | Burstable | Intel | 2 | 1 GiB | $0.0104 | **$7.59** |
| `t4g.small` | Burstable | Graviton (Arm) | 2 | 2 GiB | $0.0168 | $12.26 |
| **`t3.small`** | Burstable | Intel | 2 | 2 GiB | $0.0208 | **$15.18** |
| `t3.medium` | Burstable | Intel | 2 | 4 GiB | $0.0416 | $30.37 |
| `t3.large` | Burstable | Intel | 2 | 8 GiB | $0.0832 | $60.74 |
| `c7i.large` | Compute | Intel | 2 | 4 GiB | $0.0892 | $65.12 |
| `m7i.large` | General | Intel | 2 | 8 GiB | $0.1008 | $73.58 |
| `r7i.large` | Memory | Intel | 2 | 16 GiB | $0.1323 | $96.58 |

Sources: [EC2 on-demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/); third-party price trackers for [t4g](https://instances.vantage.sh/aws/ec2/t4g.micro), [m7i and c7i](https://www.doit.com/compute/spot/us-west-2/m7i.large) and [r7i](https://instances.vantage.sh/aws/ec2/r7i.large), which mirror the AWS price list.

## Choosing a family and size

**Why T, not M, C or R.** Student WordPress sites use little CPU on average and need it in short bursts, the exact pattern T instances are priced for. The cheapest M instance with comparable memory (`m7i.large`) costs nearly ten times as much as `t3.micro`.

**Why `micro`.** WordPress, Apache and MariaDB fit in 1 GiB with the 1 GiB swap file the setup script adds. That is enough for a demonstration and for up to about 15 students editing at once. Larger classes need more memory; see [Sizing a shared server](class-sizes.md#sizing-a-shared-server).

**Why `t3` (Intel), not `t4g` (Graviton).** The default Ubuntu image in the launch form is x86, and every tutorial students find online assumes it. Graviton is about 20% cheaper for the same memory and runs this whole stack unchanged on the Arm Ubuntu image; it is a sensible choice once students are comfortable.

**When to change.**

| Sign | Move to |
|---|---|
| Whole class edits at once and the dashboard slows down | `t3.small` (2 GiB), $15.18 a month |
| CPU credit balance stays near zero for days | `t3.medium`, or `m7i.large` if it is busy all day |
| Database grows beyond a few GB or needs backups you do not manage | Keep EC2 for the web server and move the database to Amazon RDS |

To resize, see [Costs → Change the server size](../operations/costs.md#change-the-server-size). The Elastic IP keeps every site address the same.

---

*Last updated December 17, 2026*
{: .updated }
