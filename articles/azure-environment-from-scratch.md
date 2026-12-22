---
layout: article
title: "Interview Question: How Would You Design a New Azure Environment from Scratch?"
topic: Field Notes
category: field-notes
diagram: /images/azure-from-scratch-hero.jpg
summary: An interview question I missed. I spend most of my time in established Azure environments hunting technical debt and automating manual processes, so "design it from scratch" made me stop and think. Here is the answer I would give now.
author: Todd Williamsen
date: 2026-12-22
description: How to design a new Azure environment from scratch—discovery questions, the eight Cloud Adoption Framework landing zone design areas in build order, the key decisions and why, ADR examples, best practices mapped to CAF, Well-Architected, and Zero Trust, and a day-zero checklist.
permalink: /articles/azure-environment-from-scratch/
---

I was in an interview recently, and things were going well. Identity questions, networking questions, a few “tell me about a time” stories. Then the interviewer leaned back and asked:

> “How would you design a new Azure environment from scratch?”

And I had to stop and think. Honestly, it is a question I missed.

Here is why. Most of my career has been in **established environments**. I am usually the person who walks into an Azure tenant that has been running for years and starts asking questions: Where is the technical debt? Which subscriptions have no owner? Why does this team have standing Owner rights? Which manual process is someone still running every Friday, and how do I automate it with PowerShell, Bicep, or a pipeline? That is the work I love: finding the gaps, paying down the debt, and automating what people are doing by hand.

That kind of work trains you to *react* to what is already there. You fix what is in front of you. A from-scratch question flips that around. There is nothing to audit and nothing to clean up. You have to decide what *should* be there in the first place, and explain the order and the reasons.

I know the pieces. I have built and fixed management groups, hub-and-spoke networks, PIM, Conditional Access, Policy, and Sentinel. But I know them as *pieces* I have repaired one at a time, not as a blank-page design I had to say out loud in order. So I gave a decent answer about landing zones, identity, and networking. I jumped straight to resources, and on the drive home I knew the better answer started somewhere else.

This article is the answer I would give now. The interesting part: almost every recommendation here is something I have had to *retrofit* in an established environment. Doing them on day one is how you avoid creating the technical debt I usually get hired to clean up.

<figure>
  <img src="{{ '/images/azure-from-scratch-hero.jpg' | relative_url }}" alt="Cloud architect facing an illuminated glass blueprint of a greenfield Azure environment">
  <figcaption>Figure 1. Starting from a blank grid: discover, decide, build, operate—and loop back.</figcaption>
</figure>

## Start with questions, not resources

The honest first answer to “how would you design it?” is **“it depends—here is what it depends on.”** That is not dodging the question. It shows you know that the architecture comes from the business, not the other way around.

Before I would create a single subscription, I would want answers to these:

- **Why are we moving to Azure?** Data center exit, new product, disaster recovery, M&A? The driver sets the priorities.
- **What compliance applies?** HIPAA, PCI DSS, SOC 2, CMMC, GDPR—and where must the data live?
- **What workloads are coming?** VMs being lifted and shifted, PaaS apps, containers, data platforms, AI?
- **Who runs it?** One central platform team, or many app teams with DevOps autonomy?
- **What already exists?** On-premises Active Directory, an existing Entra tenant, Microsoft 365, other clouds?
- **What are the availability targets?** RTO and RPO per workload tier, not one number for everything.
- **What is the budget and the cost model?** Chargeback, showback, or one central bill?
- **What does the team know?** The best design the team cannot operate is not the best design.

## The framework: eight design areas

I do not invent the structure. Microsoft's **Cloud Adoption Framework (CAF)** already defines the eight design areas of an Azure landing zone, and the **Well-Architected Framework (WAF)** gives you the five pillars for every decision inside them: reliability, security, cost optimization, operational excellence, and performance efficiency.

In the interview, naming the framework is a good start. Saying *the order you would build it in* and *why* is the better answer.

<figure>
  <img src="{{ '/images/azure-from-scratch-foundation.jpg' | relative_url }}" alt="Layered 3D isometric Azure landing zone built from an identity bedrock up to workloads">
  <figcaption>Figure 2. Build from the ground up: identity bedrock first, then governance, network, security, and workloads on top.</figcaption>
</figure>

### 1 — Billing and the Entra tenant

Decide who owns the tenant and the billing agreement (Enterprise Agreement, Microsoft Customer Agreement, or CSP). Create two **break-glass accounts**, exclude them from Conditional Access, and alert on every sign-in. It is boring work, and everything else depends on it. See [Entra Break-Glass Accounts from Scratch]({{ '/articles/break-glass-entra-from-scratch/' | relative_url }}).

<div class="decision-note" markdown="1">

**Decision:** One production Entra tenant, owned by the organization (not a person or a vendor). Two cloud-only break-glass accounts with phishing-resistant passkeys (FIDO2), excluded from Conditional Access, with an alert on any sign-in.

**Why:** Multiple tenants split identity, licensing, and logging for little security benefit. A tenant owned by a former employee or consultant becomes a recovery project. Cloud-only emergency accounts still work when federation, on-premises AD, or a bad Conditional Access policy locks everyone else out.

**Best practice:** Microsoft's emergency access account guidance and the CAF *Azure billing and Microsoft Entra tenant* design area. Use a separate tenant only for a hard requirement, such as a regulated isolation boundary.

</div>

### 2 — Identity and access

Identity is the control plane. Treat it that way from day one:

- MFA and **Conditional Access** for every admin, including blocking legacy authentication
- **PIM** with eligible roles. Nobody keeps Owner permanently.
- RBAC assigned to **groups**, never to individual users
- **Managed identities** for workloads, so there are no secrets in config files

<div class="decision-note" markdown="1">

**Decision:** Hybrid identity with Entra Connect (or Cloud Sync) if on-premises AD exists, otherwise cloud-only. Privileged roles are PIM-eligible only, assigned to Entra groups, with approval for Owner and User Access Administrator.

**Why:** Identity is the one control that spans Azure, Microsoft 365, and every workload, so a weakness here undoes everything else. Standing admin rights are the most common path from one phished account to a tenant-wide incident. Group-based RBAC keeps access reviewable when people change roles.

**Best practice:** Zero Trust ("verify explicitly, use least privilege, assume breach"), the CAF *identity and access management* design area, and the Well-Architected **Security** pillar. Budget for Entra ID P2 licenses, because PIM needs them.

</div>

Related: [PIM for Azure RBAC from Scratch]({{ '/articles/pim-azure-rbac-from-scratch/' | relative_url }}).

### 3 — Resource organization

Management groups hold policy and RBAC. Subscriptions are the unit of scale, billing, and blast radius. Resource groups follow lifecycle. Lay out the hierarchy by **purpose and policy needs**, not by org chart, because org charts change every year.

<figure>
  <img src="{{ '/images/azure-mg-learn.png' | relative_url }}" alt="Real Azure portal screenshot of the Management groups page showing example groups, IDs, and child subscription counts">
  <figcaption>Figure 3. The real Azure portal <strong>Management groups</strong> page, showing example groups and their subscription counts. Screenshot: <a href="https://learn.microsoft.com/en-us/azure/governance/management-groups/manage">Microsoft Learn</a> (CC BY 4.0).</figcaption>
</figure>

Agree on a **naming and tagging standard** now. At minimum, tag `owner`, `costCenter`, `env`, and `dataClassification`. Retrofitting tags across 2,000 resources is a miserable project.

<div class="decision-note" markdown="1">

**Decision:** An intermediate root management group under Tenant Root, with Platform (Identity, Management, Connectivity), Landing Zones (Corp, Online), Sandbox, and Decommissioned beneath it. Separate subscriptions for each platform function, and for prod and non-prod of each workload.

**Why:** Policy and RBAC inherit downward, so the hierarchy should group things that need the *same rules*. Corp and Online differ by whether internet exposure is allowed, which is exactly a policy difference. Subscriptions are the boundary for quotas, billing, and blast radius, so splitting them early is cheap. Moving resources between subscriptions later is slow and sometimes impossible.

**Best practice:** The CAF *resource organization* design area and the Azure landing zone reference hierarchy. Keep the tree shallow (Microsoft recommends no more than three or four levels) so policy inheritance stays easy to reason about.

</div>

More in [Landing Zone Starter: Management Groups and Policy]({{ '/articles/landing-zone-mg-policy/' | relative_url }}) and [Azure Subscription Hygiene from Scratch]({{ '/articles/subscription-hygiene-from-scratch/' | relative_url }}).

### 4 — Governance

Guardrails go in **before** workloads, because it is far easier to start compliant than to get compliant later.

- **Azure Policy** at the intermediate root: allowed regions, required tags, no public storage, diagnostics everywhere
- Start new policies in **Audit**, fix what they find, then flip them to **Deny**. See [Azure Policy: Audit Then Deny]({{ '/articles/azure-policy-audit-then-deny/' | relative_url }}).
- **Budgets and cost alerts** on every subscription, each with a named owner

<div class="decision-note" markdown="1">

**Decision:** Assign the baseline policies at the intermediate root, and workload-specific rules (such as "no public IPs" in Corp) at lower management groups. Every subscription gets a budget with alerts at 80% and 100%.

**Why:** Assigning at the root means every future subscription is compliant the moment it is created, with nothing to remember. Going straight to Deny on day one breaks legitimate deployments and trains teams to ask for exceptions. Audit first shows the real impact, then Deny locks it in. Budgets make cost an owned number instead of a month-end surprise.

**Best practice:** The CAF *governance* design area, the Microsoft cloud security benchmark as the baseline initiative, and the Well-Architected **Cost Optimization** pillar.

</div>

<figure>
  <img src="{{ '/images/azure-policy-compliance-learn.png' | relative_url }}" alt="Real Azure portal screenshot of Policy Compliance showing overall resource compliance, resources by compliance state, and a non-compliant diagnostic log assignment">
  <figcaption>Figure 4. The real Azure portal <strong>Policy | Compliance</strong> page: overall compliance, counts by state, and per-assignment results. Screenshot: <a href="https://learn.microsoft.com/en-us/azure/governance/policy/how-to/get-compliance-data">Microsoft Learn</a> (CC BY 4.0).</figcaption>
</figure>

### 5 — Network topology and connectivity

**Plan the IP address space first.** Overlapping ranges with on-premises or a future acquisition are the hardest thing to undo in Azure. Then choose a topology:

- **Hub-and-spoke** when you have a few regions and want full control
- **Azure Virtual WAN** when you have many regions or branches and want Microsoft to manage the transit

Either way: a central firewall for egress, Bastion instead of public RDP/SSH, private DNS designed up front, and **private endpoints** for PaaS data services.

<div class="decision-note" markdown="1">

**Decision:** Hub-and-spoke in one primary region (paired with a secondary region for DR), a /16 or larger reserved per region, Azure Firewall in the hub, and a route on every spoke subnet sending 0.0.0.0/0 to the firewall.

**Why:** For a new environment with a handful of regions, hub-and-spoke gives full control over routing and inspection, and the team can troubleshoot it. Virtual WAN wins when there are many regions, branches, or SD-WAN devices, because Microsoft manages the transit. Forcing egress through one firewall gives a single place to log, inspect, and block traffic. Designing private DNS up front avoids the most common private endpoint failure: resolution that works in one spoke and not another.

**Best practice:** The CAF *network topology and connectivity* design area and the Well-Architected **Reliability** and **Security** pillars. Write the IP plan down and treat it like code.

</div>

<figure>
  <img src="{{ '/images/azure-hub-spoke-learn.svg' | relative_url }}" alt="Microsoft's official hub-and-spoke topology diagram showing a hub virtual network with Bastion, Azure Firewall, and VPN Gateway connected to production and nonproduction spokes and a cross-premises network">
  <figcaption>Figure 5. Microsoft's official hub-and-spoke topology: a hub with firewall, Bastion, and gateway, with spokes forced through it. Diagram: <a href="https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke">Azure Architecture Center</a> (CC BY 4.0).</figcaption>
</figure>

Related: [Hub-and-Spoke with Bastion in the Hub]({{ '/articles/hub-spoke-bastion/' | relative_url }}).

### 6 — Security

- **Defender for Cloud** plans enabled for the workload types you actually run, plus the Microsoft cloud security benchmark as the baseline initiative
- **Key Vault** for secrets, keys, and certificates, accessed by managed identity
- **Microsoft Sentinel** connected to Entra ID, Azure Activity, and Defender from day one, so the SOC sees the environment while it is still being built

<div class="decision-note" markdown="1">

**Decision:** Enable Defender for Cloud's free posture management (CSPM) everywhere, and turn on paid Defender plans only for the resource types actually deployed (servers, storage, SQL, containers, Key Vault). Sentinel goes on the central workspace in the Management subscription.

**Why:** Enabling every paid plan "just in case" is expensive and creates noise nobody triages. Matching plans to real workloads keeps Secure Score meaningful. Connecting Sentinel during the build means the first suspicious sign-in or role change is caught, instead of being found later during cleanup.

**Best practice:** The CAF *security* design area, the Microsoft cloud security benchmark, and the Zero Trust "assume breach" principle.

</div>

Related: [Defender for Cloud: Plans and Secure Score Triage]({{ '/articles/defender-for-cloud-baseline/' | relative_url }}) and [Azure Landing Zone Security]({{ '/articles/azure-landing-zone-security/' | relative_url }}).

### 7 — Management and operations

A central **Log Analytics workspace** (or a small, deliberate set of them), diagnostic settings enforced by policy, Azure Monitor alerts that route to a real on-call owner, patching with Azure Update Manager, and **Azure Backup with a tested restore**. A backup you have never restored is only a hope. See [Send Azure Diagnostics to Log Analytics]({{ '/articles/diagnostics-to-log-analytics/' | relative_url }}).

<div class="decision-note" markdown="1">

**Decision:** One central Log Analytics workspace for platform and security logs, with a second only when data residency or access separation requires it. Diagnostic settings are deployed by a DeployIfNotExists policy. Backup policies and restore tests are tied to each workload's RTO and RPO tier.

**Why:** Every extra workspace means another place to query during an incident and another set of permissions to manage. Policy-driven diagnostics catch resources created outside the pipeline. Tiered backup avoids paying gold-tier prices for dev workloads, or giving bronze-tier protection to the payroll system.

**Best practice:** The CAF *management* design area and the Well-Architected **Operational Excellence** and **Reliability** pillars.

</div>

### 8 — Platform automation and DevOps

The platform itself is **code**: Bicep or Terraform in a repo, deployed by pipelines that authenticate with **OIDC (workload identity federation)**, so no client secrets are stored anywhere. New teams get a new subscription through **subscription vending**: a request goes in, and a pre-wired, policy-compliant subscription comes out. See [GitHub Actions OIDC Deploy to Azure]({{ '/articles/github-actions-oidc-azure/' | relative_url }}) and [Your First Bicep Deploy End-to-End]({{ '/articles/bicep-first-deploy/' | relative_url }}).

<div class="decision-note" markdown="1">

**Decision:** Start from the Azure landing zone accelerator (Azure Verified Modules), in Bicep for an Azure-only shop or Terraform for a multicloud shop. Changes go through pull request review, and pipelines authenticate with OIDC.

**Why:** The accelerator encodes years of Microsoft field experience, so the team customizes it instead of rediscovering it. Bicep supports new Azure features as soon as they ship and has no state file to protect. Terraform is the better choice when the same team also manages AWS, GCP, or SaaS providers. OIDC removes long-lived secrets, so there is nothing to rotate or leak. Pull requests turn every platform change into a reviewed, auditable event.

**Best practice:** The CAF *platform automation and DevOps* design area and the Well-Architected **Operational Excellence** pillar.

</div>

Only after all of that do the **workloads land**, in application landing zones that inherit everything above them.

## Design factors I would weigh

These are the trade-offs I would write down and decide on purpose, ideally as short Architecture Decision Records (ADRs).

| Factor | The question it answers |
| --- | --- |
| Compliance and data residency | Which regions are allowed, and which controls are mandatory? |
| Region strategy | Primary and paired or secondary region, availability zones, latency to users |
| Identity model | Cloud-only, hybrid with Entra Connect, or federated? |
| Operating model | Central IT, DevOps teams, or a platform team serving app teams? |
| Network topology | Hub-and-spoke or Virtual WAN, and how traffic reaches on-premises |
| Resilience targets | RTO and RPO per tier, and which workloads need multi-region |
| Cost model | Chargeback or showback, reservations, savings plans, budgets |
| Scale | Number of subscriptions, teams, and workloads over three years |
| Skills | What the team can build *and* operate on a Saturday at 2 a.m. |
| IaC tooling | Bicep or Terraform, GitHub or Azure DevOps |

## The decision log: how I would record the choices

A design is a set of decisions, and the reasoning gets lost faster than the resources do. I would keep a short **Architecture Decision Record (ADR)** for every decision that would be expensive to reverse. Each one is a single page in the platform repo: the context, the options considered, the decision, why, and the consequences we accept.

Here are three I would write in the first week.

<div class="decision-note" markdown="1">

**ADR-001: Network topology: hub-and-spoke instead of Virtual WAN**

**Context:** One primary region plus a DR region, one data center connected by ExpressRoute, and fewer than 20 spokes expected in three years.

**Options considered:** (1) Hub-and-spoke with Azure Firewall. (2) Azure Virtual WAN with a secured hub. (3) Flat, separate VNets with no hub.

**Decision:** Hub-and-spoke with Azure Firewall.

**Why:** At this scale it is cheaper, gives full control over routing, and the team already knows how to troubleshoot it. Flat VNets give up central inspection and logging, which fails our security requirements.

**Consequences:** We own the route tables and peering. We will revisit Virtual WAN if we pass three regions or start adding many branch offices.

</div>

<div class="decision-note" markdown="1">

**ADR-002: Infrastructure as code: Bicep with Azure Verified Modules**

**Context:** Azure-only today, the team knows PowerShell and ARM, and we deploy from GitHub Actions.

**Options considered:** (1) Bicep. (2) Terraform. (3) Portal plus scripts.

**Decision:** Bicep, starting from the Azure landing zone accelerator and Azure Verified Modules.

**Why:** Bicep supports new Azure features as soon as they ship, has no state file to secure, and is the shortest learning path for this team. Portal plus scripts cannot be reviewed or rebuilt reliably.

**Consequences:** If we adopt a second cloud, we will reassess Terraform for new work instead of maintaining two tools by default.

</div>

<div class="decision-note" markdown="1">

**ADR-003: Policy rollout: audit first, then deny**

**Context:** The baseline policies affect every subscription, and some teams are already deploying test workloads.

**Options considered:** (1) Deny from day one. (2) Audit only, forever. (3) Audit, remediate, then deny on a published schedule.

**Decision:** Audit for two weeks, fix the findings, then switch to Deny with a published date.

**Why:** Starting with Deny breaks real deployments and pushes teams toward exceptions. Audit-only never actually enforces anything. A dated switch gives teams warning and still ends with enforcement.

**Consequences:** There is a short window where non-compliant resources can exist. Defender for Cloud and the compliance dashboard cover that window.

</div>

The format matters less than the habit. If a decision is written down with the options and the reasoning, the next engineer can disagree with it intelligently instead of undoing it by accident.

## Best practices I would follow, and why

Each of these maps back to Microsoft's frameworks: the **Cloud Adoption Framework (CAF)** for how the environment is organized, the **Well-Architected Framework (WAF)** pillars for the quality of each decision, and **Zero Trust** for security posture.

1. **Use the Azure landing zone accelerator.** *Why:* It is Microsoft's tested reference, in Bicep and Terraform. Customizing it is faster and safer than reinventing it. *(CAF: Ready)*
2. **Identity before infrastructure.** *Why:* Every later control (RBAC, Policy exemptions, pipeline access) assumes identity is already solid. *(Zero Trust: verify explicitly)*
3. **Policy before workloads.** *Why:* Guardrails assigned on day one apply to every future subscription automatically. Applied on day 300, they produce a remediation backlog. *(CAF: Governance)*
4. **Subscriptions are cheap; use more of them.** *Why:* They are the boundary for quotas, billing, and blast radius. Separating prod from non-prod, and platform from workloads, limits the damage from any single mistake. *(WAF: Reliability, Security)*
5. **Nothing deployed at Tenant Root.** *Why:* An intermediate root lets you assign org-wide policy without touching Tenant Root, and keeps the hierarchy movable. *(CAF: Resource organization)*
6. **Plan IP space for five years, not five months.** *Why:* Overlapping ranges block peering, hybrid connectivity, and mergers. Re-addressing a live network is one of the most disruptive changes there is. *(CAF: Network topology)*
7. **Private by default.** *Why:* Every public endpoint is attack surface. Making public access the exception forces an owner and a reason for each one. *(Zero Trust: assume breach)*
8. **No standing admin.** *Why:* Just-in-time elevation through PIM shrinks the window an attacker has with a stolen account. Monitored break-glass accounts keep recovery possible. *(Zero Trust: least privilege)*
9. **Everything as code, deployed by pipeline.** *Why:* Code gets reviewed, versioned, and can be redeployed. Portal clicks drift and cannot be audited. *(WAF: Operational Excellence)*
10. **Log centrally from the start.** *Why:* An investigation can only use the logs that already exist. A single workspace makes cross-resource queries possible during an incident. *(WAF: Operational Excellence, Security)*
11. **Design for cost from day one.** *Why:* Tags, budgets, and right-sizing are much harder to add later, and unowned costs rarely go down. *(WAF: Cost Optimization)*
12. **Write down the decisions.** *Why:* The ADR you write today answers the question the next engineer asks in two years, and stops good decisions from being undone by accident. *(WAF: Operational Excellence)*

## The checklist I would hand the team

<figure>
  <img src="{{ '/images/azure-from-scratch-blueprint.jpg' | relative_url }}" alt="Illuminated dark-indigo cloud security blueprint with glowing checkmarks and lock nodes">
  <figcaption>Figure 6. The day-zero blueprint—what I want true before the first workload lands.</figcaption>
</figure>

**Discovery**

- [ ] Business drivers, compliance scope, and data residency documented
- [ ] Workload inventory with RTO/RPO tiers
- [ ] Operating model and RACI agreed (who owns platform vs. workloads)
- [ ] Key design decisions captured as ADRs

**Tenant and identity**

- [ ] Tenant and billing ownership confirmed
- [ ] Two break-glass accounts, excluded from Conditional Access, with sign-in alerts
- [ ] MFA and Conditional Access for all admins; legacy authentication blocked
- [ ] PIM eligible assignments; no standing Owner or Global Administrator
- [ ] RBAC through groups; managed identities for workloads

**Organization and governance**

- [ ] Intermediate root and CAF management group hierarchy
- [ ] Platform subscriptions: identity, management, connectivity
- [ ] Naming and tagging standard, enforced by policy
- [ ] Allowed regions, baseline security initiative, diagnostics policy assigned
- [ ] Budgets and cost alerts on every subscription

**Network**

- [ ] Non-overlapping IP plan with room for growth
- [ ] Hub (or Virtual WAN) with firewall, Bastion, and DNS resolver
- [ ] Hybrid connectivity tested end to end, with failover
- [ ] Private DNS zones for private endpoints

**Security**

- [ ] Defender for Cloud plans enabled; Secure Score reviewed regularly
- [ ] Key Vault per workload, with RBAC and purge protection
- [ ] Sentinel connected to Entra ID, Activity logs, and Defender

**Management and resilience**

- [ ] Central Log Analytics workspace and retention policy
- [ ] Alerts routed to named on-call owners
- [ ] Backup policies, a tested restore, and a DR runbook
- [ ] Patching schedule with Azure Update Manager

**Automation**

- [ ] Platform defined in Bicep or Terraform, stored in source control
- [ ] Pipelines deploy with OIDC; no stored secrets
- [ ] Subscription vending process for new teams

## Common mistakes

| Mistake | What it costs later |
| --- | --- |
| Deploying workloads before policy | Months of remediation and exception requests |
| One giant subscription for everything | Hitting limits, no blast-radius boundary, confusing bills |
| IP ranges that overlap on-premises | Re-addressing networks while they are in production |
| Standing Owner for the whole team | One phished account becomes a tenant-wide incident |
| Building it all in the portal | Drift, no review, and no way to rebuild |
| Management groups that mirror the org chart | Rework after every reorg |

## The two-minute interview answer

If I got the question again tomorrow, this is roughly what I would say:

> “First I would ask about the business: why we are moving, what compliance applies, what workloads are coming, and who will run it. Then I would follow the Cloud Adoption Framework landing zone design areas, in order. Tenant and break-glass first, then identity with PIM and Conditional Access, then a management group hierarchy with Azure Policy guardrails and budgets before any workloads. Next a hub-and-spoke or Virtual WAN network with a firewall and private endpoints, Defender and Sentinel for security, and central logging and backup for operations. All of it as Bicep or Terraform, deployed by pipeline with OIDC, so new teams get a compliant subscription through vending. Then I would use the Well-Architected pillars to make the trade-offs for each workload. Most of my experience is cleaning up established environments, so I know exactly what it costs when these steps get skipped, and I would design to avoid that debt from day one.”

That answer would have taken me about two minutes. In the room, my answer was correct but out of order, and the order is what shows you have actually done this.

That last sentence is the one I wish I had said. Brownfield experience is not a weakness in a greenfield question. It is the reason you know which shortcuts turn into technical debt.

## What you should remember

1. **Start with questions.** The business drives the architecture.
2. **Use the frameworks.** CAF gives you the design areas, and WAF helps you make the trade-offs.
3. **Build in order:** identity, then organization, governance, network, security, management, and automation. Workloads come last.
4. **Guardrails before workloads.** It is far cheaper to start compliant than to get compliant.
5. **Every decision needs a why.** Record the options and the reasoning, so the design can be defended, and changed on purpose.
6. **Code, policy, and written decisions** keep the design true after the people who built it move on.

I missed that question in the room, and I am glad I did. My day job is still finding technical debt and automating the processes people run by hand in established environments. Writing this down made me realize that work is really the same design, done in reverse. If you spend your time in brownfield like I do, this question is worth practicing out loud before your next interview.

Next: [Part 2: How Would You Design Microsoft 365, Teams, and SharePoint from Scratch?]({{ '/articles/m365-teams-sharepoint-from-scratch/' | relative_url }})
