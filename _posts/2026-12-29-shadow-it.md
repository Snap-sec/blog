---
layout: post
title: "Shadow IT: The Infrastructure Your Security Team May Not Know Exists"
author: snapsec
categories: [Asset Management, Security Operations]
description: "What shadow IT is, where it hides, and how to find it, check it and give it an owner. Includes a short checklist and how AssetIQ keeps your asset inventory up to date."
image: assets/images/23/shadow-it-feature.jpg
---

> **Key takeaways**
>
> - Most shadow IT starts with somebody trying to get work done, and it often goes unrecorded.
> - No ban needed. Find it, check it and give it an owner, often enough to keep up.
> - The assets nobody will claim are the best place to start looking.
> {: style="list-style: disc; padding-left: 1.4em;"}

Shadow IT is any system, service or account used for work that the security team doesn't know about. If you look after security or IT at a growing company, you almost certainly have some. In a 2025 Trend Micro study of more than 2,000 cybersecurity leaders, 74% said they had experienced a security incident because of unknown or unmanaged assets.

It usually comes down to a gap in the asset inventory. A server, subdomain or cloud account that was never recorded doesn't get scanned, patched or assigned to anyone.

[AssetIQ](https://snapsec.co/discovery/assetiq?utm_source=blog&utm_medium=organic&utm_campaign=assetiq_day6&utm_content=intro), our asset inventory product, is built to close that gap. It pulls assets in from the tools you already use, puts them in one inventory, and flags the ones with no owner or no recent change.

## Where it hides

Some shadow IT was never approved. Some was approved once, then forgotten. Either way, it tends to turn up in the same four places.

- **Cloud services.** An account one team opened to avoid waiting, or a storage bucket made for a single project.
- **Forgotten applications.** Old campaign sites, retired portals, and the first version of an API that was meant to be replaced.
- **Test environments.** Often built with weaker settings, because they were only supposed to last a week.
- **Tools people sign up for themselves.** File sharing, project boards and, more and more, AI assistants. IBM's 2025 Cost of a Data Breach report studied 600 organizations that had been breached, and one in five had a breach linked to AI tools nobody had approved.
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}

Chances are, nobody is checking on any of them.

## What happens when nobody is looking

When a system drops out of sight, its weaknesses stay open for as long as it keeps running. Even Microsoft has been caught out by an old, unprotected system. In January 2024, the company disclosed that a state-backed group had reached some of its corporate email accounts. The way in was the third kind on that list: an old test account, outside production, without multifactor authentication. A legacy test application then gave the attackers a path to the mailboxes.

Attackers start with whatever they can reach, and forgotten systems are often the easiest way in. So the job is to find them first.

## A checklist you can start today

**Find what's really there**

- List every DNS record you own, including the ones nobody recognizes.
- Search public certificate logs, such as crt.sh, for your domains. A certificate is often the first trace of a new system.
- Ask finance for card payments to cloud and software providers.
- Check which outside apps staff have connected to their company Google or Microsoft accounts.
- Ask each team which AI tools they use. Ask, don't accuse, or you'll only hear about the approved ones.
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}

*In AssetIQ:* domains and certificates are pulled in for you. Connect Google Workspace, and it lists the outside apps staff have linked there too.

**Check what matters**

- Is it still running, and can it be reached from the internet?
- What data does it hold?
- Is it live, a test, or left over from something finished?
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}

Then decide by risk. If it faces the internet, holds personal data and has no owner, deal with it today. If it's internal, holds nothing sensitive and has an owner, it can wait for the next review.

*In AssetIQ:* filter the inventory by whether an asset is reachable, which environment it's in and whether it's still active.

**Give it an owner**

- Name one person or team for every asset. "IT" is too vague to help when something breaks.
- If nobody claims it, set a deadline, take a backup and switch it off.
- Make registering something new quicker than creating it, or people will skip it.
- Look again when a project ends or someone who builds things leaves. That's when assets lose their owner.
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}

*In AssetIQ:* set an accountable person or team on each asset, and see how many still have none.

If you only have an hour this week, take the list you already have and add an owner to each line. **The lines you can't fill in are where to look first.**

## Keeping it up to date

Doing this once is the easy part. The trouble is that many asset lists live in a spreadsheet, split across teams, and start going out of date the day they're finished. Then someone asks a simple question, like how many public IP addresses you have, and nobody can answer it with confidence. In the same Trend Micro study, 55% of organizations said they had no process for managing this risk continuously.

AssetIQ replaces that spreadsheet. It does the finding and the flagging, so your time goes on the decisions.

<table style="font-size: 15px;">
<thead><tr><th style="padding: 12px 8px; text-align: left;"></th><th style="padding: 12px 8px; text-align: left;">Spreadsheet</th><th style="padding: 12px 8px; text-align: left;">AssetIQ</th></tr></thead>
<tbody>
<tr><td style="padding: 12px 8px;"><strong>Where assets come from</strong></td><td style="padding: 12px 8px;">Typed in by hand</td><td style="padding: 12px 8px;">Pulled in from connected tools and public sources</td></tr>
<tr><td style="padding: 12px 8px;"><strong>Who owns them</strong></td><td style="padding: 12px 8px;">A column that goes out of date</td><td style="padding: 12px 8px;">A person or team, with gaps flagged</td></tr>
<tr><td style="padding: 12px 8px;"><strong>Stale records</strong></td><td style="padding: 12px 8px;">Easy to miss</td><td style="padding: 12px 8px;">Flagged after 30 days without a change</td></tr>
<tr><td style="padding: 12px 8px;"><strong>New assets</strong></td><td style="padding: 12px 8px;">Added when someone remembers</td><td style="padding: 12px 8px;">Alert when a new subdomain appears</td></tr>
</tbody>
</table>

**It finds.** AssetIQ connects to what your teams already use, such as Cloudflare, GitHub, Google Workspace, Postman and Oracle Cloud, and to public sources like certificate logs. A server in a cloud it doesn't connect to directly can still show up through its domain name or certificate, and there's an agent for Linux, Windows and macOS machines.

![AssetIQ Integrations page with sources including Oracle Cloud, GitHub, GitLab, Postman, Swagger, CRT, Censys, HackerTarget and Slack](/assets/images/shadow-it-assetiq-sources.png)

<p align="center"><em>Assets come from the services your teams already use.</em></p>

**It checks.** Everything lands in one inventory, and records with no owner, no priority or no recent change are flagged for review. Of the stale ones, some will be stable systems that rarely change. Others will be the forgotten ones you're looking for. What data a system holds is still a question for a person.

![AssetIQ Inventory Hygiene panel counting unowned assets, assets with missing criticality and stale records with no change in 30 days or more](/assets/images/shadow-it-assetiq-hygiene.png)

<p align="center"><em>Records that need a decision: no owner, no priority, or no recent change.</em></p>

**It gives each asset a home.** You assign a person or team, and you can set rules, such as an alert when a new subdomain appears. That gives a new asset a good chance of getting an owner while someone still remembers why it was created.

No tool will catch everything. If someone pays for a service with their own card and a personal email, an inventory won't see it, and that includes ours. What helps there is being the team people don't mind telling.

## Start small

You'll probably never get to zero shadow IT, and that's fine. What makes the difference is how quickly a new thing gets an owner.

If you'd like to see how ownership connects to testing and fixing, we covered that in [the security tool sprawl problem](/security-tool-sprawl/).

[See unowned and stale records in the AssetIQ demo](https://demo.snapsec.co/demo?utm_source=blog&utm_medium=organic&utm_campaign=assetiq_day6&utm_content=end_cta). Enter your name, company and work email, confirm the code, and you're in. Then open AssetIQ and look for Inventory Hygiene on the dashboard. No credit card needed.

## Frequently asked questions

**Is shadow IT always bad?**

No. It often shows you what people need and aren't getting. The risk is that nobody is securing it, so find it first and skip the blame.

**How often should we look for it?**

Continuously if you can, and at least once a month if you're doing it by hand. New subdomains, certificates and cloud resources can appear in any week.

## Sources

- [Trend Micro: Three quarters of cybersecurity incidents occur due to unmanaged assets (2025)](https://newsroom.trendmicro.com/2025-04-29-New-Research-Reveals-Three-Quarters-of-Cybersecurity-Incidents-Occur-Due-to-Unmanaged-Assets)
- [IBM Newsroom: 2025 Cost of a Data Breach Report findings](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls)
- [Microsoft Security: Midnight Blizzard, guidance for responders on nation-state attack (2024)](https://www.microsoft.com/en-us/security/blog/2024/01/25/midnight-blizzard-guidance-for-responders-on-nation-state-attack/)
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}
