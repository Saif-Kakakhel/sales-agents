# CIBC: sales brief

Researched: 2026-12-31 | Facts dated before 2026-06-30 are flagged | Numbers in [brackets] match the Sources list at the end

**Account status:** New prospect (no sign of Abnormal found; check your CRM) | **ICP fit:** 4/5 | **Segment:** Enterprise

> **Check who runs security before you call.** The previous Chief Security Officer has left CIBC [1], but some profile sites are out of date.

## 1. What they sell and to whom
- **Sells:** bank accounts, credit cards, mortgages, loans, investments and insurance, plus business banking, commercial banking and wealth management [2] ⚠️ UNDATED
- **Customers:** 15 million personal, business, public sector and institutional clients [3]
- **Employees:** 51,215 full-time equivalent at 2026-10-31 [4]
- **Revenue:** C$32,955 million for the year to 2026-10-31, up from C$29,133 million [4]

## 2. Buying triggers
1. **AI agents for employees** (2026-07-31): CIBC announced CAI 2.0, a workspace where users connect their data and tools and assign work to AI agents. It was in pilot at the time. The earlier CAI tool had reached more than 50,000 employees [3].
   - Stated reason: "By embedding agentic AI into the way we work, we are making it easier for our teams across the enterprise", the Chief Data & Artificial Intelligence Officer [3]
   - Inference: agents with access to data and tools give security more accounts and permissions to watch.
2. **Security chief left** (reported 2026-11-17; exact departure date not found): CIBC's former Executive Vice-President and Chief Security Officer joined Netcraft as a strategic advisor [1]. Before that, the Chief Technology and Information Officer took on responsibility for the Chief Security Office on 2026-05-28 [5] ⚠️ OLDER THAN 6 MONTHS.
   - Stated reason: not found for the departure or for the reporting change.
   - Inference: a change at the top of security can reopen decisions about tools and suppliers.
3. **Hiring for internal fraud monitoring** (posted 2026-11-16): CIBC advertised a Sr. Analyst, Corporate Security - Risk Reporting & Analytics, asking for "experience with internal fraud monitoring technologies (i.e. DTEX, Microsoft UEBA, Proofpoint)" [6]. The date comes from a job aggregator.
   - Stated reason: not found. I didn't search for this one.
   - Inference: CIBC is investing in spotting unusual user behaviour, which is close to what Abnormal does.

**Also worth knowing: a new cybersecurity law covers banking** (June 2026) ⚠️ OLDER THAN 6 MONTHS. Bill C-8 lists "Banking systems" as a vital service. It allows penalties of up to $15,000,000 per violation for an organization, and each day counts separately. The duties start on dates still to be set [17].
- Inference: CIBC is likely to be covered as a large bank, but I didn't find confirmation. Don't claim that Abnormal makes a company compliant.

## 3. Most likely buyers
1. **Chief Information Security Officer** (name found, kept private)
   - Evidence: interviewed as Executive Vice-President and CISO in an article dated 2026-11-09 [7]. The article is sponsored by CIBC Innovation Banking. Still in the role: confirmed by the user on LinkedIn, 2026-12-31.
   - Inference: the most likely person to own the security budget. The CISO says of growing threats that "AI is supercharging those" [7].
   - Useful before a call: the CISO wants "design and development partners", and says a tool that is hard to integrate "doesn't matter if it's two percent better than the other solution" [7].
2. **Chief Technology and Information Officer** (name found, kept private)
   - Evidence: given responsibility for the Chief Security Office on 2026-05-28 [5] ⚠️ OLDER THAN 6 MONTHS
   - Inference: probably the executive sponsor for a large security purchase, not the first call.
3. **Senior Manager, Information Security - Cyber Operations** (name not found)
   - Evidence: a job post for this exact title at CIBC Bank USA in Chicago, listed as about three weeks old [8] ⚠️ UNDATED. The role covers cyber operations governance and reviewing AI-related initiatives.
   - Inference: closest to daily operations, but the role is US only and may still be vacant.

## 4. ICP fit: 4/5
| Criterion | Result | Evidence |
| --- | --- | --- |
| 1. Big enough | Met | 51,215 full-time equivalent employees [4] |
| 2. Supported email platform | Met | Abnormal connects to Microsoft 365 and Google Workspace [11]. A CIBC job post of 2026-07-15 covers "Microsoft 365 collaboration services", including SharePoint Online and Teams [16]. It doesn't mention mailboxes. A 2021 announcement also refers to Office 365 [9] ⚠️ OLDER THAN 6 MONTHS. |
| 3. Recent trigger | Met | CAI 2.0 pilot, 2026-07-31 [3] |
| 4. Security team in place | Met | CISO named [7], and a cyber operations role advertised [8] ⚠️ UNDATED |
| 5. Tool gap | Not found | No page I opened names CIBC's email security tool. Proofpoint is named only for internal fraud monitoring [6], which doesn't show that it filters CIBC's email. |

**Disqualifiers:** none found
**Summary:** A strong fit on size, triggers and security team, but which email security tool CIBC uses is unknown.

**Closest Abnormal customer:** an unnamed Global 500 company headquartered in Canada that sells insurance, investments, financial advice and asset management. Abnormal protects more than 34,000 of its inboxes and was added on top of its existing email gateway [14] ⚠️ UNDATED. It isn't described as a bank, and you shouldn't guess its name on a call.

## 5. Outreach
Both drafts are for the Chief Information Security Officer.

### Cold call opener
> **You:** Hi [first name], this is [name] with Abnormal AI. How are you?
>
> *(pause)*
>
> **You:** I'm calling about the AI agent workspace CIBC announced in July. We already protect email for a large Canadian insurance and asset management company. Does the security side of that workspace fall under your team?
>
> *(pause)*
>
> **You:** We find the AI tools employees are using, approved or not. How are you keeping track of which ones can reach company email today?

**If they ask "What's Abnormal?":** We're an email and account security company. I'm calling about the AI agent workspace CIBC announced in July. Does the security side of that fall under your team?

Sources used: [3] [10] [11] [12] [14]

### First email
**Subject:** AI agents and account access

Hi [first name],

In July, CIBC announced a pilot of a workspace where employees can connect their data and hand tasks to AI agents. Is it getting harder to see which AI tools have access to company accounts? Abnormal AI discovers approved and unapproved AI tools through connected email, identity and OAuth signals. Who on your team would be the right person to ask about this?

[Name]

Sources used: [3] [12]

## Gaps to check before calling
- **Current email security tool:** not found. This is the most important question for a first call.
- **Current email platform:** CIBC uses Microsoft 365 [16], but nothing I opened says its mailboxes are there. Ask whether every mailbox is in Microsoft 365 or some are still on CIBC's own servers. Abnormal said on 2026-07-02 that protection for those was coming "in the coming months" [15]; I didn't find whether it has launched.
- **New Chief Security Officer:** not found. It isn't clear whether the role still exists or whether the CISO has taken on part of it.
- **When and why the last one left:** not found. They were still introduced as CIBC's security chief in a podcast dated 2026-06-10 [13] ⚠️ OLDER THAN 6 MONTHS, although that page's header now says "Former".
- **CAI 2.0 status:** I didn't find whether it is still in pilot. A search result says Bloomberg reported about 250 testers; I didn't open that report, so check it before quoting.
- **Open jobs:** the two current posts come from job aggregators. Check CIBC's careers site.
- **Phishing workload:** a search preview mentioned a CIBC security role analysing phishing emails, but I couldn't open the listing.

## Sources
[1] Netcraft, strategic advisor announcement, 2026-11-17
Link kept private because the address contains a person's name.

[2] CIBC, Corporate profile, undated
https://www.cibc.com/en/about-cibc/corporate-profile.html

[3] CIBC, agentic AI workspace announcement, 2026-07-31
https://cibc.mediaroom.com/2026-07-31-CIBC-introduces-the-first-enterprise-wide-agentic-AI-workspace-in-Canadian-banking

[4] CIBC, fourth quarter and fiscal 2026 results, 2026-12-03
https://cibc.mediaroom.com/2026-12-03-CIBC-announces-fourth-quarter-and-fiscal-2026-results

[5] CIBC, Senior Executive Leadership Changes, 2026-05-28
https://cibc.mediaroom.com/2026-05-28-CIBC-announces-Senior-Executive-Leadership-Changes

[6] Zapply (job aggregator), Sr. Analyst, Corporate Security - Risk Reporting & Analytics, 2026-11-16
https://zapply.jobs/jobs/1a07bfaf-e602-4fa2-a1e5-1a4850555916/
Quote: "Experience with internal fraud monitoring technologies (i.e. DTEX, Microsoft UEBA, Proofpoint)" (job requirements)

[7] BetaKit, CIBC's security chief on how AI is changing cybersecurity (sponsored), 2026-11-09
https://betakit.com/cibcs-security-chief-on-how-ai-is-changing-cybersecurity/

[8] Dreamwork (job aggregator), Senior Manager, Information Security - Cyber Operations, undated, listed as 3 weeks old
https://www.dreamworkhq.com/job/afea50cd-4e90-4e90-ba8d-a33795187e4e

[9] Microsoft, CIBC strategic relationship, 2021-07-08
https://news.microsoft.com/en-ca/2021/07/08/cibc-and-microsoft-announce-strategic-relationship-to-accelerate-the-banks-transformation-and-cloud-first-approach/
Quote: "enabling CIBC's workforce with Office 365" (body of the announcement, describing earlier work together)

[10] Abnormal AI, Inbound Email Security, undated
https://abnormal.ai/products/inbound-email-security
Quote: "Powered by Attune 1.0, it builds a behavioral baseline for every employee and vendor, then catches anything that deviates." (top of page)
Quote: "Search across Microsoft 365 and Google Workspace simultaneously" (section: Built for the Modern Security Team, card: Search & Respond)

[11] Abnormal AI, Account Takeover Protection, undated
https://abnormal.ai/products/account-takeover-protection
Quote: "Connects via API to Microsoft 365 (including Microsoft Entra ID sign-in telemetry) and Google Workspace" (card: Native M365 & Google Workspace Integration)

[12] Abnormal AI, AI Governance, undated
https://abnormal.ai/products/ai-governance
Quote: "Discover approved and shadow AI through connected email, identity, and OAuth signals." (top of page)

[13] Enterprise AI Defenders podcast, episode 40, 2026-06-10
Link kept private because the address contains a person's name.

[14] Abnormal AI, Global 500 financial organization customer story, undated
https://abnormal.ai/customers/stories/global-500-financial-organization
Quote: "insurance, investment, financial advisory, and asset management services" (company description)
Quote: "more than 34,000 inboxes worldwide" (customer story)

[15] Abnormal AI, auto-forwarding mail protection, 2026-07-02
https://abnormal.ai/blog/auto-forwarding-mail-protection-for-microsoft-365-and-google-workspace
Quote: "In the coming months, Abnormal will extend pre-delivery protection coverage to on-premises mailboxes within Microsoft 365 hybrid deployments" (section: What's Next)

[16] Jobs.ca, Collaboration Technical Specialist-2 at CIBC, 2026-07-15, expired 2026-07-22
https://www.jobs.ca/cibc/jobs/collaboration-technical-specialist-2-ontario-f8ef3e8adc18
Quote: "for Microsoft 365 collaboration services" (section: What you'll be doing)
Quote: "administration and operational support for SharePoint Online, Microsoft Teams, OneDrive for Business" (section: How you'll succeed)

[17] Parliament of Canada, Bill C-8 as passed, June 2026
https://www.parl.ca/DocumentViewer/en/45-1/bill/C-8/royal-assent
Quote: "Banking systems" (Schedule 1, Vital Services and Vital Systems)
Quote: "$15,000,000 in any other case" (Critical Cyber Systems Protection Act, section 91, maximum penalty other than for an individual)
