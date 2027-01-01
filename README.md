# Sales agents: account research and call prep

**An AI agent that helps a salesperson decide which accounts deserve their time, then prepares them for the first call.**

I'm a salesperson, not a software engineer. I built this by directing Claude Code: I defined the sales problem, set the rules, reviewed the output and had it fixed when it was wrong. Claude wrote the files. The aim is to spend less time on manual research and more time on the accounts most likely to become pipeline.

> **This is a personal practice project.** I don't work for Abnormal AI. Neither Abnormal AI nor the companies researched here were involved in it or endorse it. The seller role is a scenario. Briefs use public web pages, may contain mistakes, and leave out people's names.

## The problem
Before a first call, a rep needs to know:
- Can this company use what I sell?
- Why would they care now?
- Who should I call, and what should I say?

Finding out takes time, and some of it goes to companies that could never buy. AI can speed this up, but it can also sound sure of itself when it's wrong.

## What it does
Type `/brief` and a company name. The agent:
1. **Checks for deal-breakers first.** If it finds one, it stops, shows the evidence and link, and asks me to decide.
2. **Researches the company:** what it sells, recent buying triggers, likely buyers, and links to competitors or partners.
3. **Scores the fit from 0 to 5** using rules I can edit.
4. **Answers "why would they need us if they already have tools?"** It compares the tools it finds with the product, and says where the case is weak.
5. **Drafts a call opener and a 4-sentence email.** The opener is a short back-and-forth that uses your team's own intro and gets to why the call is relevant within seconds.
6. **Shows its sources.** Facts are numbered and linked. Old or undated information is flagged, and missing information says "not found".

## What happened when I used it
The scenario: I'm an account executive selling Abnormal AI's email security.

| Company | Result | Main reason |
| --- | --- | --- |
| [CIBC](briefs/cibc.md) | 4/5 | Strong fit |
| [TELUS](briefs/telus.md) | 4/5 | Strong fit, but it also sells a competing product |
| [Canadian Tire](briefs/canadian-tire.md) | 4/5 | Strong fit, but its email security tool is unknown |
| [Beanfield](briefs/beanfield.md) | 3/5 | Smaller, but has a security team and a timely AI project |
| [Vancity](briefs/vancity.md) | 2/5 | Email platform not confirmed |
| [37signals](briefs/37signals.md) | Disqualified | Appears to use its own email product |
| Zoho | Disqualified | Uses its own email product |

**Before and after:** 37signals got a full brief before I ruled it out. I asked for deal-breakers to be checked first. On the next run, Zoho was stopped after four searches and three page reads, with no brief written.

## Where my judgment mattered
Every problem and fix is in [log.md](log.md). Some examples:

| What I noticed | What changed |
| --- | --- |
| I couldn't find a cited claim on its page | Product claims now need the exact quote and where it appears |
| A minimum company size had no source | Removed. Small companies are lower priority, not excluded. |
| I could open a useful page that the agent couldn't | Briefs now list links for a person to check. See [web-limits.md](web-limits.md). |
| TELUS sells a competing product | The agent now separates what a company sells from what it uses |
| The brief didn't say why TELUS would need the product when it already has security tools | The agent now compares each tool and suggests a first question to ask. So far, only the TELUS brief has this section. |
| The call openers talked at the prospect for about 30 seconds | They now pause for answers, and say why the call is relevant straight after the hello |
| A new cybersecurity law affects telecom companies | It can be mentioned briefly in outreach, without using fines as a scare tactic |

## What it doesn't prove
- It hasn't been used on real prospects, so I have no results for meetings, pipeline or time saved.
- My reviews were quick and I didn't time them. "None reported" in the log doesn't mean every fact was checked.
- The scoring rules are my assumptions, not Abnormal AI's.
- It researches one company at a time. It doesn't find new leads.

## Try it
1. Open Claude Code in this folder.
2. Type `/brief` and a company name, for example `/brief Acme Corp`. Use the website address if the name is common.
3. If it finds a deal-breaker, decide whether to disqualify the company or keep going.
4. Otherwise, open the new file in `briefs/` and check the sources for anything you plan to say or send.

If `/brief` doesn't appear, restart Claude Code in this folder.

### Use it for your own product
1. Copy `icp-template.md` over `icp.md` and fill in the blanks.
2. Add your own disqualifiers. For example, if your product only works with one point of sale system, make any other system a deal-breaker.
3. Replace the call intro with the one your team uses.
4. Run `/brief`.

If Apollo is connected to your Claude account, the agent can offer to look up company and buyer details. Company lookups cost a credit, so it asks first.

## What's in the folder
| File | What it does |
| --- | --- |
| `.claude/skills/brief/SKILL.md` | The instructions the agent follows |
| `icp.md` | Who I sell to, how fit is scored, and which product claims are allowed |
| `icp-template.md` | A blank version to fill in for your own product |
| `briefs/` | Finished briefs, one per company |
| `disqualified.md` | Companies ruled out, with the evidence and who decided |
| `web-limits.md` | Which pages the agent can't open, why, and what to do instead |
| `log.md` | What I caught and what changed |
| `private/` | Contact names, kept out of Git |

## What's next
1. **Lead generation:** a separate tool that goes through companies in one industry, does a light fit check and finds the ones worth a full brief.
2. **Connected data:** a tool that uses information from other systems.

## Licence
[MIT](LICENSE). You can use, change and share this, as long as you keep the copyright notice. Short quotes from other companies' pages belong to their owners.
