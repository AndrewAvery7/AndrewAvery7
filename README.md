<h1 align="center">Andrew Avery</h1>

<p align="center">
  <b>A system's own status report is a claim, not evidence.</b>
</p>

<p align="center">
  Operations × AI leader — 15+ years of P&amp;L turnarounds, PMO leadership and<br>
  strategic portfolios in retail energy — now full-time building AI products, including<br>
  <a href="https://briopost.com">Briopost</a>, and the tooling that checks whether AI systems tell the truth about themselves.
</p>

<p align="center">
  <a href="https://averyresume.com">averyresume.com</a>
  &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/andrewavery">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="https://cal.com/andrewavery7/30min">Book 30 minutes</a>
  &nbsp;·&nbsp;
  <a href="mailto:andrew@averyemail.com">andrew@averyemail.com</a>
</p>

---

## Six projects. One rule.

Each of these began the same way. A tool reported a result, and the result was not true.

| Project | What the tool reported | What was actually happening |
|---|---|---|
| **[claude-codex-bridge](https://github.com/AndrewAvery7/claude-codex-bridge)** | Transfer failed. | The transfer had **succeeded**. Codex writes ledger paths with the Windows `\\?\` extended-length prefix; the lookup compared them against `realpathSync` output, which does not carry it. Two spellings of the same path, never equal. |
| **[claude-markitdown-hook](https://github.com/AndrewAvery7/claude-markitdown-hook)** | Conversion succeeded. Exit code 0. | **Nothing had been extracted.** An image-only PDF has no text layer, so the converter writes an empty file and exits clean. Hand that to a model and it will tell you, with total confidence, that your document is blank. |
| **[PromptSpend](https://github.com/AndrewAvery7/promptspend)** | 70 prices, all confirmed this morning. | Twelve of them carried a confirmation date **one day after** the verification that supposedly produced it. A price cannot be confirmed tomorrow. The catalog was describing work that had never happened. |
| **[Ground Truth](https://github.com/AndrewAvery7/ground-truth)** | Job-alert emails: open roles, apply now. | Of **1,577** listings read in three days, **40** were already closed and **14** had no real posting behind them. The aggregators were still advertising both. |
| **[Vialmetry](https://vialmetry.app)** | Reminder time saved. Reminders working. | Typing `9:00` instead of `09:00` worked for reminders, but quietly broke the whole bundle check, so every backup, restore and cloud copy would have failed. My own audit caught it before release; it is fixed and tested. |
| **[Briopost](https://briopost.com)** | Email-report setup script finished cleanly. | It had **replaced** rather than added. The mail service keeps one address list per event for the whole domain, so the update quietly removed the customer site's and staging's delivery webhooks, and their bounce and unsubscribe reports stopped arriving. Caught the next day and repaired; the script now only ever adds. |

The first two were other people's software. The last four were mine, which is the harder version of the same discipline.

---

### [Briopost](https://briopost.com) — a LinkedIn post studio that asks before it acts

Founded in October 2026; open beta since 22 November. Briopost drafts LinkedIn posts and carousels with Claude,
with brand kits, scheduling, team workspaces, an API and an MCP server, so an AI assistant can plan a week of posts
too. The rule is the same one as everything else on this page: nothing happens on someone's behalf without a
visible, deliberate step.

- **Nothing posts to LinkedIn without the user's per-post confirmation.** A connected AI assistant can draft and
  schedule; it can never publish.
- **Every AI action shows its approximate cost before it runs**, against a monthly credit allowance.
- **Public share and review links are built from an allowlist**, so pasted source text, slide notes and private
  brand settings never leave the account. Add a field to a slide and the typecheck fails until someone decides
  whether it is public.
- **A customer's own AI keys are stored encrypted** and only ever shown back as their last four characters.

Built with Claude Code, five weeks from first commit to open beta: 399 shipped changes and 3,015 automated tests,
with separate staging, customer and studio deployments. The product code is private; the
[website's code](https://github.com/AndrewAvery7/briopost-website) is public. [Join the beta at briopost.com](https://briopost.com).

https://github.com/user-attachments/assets/0b7d7b5f-ba04-4be9-abdb-632e75be6504

<sub><i>2 minutes 35 — the film from briopost.com. Press play, and hit 🔊 to unmute (GitHub starts videos silent).</i></sub>

### [PromptSpend](https://github.com/AndrewAvery7/promptspend) — LLM pricing that shows its work

Every LLM cost calculator on the web is a snapshot: someone hard-codes a dozen prices and within
months the premise is wrong. PromptSpend is built the other way round — **the pipeline is the product.**
Every morning a GitHub Action re-checks 130-plus models across 16 providers, merges sources under an explicit
trust order, and a run that loses a source or would shrink the catalog publishes nothing and fails loudly.

The differentiator is provenance, not breadth. Competitors advertise more models. Here every price carries
the vendor page it was read from and the date it was read, and prices two sources disagree about are
**marked rather than quietly resolved**. Most of the catalog has been read against a vendor's own page; the
rest stay labeled as feed-sourced, because using an aggregator to close that gap would launder a third
party's number into a first-party claim.

Answers in five places — [the site](https://promptspend.com), including a Receipt you paste into an existing AI
conversation for a one-response cost audit; free native apps for
[iPhone](https://apps.apple.com/app/id6800386428) and [Android](https://play.google.com/store/apps/details?id=com.promptspend.app)
that price a pasted conversation on the device; a keyless CORS-open API with an OpenAPI 3.1 description; an MCP
server on [npm](https://www.npmjs.com/package/@promptspend/mcp) so a coding agent gets the same figures with the same paperwork; and a VS Code extension ([Open VSX](https://open-vsx.org/extension/promptspend/promptspend)) that
annotates a model id inline with its rate and the date it was last confirmed. Price changes arrive by Atom feed,
browser push or double-opt-in email, and the catalog's own change history is what the
[August 2026 Price Movement Report](https://promptspend.com/writing/2026-08-price-movement-report/) is written from.
2,183 automated tests, 488 of them in a real browser across four viewports, axe auditing
at WCAG 2.1 A/AA. No accounts, no analytics, no cookies.

https://github.com/user-attachments/assets/881c77a4-05d4-4df0-9ca3-d63861238c1d

<sub><i>2 minutes 9 — press play, and hit 🔊 to unmute (GitHub starts videos silent).</i></sub>

### [claude-markitdown-hook](https://github.com/AndrewAvery7/claude-markitdown-hook) — cheap, honest document ingestion

Converts the PDFs and Office files you mention to markdown and hands Claude Code a **pointer** rather than
the contents, so referencing a large document costs almost nothing until its contents actually matter.

Because the underlying converter exits 0 on an empty extraction, every conversion is **graded on the text it
actually recovered** — PDFs by characters per page against a threshold chosen from measured documents.
Image-only PDFs measure 0–40 characters per page; real text PDFs measure 650–950; the default threshold of
100 sits in the gap between them. A failed extraction writes no file and tells Claude to read the original
with vision instead. 41 tests, twelve formats, CI across Windows, macOS and Linux on Python 3.10 and 3.12.
No OCR, no server, no telemetry.

https://github.com/user-attachments/assets/7bafcbea-fff1-45b6-a8bf-1df4524a4826

<sub><i>1 minute 17 — press play, and hit 🔊 to unmute (GitHub starts videos silent).</i></sub>

### [claude-codex-bridge](https://github.com/AndrewAvery7/claude-codex-bridge) — hand a live session to another model

One command moves a running Claude Code session into OpenAI Codex with the conversation, skills, operating
instructions and memory layer intact — and opens the Codex desktop app directly on the transferred thread.
A desktop launcher does the same without spending a Claude token, which matters when you are rate-limited.

The Windows false-failure diagnosis above was submitted upstream as
[codex-plugin-cc#551](https://github.com/openai/codex-plugin-cc/pull/551): a 19-line fix, unit-tested, verified
against a real Windows 11 ledger. I withdrew it because a broader contributor patch,
[#469](https://github.com/openai/codex-plugin-cc/pull/469), already covered both defects. As of 30 November 2026 no fix
has been merged and the bug is still tracked upstream as [issue #618](https://github.com/openai/codex-plugin-cc/issues/618).
The fix ships here instead — this kit detects the imported thread directly in Codex's state database, because
it trusts the evidence rather than the success message.

https://github.com/user-attachments/assets/f87925d1-722b-443e-b3a1-8aaefdc36353

<sub><i>67 seconds — press play, and hit 🔊 to unmute (GitHub starts videos silent).</i></sub>

### [Ground Truth](https://github.com/AndrewAvery7/ground-truth) — a job search that reads everything and lies about nothing

An operations system for a real job search. Twice a day it reads the job-alert emails I already receive, applies the
hard rules in deterministic code, researches every survivor back to the employer's own posting, scores fit from
evidence it quotes, and — only when asked — drafts an application package. A separate agent checks every claim in it
against an untouched master resume, and a line the record cannot support is held back. It never submits
anything on its own. The repository is the public half of the live system: the agents' instruction files, the screener
and claims checker (deliberately code, not AI), runnable examples with a fictional candidate, and the guardrails.
Its first three days of run reports are published, re-added by hand because a model wrote them. Standard library only,
MIT, [citable](https://doi.org/10.5281/zenodo.23090642). [Live demo and write-up](https://averyresume.com/system/).

https://github.com/user-attachments/assets/c0d933e1-5001-4b5d-bfcb-eb3ae8ed94b8

<sub><i>94 seconds — press play, and hit 🔊 to unmute (GitHub starts videos silent).</i></sub>

### [Vialmetry](https://vialmetry.app) — a logbook that shows its arithmetic

A private logbook for the vials you mix, the units you draw and the injection sites you use, with the working shown
behind every number so you can check it yourself. Local-first: no account needed, no ads, no tracking in the app, and it
never recommends a dose — it calculates and records. Native apps for
[iPhone and iPad](https://apps.apple.com/app/id6814296316) and
[Android](https://play.google.com/store/apps/details?id=com.crestwoodholdings.vialmetry).

https://github.com/user-attachments/assets/cea94039-0271-4980-81af-7ae2af67ec15

<sub><i>61 seconds — the tour from vialmetry.app. Press play, and hit 🔊 to unmute (GitHub starts videos silent).</i></sub>

---

## Before the code

Fifteen years of running operations where being wrong is expensive, which is where the habit comes from.

- Returned a **$25M annual-loss business unit to profitability in 12 months** at NRG Energy.
- Took **$91.6M out of the cost base in three years** against a four-year plan at Direct Energy — beating the target by $12.8M, 14% over.
- Stood up a **PMO from scratch** across multi-segment GTM partnerships; managed five team leads across ~30 staff.
- Served on the executive leadership team accountable for NRG's **M&A divestiture**, which unified the operating model and consolidated cross-functional teams.
- Redesigned customer engagement at Direct Energy: **retention +11%**, revenue **+$100K in the first month**.

Most recently Senior Manager, Business Performance &amp; Strategic Initiatives at NRG Energy (Fortune 150), January 2021
to April 2026: ran the strategic-initiative portfolio for a multi-segment retail energy and home-protection P&amp;L,
working with the C-suite on prioritization, capital allocation and performance reporting. Full-time on applied AI
since April 2026.

## Now

Post-graduate **AI &amp; Machine Learning: Business Applications** at UT Austin (McCombs), in progress — four graded
builds spanning multi-agent automation, RAG document analysis, predictive-maintenance networks and clinical
decision support. Builds 1 and 2 are complete: a wind-turbine drivetrain fault classifier, and a RAG research
assistant over financial news, stock prices and SEC filings. A program hackathon on restaurant revenue, built with
Claude Cowork, placed 6th of 53. All three are written up in full at
[averyresume.com/mccombs.html](https://averyresume.com/mccombs.html). Executive education in AI strategy at **UC Berkeley (Haas)**. 28 credentials,
21 of them in AI, alongside CSM, CAL-E and CPP.

Ships code daily with Claude Code and Grok Build, with evidence-based judgment about where LLM-assisted
development helps and where it does not — evidenced by the repositories above rather than asserted.

---

<p align="center">
  <b>Open to senior product, operations and AI leadership roles and contract engagements.</b><br>
  Industry-open.
</p>

<p align="center">
  <a href="https://cal.com/andrewavery7/30min">Book 30 minutes</a>
  &nbsp;·&nbsp;
  <a href="mailto:andrew@averyemail.com">andrew@averyemail.com</a>
  &nbsp;·&nbsp;
  <a href="https://averyresume.com/resume-request.html">Resume</a>
  &nbsp;·&nbsp;
  <a href="https://linkedin.com/in/andrewavery">LinkedIn</a>
</p>

<p align="center">
  <a href="https://u8views.com/github/AndrewAvery7"><img src="https://u8views.com/api/v1/github/profiles/204509720/views/day-week-month-total-count.svg" alt="Profile views"></a>
  <a href="https://www.npmjs.com/package/@promptspend/mcp"><img src="https://img.shields.io/npm/dt/@promptspend/mcp?label=PromptSpend%20MCP%20downloads&labelColor=24292f&color=6d96ff&style=flat" alt="PromptSpend MCP npm downloads" width="252"></a>
</p>
