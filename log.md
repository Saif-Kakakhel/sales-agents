# Run log

Add one row per brief. Check the source links before counting errors.

**Error types:** wrong fact, bad link, wrong date, missed flag, guessed, wrong score, weak outreach

| Date | Company | Agent time (min) | My review time (min) | Errors (number and type) | Fix made |
| --- | --- | --- | --- | --- | --- |
| 2026-12-31 | TELUS | Not measured | 1 to 2, estimated, plus a separate link check that wasn't timed | None in the 13 sources I checked: [5], [7], [10], [12], [14], [16], [19], [28] to [33] | Added how TELUS is connected to Check Point and Google |
| 2026-12-31 | Canadian Tire | Not measured | 1 to 2, estimated | None reported | Security chief confirmed |
| 2026-12-31 | Beanfield | Not measured | 1 to 2, estimated | None reported | Added the new cybersecurity law to the email |
| 2026-12-31 | Vancity | Not measured | 1 to 2, estimated | None reported | Score went from 1 to 2 after I opened a page Claude couldn't |

**My review time:** I didn't time each brief. My estimate on 2026-12-31 was a minute or two at most, including when I had to open LinkedIn. Agent time wasn't measured either.

# Feedback log

"First test brief" was written for a different seller before I switched the scenario to Abnormal AI. It isn't published here.

Problems I caught when reviewing briefs, and what was changed. Claude adds a row each time I flag something. "Tested" stays "Not yet" until a new brief shows the fix working.

| # | Date | Brief | What I caught | Why it mattered | Fix made | Where | Tested |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2026-12-24 | First test brief | Links opened invalid pages | Sources couldn't be checked quickly | Facts are numbered, and each full link sits alone on its own line | `SKILL.md`, `icp.md`, brief | Format checked; click test not yet |
| 2 | 2026-12-24 | First test brief | Revenue was just "not found" | Private companies still have useful estimates on sales data sites | Shows disclosed figures plus an estimated range, clearly labelled | `SKILL.md`, brief | Not yet |
| 3 | 2026-12-24 | First test brief | Sales tools like Apollo weren't used | Salespeople rely on them for company data | Skill offers Apollo and asks before spending credits | `SKILL.md`, `README.md` | Not yet |
| 4 | 2026-12-24 | First test brief | The engineering and operations merger had only an inference, no search for leadership's reasons | Their own words are stronger than a guess | Skill searches press releases, interviews, podcasts and posts for a stated reason | `SKILL.md`, brief | Not yet |
| 5 | 2026-12-24 | First test brief | An analyst job post read like evidence of a director-level vacancy | Could point me at the wrong person | Brief says it was an analyst post that mentions a director; skill must state the type of evidence | `SKILL.md`, brief | Not yet |
| 6 | 2026-12-24 | First test brief | The 2,000-employee limit was wrong | The first seller I tested sells to mid-market and enterprise | Removed the upper limit | `icp.md`, brief | Not yet |
| 7 | 2026-12-24 | First test brief | A strong fit scored only 2 out of 5 | Multiple product lines and funding signal a good fit | Rescored 5 out of 5; possible customer status is now reported separately | `icp.md`, `SKILL.md`, brief | Not yet |
| 8 | 2026-12-24 | First test brief | The ICP wasn't checked against the seller's real customers | Featured customers show who actually buys | Added featured customers by industry and size; only ten had a stated size | `icp.md` | Not applicable |
| 9 | 2026-12-31 | CIBC | The Microsoft 365 and Google Workspace claim was cited, but I couldn't find it on the page | A link alone means searching the whole page to check one fact | Product, platform and tool facts now have an exact quote and its section on the page | `SKILL.md`, `icp.md`, brief | Not yet |
| 10 | 2026-12-31 | CIBC | Abnormal's customers were described only by broad industry, and big names such as Lowe's, Chipotle and Marriott were missing | "Financial services" could mean a fintech, an investment bank or a retail bank | Says what each customer sells and to whom; added the large homepage customers and two more customer stories | `SKILL.md`, `icp.md`, brief | Not yet |
| 11 | 2026-12-31 | CIBC | Naming Microsoft 365 and Google Workspace doesn't prove they are the only platforms supported | Could wrongly rule a prospect in or out | Checked integrations, blog and third-party pages; each email setup is now labelled by who confirms it | `SKILL.md`, `icp.md`, brief | Not yet |
| 12 | 2026-12-31 | Both | Briefs named specific executives | The project will be public, next to sales scripts and guesses about those people | Briefs use job titles; names and links containing them go in a private folder that Git ignores | `SKILL.md`, `README.md`, `.gitignore`, both briefs | Not yet |
| 13 | 2026-12-31 | 37signals (before the brief) | The 250-employee cutoff had no source | It would have ruled out companies Abnormal really sells to; one customer has about 220 mailboxes | Removed the cutoff; size is now a priority signal, and the segment line uses Abnormal's own 3,000-mailbox split | `icp.md` | Not yet |
| 14 | 2026-12-31 | Five new briefs | Found by Claude, not me: the same kind of evidence was scored differently in different briefs | Scores couldn't be compared | Added rules for judging evidence, allowed a score of 0, and rescored. Vancity went from 2 to 1 and 37signals from 1 to 0 | `icp.md`, `SKILL.md`, briefs | Not yet |
| 15 | 2026-12-31 | Vancity | I could open a "preview only" link that Claude couldn't, and it held useful evidence | Good facts were being lost, and scores came out too low | Wrote a guide to what Claude can't open; briefs now list links for me to check, and what I confirm counts. Vancity went from 1 to 2 | `web-limits.md`, `SKILL.md`, `icp.md`, brief | Not yet |
| 16 | 2026-12-31 | 37signals | A full brief was written for a company that probably can't use the product | Wasted research time | Checks disqualifiers first, shows the evidence and link, and asks me to decide | `SKILL.md`, `disqualified.md` | Yes, Zoho, 2026-12-31: stopped before the full research and asked me |
| 17 | 2026-12-31 | TELUS | The brief didn't explain how TELUS is connected to vendors it sells or partners with | It changes the pitch and the likely objections | Checks each business unit and partner, and separates "sells it" from "uses it" | `SKILL.md`, brief | Not yet |
| 18 | 2026-12-31 | 37signals | Asked whether Abnormal itself confirms that Microsoft and Google are required | A deal-breaker needs better proof than outside websites | Found Abnormal's own fact page, which lists only those two | `icp.md` | Not applicable |
| 19 | 2026-12-31 | All | Disqualifiers were written only for Abnormal | Other salespeople need their own deal-breakers | Disqualifiers are now a table anyone can edit, with a blank template and an example | `icp.md`, `icp-template.md`, `SKILL.md`, `README.md` | Not yet |
| 20 | 2026-12-31 | Beanfield | The email didn't use the new cybersecurity law | Regulated companies have to be careful with security whatever their size | Added one short, neutral mention, with no fines, and a rule for regulated industries | `SKILL.md`, brief | Not yet |
| 21 | 2026-12-31 | TELUS | The brief didn't say why TELUS would need Abnormal when it already has security tools | It's the first objection a buyer would raise | Compares each tool with the product, admits where the case is weak, and suggests a first question | `SKILL.md`, `icp.md`, brief | Not yet |
| 22 | 2026-12-31 | All | The call openers were monologues: about 70 words before the prospect could speak | A prospect needs to know within seconds that the call is relevant, and a good opener gets them talking | Openers are now three short turns with pauses, relevance comes straight after the hello, and each team can set its own intro | `SKILL.md`, `icp.md`, `icp-template.md`, `README.md`, all briefs | Not yet |

**Worked well, keep doing:** using Bloomberg as a source; finding FP&A job posts for the target buyers; quoting a security leader's own words on AI and identity (TELUS); spotting new cybersecurity law that affects regulated industries (TELUS and Beanfield).
