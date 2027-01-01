# Canadian Tire Corporation: sales brief

Researched: 2026-12-31 | Facts dated before 2026-06-30 are flagged | Numbers in [brackets] match the Sources list at the end

**Account status:** New prospect (no sign of Abnormal found; check your CRM) | **ICP fit:** 4/5 | **Segment:** Enterprise (based on employee count, because mailbox count was not found)

> **The only recent trigger is a July job post for an AI and data security lead, which has since closed** [1]. The Copilot rollout and the data breach are both older than six months.

## 1. What they sell and to whom
- **Sells:** household, automotive, seasonal and gardening goods at Canadian Tire stores; casual and industrial clothing at Mark's; sporting goods at SportChek and sister chains; party supplies at Party City; plus fuel and financial services [2]
- **Customers:** Canadian consumers. Its Triangle Rewards loyalty program has close to 10 million registered members and covers more than 1,600 retail and gasoline outlets [2]
- **Employees:** about 27,000 to 30,000, `ESTIMATE` from two third-party profiles [3] [4]. The company says only that it, its local Dealers and its franchisees together employ "tens of thousands of Canadians" [2].
- **Revenue:** C$16,315.5 million for the year ended 2026-01-03 [5] ⚠️ OLDER THAN 6 MONTHS. Latest quarter (third quarter of 2026): C$4,324.2 million, up from C$4,105.8 million [2].

## 2. Buying triggers
1. **Hiring to lead AI and data security** (posted 2026-07-15): Canadian Tire advertised a Program Manager, Data and AI Security. The work included an AI and data security roadmap and looking for security tools to consolidate. The post closed on 2026-10-24 [1]. The dates come from a job aggregator.
   - Stated reason: not found
   - Counted under criterion 3 as AI and data security hiring. The post also mentions "Tool rationalization opportunities" [1], which isn't proof of a consolidation project under way.
   - Inference: someone may now be choosing AI security controls and reviewing which tools to keep.
2. **Microsoft 365 Copilot rollout to corporate staff** (2026-02-18) ⚠️ OLDER THAN 6 MONTHS: the company said it had started a national rollout [6]. A trade article dated 2026-08-20 still described it as under way [7], and a job post from about 2026-12-17 lists Copilot among the role's tools [3].
   - Stated reason: "This gives teams new trusted tools to analyze information and collaborate more effectively", from the company's release, not attributed to a leader [6] ⚠️ OLDER THAN 6 MONTHS
   - Inference: Copilot can reach more company data through each account, so a compromised account could matter more.
3. **Customer data breach** (identified 2025-10-02) ⚠️ OLDER THAN 6 MONTHS: customer information in an e-commerce database was accessed. Canadian Tire Bank information and Triangle Rewards loyalty data were not in it [8].   - Stated reason: not applicable to a breach. How the attackers got in: not found.
   - Inference: security spending may get more executive attention. Nothing I found links the breach to email, so don't suggest it, and don't raise the breach in a first contact.

## 3. Most likely buyers
1. **Vice President and Chief Information Security Officer** (name found, kept private)
   - Evidence: named in this role in an article dated 2026-09-13 [10]. A directory also shows the title filled, in a profile updated 2026-12-01 [4]. Still in the role: confirmed by the user, 2026-12-31.
   - Inference: the most likely owner of the security budget. The Chief Information & Technology Officer's remit includes cybersecurity [11] ⚠️ UNDATED, so that executive may be the sponsor.
2. **AVP, Cyber Security Program Management** (name not found)
   - Evidence: a mention in the Program Manager post, which says that role reports to this one [1]. It is not a job post for the AVP role.
   - Inference: likely to influence AI security projects and tool consolidation.
3. **Manager, Cyber Incident Response Team** (name not found)
   - Evidence: a job post for this exact title, removed 2026-02-28 [12] ⚠️ OLDER THAN 6 MONTHS. I didn't find whether it was filled.
   - Inference: closest to daily detection and response, so a possible champion or evaluator.

## 4. ICP fit: 4/5
| Criterion | Result | Evidence |
| --- | --- | --- |
| 1. Big enough | Met | About 27,000 to 30,000 employees, `ESTIMATE` [3] [4] |
| 2. Supported email platform | Met | A job post from about 2026-12-17 names Microsoft 365 Copilot and SharePoint [3]. Abnormal supports Microsoft 365 [13]. No source says outright that mailboxes are in Microsoft 365. An older post names Outlook as a staff communication channel [14] ⚠️ OLDER THAN 6 MONTHS. |
| 3. Recent trigger | Met | Hiring for an AI and data security role, 2026-07-15 [1]. The Copilot rollout [6] and the breach [8] are both ⚠️ OLDER THAN 6 MONTHS and don't count. |
| 4. Security team in place | Met | CISO named 2026-09-13 [10]. An incident response manager role was advertised, asking for security operations centre or incident response experience [12] ⚠️ OLDER THAN 6 MONTHS. |
| 5. Tool gap | Not found | No page I opened names the email security tool or an email attack that got through. The AI and data security role [1] already counts under criterion 3, and one fact can't earn two points. |

**Disqualifiers:** none found. The current email security tool is unknown, so a recent rollout of a competing tool can't be ruled out.
**Summary:** A strong fit on size, Microsoft 365 use, security team and recent AI security hiring, but with an unknown email security tool.

**Closest Abnormal customer:** Lowe's, a US home improvement retailer with more than 1,750 stores [15] ⚠️ UNDATED. Its logo is on Abnormal's homepage [16] ⚠️ UNDATED. The homepage doesn't say which products it uses.

## 5. Outreach
Both drafts are for the Chief Information Security Officer. They use the July job post, the only trigger within six months. They leave out the Copilot rollout and the breach.

### Cold call opener
> **You:** Hi [first name], this is [name] with Abnormal AI. How are you?
>
> *(pause)*
>
> **You:** I'm calling about Canadian Tire's AI and data security work. I saw a program manager role for it posted in July. We're a security company, and Lowe's is one of our customers. Is that work still going ahead?
>
> *(pause)*
>
> **You:** We find the AI tools employees connect to company accounts, approved or not. How does your team keep track of those today?

**If they ask "What's Abnormal?":** We're an email and account security company, and Lowe's is one of our customers. I'm calling about your AI and data security work. Is that still going ahead?

Sources used: [1] [13] [16] [17]

### First email
**Subject:** AI tools and account access

Hi [first name],

In July, Canadian Tire posted a program manager role to lead AI and data security initiatives. Is it getting harder to see which AI tools employees have connected to company accounts? Abnormal AI discovers approved and unapproved AI tools through connected email, identity and OAuth signals. Who on your team would be the right person to ask about this?

[Name]

Sources used: [1] [17]

## Gaps to check before calling
- **Current email security tool:** not found. This is the most important question for a first call.
- **Email platform:** confirm that mailboxes are in Microsoft 365, and whether any are still on the company's own servers.
- **Possible recent trigger:** search previews show a senior cyber threat intelligence specialist post dated 2026-09-15. PREVIEW ONLY: a copy of the post opened, but without a date. If confirmed, it is a second recent trigger. The July role could then count as the AI security project in criterion 5, making the score 5/5.
- **Copilot status:** whether the rollout is finished, and how many people have it, not found.
- **AI and data security role:** whether it was filled or cancelled, not found.
- **Employees:** no official count found. The annual report and annual information form couldn't be read. The two estimates differ [3] [4].
- **Loyalty members:** the February release says over 12 million [5] ⚠️ OLDER THAN 6 MONTHS and the November one says close to 10 million [2]. I used the newer figure.
- **Third-quarter earnings call:** the transcript couldn't be read, so check it for comments on AI or security.

## Sources
[1] Freehire (job aggregator), Program Manager, Data and AI Security, posted 2026-07-15, closed 2026-10-24
https://freehire.me/jobs/program-manager-data-and-ai-security-canadian-tire-46iburxy
Quote: "will lead strategic initiatives in the AI and data security domains" (section: Description)
Quote: "Reporting to the AVP, Cyber Security Program Management" (section: Description)
Quote: "Tool rationalization opportunities" (section: Prioritization and Planning)

[2] 6ix (copy of the company's release), third quarter 2026 results, 2026-11-12
https://6ix.com/news/canadian-tire-corporation-reports-strong-third-quarter-2026-results-and-annual-dividend-increase

[3] Built In (job aggregator), Communications Data Analyst at Canadian Tire Corporation, listed as posted 14 days ago, so about 2026-12-17
https://builtin.com/job/communications-data-analyst/13737054
Quote: "using Excel, Power BI, SharePoint, Microsoft 365 Copilot, and Power Automate" (section: The Role)

[4] LeadIQ (directory), Canadian Tire employee directory, figures as of November 2026
https://leadiq.com/c/canadian-tire/5a1d959123000051008441b2/employee-directory

[5] Canadian Tire Corporation via Newswire, fourth quarter and full-year 2025 results, 2026-02-18
https://www.newswire.ca/en/releases/archive/February2026/19/c7794.html

[6] Retail IT Insights (copy of the company's release), expanded Microsoft collaboration, 2026-02-18
https://www.retailitinsights.com/doc/canadian-tire-corporation-expands-microsoft-collaboration-building-next-generation-retail-intelligence-platform-0001
Quote: "the Company has initiated a national rollout of Microsoft 365 Copilot" (body of the release, no section heading)

[7] Retail Insider, Canadian Tire Prepares for AI Shopping as Retail Strategy Evolves, 2026-08-20
https://retail-insider.com/retail-insider/2026/08/canadian-tire-prepares-for-ai-shopping-as-retail-strategy-evolves/
Quote: "is rolling out Microsoft 365 Copilot to corporate employees." (section: AI Moves Deeper Into Canadian Tire)

[8] Canadian Tire Corporation, cyber incident page, as of 2025-11-08
https://corp.canadiantire.ca/English/media/cyber-incident

[9] Source removed during review. The number is kept so the others don't change.

[10] Security Boulevard, Toronto's CISOs to Watch, 2026-09-13
https://securityboulevard.com/2026/09/torontos-cisos-to-watch-leaders-across-industry/

[11] Foundry, event speaker profile of the Chief Information & Technology Officer, undated
Link kept private because the address contains a person's name.

[12] Built In Toronto (job aggregator), Manager, Cyber Incident Response Team, removed 2026-02-28
https://builtintoronto.com/job/manager-cyber-incident-response-team/8203219

[13] Abnormal AI, Account Takeover Protection, undated
https://abnormal.ai/products/account-takeover-protection
Quote: "detects and remediates compromised Microsoft 365 and Google Workspace accounts" (section: Analyze Behavior to Detect and Mitigate Email Account Takeovers)
Quote: "On a confirmed compromise, Abnormal revokes sessions, blocks access, and forces a reset." (section: Why Abnormal, card: Autonomous, Explainable Lockout)

[14] Built In (job aggregator), Advisor, Communications, Content & Channels, removed 2026-06-29. The page header names Hudson's Bay Company, but the text describes Canadian Tire (CTC).
https://builtin.com/job/advisor-communications-content-channels/9617421
Quote: "Proficiency with Microsoft platforms (SharePoint, Viva Engage, Outlook, Teams)" (section: What you bring)

[15] Lowe's, Who we are, undated
https://corporate.lowes.com/who-we-are

[16] Abnormal AI, homepage, undated
https://abnormal.ai
Quote: "Trusted by 5,000 Organizations, Including 30% of the Fortune 500" (heading above the customer logos)

[17] Abnormal AI, AI Governance, undated
https://abnormal.ai/products/ai-governance
Quote: "Discover approved and shadow AI through connected email, identity, and OAuth signals." (top of page)
