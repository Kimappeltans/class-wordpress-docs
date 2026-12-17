---
title: 2. Give it a fixed address
---

# Give it a fixed address

Kim Appeltans
{: .byline }

Attach an **Elastic IP**, a public IPv4 address that stays with your account, so the server keeps the same address when it is stopped and started. Every student site address contains this IP, so do this **before** installing WordPress.

## 2.1 Allocate an Elastic IP

1. In the EC2 left menu, open **Network & Security → Elastic IPs**.
2. Click **Allocate Elastic IP address**.
3. Keep **Amazon's pool of IPv4 addresses** and click **Allocate**.

## 2.2 Associate it with the server

1. In the green banner, click **Associate this Elastic IP address**.
2. **Resource type**: Instance. **Instance**: choose your server.
3. Click **Associate**.

![Elastic IP 100.23.240.250 associated with the instance](../assets/images/elastic-ip-associated.jpg){ loading=lazy }

## 2.3 Work out your base address

Write your Elastic IP with dashes instead of dots and add `.sslip.io`. That is your class's base address.

| Elastic IP | Base address | Student 1 |
|---|---|---|
| `100.23.240.250` | `100-23-240-250.sslip.io` | `student01.100-23-240-250.sslip.io` |

sslip.io is a free public DNS service: any name that contains an IP address resolves to that address, so these names work immediately with no domain purchase or DNS setup.

!!! danger "Never release the Elastic IP while the class is running"
    If the Elastic IP is released, the server gets a different address and every student site address stops working. Keep it attached until the end of the term.

!!! info "Cost"
    An Elastic IP costs $0.005 per hour, the same as any public IPv4 address, whether or not the server is running. See [Costs](../operations/costs.md).

[Next: install WordPress →](install-wordpress.md){ .md-button .md-button--primary }

---

*Last updated December 17, 2026*
{: .updated }
