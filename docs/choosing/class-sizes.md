---
title: Class sizes compared
---

# Class sizes compared

Kim Appeltans
{: .byline }

**Audience:** instructors and academic technology staff planning student websites for a course.

The right setup depends less on the technology than on two numbers: **how many students are enrolled**, and **how many edit at the same time**. This page compares the main approaches for four typical class sizes, on cost, server size, effort and what students learn.

## The four approaches

| Approach | How it works | Best for |
|---|---|---|
| **A server per student** | Each student launches their own EC2 server, as in the [tutorial](../tutorial/index.md) | Courses that teach servers, Linux and the cloud hands-on |
| **One shared server** | One EC2 server runs WordPress Multisite, with a site per student, as in the [instructor guide](../instructor/index.md) | Courses that teach web publishing and want students to see real hosting |
| **The university's WordPress service** | Central IT hosts the sites; faculty request them | Courses that only need students to publish |
| **An education hosting vendor** | For example Reclaim Hosting's Domain of One's Own, bought by the institution | Programs that want every student to own a lasting web presence |

See [WordPress platforms compared](wordpress-platforms.md) for the last two in detail.

## Monthly cost by class size

On-demand AWS prices for `us-west-2`, December 2026, servers always on. Vendor prices are list prices; confirm before budgeting.

| | Seminar (15) | Standard class (40) | Large class (100) | Lecture or several sections (300) |
|---|---|---|---|---|
| **A server per student**, always on | $178 | $475 | $1,188 | $3,564 |
| **A server per student**, on 10 hours a week only | $19 | $50 | $126 | $378 |
| **One shared server** | $12 (`t3.micro`) | $20 (`t3.small`) | $36 (`t3.medium`) | $69 (`t3.large`) |
| **WordPress.com Personal**, one plan per student | $60 | $160 | $400 | $1,200 |

Two options don't scale per class: the **university's WordPress service** is usually free to the course, and **Domain of One's Own** is an institution-wide contract from about $700 a month for up to 500 accounts.

How the figures are built:

- **A server per student:** `t3.micro` with an 8 GB disk and a public IPv4 address, $11.88 a month always on, or $1.26 at 40 hours a month (stopped the rest). See [Costs](../operations/costs.md).
- **One shared server:** compute + Elastic IP $3.65 + disk at $0.08 per GB (8, 16, 30 and 60 GB as the class grows).
- **WordPress.com:** Personal plan at $4 a month, billed yearly.

!!! info "The pattern"
    A server per student costs about the same per student at every size, so the bill grows in a straight line. One shared server grows in steps, and its cost per student *falls* as the class grows: from about $0.80 a student at 15 to about $0.23 at 300.

## Sizing a shared server

Size by **students editing at the same time**, not by enrolment: 300 enrolled students rarely edit all at once, but a 40-student lab session can. These are starting estimates for WordPress Multisite with Apache, PHP and MariaDB on one server; watch memory and CPU credits and resize when needed.

| Students editing at once | Instance | Memory | Disk | Server per month |
|---|---|---|---|---|
| Up to about 15 | `t3.micro` | 1 GiB + 1 GiB swap | 8 GB | $7.59 |
| About 15 to 40 | `t3.small` | 2 GiB | 16 GB | $15.18 |
| About 40 to 100 | `t3.medium` | 4 GiB | 30 GB | $30.37 |
| About 100 to 200 | `t3.large` | 8 GiB | 60 GB | $60.74 |
| Busy all day, every day | `m7i.large` | 8 GiB | 60 GB | $73.58 |

Resizing takes a few minutes and keeps every site and address; see [Change the server size](../operations/costs.md#change-the-server-size). A common pattern is to run the smaller size most of the term and step up only for lab sessions and deadline weeks.

## Comparison by class size

### Seminar, up to 15 students

- **Server per student** is affordable even always on, and teaches the most. Students can use [AWS Academy Learner Lab](https://aws.amazon.com/training/awsacademy/) sandboxes so nothing is billed to a personal card.
- **One shared server** on `t3.micro` is the cheapest option of all and the least work.
- **Recommendation:** a server per student if the course is about the cloud; otherwise one shared server.

### Standard class, 16 to 40 students

- **Server per student** starts to cost real money always on, and the instructor supports up to 40 separate servers. Stopping servers between classes keeps it near $50 a month.
- **One shared server** on `t3.small` handles a full lab session for about $20 a month.
- **Recommendation:** one shared server, with the [tutorial](../tutorial/index.md) as a one-week lab so every student still launches a server once.

### Large class, 41 to 100 students

- **Server per student** passes $1,000 a month always on, and support questions multiply.
- **One shared server** on `t3.medium` still costs under $40. Add nightly backups (EBS snapshots) because one failure now affects every student.
- **University service or vendor** becomes attractive if teaching assistants cannot support a server.
- **Recommendation:** one shared server with backups, or the university's service if the course only needs publishing.

### Lecture course or several sections, 100 students or more

- **One shared server** is now a single point of failure for hundreds of students. Split it: one server per section of 50 to 100, so a problem in one section does not reach the others, or move the database to a managed service (Amazon RDS).
- **University service or vendor** provides central support, sign-in and accessibility checks at a scale one instructor cannot.
- **Recommendation:** a server per section, or a central service. Keep the server-per-student tutorial as a short lab, not the course platform.

## Effort and learning compared

| | Server per student | One shared server | University service | Education vendor |
|---|---|---|---|---|
| What students learn about hosting | Most: they run the whole server | Some: they see the real address, HTTPS and the dashboard | Little | Some: domains and a hosting panel |
| Instructor effort | High: supports every server | Low: one machine, one set of updates | Lowest | Low |
| Risk if something breaks | One student affected | Whole class affected | Central IT handles it | Vendor handles it |
| University sign-in | No | No | Yes | Usually |
| Students keep their site | Only if they keep paying | No, unless they export it | No | Yes |

## Related pages

- [WordPress platforms compared](wordpress-platforms.md): the university service, vendors and managed WordPress
- [EC2 instance types](ec2-instance-types.md): what the instance names mean
- [Costs](../operations/costs.md): unit prices and how to keep the bill under control

---

*Last updated December 17, 2026*
{: .updated }
