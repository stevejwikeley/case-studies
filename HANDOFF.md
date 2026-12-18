# Steve Wikeley – AI product case studies

This is a portable copy of my case study website. Everything in it is anonymised: customers are described by sector, with no ARR figures, colleague names or internal links.

## What's in this folder

- `site/index.html`: the whole website in one file (five tabs, charts and interactive mock-ups). Open it in a browser, or publish it as is. It needs `site/img/` next to it.
- `site/img/`: three illustrative screens for the MCP case (search trail, review board, outreach draft). They show sample people and companies.
- Data: kept separately in `steve-case-studies-data-internal.zip` (internal company data; see below).

## The five case studies

1. **Agent pilot to AI in the workflow:** retired my own AI agent. The AI moved into the filter panel (AI assisted filters) and the agent moved into an MCP. 20x more Fortune 500 customers could enable it.
2. **JD parser evals:** a quick story about an eval that found the real bottleneck after the model.
3. **Talent Match 2.0:** tested the business hypothesis that a taxonomy would improve match quality, using Prolific studies and a golden dataset, then rebuilt the matching.
4. **Unified search:** rebuilt Suggested Contacts as hybrid Elasticsearch filters plus AI ranking. It became one search experience behind sourcing, prospecting, applicant review and the MCP.
5. **MCP discovery and pilot:** eight customer conversations, six AI assistants, a decision log, a reference skill pack and a pilot plan.

## House style for any edits

- UK English (colour, organisation, prioritise).
- En dashes (–) only, never em dashes.
- Never use the words "load-bearing" or "surface" (say "experience" instead).
- No AI-style openers.
- Keep customers anonymised by sector.

## Prompt to paste into a new Claude chat

> I'm attaching my product case study website (`site/index.html`, `site/img/`) (add the data zip only if you have cleared it). It's a single-file HTML site with five tabs. Please read `HANDOFF.md` first and follow its house style. I want to keep developing this for interviews for first PM, Head of Product or AI-forward PM roles. Start by summarising what's on each tab, then wait for my next request.

## Not included

- **The slide decks:** export them from Claude with the deck's Share › Export, which saves them as PowerPoint or PDF.
- **The interview Claude Doc:** export it as Word, PDF or Markdown.
- **One data file that names customers and ARR** (`ai_filters_rollout_cohort_PRIVATE.csv`): left out on purpose.

## About the data zip

`steve-case-studies-data-internal.zip` holds the raw eval, usage and study data behind the charts. It is internal Beamery data, and some JD eval vacancy titles come from real customer vacancies. Check your obligations before you keep it in a personal account. The website doesn't need it: every figure the site shows is already in `index.html`.

## Design system (December 2026 restyle, direction E "Single focus")

Agreed in a design review on a Claude design canvas. Keep to these rules when building the site out.

- **Layout:** one reading column, at most 800px wide. A 200px column on the left holds the section number. Every section opens with a 4px black rule across the reading column. No two-column text sections.
- **Section numbers:** Foundry Gridnik Regular (never bold), 72px, letter-spacing −4px. Numbered by case and section (1.1, 1.2 …). The case opener shows the case number at 88px (01–05). A yellow highlighter line sits under each number. A small pink shape below it hints at the section type: ring for problem, half circle for assumptions, pie for discovery, dashed square for solution, bars for evidence, triangle for go-to-market, and so on.
- **Type:** Inter Tight 500/600 for headings and key figures (Helvetica-like grotesque), Inter for body. Gridnik only for section numbers and the small tab numbers. Gridnik has no "→", so keep arrows in Inter Tight.
- **Colour:** white page, black type, greys. Pink #ff2e93 marks only the new or AI part of a chart. Yellow #ffe600 is used only as a highlighter (one key fact per case, callout lead-ins, section numbers). No colour fields or tinted panels.
- **Charts:** solid flat blocks, no texture. Before or old = light grey, after or production = black, new or AI = pink. Shapes carry meaning: one square per customer (case 1 opener), pie circles for percentages, ring vs filled dot for old vs new, full, half and empty circles for risk or confidence.
- **Active states:** the current tab gets a 4px yellow underline; a selected button is a solid black block.
- **Fonts on the live site:** GT Pressura is no longer used. Foundry Gridnik is a desktop font file; check you have a webfont licence before the site goes public.
