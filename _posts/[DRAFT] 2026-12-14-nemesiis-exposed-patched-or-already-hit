---
layout: post
title: "NemesIIS: How to Tell If You're Exposed, Patched, or Already Hit"
author: snapsec
categories: [Vulnerability Management, Incident Response]
description: "NemesIIS (CVE-2026-142748) and CVE-2026-105519 need two separate updates and a reboot, and patching doesn't change stolen machine keys. Four checks: exposure, reachability, patch state and signs of compromise."
image: assets/images/23/nemesiis-feature.png
---

NemesIIS (CVE-2026-142748) is pre-authentication remote code execution in classic ASP.NET on IIS. One HTTP request is enough, a default install is vulnerable, and exploitation started less than a day after a public proof of concept. Ransomware crews followed within days.

One patch doesn't cover it. A second exploited IIS flaw, CVE-2026-105519, has its own update, and attackers are stealing ASP.NET machine keys, which patching doesn't change. Below are four checks (do you run it, can attackers reach it, are both updates in, were you hit), what to do about the keys, what to fix first, and how we track it in UniRisk, Snapsec's vulnerability management platform.

We haven't reproduced the exploit, and there are no exploit steps here. The facts come from Microsoft and the responding teams listed under Sources. Try the commands on one server before running them across a fleet. Current as of December 14, 2026.

## What NemesIIS is

Adam Kues of Searchlight Cyber found it with help from OpenAI's Daybreak models, and Microsoft fixed it in the December 8 .NET Framework updates (CVSS 9.8). It chains three logic flaws in classic ASP.NET. ASP.NET Core is not affected.

1. **Legacy path handling.** Apps that target a .NET Framework older than 4.6.2, the default when web.config doesn't say, read a `...` path segment as `..` while IIS treats it as a name. For paths over 259 characters, ASP.NET's traversal check misses this, so a request can reach any .aspx file on disk.
2. **Cookieless session rewriting.** IIS accepts tokens like `/(X(A))/` on every page. A crafted path around one shifts part of the query string into the path.
3. **Unescaped paths in generated code.** ASP.NET writes the file path into generated VB.NET without escaping it, so the path becomes code that `vbc.exe` compiles inside `w3wp.exe`.

The public chain targets stock pages under `C:\Windows\WinSxS`, so no custom app is needed. Code runs as the app pool identity: SYSTEM through OWA on Exchange, Network Service on WSUS. It affects Windows Server 2012 through 2025 and Windows 10 and 11 running classic ASP.NET on .NET Framework 3.5 or 4.6.2 through 4.8.1. Server 2012, 2012 R2 and Windows 11 23H2 get no update.

### Three bugs, two updates

| CVE | What it is | Fixed by | Exploited |
| --- | --- | --- | --- |
| CVE-2026-142748 (NemesIIS) | Pre-auth RCE in classic ASP.NET. CVSS 9.8 | Dec 8 .NET Framework update | Yes, in KEV since Dec 9 |
| CVE-2026-105519 | IIS path-equivalence flaw that bypasses access restrictions and, in some setups, leads to RCE. CVSS 8.1 | Dec 10 out-of-band Windows update | Yes, in KEV since Dec 10 |
| CVE-2026-145705 (IIS2Bleed) | HTTP.sys out-of-bounds read over HTTP/2 or HTTP/3 that can leak memory, including machine keys set in config. CVSS 7.5 | Dec 8 Windows update, superseded by Dec 10 | Not reported |

Despite some early reports, the Windows update does not include the NemesIIS fix. You need both.

## Timeline

| Date (2026) | What happened |
| --- | --- |
| Dec 2 | Searchlight Cyber and OpenAI report the bug to Microsoft. |
| Dec 8 | Patch Tuesday fixes NemesIIS and IIS2Bleed. VulnCheck publishes a basic proof of concept. |
| Dec 9 | GreyNoise sees the first exploitation attempt at 07:08 UTC. CISA adds NemesIIS to KEV. Sophos sees Weaxor ransomware activity. |
| Dec 10 | Out-of-band fix for CVE-2026-105519, already exploited. CISA adds it to KEV. |
| Dec 12 | Microsoft confirms both updates are required. Sorry ransomware hits Exchange (Unit 42) and Server 2012 R2 hosts (Huntress). Huntress counts at least 3,395 affected servers. |
| Dec 13 | Unit 42's unpatched honeypot is encrypted a second time, about 45 minutes after it was exposed again. |

Assume any server that was reachable and unpatched on December 9 was tried.

## Check 1: Do you run classic ASP.NET on IIS?

What matters is whether the classic ASP.NET feature is installed, not what your app is written in.

```powershell
# Windows Server
Get-WindowsFeature Web-Asp-Net, Web-Asp-Net45 | Select-Object Name, InstallState

# Windows 10 and 11
Get-WindowsOptionalFeature -Online |
  Where-Object FeatureName -in 'IIS-ASPNET', 'IIS-ASPNET45' |
  Select-Object FeatureName, State
```

Easy to miss: Exchange (OWA, ECP and EWS, where Unit 42's ransomware case came in), SharePoint, WSUS, and vendor products that install IIS for an admin console. If the feature isn't installed, NemesIIS doesn't apply: keep the output as evidence and close the finding. Still take the Windows update if IIS runs, because IIS2Bleed is in HTTP.sys.

## Check 2: Can attackers reach it?

Unit 42's Cortex Xpanse data counted more than 1.2 million internet-exposed ASP.NET instances in the first week of December, over 90% of them on IIS. Patch internet-facing servers first, including anything behind a load balancer or CDN, then servers reachable from partners or VPN, then internal ones. Find the exposed ones from what lets traffic in (firewall and NAT rules, load balancer pools, public DNS), then check from outside:

```bash
curl -skI https://portal.example.com/ | grep -iE '^(server|x-powered-by|x-aspnet-version):'
```

`X-AspNet-Version` means classic ASP.NET answered. Missing headers prove nothing.

### If you can't patch today

Microsoft lists temporary controls and says they don't replace the update:

- Restrict access to the networks or users that need the app.
- Turn off legacy path handling on .NET 4.x apps: set `targetFramework` to 4.6.2 or later, or set `Switch.System.IO.UseLegacyPathHandling` to `false`. Test first.
- Set `urlLinePragmas="false"` on `<compilation>`. On .NET 2.0 to 3.5, that plus access restriction and a WAF is all you have.
- Remove antivirus exclusions for the ASP.NET temporary compilation folder.

Azure WAF has rules for both CVEs, and Searchlight gave Cloudflare and Akamai mitigations before disclosure. All of it is cover until the reboot, not a fix.

## Check 3: Are both updates in, followed by a reboot?

A server is patched when it has the December 8 .NET update for its .NET version, the December 10 Windows update or a later cumulative one, and a reboot after both. Restarting IIS or recycling app pools doesn't count.

| Windows Server | .NET Framework update (Dec 8) | Windows update (Dec 10) |
| --- | --- | --- |
| 2025 | KB5137282 | KB5143580 (hotpatch: KB5143588) |
| 2022 | KB5137287 (.NET 4.8) or KB5137284 (.NET 4.8.1) | KB5143584 |
| 2019 | KB5137289 (.NET 4.8) or KB5137290 (.NET 4.7.2 and earlier) | KB5143582 |
| 2016 | KB5137295 (.NET 4.8) or KB5134786 (.NET 4.6.2 to 4.7.2) | KB5143581 |
| 2012 and 2012 R2 | None | None |

For Windows 10 and 11, check the Security Update Guide. Fixed .NET builds include 4.8.4813.0 (4.8), 4.8.9366.0 (4.8.1) and 4.7.4152.0 (4.7.2).

```powershell
# December updates installed, with dates
Get-HotFix | Where-Object InstalledOn -ge '2026-12-08' |
  Select-Object HotFixID, Description, InstalledOn

# Last boot: must be later than both installs
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime

# Is a reboot still pending?
Test-Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending'
```

`InstalledOn` has no time of day, so if the install and the boot share a date, check the update history. Some .NET updates don't appear in `Get-HotFix`, so if a .NET KB is missing, check Windows Update history or your patch tool before calling the server unpatched. Make sure your scanner checks both CVEs (in Qualys, QIDs 92532 and 92535).

## Check 4: Were you hit before you patched?

Hunt on any server that was reachable and unpatched at any point since December 8.

### Processes

The best signal is `w3wp.exe` starting `vbc.exe` or `csc.exe` (Huntress sees two compiler starts per request), then `cmd.exe` or `powershell.exe` about a second later running commands like `whoami` (Acronis). Unit 42 treats `w3wp.exe` starting `MSBuild.exe` as a high-fidelity sign of compromise.

```kql
DeviceProcessEvents
| where Timestamp >= datetime(2026-12-08)
| where InitiatingProcessFileName =~ "w3wp.exe"
| where FileName in~ ("vbc.exe", "csc.exe", "MSBuild.exe", "cmd.exe",
                      "powershell.exe", "certutil.exe", "whoami.exe")
| project Timestamp, DeviceName, InitiatingProcessAccountName,
          FileName, ProcessCommandLine
```

Apps also compile after deploys and recycles, so expect some noise. A compiler followed by a shell, or any MSBuild, needs a look.

### IIS logs

Look for very long URLs, `/.../` segments, `/(X(` or `/(S(` tokens on sites that don't use cookieless sessions, and encoded characters aimed at `WinSxS`. Include 500s, because Huntress saw successful exploitation logged that way. For CVE-2026-105519, the logs are nearly the only evidence.

```powershell
Get-ChildItem 'C:\inetpub\logs\LogFiles' -Recurse -Filter *.log |
  Select-String -Pattern '/\((X|S)\(', '/\.\.\./', 'WinSxS' |
  Select-Object Path, LineNumber, Line
```

Attackers encode characters, so no hits doesn't mean clean.

### Leftovers

| Look for | What it is | Reported by |
| --- | --- | --- |
| `o_*.txt`, `nmx_*.txt` or `nem_*.txt` in `C:\Windows\Temp` | Exploit output files | Sophos |
| New .aspx, .ashx or .asmx files in web folders since Dec 8 | Web shells | Sophos |
| `C:\ProgramData\DeviceHealth_<ID>\` and a task under `\Microsoft\Windows\DeviceHealth\` | Sorry ransomware staging | Huntress, Unit 42 |
| `C:\Windows\Temp\gp.exe`, `nm-helper.exe` | GodPotato, XMRig miner | Huntress |
| New local admins, WinRM or RDP turned on | Persistence | Huntress |
| Traffic to `198.211.104[.]54`, `168.144.137[.]247` or `132.243.175[.]158:8008` | Payload and command servers | Unit 42, Huntress, Sophos |

Sophos saw injected code reading `machineKey` entries and auto-generated keys, and Microsoft saw one exploit export the Exchange Auth Certificate. If code ran on a server, assume its keys are gone. Any hit is an incident: isolate the server and preserve logs, memory and EDR data before cleaning anything.

## After the patch: machine keys and cleanup

Machine keys sign ViewState and login cookies. With stolen keys, an attacker can send a forged ViewState that the server deserializes, which is code execution without NemesIIS, and patching doesn't change the keys (Sophos, Microsoft). IIS2Bleed can also leak explicit keys from memory on unpatched servers that speak HTTP/2 or HTTP/3.

The order, per Qualys and Microsoft: isolate any exposed server you can't show is clean, preserve evidence, install both updates and reboot every node, then rotate the keys. Rotating earlier leaves a vulnerable server holding the new keys. Expect users to be logged out.

- **One server with fixed keys:** IIS Manager, Machine Key, Generate Keys, Apply.
- **Web farm:** one new pair, deployed to every node at once.
- **Auto-generated keys:** replace these too (Sophos), using the application's supported procedure (Microsoft).
- **SharePoint and Exchange:** use the product's own procedure. SharePoint has a Machine Key Rotation job. On Exchange, review the Auth Certificate too.

Rotation doesn't remove persistence. Huntress also advises rotating credentials the app pool could read, checking for unknown local admins, new WinRM or RDP access and unfamiliar scheduled tasks, and rebuilding servers with hands-on-keyboard activity. Restore backups only onto servers that are patched, rebooted and re-keyed.

## What to fix first

| What you found | What it means | When |
| --- | --- | --- |
| Anything in Check 4 | Compromised | Now: isolate, preserve, rebuild where needed |
| Internet-facing, either update missing | Exposed to exploited RCE | Now, or isolate it |
| Server 2012 or 2012 R2 with ASP.NET | No fix exists | Today: off the internet, then replace |
| Internet-facing, patched on or after Dec 9 | Possibly already hit | Today: Check 4 and key rotation |
| Internal only, either update missing | A next hop for an attacker inside | This week |
| Classic ASP.NET not installed | Not affected by NemesIIS | Close with the Check 1 output |

## How we run this in UniRisk

On one server, these checks are easy. Across dozens of servers owned by different teams, the hard part is tracking which are in scope, which got both updates and which actually rebooted. That is what UniRisk is for.

Scanner and pentest findings land in the Vulnerability Feed, with one row per affected server and an owner on each:

![Vulnerability Feed in a UniRisk demo workspace with example NemesIIS, CVE-2026-105519 and IIS2Bleed findings](/assets/images/nemesiis-unirisk-feed.png)

False Positive Analysis can screen out servers where classic ASP.NET isn't installed by suggesting a verdict, which a reviewer approves with the Check 1 output as evidence. True Risk puts internet-facing, KEV-listed findings first, using weights you set:

![True Risk settings in a UniRisk demo workspace: CVSS, exposure, SLA and KEV weighted at 25% each](/assets/images/nemesiis-unirisk-truerisk.png)

A campaign in Remediation Tracks holds every NemesIIS finding with one definition of done: both updates, a reboot and key rotation. Servers that can't reboot yet stay open, a decision to wait goes through Risk Acceptance with an owner, and nothing closes as Resolved until it passes Re-test.

[See it in the UniRisk live demo](https://suite.snapsec.co/demo)

## Sources

- [Microsoft MSRC: Customer guidance for the out-of-band IIS security update CVE-2026-105519](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)
- [Microsoft Security: Critical ASP.NET and IIS vulnerabilities: exploitation, mitigation, and Microsoft guidance](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/)
- [Microsoft Security Update Guide: CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748)
- [Microsoft Security Update Guide: CVE-2026-105519](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519)
- [Microsoft Security Update Guide: CVE-2026-145705](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-145705)
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
- [VulnCheck: CVE-2026-142748 root-cause analysis](https://www.vulncheck.com/blog/cve-2026-142748-nemesiis)
- [Invicti: NemesIIS vulnerability entry](https://www.invicti.com/web-application-vulnerabilities/nemesiis-pre-authentication-remote-code-execution-in-microsoft-iis-and-asp-net-framework-cve-2026-142748)
- [BleepingComputer: Microsoft releases emergency patch for new IIS zero-day](https://www.bleepingcomputer.com/news/security/microsoft-releases-emergency-patch-for-new-iis-zero-day-exploited-in-attacks/)
- [BetaNews: NemesIIS exploited after patch](https://betanews.com/article/nemesiis-iis-flaw-exploited-after-patch/)
- [Unit 42: NemesIIS actively exploited](https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/)
- [Huntress: Exploitation of NemesIIS targets IIS servers running ASP.NET](https://huntress.com/blog/nemesiis-exploitation-iis-aspnet)
- [Sophos: NemesIIS exploitation targets ASP.NET machine keys](https://www.sophos.com/en-us/blog/nemesiis-exploitation-targets-asp-net-machine-keys)
- [Qualys: NemesIIS, IIS2Bleed and CVE-2026-105519 dual-patch remediation guide](https://blog.qualys.com/vulnerabilities-threat-research/2026/12/09/nemesiis-cve-2026-142748-find-and-fix-exploited-asp-net-servers-now)
- [Acronis TRU: NemesIIS, 48 hours in](https://www.acronis.com/en/tru/posts/nemesiis-48-hours-in-who-is-exploiting-cve-2026-142748-and-what-they-want/)
- [Aikido: NemesIIS, am I affected?](https://www.aikido.dev/blog/nemesiis)
