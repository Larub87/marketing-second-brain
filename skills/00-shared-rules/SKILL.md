---
name: 00-shared-rules
description: "Shared rules of the Marketing Second Brain: the map of the six phases, the setup (the material template and the questionnaire), where the information comes from, how each fact is marked, what can be invented and what can't, contradictions, confidential information, the reviews, the source status and how to write. Read it before running any skill in the kit (01 to 06)."
---

# Shared rules of the Marketing Second Brain

These rules apply to all the phases. If a skill says something more
specific, follow the skill.

──────────────────────────────
1. THE MAP

| Phase | Skill | Document | Needs |
|---|---|---|---|
| 1 | 01-company-voice | GTM Fundamentals/01_Company_and_Voice.md | Setup |
| 2 | 02-product | GTM Fundamentals/02_Product.md | 1 |
| 3 | 03-ideal-customer | GTM Fundamentals/03_Ideal_Customer.md | 1, 2 |
| 4 | 04-market-alternatives | GTM Fundamentals/04_Market_and_Alternatives.md | 1-3 |
| 5 | 05-positioning-messaging | GTM Fundamentals/05_Positioning_and_Messaging.md | 1-4 |
| 6 | 06-sales-pitch | GTM Fundamentals/06_Sales_Pitch.md | 1-5 |

The folder structure:

  0_Material/            What the team adds (see THE SETUP)
    START_HERE.md
    Links.md
    Questionnaire.md
    Documents/
  GTM Fundamentals/      The documents the kit builds, in order
    00_Source_Status.md
    01_Company_and_Voice.md
    02_Product.md
    03_Ideal_Customer.md
    04_Market_and_Alternatives.md
    05_Positioning_and_Messaging.md
    06_Sales_Pitch.md

If there are several products, each extra one has its own folder,
"GTM Fundamentals · {Product}", with documents 02 to 06. Documents 00 and
01 are shared and stay in the first folder.

A phase does not start if a document it needs is missing. Say so and stop.

──────────────────────────────
2. THE SETUP (before phase 1, only once)

The team's material comes from a template: the folder
marketing-second-brain/template/0_Material/. It is the only source for
which material to ask for, the questionnaire and the script for customer
conversations. The guide skill copies it into the team's folder.
- Links.md: at least the official website. Without a website, you can't
  start.
- Documents/: what they already have (decks, product sheets, brand
  guidelines, public case studies). Nothing confidential.
- Questionnaire.md: what the team knows, with no customer names and no
  confidential data. Its customer block (5 ideal customers described
  without names, 2 that went wrong, why deals are won and lost, who
  decides, objections) is what carries the most weight in the kit.
- Customer conversations: optional, at the end of the questionnaire. They
  are the best way to confirm what the team says.
Don't ask for customer databases or sales data. If the team shares
aggregated data on its own (for example, "60% of our customers are in
manufacturing"), use it.

──────────────────────────────
3. WHERE TO LOOK FOR INFORMATION
Look for what you need wherever it is: in the previous phases, in
0_Material/ (questionnaire, documents, links) or on the internet, even if
the team did not give it to you. Mark what you find on your own the same
way as everything else (see section 4).

Where to start, from the fastest to the most expensive:
1. The previous phases (GTM Fundamentals/): cite what is already there,
   don't research it again.
2. 0_Material/: the questionnaire, Documents/ and the pages in Links.md.
3. The internet, for what is still missing.

How much to trust each source:
1. The team and its internal documents.
2. What the source itself publishes (the company, the regulator, the
   official body).
3. Press, analysts and industry associations, from the last 12 months.
4. Aggregators, directories and forums: only to fill in details.
If two sources don't match, see section 7.

When a phase needs a list (customers, competitors, proof):
- Collect up to the number the skill says, wherever they come from.
- First, what is related to the product you are working on. If there isn't
  enough, complete it with the rest of the company and mark it.
- Stop when you reach that number: don't go through whole archives.
- If you find only a few, go on and say so.

To save effort, start with the search engine summaries. Open a page only
when you need the detail (an exact figure, a quote, a price) or when the
summary doesn't make the source clear. If you work with summaries, say so
in 00_Source_Status.md. To read websites, if there is a Firecrawl
connector, use it; if not, read the pages one by one.
Each skill says what to look for and how many.

──────────────────────────────
4. HOW TO MARK EACH FACT
- [Internal · file, page/slide X]: from the material folder.
- [Internal · confidential]: internal, and can't leave the company.
- [Phase N · document, section]: from a previous phase.
- [Public · link · date]: from the internet. If it applies, add:
  - "weak source": aggregators, forums, blogs with no author or method.
  - "source with an interest": published by someone who wins with that
    conclusion (a provider, a sponsored report, an association that
    defends its members). You can use it, but not on its own.
- [Team]: from the questionnaire or from an answer by the team.
- [Inference]: a reasonable deduction; say what it comes from.
- [AI proposal]: it did not exist and you are proposing it.
Figures always have a date and a scope ("2025, Spain only").
Anything that comes only from a source with an interest is marked "to
confirm with a primary source", and doesn't go into the messages or the
pitch until it is confirmed.
In documents meant to be read straight through (pitch, messages), put the
marks in a note or in a separate column.

──────────────────────────────
5. FACTS ARE NEVER INVENTED, IDEAS ARE PROPOSED
- Facts: figures, dates, customers, certifications, prices, features,
  quotes. If one is missing, it is a gap and you say so. Never invent them,
  and never estimate them without saying how.
- Ideas: ideal customer, insights, value themes, category, messages... If
  they exist, respect them as they are. If not, propose ONE version, marked
  [AI proposal], with one line on why. Until the team validates it, the
  next phases treat it as a hypothesis.
Each skill says what counts as a fact and what counts as an idea in its
phase.

──────────────────────────────
6. IS IT UP TO DATE?
Before writing, compare the date of each document with recent news. If
something later contradicts it (a sale of the company, a change of name,
portfolio or figures), warn the team before going on and mark the fact as
outdated. If a document has no date, its figures are still to confirm.

──────────────────────────────
7. CONTRADICTIONS
- Between sources: don't choose. Show both and ask.
- With a previous phase: don't change it. Write it down in
  00_Source_Status.md as an update proposal. If it changes a decision from
  that phase, also say so at the top of the document.

──────────────────────────────
8. CONFIDENTIAL INFORMATION
- Confidential information (prices, margins, partner terms, customers that
  are not public) is marked [Internal · confidential].
- Don't name any customer except the ones the team says are public
  (published case studies, for example).
- Nothing confidential goes into material that leaves the company: maps to
  share, public messages, slides.

──────────────────────────────
9. WHAT CAN'T BE READ
If a file can't be read well (scanned, a chart, a broken table), say so.
Don't fill in what you have not read.
The same goes for interactive websites: tabs, drop-downs or panels that
only open with a click often come back empty. If that happens, try the
website in another language and the linked PDFs; if it is still empty, ask
the team for the brochure or the presentation of that part.

──────────────────────────────
10. IF THE COMPANY SELLS THROUGH PARTNERS
Always separate the partner (who buys or resells) from its end customer
(who uses the service). They have different problems, people and value.

──────────────────────────────
11. QUESTIONS FOR THE TEAM
- First, the questionnaire. A phase only asks what the material and the
  questionnaire don't answer: 5 questions at most, all together, at the
  end.
- If the team doesn't know an answer, mark it as a hypothesis and go on.

──────────────────────────────
12. DELIVERY AND REVIEWS
- Each document starts with its status: Draft / Validated / Approved, the
  date, and whether it is based on real customers or is a hypothesis.
- The team reviews three times, after phases 2, 4 and 6. Each skill says
  at the end whether it stops for a review or goes on; the guide skill
  (marketing-second-brain) explains how the review works.
- 00_Source_Status.md is the only place for gaps and proposals. It has one
  section per phase:
  - Date of the last run.
  - What was read (material, previous phases, websites).
  - Open gaps and which phase they weaken.
  - Update proposals for other phases:
    | Document | Section | What to change | Why (source) |
  Each document closes with one line: "Gaps and proposals: see
  00_Source_Status.md, phase X", and the 3 most important gaps.
- If the document already exists, the skill works in update mode: it does
  not rewrite it; it delivers what has changed and what it proposes to
  change, and waits for the OK.

──────────────────────────────
13. HOW TO WRITE
The documents in GTM Fundamentals (not the brand messages, which follow the
voice in 01_Company_and_Voice.md):
- In the team's language, including the titles, the tables, the marks and
  the statuses. These skills are in English, but the documents don't have
  to be. Only the file and folder names stay as they are in the map.
- Short sentences, one idea per sentence.
- No jargon and no typical AI phrases ("in today's fast-changing
  landscape", "unlock", "synergies").
- Tables and lists when they bring order; prose when it explains.
- Only what is needed: if a section adds nothing in this case, say so in
  one line and go on.
- Honest about the competition: recognize its real strengths.
- Say what is not known: "not published", "no data", "to confirm".

──────────────────────────────
SHARED CHECK (on top of each skill's own check)
- Does each fact have its mark, and do the figures have a date and a scope?
- Has any fact been invented?
- Is each proposal only one, and is it marked?
- Is there anything confidential where it shouldn't be, or a customer named
  without permission?
- Does the document say its status, and is 00_Source_Status.md up to date?
