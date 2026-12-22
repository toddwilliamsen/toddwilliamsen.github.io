---
layout: article
title: "Interview Follow-Up: How Would You Design Microsoft 365, Teams, and SharePoint from Scratch?"
topic: Field Notes
category: field-notes
diagram: /images/m365-from-scratch-hero.jpg
summary: Part 2 of the interview question I missed. After Azure, the natural follow-up is Microsoft 365. I usually clean up years of Teams sprawl and SharePoint oversharing, so here is how I would build it right from day one.
author: Todd Williamsen
date: 2026-12-22
description: How to design a new Microsoft 365 tenant with Teams and SharePoint from scratch—identity, Teams lifecycle governance, external sharing, SharePoint information architecture, Purview sensitivity labels, DLP, retention, Copilot readiness, the key decisions and why, ADR examples, best practices, and a day-zero checklist.
permalink: /articles/m365-teams-sharepoint-from-scratch/
---

This is Part 2. In [Part 1]({{ '/articles/azure-environment-from-scratch/' | relative_url }}) I wrote about an interview question I missed: *“How would you design a new Azure environment from scratch?”*

Once I had worked through that answer, the obvious follow-up was the one I would expect next in the same interview:

> “Okay. And what about Microsoft 365, Teams, and SharePoint?”

It is the same trap, and it catches the same kind of engineer. Most of my work is in **established environments**, and Microsoft 365 is where I find the most technical debt. Every tenant I walk into has some version of the same story:

- Thousands of Teams, a third of them with **no owner** and no activity in a year
- Sites shared with **“Everyone except external users”** because it was the fastest way to make a permissions error go away
- **Guests** from projects that ended three years ago, still with access
- No sensitivity labels, so nobody can say where the confidential data actually lives
- A Copilot rollout that suddenly makes all that oversharing **searchable**
- Someone still creating Teams by hand from a ticket every week, a process that is begging to be automated

My usual job is to find that debt and automate the cleanup. So, like Part 1, this article flips it around: if you started with an empty tenant, what would you put in place so none of that happens? Almost every recommendation below is something I have had to retrofit later, at much higher cost.

<figure>
  <img src="{{ '/images/m365-from-scratch-hero.jpg' | relative_url }}" alt="Architect facing an illuminated wall of collaboration panels connected to a central identity shield">
  <figcaption>Figure 1. In Microsoft 365, every chat, meeting, and file connects back to identity and governance.</figcaption>
</figure>

## Start with questions, not settings

Microsoft 365 has hundreds of toggles, and it is tempting to start flipping them. The better first answer is the same as for Azure: ask about the business first.

- **How do people actually collaborate?** By department, by project, with customers, with partners?
- **How much external collaboration is there?** Occasional guests, or entire projects run with outside firms?
- **What compliance applies?** Retention periods, eDiscovery and legal hold, HIPAA, FINRA, GDPR, data residency (Multi-Geo)?
- **What is being migrated?** File shares, on-premises SharePoint, Google Workspace, another tenant after a merger?
- **Which licenses?** Business Premium, E3, or E5. This decides which Purview, Defender, and Entra features you can actually use.
- **Is Copilot on the roadmap?** If yes, permissions and labels become urgent, not optional.
- **Who will own it day to day?** A central IT team, or a model where business owners manage their own Teams?

## The design areas, in build order

Microsoft 365 does not have a single framework like the Azure landing zone design areas. But Microsoft's guidance across Entra, Teams, SharePoint, and Purview points to a clear order. This is the order I would build in, and the decisions I would make in each area.

<figure>
  <img src="{{ '/images/m365-from-scratch-architecture.jpg' | relative_url }}" alt="Isometric illustration of copper hub platforms connected to organized clusters of glass site tiles">
  <figcaption>Figure 2. A flat, hub-based structure is easier to govern than a deep tree of nested sites.</figcaption>
</figure>

### 1 — Tenant foundation

Choose the tenant name carefully, add and verify custom domains, set the data location, and pick the licensing. If you already built Azure, this is the **same Entra tenant**, so the break-glass accounts and admin model from Part 1 carry over.

<div class="decision-note" markdown="1">

**Decision:** One tenant for both Azure and Microsoft 365, with a short, neutral `.onmicrosoft.com` name (not a product name or a project name). Microsoft 365 E3 plus the security add-ons we need, or E5 if compliance requires eDiscovery Premium and advanced DLP. Multi-Geo only if data residency truly requires it.

**Why:** The initial `.onmicrosoft.com` name appears in SharePoint and OneDrive URLs and is effectively permanent. SharePoint can be renamed, but it is a disruptive project. Splitting Azure and Microsoft 365 into separate tenants doubles the identity, security, and licensing work. The licensing tier decides the rest of the design, so it has to be settled first.

**Best practice:** Microsoft's tenant planning guidance and Zero Trust: one identity plane, verified explicitly. Use a separate tenant only for a hard isolation requirement.

</div>

### 2 — Identity and access

Everything in Microsoft 365 is an identity decision: who can sign in, from which devices, and with which admin rights.

- **Conditional Access** baseline: MFA for everyone, phishing-resistant MFA for admins, block legacy authentication, require compliant or hybrid-joined devices for sensitive apps
- **Intune** for device compliance, with app protection policies for personal phones
- Admin roles through **PIM**, using the narrowest role: Teams Administrator, SharePoint Administrator, Exchange Administrator. Not Global Administrator for everyday work.

<div class="decision-note" markdown="1">

**Decision:** Conditional Access policies built from Microsoft's templates and deployed in report-only mode first. Global Administrator limited to fewer than five people, all PIM-eligible. Workload admins get role-specific roles. Unmanaged devices get browser-only access to SharePoint and OneDrive.

**Why:** In Microsoft 365, a phished account means mail, files, and chats, not just one app. Report-only mode shows who a policy would block before it blocks them. Browser-only access on unmanaged devices lets people work from a home PC without files syncing to a device you do not control.

**Best practice:** Microsoft recommends fewer than five Global Administrators and least-privileged roles. Conditional Access templates follow Zero Trust. Related: [Identity First: Lessons from Azure and M365]({{ '/articles/lessons-identity-entra-m365/' | relative_url }}) and [Conditional Access: Lessons from Policies That Drifted]({{ '/articles/lessons-conditional-access/' | relative_url }}).

</div>

### 3 — Teams and Microsoft 365 Groups governance

Every Team is a Microsoft 365 Group with a SharePoint site, a mailbox, and a Planner behind it. Sprawl starts here, so the lifecycle rules go in **before** people start creating Teams.

<figure>
  <img src="{{ '/images/m365-from-scratch-lifecycle.jpg' | relative_url }}" alt="Isometric lifecycle loop moving team workspaces through creation, collaboration, review, and archive">
  <figcaption>Figure 3. Create, collaborate, review, archive. Every Team needs an end, not just a beginning.</figcaption>
</figure>

- **Naming policy:** a prefix or suffix, such as `PRJ-`, `DEPT-`, or `EXT-`, plus a blocked-words list
- **Expiration policy:** groups with no activity get renewal notices and expire after a set period
- **Ownership:** at least two owners per Team, and an ownerless-group policy that asks members to step up
- **Teams policies:** meeting lobby rules for external attendees, recording retention, and app permission policies that only allow approved third-party apps

<div class="decision-note" markdown="1">

**Decision:** Self-service Team creation stays on, with guardrails: naming policy, 180-day inactivity expiration, two required owners, and Team templates for common types (project, department, external). Third-party Teams apps are blocked until approved.

**Why:** Locking creation down to IT creates a ticket queue, and people move to shadow IT (personal Dropbox, WhatsApp groups) instead. Guardrails keep creation fast but stop it from becoming permanent clutter. Expiration and ownership rules turn cleanup into an automatic process instead of a yearly project. That yearly project is usually the one I get hired for.

**Best practice:** Microsoft's Teams governance and lifecycle guidance. Naming and expiration policies require Entra ID P1.

</div>

### 4 — External collaboration

Decide how outside people get in **before** the first project with a vendor forces a rushed decision.

- **Entra B2B settings:** who can invite guests, and which domains are allowed or blocked
- **SharePoint and OneDrive sharing:** the organization-level ceiling for sharing, and the default link type
- **Teams external access** (chat with people in other organizations) versus **guest access** (people added to your Teams). These are different settings that people often confuse.
- **Cross-tenant access settings** for trusted partner organizations

<figure>
  <img src="{{ '/images/m365-sharepoint-sharing-learn.png' | relative_url }}" alt="Real SharePoint admin center screenshot of the Sharing page showing external sharing sliders for SharePoint and OneDrive and guest expiration settings">
  <figcaption>Figure 4. The real SharePoint admin center <strong>Sharing</strong> page. Microsoft's example shows the sliders at the most permissive end; I would set SharePoint to "New and existing guests," default links to "Specific people," and guest access to expire. Screenshot: <a href="https://learn.microsoft.com/en-us/sharepoint/turn-external-sharing-on-or-off">Microsoft Learn</a> (CC BY 4.0).</figcaption>
</figure>

<div class="decision-note" markdown="1">

**Decision:** SharePoint allows new and existing guests, while OneDrive allows existing guests only. Anonymous "Anyone" links are turned off. The default link type is **Specific people** with view permission. Guest access expires after 90 days, and quarterly access reviews cover guests in every Team.

**Why:** Blocking all external sharing just pushes people to personal email and consumer file-sharing apps, where you have no visibility at all. "Specific people" as the default means the easy click is also the safe click. Expiring guest access fixes the "guests from three years ago" problem at the source.

**Best practice:** Microsoft's secure external collaboration guidance and Zero Trust least privilege. Sensitive sites can be set stricter than the tenant ceiling, never looser.

</div>

### 5 — SharePoint information architecture

Decide how content is organized before the migration starts, because migrated content tends to stay exactly where it lands.

- **Flat architecture:** each site is a standalone site, connected through **hub sites** for navigation and branding. No deep trees of subsites.
- **Communication sites** for publishing (intranet, HR, policies) and **Team sites** for collaboration
- A **home site** as the intranet front door, surfaced in Teams through Viva Connections
- Know what Teams channels do to storage: **private and shared channels each create their own SharePoint site**, with separate permissions

<div class="decision-note" markdown="1">

**Decision:** Flat architecture with hub sites per department or business unit, a home site for the intranet, and no subsites. File shares are reorganized into sites before migration instead of being copied one-to-one. Site permissions use the built-in Owners, Members, and Visitors groups, and avoid breaking permission inheritance on folders.

**Why:** Subsites tie permissions, navigation, and lifecycle together, so restructuring later means moving content. Flat sites can be re-associated to a different hub in minutes after a reorg. Copying a 20-year-old file share as-is moves the mess into the cloud, along with every broken permission. Unique permissions on individual folders are the main source of oversharing I find, and they are nearly impossible to audit.

**Best practice:** Microsoft's modern SharePoint information architecture guidance (flat with hubs). Plan for private and shared channel sites in governance and retention.

</div>

### 6 — Data protection and compliance (Purview)

This is where Microsoft 365 design differs most from Azure. The data itself carries the protection.

<figure>
  <img src="{{ '/images/m365-purview-labels-learn.png' | relative_url }}" alt="Real Microsoft Purview portal screenshot of the Sensitivity labels page listing Personal, Public, General, Confidential, and Highly Confidential labels with their scopes">
  <figcaption>Figure 5. The real Microsoft Purview <strong>Sensitivity labels</strong> page. Keep the published set short, and apply labels to Teams and sites as well as files. Screenshot: <a href="https://learn.microsoft.com/en-us/purview/create-sensitivity-labels">Microsoft Learn</a> (CC BY 4.0).</figcaption>
</figure>

- **Sensitivity labels** for files and email, *and* for containers (Teams, groups, and sites), with a default label and mandatory labeling
- **Data loss prevention (DLP)** for credit card numbers, health data, and other sensitive information in Exchange, SharePoint, OneDrive, and Teams chats
- **Retention policies** that match the legal and records requirements, plus eDiscovery and audit
- **Copilot readiness:** permission reports and oversharing reviews, using SharePoint Advanced Management (included with Microsoft 365 Copilot licenses)

<div class="decision-note" markdown="1">

**Decision:** Four labels: Public, General, Confidential, and Highly Confidential. General is the default, and downgrading requires a justification. Labels control Team privacy, guest access, and unmanaged-device access. DLP starts in test mode with policy tips, then moves to blocking. An org-wide baseline retention policy, plus longer retention for specific record types. Oversharing reviews run before any Copilot license is assigned.

**Why:** Most people will not remember more than four or five labels, so a long taxonomy means nobody labels anything. Container labels apply the right settings to every new Team automatically, instead of relying on each owner. Testing DLP first finds false positives before they block a real business process. Copilot only shows content a user can already access, but it makes overshared content much easier to find, so permissions need to be fixed first.

**Best practice:** Microsoft Purview deployment guidance (start simple, test, then enforce) and Microsoft's Copilot data security guidance.

</div>

<figure>
  <img src="{{ '/images/m365-from-scratch-protection.jpg' | relative_url }}" alt="Labeled documents flowing through a gateway while a highly confidential document is blocked by a copper shield">
  <figcaption>Figure 6. Labels travel with the file. DLP decides what is allowed to leave.</figcaption>
</figure>

### 7 — Security operations

- **Defender for Office 365** with the **Standard or Strict preset security policies**: Safe Links, Safe Attachments, anti-phishing, and impersonation protection
- Email authentication on every domain: **SPF, DKIM, and DMARC**, moving DMARC to `p=reject` once reporting is clean
- **Unified audit log** retained and sent to Sentinel, alongside the Entra logs from Part 1
- **Microsoft Secure Score** and Defender XDR as the ongoing to-do list

<div class="decision-note" markdown="1">

**Decision:** Use the preset security policies instead of custom anti-phishing and anti-malware rules. DMARC starts at `p=none` for reporting, then moves to `quarantine` and `reject`. Microsoft 365 audit logs go to the same Sentinel workspace as Azure.

**Why:** Preset policies are updated by Microsoft as threats change. Custom rules drift and quietly become weaker than the defaults. Going straight to DMARC reject without reporting can block legitimate mail from marketing platforms or ticketing systems that send on your behalf. One workspace means one place to investigate an incident that starts in email and ends in Azure.

**Best practice:** Microsoft's recommended configuration for Defender for Office 365 and the Zero Trust "assume breach" principle.

</div>

### 8 — Automation and adoption

- **Provisioning:** a Team request form (Microsoft Forms, Power Automate, or a small app) that creates Teams from templates through Microsoft Graph, with the naming, owners, and label applied automatically
- **Configuration as code:** export the tenant configuration with **Microsoft365DSC** and check it into source control to detect drift
- **Reporting:** Microsoft Graph PowerShell scripts for ownerless Teams, inactive sites, guest access, and sharing links. See [cloud-powershell: Scripts That Earn Their Keep]({{ '/articles/cloud-powershell-scripts/' | relative_url }}).
- **Adoption:** a champions network, short training, and clear guidance on *which tool for what*: chat in Teams, files in SharePoint, personal drafts in OneDrive

<div class="decision-note" markdown="1">

**Decision:** Teams are created through a request flow that calls Microsoft Graph, not by hand. The tenant configuration is exported weekly and compared with the approved baseline. Governance reports run on a schedule and go to the owners who can act on them.

**Why:** Manual provisioning is exactly the kind of weekly process I usually end up automating. Starting automated means every Team is created consistently, with the right name, owners, and label. Microsoft 365 settings are changed in many different admin centers, so without a configuration baseline nobody notices when a setting drifts. Reports sent to the people who own the content are acted on. Reports sent only to IT pile up.

**Best practice:** Microsoft Graph for automation, Microsoft365DSC for configuration management, and Microsoft's adoption guidance. Technology without adoption turns into shadow IT.

</div>

## The decision log

Like Part 1, I would record each decision that is expensive to reverse as a one-page **Architecture Decision Record (ADR)**. These three would come up in the first week.

<div class="decision-note" markdown="1">

**ADR-001: Team creation: self-service with guardrails, not IT-only**

**Context:** 2,000 users, many cross-department projects, and a history of shadow IT.

**Options considered:** (1) Anyone can create Teams with no rules. (2) Only IT creates Teams through tickets. (3) Self-service with naming, expiration, two owners, and templates.

**Decision:** Self-service with guardrails.

**Why:** No rules is how tenants get thousands of ownerless Teams. IT-only creation creates delays and pushes people to unmanaged tools. Guardrails keep creation fast and make cleanup automatic.

**Consequences:** We need an expiration process and owner communications. We will review sprawl metrics quarterly and tighten if needed.

</div>

<div class="decision-note" markdown="1">

**ADR-002: Default sharing link: "Specific people"**

**Context:** Frequent collaboration with outside firms, plus confidential HR and finance content.

**Options considered:** (1) "Anyone" links. (2) "People in your organization." (3) "Specific people."

**Decision:** "Specific people" with view permission. Anonymous links are disabled.

**Why:** Anonymous links cannot be traced to a person and get forwarded. "People in your organization" links can still be opened by everyone in the company, which becomes a Copilot oversharing problem. "Specific people" makes the default share the least-privileged share.

**Consequences:** Users share with named people, which takes slightly more effort. Training covers it, and owners can still choose a broader link on purpose.

</div>

<div class="decision-note" markdown="1">

**ADR-003: Sensitivity labels and permission cleanup before Copilot**

**Context:** Leadership wants Copilot within six months, and content from file shares is being migrated.

**Options considered:** (1) Roll out Copilot now and fix permissions later. (2) Delay Copilot indefinitely. (3) Labels, oversharing review, and a pilot group first, then a broader rollout.

**Decision:** Labels and an oversharing review first, then a Copilot pilot, then a phased rollout.

**Why:** Copilot respects existing permissions. If those permissions are too broad, it surfaces confidential content to people who technically had access but never knew it existed. Fixing permissions first turns Copilot into a productivity win instead of a data exposure incident.

**Consequences:** The Copilot rollout starts later, but on a foundation we can defend to legal and compliance.

</div>

## Best practices I would follow, and why

1. **One tenant for Azure and Microsoft 365.** *Why:* One identity plane, one set of Conditional Access policies, one place to investigate.
2. **Pick the tenant name like it is permanent.** *Why:* It appears in SharePoint and OneDrive URLs, and changing it later is disruptive.
3. **Fewer than five Global Administrators, all through PIM.** *Why:* A Global Administrator account is the keys to mail, files, and identity at once. *(Zero Trust: least privilege)*
4. **Governance before creation.** *Why:* Naming, expiration, and ownership policies only prevent sprawl if they exist before the sprawl does.
5. **Self-service with guardrails.** *Why:* Lockdown creates shadow IT. Guardrails keep people inside the system you can govern.
6. **"Specific people" as the default link, with guest expiration.** *Why:* The easy click becomes the safe click, and old access cleans itself up.
7. **Flat SharePoint with hub sites, no subsites.** *Why:* Hubs can be rearranged after a reorg without moving content.
8. **Clean up before you migrate.** *Why:* Copying a file share as-is moves 20 years of broken permissions into the cloud.
9. **A short label set, applied to Teams and sites.** *Why:* People use four labels. They ignore twelve.
10. **Test, then enforce, for DLP and Conditional Access.** *Why:* Report-only and test modes find the false positives before they stop the business.
11. **Fix oversharing before Copilot.** *Why:* Copilot makes existing permission mistakes visible and searchable.
12. **Automate provisioning and reporting from day one.** *Why:* Every manual process becomes inconsistent, and eventually becomes technical debt.

## The checklist I would hand the team

**Discovery**

- [ ] Collaboration patterns, external partners, and migration sources documented
- [ ] Compliance, retention, and data residency requirements confirmed
- [ ] Licensing decided (Business Premium, E3, E5, add-ons, Copilot)
- [ ] Ownership model and RACI agreed (IT vs. business owners)

**Tenant and identity**

- [ ] Tenant name, custom domains, and data location confirmed
- [ ] Break-glass accounts shared with Azure, monitored
- [ ] Conditional Access baseline tested in report-only mode, then enabled
- [ ] Fewer than five Global Administrators; workload admin roles through PIM
- [ ] Intune compliance and app protection policies; browser-only access for unmanaged devices

**Teams governance**

- [ ] Group naming policy and blocked words
- [ ] Group expiration policy and ownerless-group policy
- [ ] Team templates for project, department, and external Teams
- [ ] Meeting, messaging, and app permission policies; third-party apps approved before use

**External collaboration**

- [ ] Guest invitation settings and allowed or blocked domains
- [ ] SharePoint and OneDrive sharing ceilings; anonymous links disabled
- [ ] Default link type set to "Specific people"
- [ ] Guest access expiration and quarterly access reviews

**SharePoint**

- [ ] Hub sites and home site planned; no subsites
- [ ] Migration content reorganized and cleaned before moving
- [ ] Owners, Members, and Visitors groups used instead of folder-level permissions

**Data protection and compliance**

- [ ] Sensitivity labels published, with a default label and container settings
- [ ] DLP policies in test mode, then enforced
- [ ] Retention policies and eDiscovery roles configured
- [ ] Oversharing review completed before Copilot rollout

**Security operations**

- [ ] Defender for Office 365 preset security policies
- [ ] SPF, DKIM, and DMARC on every domain, with DMARC moving toward reject
- [ ] Audit logs sent to Sentinel; Secure Score reviewed regularly

**Automation and adoption**

- [ ] Team request and provisioning flow through Microsoft Graph
- [ ] Tenant configuration baseline exported and checked for drift
- [ ] Scheduled reports on ownerless Teams, inactive sites, guests, and sharing links
- [ ] Champions network and "which tool for what" guidance

## Common mistakes

| Mistake | What it costs later |
| --- | --- |
| Turning on Teams before governance policies | Thousands of ownerless, duplicate Teams to clean up |
| "Everyone except external users" on sites | Oversharing that Copilot makes searchable |
| Anonymous "Anyone" links as the default | Files forwarded to people you cannot identify |
| Guests with no expiration | Former vendors with access years after the project ended |
| Copying file shares one-to-one | Broken permissions and folder sprawl, now in the cloud |
| Twelve sensitivity labels | Nobody labels anything |
| Custom security policies instead of presets | Protection quietly falls behind Microsoft's defaults |

## The two-minute interview answer

> “Same approach as Azure: start with the business. How do people collaborate, how much external sharing is there, what compliance applies, and is Copilot coming? Then I would build in order. Use the same Entra tenant with Conditional Access, PIM, and fewer than five Global Administrators. Put Teams governance in place before anyone creates a Team: naming, expiration, two owners, and templates, with self-service creation inside those guardrails. Set external sharing to 'Specific people' by default with expiring guest access. Use a flat SharePoint architecture with hub sites. Purview sensitivity labels on Teams and files, DLP tested before enforcing, and retention to match legal requirements. Defender for Office 365 presets and DMARC for security. Automate provisioning and reporting through Microsoft Graph. And fix oversharing before Copilot, not after. Most of my experience is cleaning up tenants where these steps were skipped, so I know what each shortcut costs.”

## What you should remember

1. **Start with how people collaborate.** The settings follow the business, not the other way around.
2. **Governance before creation.** Sprawl is far easier to prevent than to clean up.
3. **Make the easy path the safe path.** Default links, templates, and container labels do the work so users do not have to.
4. **Labels and permissions before Copilot.** AI makes oversharing visible.
5. **Automate from day one.** Every manual process eventually becomes technical debt.
6. **Every decision needs a why.** Write it down, so the next admin can change it on purpose.

I spend most of my time cleaning up Microsoft 365 tenants that grew without a plan: ownerless Teams, broken permissions, forgotten guests, and manual processes nobody had time to automate. Writing this down made the same point as Part 1. Brownfield experience is exactly what tells you which day-one decisions matter most.

Previous: [Part 1: How Would You Design a New Azure Environment from Scratch?]({{ '/articles/azure-environment-from-scratch/' | relative_url }})
