# Ideal customer profile (ICP)

**Practice scenario (I don't work for Abnormal AI):** I'm an AE at Abnormal AI selling email, identity and AI security to security teams at mid-size and large organizations.

Product facts are sourced and were checked on 2026-12-31. Numbers in [brackets] match the source list at the end. Everything marked **Assumption** is a starting point, not Abnormal policy.

## What I sell
Each claim is followed by Abnormal's own words and where to find them on the page. Use Ctrl+F with a few words of the quote.

- **Inbound Email Security** learns the normal behaviour of each employee and vendor, then flags messages that don't fit. [2]
  - Quote: "Powered by Attune 1.0, it builds a behavioral baseline for every employee and vendor, then catches anything that deviates." (top of page)
  - Quote: "BEC, vendor fraud, and social engineering arrive with no malicious payload and no authentication failures" (section: The Challenge). BEC is business email compromise.
- **Account Takeover Protection** finds compromised accounts and locks the attacker out. [3]
  - Quote: "Automatically remediates a confirmed compromise by signing out all open sessions, blocking access, and forcing a password reset" (card: Real-Time Disarming)
  - For Google Workspace, released 2026-12-18: "New models score each sign-in on how unusual it is for that user and how risky the network or device is." (body of the announcement) [24]
- **AI Governance** finds the AI tools employees use, approved or not. [4]
  - Quote: "Discover approved and shadow AI through connected email, identity, and OAuth signals." (top of page)
- **Customer base:** [1]
  - Quote: "Trusted by 5,000 Organizations, Including 30% of the Fortune 500" (top of page)

### Which email platforms it runs on
**Microsoft 365 and Google Workspace.** The clearest statement is on the Account Takeover page, not the Inbound Email Security page.

- **Account Takeover Protection:** [3]
  - Quote: "Connects via API to Microsoft 365 (including Microsoft Entra ID sign-in telemetry) and Google Workspace" (card: Native M365 & Google Workspace Integration)
- **Inbound Email Security:** [2]
  - Quote: "Search across Microsoft 365 and Google Workspace simultaneously" (section: Built for the Modern Security Team, card: Search & Respond)
  - Quote: "Abnormal + Microsoft/Google is the complete stack." (section: Native Email Handles the Known. We Handle the Unknown.)
  - Quote: "Deploy in 60 seconds via API. No MX changes." (bottom of page)
- **Homepage:** lists Microsoft 365 and Google Workspace under Data Integrations, Cloud Office. Okta, Entra and Ping Identity are listed under Identity. [1]

**What about other email platforms?** Treat these two as confirmed and anything else as "ask Abnormal first".

| Email setup | Supported? | Evidence |
| --- | --- | --- |
| Microsoft 365 or Google Workspace | Yes | Abnormal's own pages, quoted above |
| Hybrid: Microsoft 365 plus some mailboxes on the company's own Exchange servers | Cloud mailboxes yes. For the others, Abnormal announced pre-delivery protection as coming; I didn't find whether it has launched. | Abnormal, 2026-07-02: "In the coming months, Abnormal will extend pre-delivery protection coverage to on-premises mailboxes within Microsoft 365 hybrid deployments" (section: What's Next) [15] |
| Only the company's own Exchange servers, or another email provider | Probably not | Not on Abnormal's own list [23]. Only third parties say outright that it won't work. MailRoute, a competitor: "It requires Microsoft 365 or Google Workspace" [16]. CaptainDNS: "No Exchange on-premises support." [17] |

**How sure is this?** Abnormal's own fact page gives the full list as "Email environments: Microsoft 365 and Google Workspace." [23]. Its AWS listing, platform pages and guides name the same two. I found no Abnormal page saying in so many words that other platforms don't work, and I couldn't read its product FAQ answers. Treat it as a real requirement, and ask Abnormal about any unusual setup.

**The two aren't equal.** "Feature coverage is deepest on Microsoft 365; several capabilities are Microsoft 365 only." [23] For a Google Workspace company such as TELUS, check each feature before pitching it.

### What else it connects to
These connections add data or actions. They don't replace the need for a supported email platform.

- **From the platform overview, section Data Integrations:** [18]
  - Identity: Auth0, Okta, Ping Identity
  - Cloud infrastructure: Azure, GCP, AWS, Oracle
  - Business apps: Workday, Salesforce, ServiceNow
  - AI platforms: Claude, OpenAI, Copilot
  - Agent platforms: Vertex AI, Bedrock, Copilot
  - Security operations: Splunk, Cortex XSOAR, QRadar
- **Also on the integrations page:** Microsoft Sentinel, Rapid7 InsightConnect, Revelstoke, Torq, Hunters, Google Chronicle and CrowdStrike Falcon Identity Protection [19]

The pages don't say how deep each connection goes.

These are the only product claims to use in outreach. Don't add ROI figures, prices, detection rates or customer results without a source.

## Who already buys Abnormal

### Customer stories with details
Mailboxes are not the same as employees.

| Customer | What kind of company it is | Protected mailboxes | Email setup before Abnormal |
| --- | --- | --- | --- |
| Unnamed Global 500 financial company, headquartered in Canada [9] | Insurance, investment, financial advice and asset management, with customers in Canada, the US, Asia and Europe | More than 34,000 | A secure email gateway, plus IronPort and FireEye. Abnormal was added on top. Email platform not stated. |
| Ingersoll Rand [8] | Industrial equipment maker: air compressors, power tools, pumps and material handling equipment, sold to other manufacturers | 32,000+ | Microsoft 365 and a gateway, which Abnormal replaced |
| Valvoline [7] | Vehicle maintenance chain: 1,900+ Instant Oil Change locations in North America. It sold its products division. | 9,100+ | Microsoft 365, a gateway and an API-based tool. The gateway was removed. |
| Rate [6] | US mortgage lender that also describes itself as a fintech | 7,800+ | Microsoft 365 and a gateway, which Abnormal replaced |
| Choice Hotels [10] | Hotel franchisor: 7,100 hotels, from economy to upscale, run by franchisees | 3,650+ | Microsoft 365 and two gateways. It plans to remove at least one. |
| Uzabase [22] | Japanese business information company: runs the Speeda research platform and the NewsPicks business news site | 2,000 | Google Workspace with its built-in spam filter |
| ClearBank [5] | UK clearing bank: sells payments infrastructure and banking as a service to retail banks, fintechs and other institutions, not to consumers | 1,200+ | Microsoft 365 with Microsoft Defender. Abnormal was added on top. |
| Inhance Technologies [20] | Houston company that treats plastics to improve how they perform, with 14 facilities | 220+ | An API-based email security tool, which Abnormal replaced. Email platform not stated. |

Don't guess the name of the unnamed company on a call. The story is undated.

### Large customers shown by logo
Abnormal's homepage shows these under "Trusted by" [1]. It doesn't say which products they use, how many mailboxes they have or what they replaced.

| Customer | What kind of company it is |
| --- | --- |
| Lowe's | US home improvement retailer: more than 1,750 stores and about 300,000 employees [11] |
| Marriott | Hotel company that manages, franchises and licenses more than 10,200 properties in 148 countries and territories [12] |
| Chipotle | Fast-casual restaurant chain: over 4,200 restaurants, nearly all company-owned. PREVIEW ONLY [13] |
| Liberty Mutual | Property and casualty insurer: more than 40,000 employees in 27 countries. PREVIEW ONLY [14] |

`PREVIEW ONLY` means the company's page wouldn't open, so the description comes from a search result. Some of the other logos shown: CVS Health, Hasbro, Hitachi Energy, Unilever, Nestlé, Bristol Myers Squibb, Xerox and the University of Texas at Austin.

### What this suggests
- No retail or commercial bank like CIBC appears in this list. The closest matches are the Canadian financial company, on size and country, and ClearBank, as a bank.
- Of the eight detailed stories, five name Microsoft 365 and one names Google Workspace. Three removed a gateway.
- Customers listed here range from about 220 mailboxes to more than 34,000. Large, well-known companies are front and center on the website, and few small ones appear.
- Inference: that shows who Abnormal likes to showcase, not who it will sell to. Companies prefer to feature names people recognise. Use it to spot preferences, not to exclude anyone.
- These are companies Abnormal chose to feature, so don't set size limits by industry from them.

## Fit score
One point per criterion met, from 0 to 5. "Not found" earns no point, so list it as a gap: a low score can mean missing information, not a bad fit. When it does, say what the score would become if the gaps are confirmed.

All five criteria are **Assumptions**.

**Size is a priority signal, not a cutoff.** I found no minimum size published by Abnormal. I found one small customer that isn't also an Abnormal partner: Inhance Technologies, with "220+" protected mailboxes [20]. The 1,000-employee line in criterion 1 is my own choice for what to prioritise. A smaller company loses that point but is never ruled out for its size. **Assumption:** Abnormal probably has separate sales teams for small, mid-market and enterprise accounts, so a small company may simply belong to another team.

**AI agents are a signal, not a requirement.** A recent rollout counts as a trigger. Not using AI agents never lowers the score.

| # | Criterion | Met when |
| --- | --- | --- |
| 1 | Big enough | At least 1,000 employees. **No upper limit.** |
| 2 | Supported email platform | Evidence that they use Microsoft 365 (Office 365) or Google Workspace |
| 3 | Recent trigger | At least one trigger from the list below in the last 6 months |
| 4 | Security team in place | Evidence of a CISO or equivalent and at least one security operations role, filled or advertised |
| 5 | Tool gap | Evidence of a secure email gateway or built-in filtering only, of email attacks getting through, or of an email, identity or AI security project |

| Score | Meaning |
| --- | --- |
| 5 | Excellent fit: prioritise now |
| 4 | Strong fit: reach out this week |
| 3 | Possible fit: fill the gaps first |
| 2 | Weak fit: low priority |
| 0 or 1 | Poor fit, or too little information |

### How to judge the evidence
These rules keep scores comparable between companies.

1. **Opened pages only.** A `PREVIEW ONLY` fact never earns a point, unless a person opens the page and confirms it.
2. **One fact, one point.** The same job post or event can't meet two criteria.
3. **Email platform (criterion 2):** a named Microsoft 365 or Google Workspace product counts, including Microsoft 365 Copilot or SharePoint Online. "Microsoft Copilot" alone doesn't, because it can be used without Microsoft 365. Say if mailboxes aren't mentioned.
4. **Recent trigger (criterion 3):** something new must have happened in the last 6 months, such as a launch, pilot, hire, sale or incident. Existing AI use, or a rollout that began earlier, is a useful signal to mention but earns no point.
5. **Security team (criterion 4):** the leader can have any title, as long as they head security. Closed or undated job posts count as evidence that a role exists, and must be flagged.
6. **Tool gap (criterion 5):** the project must belong to the company itself, not a subsidiary, and be more than an evaluation or a general comment.

**Segment label (doesn't affect the score):** under 3,000 mailboxes is mid-market; above that is enterprise. An Abnormal job post describes "Mid Market accounts (<3k mailbox organizations)" [21] ⚠️ OLDER THAN 6 MONTHS. Mailbox counts are rarely public, so use employee count as a stand-in and say so.

## Account status
Report this separately from the score. An existing customer can be an excellent fit and still be the wrong company to cold call.
- **New prospect:** no sign that they use Abnormal
- **Possible customer:** some evidence, such as a job post naming Abnormal. Check the CRM before any contact.
- **Confirmed customer:** named by Abnormal or by the company. Pass triggers to the account owner.

## Disqualifiers
Claude checks these before doing any deeper research. Add, change or remove rows to suit what you sell.

- **Deal-breaker:** the company can't buy or use the product. Claude stops, shows you the evidence and asks whether to disqualify.
- **Warning:** a sale is unlikely right now. Claude carries on, caps the score at 2 and says why.

| # | Rule | Type | Where to look | What counts as proof | Basis |
| --- | --- | --- | --- | --- | --- |
| 1 | Staff email runs only on something other than Microsoft 365 or Google Workspace | Deal-breaker | IT job posts, staff handbook, vendor customer stories | A page naming the platform used for staff email | Abnormal's fact page [23] |
| 2 | Insolvent or winding down | Deal-breaker | News, court or company notices | A company, court or major news report | Assumption |
| 3 | Rolled out a competing email security tool in the last 12 months, such as Proofpoint, Mimecast, Check Point or Sublime Security | Warning | Vendor customer stories, press releases, security job posts | A dated page saying the company itself uses it, not just sells it | Assumption |

## Buying triggers (Assumptions)
- email fraud, phishing, account takeover or data breach that they or a credible source reported
- new CISO, CSO, CIO or head of security operations, or a change in who security reports to
- launch, pilot or build of AI assistants or AI agents for employees
- move to Microsoft 365 or Google Workspace, or a security tool consolidation project
- hiring for security operations, email security, identity, insider risk, or AI and data security roles
- acquisition, merger or divestiture
- new cybersecurity regulation or an audit finding. A law that is still being phased in is worth raising even if it passed more than 6 months ago, but it only earns the trigger point if something new happened in the last 6 months.

## Typical buyers (Assumptions)
| Title | Usual role | Cares about |
| --- | --- | --- |
| CISO or CSO | Signs off the budget | Lower risk of fraud and breaches, board confidence |
| Head or Director of Security Operations | Champion, runs the evaluation | Fewer missed attacks, less manual email triage |
| Email, messaging or identity security lead | Technical evaluator | Integration, false positives, access controls |

Choose the three that best suit the company. For example, consider the CIO if security reports to them, or a fraud leader if the trigger is payment fraud.

## How I open a call
Every sales team has its own intro, so change this to match yours. Claude uses it word for word, then moves straight to why the call is relevant.

> Hi [first name], this is [name] with Abnormal AI. How are you?

## Sources
[1] Abnormal AI, homepage
https://abnormal.ai

[2] Abnormal AI, Inbound Email Security
https://abnormal.ai/products/inbound-email-security

[3] Abnormal AI, Account Takeover Protection
https://abnormal.ai/products/account-takeover-protection

[4] Abnormal AI, AI Governance
https://abnormal.ai/products/ai-governance

[5] Abnormal AI, ClearBank customer story
https://abnormal.ai/customers/stories/clearbank

[6] Abnormal AI, Rate customer story
https://abnormal.ai/customers/stories/rate

[7] Abnormal AI, Valvoline customer story
https://abnormal.ai/customers/stories/valvoline

[8] Abnormal AI, Ingersoll Rand customer story
https://abnormal.ai/customers/stories/ingersoll-rand

[9] Abnormal AI, Global 500 financial organization customer story
https://abnormal.ai/customers/stories/global-500-financial-organization

[10] Abnormal AI, Choice Hotels customer story
https://abnormal.ai/customers/stories/choice-hotels

[11] Lowe's, Who we are
https://corporate.lowes.com/who-we-are

[12] Marriott, third quarter 2026 results, 2026-11-02
https://finviz.com/news/413000/marriott-international-reports-third-quarter-2026-results

[13] Chipotle, third quarter 2026 results, 2026-10-28 (PREVIEW ONLY)
https://ir.chipotle.com/2026-10-28-CHIPOTLE-ANNOUNCES-THIRD-QUARTER-2026-RESULTS

[14] Liberty Mutual, Q1 2026 fact sheet (PREVIEW ONLY)
https://www.libertymutualgroup.com/documents/q1-2026-fact-sheet.pdf

[15] Abnormal AI, auto-forwarding mail protection, 2026-07-02
https://abnormal.ai/blog/auto-forwarding-mail-protection-for-microsoft-365-and-google-workspace

[16] MailRoute (competitor), comparison with Abnormal, 2026-09-10
https://mailroute.net/compare/mailroute-vs-abnormal-security

[17] CaptainDNS (third party), guide to Abnormal, 2026-04-13
https://www.captaindns.com/en/blog/abnormal-secure-email-gateway

[18] Abnormal AI, platform overview
https://abnormal.ai/platform/overview

[19] Abnormal AI, integrations
https://abnormal.ai/platform/technology-integrations

[20] Abnormal AI, Inhance Technologies customer story
https://abnormal.ai/customers/stories/inhance-technologies

[21] Menlo Ventures job board, Abnormal AI Mid Market Account Executive (closed), posted more than 6 months ago
https://jobs.menlovc.com/companies/abnormal-ai-2/jobs/79821058-mid-market-account-executive-boston

[22] Abnormal AI, Uzabase customer story
https://abnormal.ai/customers/stories/uzabase

[23] Abnormal AI, fact page for AI tools (llms.txt), undated
https://abnormal.ai/llms.txt
Quote: "Email environments: Microsoft 365 and Google Workspace." (list at the top of the page, under the title "Abnormal AI")
Quote: "Feature coverage is deepest on Microsoft 365; several capabilities are Microsoft 365 only." (same bullet point)

[24] Abnormal AI, New Google Workspace Detection Models for Identity Security, 2026-12-18
https://abnormal.ai/platform/whats-new/new-google-workspace-detection-models-for-identity-security
