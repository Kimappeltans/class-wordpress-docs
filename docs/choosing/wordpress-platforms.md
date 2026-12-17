---
title: Comparing WordPress platforms
---

# Comparing WordPress platforms

Kim Appeltans
{: .byline }

**Audience:** instructors and academic technology staff choosing where student websites should live.

Before building a server, check whether a platform the university already runs, or an education vendor, meets the course's needs. This page compares five options for giving each student their own WordPress site. For costs at different class sizes, see [Class sizes compared](class-sizes.md).

## The options

**The university's own WordPress service.** Many universities run a central WordPress platform, hosted by central IT, with ready-made university themes and university sign-in. Faculty request a course site through the IT help portal, and sites must meet the university's web accessibility standards. Allow time for the request and launch.

**Reclaim Hosting, Domain of One's Own.** An education vendor that gives each student their own domain and hosting (cPanel, with one-click WordPress and over 100 other open-source applications), branded for the institution and connected to single sign-on. Sold to institutions in blocks of 500 accounts, starting at about $8,400 a year.

**WordPress.com.** Managed WordPress from Automattic. Each student buys or is given a plan; paid plans can install plugins. Personal is about $4 a month billed yearly ($9 billed monthly); Business is about $25 a month billed yearly.

**Amazon Lightsail with the WordPress blueprint.** A preconfigured WordPress server at a flat monthly price. Simple, but it is one site per server unless you set up Multisite yourself.

**Self-managed WordPress Multisite on Amazon EC2 (this platform).** One shared server the instructor runs, with a site for every student. About $12 a month for the class. See [Why this setup](index.md).

## Side by side

Prices checked December 2026; confirm with each vendor.

| | University WordPress service | Reclaim Hosting (Domain of One's Own) | WordPress.com | Lightsail WordPress | EC2 Multisite (this platform) |
|---|---|---|---|---|---|
| **How cost scales** | Usually no charge to the course | Institutional contract, from about $700 a month for up to 500 accounts | About $4 per student per month (Personal, billed yearly) | Per server: from $12 a month | One shared server: about $12 to $69 a month from 15 to 300 students |
| **Who runs and patches it** | Central IT | Reclaim Hosting | Automattic | Instructor | Instructor |
| **University sign-in (single sign-on)** | Yes | Available, set up per institution | No | No | No |
| **Data classification** | Public; confirm with Information Security for anything else | Needs information security approval for anything beyond Public | Public content only | Public content only | Public content only |
| **Accessibility** | University themes built to its accessibility standards | Depends on the theme students choose | Depends on the theme | Depends on the theme | Depends on the theme; check with an accessibility checker |
| **Time to first site** | Days to weeks (request and launch) | Weeks (contract and setup) | Minutes | About 15 minutes | About 30 minutes |
| **Students keep their site after the course** | No | Yes, they can take the domain with them | Yes, if they keep paying | No | No, unless they export it |
| **What students learn** | Content and WordPress | Hosting, domains and WordPress | WordPress | WordPress | WordPress, and how the cloud server behind it works |

## Questions to ask before choosing

1. **What should students learn?** Publishing only, or how hosting and servers work?
2. **What data will the sites hold?** Public coursework only, or anything the university classifies as Internal, Confidential or Restricted?
3. **Does it need university sign-in?** If yes, start with the university's WordPress service or a vendor with single sign-on.
4. **Who supports it at 11 p.m. before a deadline?** A central team, a vendor, or the instructor?
5. **Does it need to meet accessibility standards?** University websites must meet the institution's web accessibility standards.
6. **How fast is it needed?** A central request or a vendor contract takes days to weeks; a server takes an afternoon.
7. **Should students keep their site?** Only Domain of One's Own and WordPress.com make that straightforward.

## Scoring for this course

This course teaches web deployment, so skills carry the most weight. Scores are 1 (poor) to 5 (best). Change the weights for a different course and the answer can change.

| Criterion | Weight | University WordPress | Reclaim | WordPress.com | Lightsail | EC2 Multisite |
|---|---|---|---|---|---|---|
| What students learn about hosting | 30% | 1 | 4 | 1 | 3 | 5 |
| Cost | 20% | 4 | 2 | 2 | 4 | 5 |
| Security, sign-in and data | 20% | 5 | 4 | 3 | 2 | 2 |
| Support load on the instructor | 15% | 5 | 4 | 4 | 2 | 2 |
| Time to start | 15% | 2 | 2 | 5 | 4 | 4 |
| **Weighted score** | | **3.15** | **3.30** | **2.65** | **3.00** | **3.80** |

## Recommendation

- **Course teaches the web and the cloud:** self-managed EC2 Multisite. Students see the server, the address and the security rules behind their site.
- **Course only needs students to publish, or the sites need university sign-in:** the university's WordPress service, requested well before the term.
- **Program wants every student to own a lasting web presence:** an institutional Domain of One's Own contract.
- **One-off project with no budget for setup time:** WordPress.com.

!!! note "Limits of this platform"
    The EC2 platform has no university sign-in and no central support, and is for public coursework only. Do not use it for student records or any data classified above Public.

## Sources

[Reclaim Hosting: Domain of One's Own](https://reclaimhosting.com/domain-of-ones-own/) · [WordPress.com plans](https://wordpress.com/pricing/) · [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/)

## Related pages

- [Comparing cloud providers](cloud-providers.md): server prices across AWS, Azure, Google Cloud and others
- [Types of servers](server-types.md): shared, managed, VPS, cloud, dedicated and serverless hosting
- [Costs](../operations/costs.md): what this platform costs to run

---

*Last updated December 17, 2026*
{: .updated }
