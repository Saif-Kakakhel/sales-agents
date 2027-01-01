# What Claude can't open, and what to do about it

Recorded while researching seven companies in December 2026. Sites change, so treat the examples as a guide.

## Why this matters
Claude finds pages with a search tool, then opens them with a separate page reader. Search often shows a useful preview of a page the reader can't open. A person can often open the same link in a normal browser.

**Example:** a Vancity security job post was blocked for Claude, but opened normally for me. It confirmed a security operations role and raised the fit score by a point.

## What went wrong, and the fix
| Problem | What Claude sees | Where it happened | What to do |
| --- | --- | --- | --- |
| **Site refuses the page reader** | Error 401 or 403 | Workopolis, Glassdoor, Indeed, ZoomInfo, The Org, some investor pages | **A person opens the link** |
| **Login or sign-up needed** | A partial page, or a sign-up wall | X, PrivCo, parts of LinkedIn | **A person opens the link** |
| **Page removed** | Error 404 or 410 | Expired posts on Jobs.ca, HireDiverse, Eluta, Abnormal's careers site | Search for another copy. A person probably can't open it either. |
| **Link leads somewhere else** | A redirect, or unrelated content | Welcome to the Jungle; Zapply later showed Target store jobs instead of the original post | Check that the page names the right company. Search for another copy. |
| **Content loads later or sits behind a click** | Headings without the text | Abnormal's FAQ answers, 68 of its 81 customer stories, Canadian Tire's leadership page | **A person opens the link**, or find the same fact on another page |
| **Page too long** | Only the first part is read | The text of Bill C-8 | Ask Claude to read on from where it stopped. This worked. |
| **PDF can't be read** | Garbled text | A parliamentary summary, some annual reports | Look for a web version, or open the PDF and paste the part you need |

## Things that look fine but can mislead
- **The page reader usually returns a summary, not the page.** A separate model reads the page and answers a question about it. Ask for exact words before quoting, and expect quotes to be cut at about 125 characters.
- **It can leave things out.** If the question doesn't ask about something, the answer may not mention it.
- **Search previews can be wrong or old.** Use them as leads, not facts.
- **Dates on job boards are often relative,** such as "3 weeks ago", or differ between copies of the same post.

## How the tool handles it
1. A fact seen only in a preview is labelled `PREVIEW ONLY` and earns no points.
2. Each brief ends with **Links for you to open**, with the ones that could change the score first.
3. When a person opens a link and confirms the fact, it counts. The brief says who checked it and when.

**Don't try to get around a block or a login.** If a site refuses the page reader, pass the link to a person.

## Official documentation
https://code.claude.com/docs/en/tools-reference
