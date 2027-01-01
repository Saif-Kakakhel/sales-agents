# 37signals: sales brief

Researched: 2026-12-31 | Facts dated before 2026-06-30 are flagged | Numbers in [brackets] match the Sources list at the end

**Account status:** New prospect (no sign of Abnormal found; check your CRM) | **ICP fit:** 0/5 | **Segment:** Mid-market (based on employee count; mailbox count not found)

> **DISQUALIFIED by the user, 2026-12-31. Don't contact.** This brief was written before the quick disqualifier check existed, and is kept as the example that led to it.

> **Why:** the evidence points to 37signals running staff email on HEY, its own product, not Microsoft 365 or Google Workspace [1] [2]. It is not confirmed. If it is true, a disqualifier applies.

## 1. What they sell and to whom
- **Sells:** Basecamp, a project management platform [3] ⚠️ UNDATED, and HEY, an email service. It also makes Fizzy [4] ⚠️ UNDATED.
- **Customers:** "small and mid-sized companies just like us" [5] ⚠️ UNDATED. It says it has earned the trust of "hundreds of thousands of companies worldwide" over 20 years [6] ⚠️ UNDATED.
- **Employees:** "60 people as we are now", said by the co-owner and CTO on 2024-09-18 [7] ⚠️ OLDER THAN 6 MONTHS. This is the best figure found because it comes from the company. Aggregators say more: about 175 in November 2026 [8] `ESTIMATE`, and 100-200 on 2026-12-21 [9] `ESTIMATE`. No current official figure found.
- **Revenue:** no disclosed figure found. `ESTIMATE` range: $6.6 million to $380 million, too wide to use.
  - LeadIQ: $100M-$250M, November 2026 [8]
  - SignalHire: $50M-$100M, 2026-12-21 [9]
  - Dealroom: $10M-$50M [10] ⚠️ UNDATED
  - ZoomInfo: $6.6 million, `PREVIEW ONLY` [11] ⚠️ UNDATED
  - PrivCo: $380 million for 2024, `PREVIEW ONLY` [12] ⚠️ OLDER THAN 6 MONTHS
  - With no disclosed figure, there is nothing to check these against.

## 2. Buying triggers
1. **Staff use of AI tools disclosed** (2026-10-03): 37signals told customers that staff use AI tools from Anthropic and OpenAI, and listed both as new subprocessors [13]. The privacy policy says staff use them for "writing software, helping customers, and investigating problems" [14]. This is the disclosure date; when staff started using them was not found, so this is a signal and doesn't earn the trigger point.
   - Stated reason: for the listing, "Our staff use AI tools from Anthropic and OpenAI, so both are on our subprocessor lists" (company notice, no named speaker) [13]. On the benefit of AI in development, the co-owner and CTO said it "allowed our design team to start developing much more of the implementation by themselves" (2026-07-01) [15].
   - Inference: the tools can handle customer data, and 37signals says "no DLP-style AI-ingestion control exists" [16]. DLP is data loss prevention. That may make visibility of AI tools worth discussing.
2. **not found**
3. **not found**

**Useful context, not counted as triggers** (neither is on the trigger list in `icp.md`):
- A set of internal security policies was adopted on 2026-08-31, including governance and access management [17].
- Valid bug reports through HackerOne have risen steadily since November 2025, according to a 2026-10-05 post [18]. These are product flaws, not email attacks, and the post doesn't say 37signals was breached.

## 3. Most likely buyers
37signals says it has no CISO title [17], so the usual first contact doesn't exist.

1. **Co-owner and Chief Technology Officer** (name found, kept private)
   - Evidence: named with this title on their own blog, which had posts up to 2026-10-24 [19]
   - Inference: probably approves technology spending. As a co-owner of a company that sells its own email service, they may be hard to persuade.
2. **SIP Coordinator** (name not found). SIP is the Security, Infrastructure and Performance team.
   - Evidence: the handbook says a tech lead on the SIP team holds this role [20] ⚠️ UNDATED. It is a handbook mention, not a job post or a named person.
   - Inference: closest match to a head of security operations, because SIP shares responsibility for access management and incident response [6] ⚠️ UNDATED.
3. **Lead Programmer, SIP** (name found, kept private)
   - Evidence: byline on a security engineering post dated 2026-10-05 [18]
   - Inference: a likely technical evaluator, though their published work is about application security, not email.

## 4. ICP fit: 0/5
| Criterion | Result | Evidence |
| --- | --- | --- |
| 1. Big enough | Not met | About 60 people in 2024 [7] ⚠️ OLDER THAN 6 MONTHS. The highest estimate opened is a range of 100-500 [10] ⚠️ UNDATED. Both are under 1,000. This lowers priority; it doesn't rule them out. |
| 2. Supported email platform | Not found | No evidence of Microsoft 365 or Google Workspace for staff email. The handbook points to HEY [1] ⚠️ UNDATED, and in 2020 the company was using the work version of HEY [2] ⚠️ OLDER THAN 6 MONTHS. |
| 3. Recent trigger | Not found | Staff AI tools were disclosed 2026-10-03 [13], but that is existing use, not a new launch. |
| 4. Security team in place | Not met | There is a SIP team [6] ⚠️ UNDATED, but "no DPO/CISO title" [17] and no open jobs [21] ⚠️ UNDATED. The criterion needs both a CISO or equivalent and a security operations role. |
| 5. Tool gap | Not found | No page opened names an email security tool, an email attack that got through, or an email, identity or AI security project. The lack of an AI data control [16] is a gap, not a project. |

**Disqualifiers:** one may apply, unconfirmed: "email runs only on their own servers, with no Microsoft 365 or Google Workspace". 37signals builds and operates HEY's infrastructure itself [6] ⚠️ UNDATED, so staff email on HEY would fit it. The cap of 2 wouldn't change a score of 0.
**Summary:** A low-priority account: small, no CISO, and probably on an email platform Abnormal doesn't list as supported.

**Platform check:** Abnormal confirms Microsoft 365 and Google Workspace [22]. Support for HEY: not found. Ask Abnormal before pitching.

## 5. Outreach
Both drafts are for the SIP Coordinator. Send them only if you decide the account is worth a qualifying question. AI Governance works through connected email, identity and OAuth signals [23], so it may not work if staff email is on HEY.

### Cold call opener
> **You:** Hi [first name], this is [name] with Abnormal AI. How are you?
>
> *(pause)*
>
> **You:** I'm calling about the AI tools your staff use at 37signals. In October, you told customers that includes Anthropic and OpenAI. Is keeping track of those part of your role?
>
> *(pause)*
>
> **You:** We find the AI tools employees use, approved or not. How do you check which ones can reach staff accounts today?

**If they ask "What's Abnormal?":** We're an email and account security company. I'm calling about the AI tools your staff use. Is keeping track of those part of your role?

Sources used: [13] [22] [23]

### First email
**Subject:** AI tools and staff accounts

Hi [first name],

In October, 37signals told customers that staff use AI tools from Anthropic and OpenAI. Is it getting harder to see which AI tools are connected to staff accounts? Abnormal AI discovers approved and unapproved AI tools through connected email, identity and OAuth signals. Does your staff email run on HEY, or on Google Workspace or Microsoft 365?

[Name]

Sources used: [13] [23]

## Gaps to check before calling
- **Staff email platform:** not confirmed. This decides whether the account is worth pursuing. The handbook implies HEY but doesn't say every mailbox is on it. The 2020 remark describes the period when HEY was being developed. Google appears on the subprocessor list only for "Push notifications to Android devices" [24], but that list covers Basecamp customer data, so it doesn't rule out Google Workspace for staff.
- **Email security tool:** not found.
- **Second and third triggers:** not found. No reported email fraud, phishing, breach, acquisition or security hire was found in the last six months.
- **Current headcount:** no official 2026 figure. A search preview of a third-party article also has the CTO saying "about 60 people" on another podcast; the article wouldn't open. `PREVIEW ONLY` [25] ⚠️ UNDATED
- **Revenue:** no disclosed figure. ZoomInfo refused access and PrivCo hides its figures behind a sign-up.
- **When staff started using AI tools:** not found.
- **SIP Coordinator's name, and who runs Operations:** not found from a reliable source.
- **Existing Abnormal customer?** No sign found. Abnormal's customer page doesn't name 37signals or Basecamp, but only 13 of its 81 stories were visible [26] ⚠️ UNDATED.

## Sources
[1] 37signals, Employee Handbook, Managing Work Devices, undated
https://basecamp.com/handbook/managing-work-devices
Quote: "It's fine to install our Basecamp and HEY apps on these devices to access work projects and email" (section: Mobile devices and Windows). This implies work email is read in HEY; it doesn't state it outright.

[2] 37signals, REWORK podcast, HEY for Work, 2020-12-08
https://37signals.com/podcast/hey-for-work
Quote: "for the rest of the company was the work version" (transcript, 00:02:40, a co-founder describing which version of HEY the company mainly used during development)

[3] 37signals, Basecamp homepage, undated
https://basecamp.com/
Quote: "The famously straightforward, easiest-to-use project management platform." (homepage; exact section not recorded)

[4] 37signals, HEY for work, undated
https://www.hey.com/work/
Quote: "designed, built, and backed by 37signals™, the people behind Basecamp™ and Fizzy™" (exact section not recorded)

[5] 37signals, The Fortune 5,000,000, undated
https://37signals.com/10

[6] 37signals, Security Overview (PDF), undated
https://37signals.com/policies/security/37signals%20Security%20Overview.pdf
Quote: "Our Operations team and our Security, Infrastructure and Performance (SIP) team are in charge of access/identity management, network connectivity, firewalls and log file management." (section: Dedicated teams)
Quote: "Build and operate the Basecamp and HEY infrastructure, including logs, monitoring and authentication" (section: Dedicated teams)
Quote: "the trust of over hundreds of thousands of companies worldwide" (section: Conclusion)

[7] 37signals, REWORK podcast, Everybody Works, 2024-09-18
https://37signals.com/podcast/everybody-works/
Quote: "whether you're 20 people or 40 people, 60 people as we are now, it's not that different." (transcript, 01:51)

[8] LeadIQ (data aggregator), 37signals, November 2026
https://leadiq.com/c/37signals/5a1d98af2300005c0087544e

[9] SignalHire (data aggregator), 37signals, updated 2026-12-21
https://www.signalhire.com/companies/basecamp

[10] Dealroom (data aggregator), 37signals, undated
https://dealroom.co/companies/37signals-2/

[11] ZoomInfo (data aggregator), 37signals, undated (PREVIEW ONLY)
https://www.zoominfo.com/c/37signals-llc/24434238

[12] PrivCo (data aggregator), 37signals LLC, 2024 estimate (PREVIEW ONLY)
https://www.privco.com/company/37signals-llc

[13] 37signals, privacy update: Trust Center, AI, FERPA, subprocessors, 2026-10-03
https://world.hey.com/37signals.privacy.updates/37signals-privacy-trust-center-ai-ferpa-subprocessors-204ba505
Quote: "Our staff use AI tools from Anthropic and OpenAI, so both are on our subprocessor lists." (section: Privacy Policy: AI)

[14] 37signals, Privacy policy, updated 2026-12-19
https://37signals.com/policies/privacy
Quote: "Our staff use AI assistant tools from providers such as Anthropic and OpenAI in their work, like writing software, helping customers, and investigating problems." (section: Artificial intelligence)

[15] 37signals, REWORK podcast, AI challenges in software development, 2026-07-01
https://37signals.com/podcast/ai-challenges-in-software/
Quote: "AI allowed our design team to start developing much more of the implementation by themselves as part of the design process" (transcript, 01:36)

[16] 37signals, HECVAT 4 security questionnaire (self-assessment), revised 2026-12-30
https://37signals.com/policies/security/hecvat/HECVAT_4.html
Quote: "no DLP-style AI-ingestion control exists." (question DPAI-07)

[17] 37signals, CAIQ v4.1 security questionnaire (self-assessment), revised 2026-11-18
https://37signals.com/policies/security/caiq/CAIQ_v4.1.html
Quote: "No named governance/risk officer (no DPO/CISO title)" (question GRC-06.1)

[18] 37signals developer blog, Hot Cell v1.0: Securing Active Storage in the age of AI, 2026-10-05
https://dev.37signals.com/hot-cell-1-0/
Quote: "This chart is 37signals' HackerOne data: valid reports received each month." (Part 1: You are not worried enough (probably))
Quote: "There has been a steady increase since models turned the corner back in November 2025." (Part 1: You are not worried enough (probably))

[19] Co-owner and CTO's blog, latest post seen 2026-10-24
Link kept private because the address contains a person's name.

[20] 37signals, Employee Handbook, Titles for Programmers, undated
https://basecamp.com/handbook/titles-for-programmers
Quote: "A tech lead on the SIP team also acts as SIP Coordinator." (section: Programming Management)

[21] 37signals, Jobs, undated, viewed 2026-12-31
https://37signals.com/jobs
Quote: "Sorry, we don't have any job openings right now." (exact section not recorded)

[22] Abnormal AI, Account Takeover Protection, undated
https://abnormal.ai/products/account-takeover-protection
Quote: "Connects via API to Microsoft 365 (including Microsoft Entra ID sign-in telemetry) and Google Workspace" (card: Native M365 & Google Workspace Integration)

[23] Abnormal AI, AI Governance, undated
https://abnormal.ai/products/ai-governance
Quote: "Discover approved and shadow AI through connected email, identity, and OAuth signals." (top of page)

[24] 37signals, Basecamp subprocessors, updated 2026-11-18
https://37signals.com/policies/privacy/basecamp-subprocessors
Quote: "Push notifications to Android devices" (entry: Google)
Quote: "AI assistant tools used by our staff" (entries: Anthropic and OpenAI)

[25] FourWeekMBA, article about the CTO's podcast interview, date not confirmed (PREVIEW ONLY)
Link kept private because the address contains a person's name.

[26] Abnormal AI, Customers, undated
https://abnormal.ai/customers
