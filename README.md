<h1 align="center">Snow License Manager - Software Asset Management on Windows 10/11</h1>

<p align="center"><i>Snow License Manager is a software asset management platform from Snow Software that helps organizations understand what software is installed, how much of it is actually used, and whether the licenses on hand cover it. It is used most often by IT procurement, compliance and asset management teams who need to keep license costs and audit exposure under control.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-06b6d4?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Snow License Manager on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://sa4dxie07.github.io/snow-license-manager/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Snow License Manager

Snow License Manager is a software asset management platform from Snow Software, built to give an organization a single accurate inventory of the applications installed across its Windows estate. Unlike spreadsheets or basic inventory scripts, it reconciles what is installed against entitlements, contracts and usage data so that license position is calculated rather than guessed. It operates at the level of the whole organization rather than a single PC, pulling data from agents and discovery sources into one central console.

The product was built for the reality of mixed Windows environments where software arrives through installers, department purchases, bundled agreements and shadow IT, and where contracts renew on their own schedules. On a typical Windows machine it works alongside endpoint agents that report installed software, metering data and hardware details back to the server, while procurement staff work in the web console. The result is that renewal dates, over-deployment and unused licenses surface as routine operational information rather than year-end surprises.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows Server 2016 or Windows 10 | Windows Server 2019/2022 or Windows 11 |
| CPU | 4 cores | 8 cores or more |
| RAM | 8 GB | 16 GB or more |
| Network | 100 Mbps link to managed endpoints | 1 Gbps with dedicated SQL connectivity |
| Storage | 100 GB free for database and logs | 500 GB SSD with separate log volume |
| Database | SQL Server 2016 | SQL Server 2019 with current cumulative updates |

## What It Does

* Inventories installed software, versions and hardware details across managed Windows endpoints.
* Reconciles discovered installations against purchased entitlements and contract terms.
* Meters application usage and reports which titles are launched, how often and by whom.
* Flags over-deployment and unlicensed installations before they become audit findings.
* Tracks contract renewal dates and highlights agreements approaching expiry.
* Maps installations to users, devices and departments so ownership is visible.
* Produces compliance and consumption reports that procurement teams can act on.

## Why It's Useful

Software audits are the situation this program was really built around. When a publisher requests a license review, an organization that has been tracking installations and entitlements can answer with actual numbers instead of scrambling to collect spreadsheets from each department. That difference is often measured in weeks of work and, sometimes, in settlement costs.

The second common problem is money spent on software nobody uses. Metering shows which applications are opened regularly and which were installed years ago and forgotten, so renewals can be negotiated against real consumption rather than seat counts inherited from an old agreement. Many teams find that trimming unused titles pays for the tooling itself.

Contract renewals are the third. Agreements tend to renew quietly on their own dates, and a missed notice window can lock an organization into another year of a product it no longer needs. Having renewal dates and entitlement counts in the same console as usage data means the decision can be made with evidence well before the deadline.

## Getting Started

1. Install Snow License Manager on the Windows Server host and point the setup wizard at your SQL Server instance.
2. Create the administrative account and sign in to the web console at the address shown at the end of setup.
3. Deploy the inventory agent to a pilot group of Windows endpoints using Group Policy or your existing software distribution tool.
4. Add your first contract and entitlement records under the license management section so there is something to reconcile against.
5. Run the first inventory reconciliation and review the compliance summary for the pilot group.
6. Confirm data is arriving by opening a single device record and checking that installed applications and last seen time are populated.

## Common Tasks

**Check compliance for a single publisher.** Open the license summary, filter by vendor, and review the gap between installations and entitlements. The reconciliation view lists each device contributing to any shortfall.

**Find software nobody uses.** Run the usage metering report for the last 90 days, sort by launch count ascending, and export the list ahead of a renewal negotiation. Applications with zero launches are the candidates for removal.

**Set a renewal reminder.** Add the contract with its end date and notice period, then enable the alert under the renewal calendar. The dashboard will surface it as the date approaches.

**Add a new department to inventory.** Create the organizational group, assign discovered devices to it, and map the relevant cost center. Reports can then be filtered by department without re-running discovery.

## FAQ

### Can Snow License Manager track software installed outside the corporate network?
Yes. The inventory agent reports back when the device next connects, so laptops that spend time off the network still appear in the console, with the last check-in time shown on the device record.

### How does metering differ from the installed software inventory?
Inventory records what is present on the disk. Metering records what actually runs, including how often and for how long, which is what supports decisions about removing or reducing license counts.

### Can I import existing contract data instead of retyping it?
Contract and entitlement records can be imported from spreadsheets using the provided import templates, which is the usual path when an organization is migrating from a manual tracking process.

### Does it support virtualization and cloud-hosted applications?
It handles virtual machines and common cloud productivity suites through the same entitlement and usage model, though the exact depth of coverage depends on the publisher and the agreement type.

## Notes

Snow License Manager is a commercial product of Snow Software. Windows is a trademark of Microsoft Corporation. Feature availability and system requirements vary between product versions and licensing editions.