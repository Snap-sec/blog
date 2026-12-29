---
layout: post
title: "Shadow IT: The Infrastructure Your Security Team May Not Know Exists"
author: snapsec
categories: [Asset Management, Security Operations]
description: "Shadow IT is rarely sabotage. It's a test server nobody switched off and a cloud account nobody mentioned. Where it hides, why it matters, and a short checklist to find it and give it an owner."
image: assets/images/23/shadow-it-feature.jpg
---

> **Key takeaways**
>
> - Shadow IT is technology your company relies on that security doesn't know about. Most of it starts with somebody trying to get work done.
> - You don't need to ban it. You need to find it, check it and give it an owner, often enough to keep up.
> - The assets nobody will claim are the best place to start looking.
> {: style="list-style: disc; padding-left: 1.4em;"}

Two years ago, someone in marketing needed a landing page by Friday. A developer did them a favor and set up a small cloud server. The campaign went well and ended. The developer changed jobs. The server is still running.

Nobody did anything wrong, exactly. But that server is open to the internet, hasn't been patched since launch, and still holds the email addresses it collected. It isn't on anyone's list, so nobody is looking after it.

That's shadow IT, and most companies have some. In a 2025 Trend Micro study of more than 2,000 cybersecurity leaders, 74% said they had experienced a security incident because of unknown or unmanaged assets.

## Where it hides

Shadow IT is any system, service or account used for work without the knowledge of the people who secure it. The key word is *knowledge*, not permission. Plenty of it was approved once, then forgotten.

- **Cloud services.** An account one team opened to avoid waiting, or a storage bucket made for a single project.
- **Forgotten applications.** Old campaign sites, retired portals, and the first version of an API that was meant to be replaced.
- **Test environments.** Often built with weaker settings, because they were only supposed to last a week.
- **Tools people sign up for themselves.** File sharing, project boards and, more and more, AI assistants. IBM's 2025 Cost of a Data Breach report found that one in five organizations had a breach linked to unapproved AI use.
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}

They look different, but they have one thing in common: nobody is checking on them.

## What happens when nobody is looking

An unknown asset is dangerous because of everything that doesn't happen to it. Nobody patches it, tests it or watches it.

It can happen to anyone. In January 2024, Microsoft disclosed that a state-backed group had reached some of its corporate email accounts. The way in was the third kind on that list: an old test account, outside production, without multifactor authentication. A legacy test application then gave the attackers a path to the mailboxes.

Attackers don't need your asset list. They look at what they can reach, and forgotten systems are often the easiest to get into. So the job is to find them first.

## A checklist you can start today

**Find what's really there**

- List every DNS record you own, including the ones nobody recognizes.
- Search public certificate logs, such as crt.sh, for your domains. A certificate is often the first trace of a new system.
- Ask finance for card payments to cloud and software providers.
- Check which outside apps staff have connected to their company Google or Microsoft accounts.
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}

**Check what matters**

- Is it still running, and can it be reached from the internet?
- What data does it hold?
- Is it live, a test, or left over from something finished?
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}

**Give it an owner**

- Name one person or team for every asset. "IT" isn't an owner.
- If nobody claims it, set a deadline, take a backup and switch it off.
- Make registering something new quicker than creating it, or people will skip it.
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}

If you only have an hour this week, take the list you already have and add an owner to each line. **The lines you can't fill in are where to look first.**

## Keeping it up to date

Doing this once is the easy part. The trouble is that most asset lists live in a spreadsheet, split across teams, and start going out of date the day they're finished. Then someone asks a simple question, like how many public IP addresses you have, and nobody can answer it with confidence. In the same Trend Micro study, 55% of organizations said they had no process for managing this risk continuously.

That's the problem we built AssetIQ around. It follows the same three steps, without the spreadsheet.

**It finds.** AssetIQ connects to what your teams already use, such as Cloudflare, GitHub, Google Workspace, Postman and Oracle Cloud, and to public sources like certificate logs. For machines those can't see, you can install a small agent.

![AssetIQ Integrations page with sources including Oracle Cloud, GitHub, GitLab, Postman, Swagger, CRT, Censys, HackerTarget and Slack](/assets/images/shadow-it-assetiq-sources.png)

<p align="center"><em>Assets come from the services your teams already use.</em></p>

**It checks.** Everything lands in one inventory, with a note of where it was found. Records with no owner, or with no change in 30 days or more, are flagged for review. Those are the landing pages from two years ago.

![AssetIQ Inventory Hygiene panel counting unowned assets, assets with missing criticality and stale records with no change in 30 days or more](/assets/images/shadow-it-assetiq-hygiene.png)

<p align="center"><em>Records that need a decision: no owner, no priority, or no recent change.</em></p>

**It gives each asset a home.** You assign a person or team, and you can set rules, such as an alert when a new subdomain appears. The next forgotten server gets noticed in its first week, not its second year.

No tool will catch everything. If someone pays for a service with their own card and a personal email, an inventory won't see it, and that includes ours. What helps there is being the team people don't mind telling.

## Start small

The goal isn't zero shadow IT. It's a short gap between something appearing and somebody owning it.

If you'd like to see how ownership connects to testing and fixing, we covered that in [the security tool sprawl problem](/security-tool-sprawl/). And if you want to look around AssetIQ yourself, it's open at [demo.snapsec.co](https://demo.snapsec.co/?utm_source=blog&utm_medium=organic&utm_campaign=assetiq_day6&utm_content=end_cta).

## Frequently asked questions

**What is an example of shadow IT?**

A test server that was never switched off, a cloud account opened by one team, or an AI tool that staff paste company data into without anyone in security knowing.

**Is shadow IT always bad?**

No. It often shows you what people need and aren't getting. The risk is that nobody is securing it, so find it first and skip the blame.

**How often should we look for it?**

Continuously if you can, and at least once a month if you're doing it by hand.

## Sources

- [Trend Micro: Three quarters of cybersecurity incidents occur due to unmanaged assets (2025)](https://newsroom.trendmicro.com/2025-04-29-New-Research-Reveals-Three-Quarters-of-Cybersecurity-Incidents-Occur-Due-to-Unmanaged-Assets)
- [IBM Newsroom: 2025 Cost of a Data Breach Report findings](https://newsroom.ibm.com/2025-07-30-ibm-report-13-of-organizations-reported-breaches-of-ai-models-or-applications,-97-of-which-reported-lacking-proper-ai-access-controls)
- [Microsoft Security: Midnight Blizzard, guidance for responders on nation-state attack (2024)](https://www.microsoft.com/en-us/security/blog/2024/01/25/midnight-blizzard-guidance-for-responders-on-nation-state-attack/)
{: style="list-style: disc; padding-left: 1.4em; margin-bottom: 1.6em;"}
