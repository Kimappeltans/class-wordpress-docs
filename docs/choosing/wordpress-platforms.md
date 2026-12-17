---
title: Comparing WordPress platforms
---

# Comparing WordPress platforms

Kim Appeltans
{: .byline }

**Audience:** instructors and academic technology staff choosing where student websites should live.

Before building a server, check whether a platform the university already runs, or an education vendor, meets the course's needs. This page compares five options for a class of 20 students, each with their own WordPress site.

## The options

**HarvardSites WordPress (Harvard Web Publishing, powered by CampusPress).** Harvard's own WordPress platform, hosted and supported by Harvard University IT. Accessible, Harvard-branded templates; vetted plugins; approved for data up to Harvard Level 2. Sites are requested through the School's web governance process, which can take 2 to 4 weeks. Best suited to faculty profiles, events and blogs; Canvas is Harvard's platform for course websites.

**Reclaim Hosting, Domain of One's Own.** An education vendor that gives each student their own domain and hosting (cPanel, with one-click WordPress and over 100 other open-source applications), branded for the institution and connected to single sign-on. Sold to institutions in blocks of 500 accounts, starting at about $8,400 a year.

**WordPress.com.** Managed WordPress from Automattic. Each student buys or is given a plan; paid plans can install plugins. Personal is about $4 a month billed yearly ($9 billed monthly); Business is about $25 a month billed yearly.

**Amazon Lightsail with the WordPress blueprint.** A preconfigured WordPress server at a flat monthly price. Simple, but it is one site per server unless you set up Multisite yourself.

**Self-managed WordPress Multisite on Amazon EC2 (this platform).** One shared server the instructor runs, with a site for every student. About $12 a month for the class. See [Why this setup](index.md).

## Side by side

Figures are for a class of 20 for one term. Prices checked December 2026; confirm with each vendor.

| | HarvardSites WordPress | Reclaim Hosting (Domain of One's Own) | WordPress.com | Lightsail WordPress | EC2 Multisite (this platform) |
|---|---|---|---|---|---|
| **Monthly cost for 20 students** | Confirm with Harvard Web Publishing | Institutional contract, from about $1.40 per account a month at 500 accounts | About $80 (20 × Personal, billed yearly) | $12 to $24 for one shared server | About $12 |
| **Who runs and patches it** | Harvard University IT | Reclaim Hosting | Automattic | Instructor | Instructor |
| **Harvard sign-in (single sign-on)** | Yes | Available, set up per institution | No | No | No |
| **Approved data level** | Up to Level 2 | Confirm with Harvard security review | Public content only | Public content only | Public content only |
| **Accessibility** | Accessible templates built to Harvard's policy | Depends on the theme students choose | Depends on the theme | Depends on the theme | Depends on the theme; check with an accessibility checker |
| **Time to first site** | 2 to 4 weeks (governance review) | Weeks (contract and setup) | Minutes | About 15 minutes | About 30 minutes |
| **Students keep their site after the course** | No | Yes, they can take the domain with them | Yes, if they keep paying | No | No, unless they export it |
| **What students learn** | Content and WordPress | Hosting, domains and WordPress | WordPress | WordPress | WordPress, and how the cloud server behind it works |

## Questions to ask before choosing

1. **What should students learn?** Publishing only, or how hosting and servers work?
2. **What data will the sites hold?** Public coursework only, or anything that needs a Harvard data level?
3. **Does it need Harvard sign-in?** If yes, start with HarvardSites WordPress or a vendor with single sign-on.
4. **Who supports it at 11 p.m. before a deadline?** A central team, a vendor, or the instructor?
5. **Does it need to meet accessibility standards?** Public course sites at Harvard must follow the digital accessibility policy.
6. **How fast is it needed?** A governance review or a vendor contract takes weeks; a server takes an afternoon.
7. **Should students keep their site?** Only Domain of One's Own and WordPress.com make that straightforward.

## Scoring for this course

This course teaches web deployment, so skills carry the most weight. Scores are 1 (poor) to 5 (best). Change the weights for a different course and the answer can change.

| Criterion | Weight | HarvardSites | Reclaim | WordPress.com | Lightsail | EC2 Multisite |
|---|---|---|---|---|---|---|
| What students learn about hosting | 30% | 1 | 4 | 1 | 3 | 5 |
| Cost for one class | 20% | 4 | 2 | 2 | 4 | 5 |
| Security, sign-in and data | 20% | 5 | 4 | 3 | 2 | 2 |
| Support load on the instructor | 15% | 5 | 4 | 4 | 2 | 2 |
| Time to start | 15% | 2 | 2 | 5 | 4 | 4 |
| **Weighted score** | | **3.15** | **3.30** | **2.65** | **3.00** | **3.80** |

## Recommendation

- **Course teaches the web and the cloud:** self-managed EC2 Multisite. Students see the server, the address and the security rules behind their site.
- **Course only needs students to publish, or the sites hold Level 2 data:** HarvardSites WordPress, requested well before the term.
- **Program wants every student to own a lasting web presence:** an institutional Domain of One's Own contract.
- **One-off project with no budget for setup time:** WordPress.com.

!!! note "Limits of this platform"
    The EC2 platform has no Harvard sign-in, no central support and is for public coursework only. Do not use it for student records or any data above Harvard Level 1.

## Sources

[HarvardSites WordPress](https://hwp.harvard.edu/harvardsites-wordpress) · [Harvard Web Publishing: compare platforms](https://hwp.harvard.edu/compare-platforms) · [Request a HarvardSites site](https://hwp.harvard.edu/request-site) · [Reclaim Hosting: Domain of One's Own](https://reclaimhosting.com/domain-of-ones-own/) · [WordPress.com plans](https://wordpress.com/pricing/) · [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/)

## Related pages

- [Comparing cloud providers](cloud-providers.md): server prices across AWS, Azure, Google Cloud and others
- [Types of servers](server-types.md): shared, managed, VPS, cloud, dedicated and serverless hosting
- [Costs](../operations/costs.md): what this platform costs to run

---

*Last updated December 17, 2026*
{: .updated }
