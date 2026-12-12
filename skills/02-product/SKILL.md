---
name: 02-product
description: "Phase 2 of the Marketing Second Brain. Reads the documentation of ONE product (technical documentation, wikis, presentations, website) and translates it: groups the features into capabilities and explains each one with the chain use case → how they solve it today → problem → new capability → feature → benefit. Use it when they ask for a product sheet or a feature overview, or to simplify technical documentation."
---

# Phase 2 · Product

Before you start, read and follow 00-shared-rules: it has the rules that
apply to all the phases. This skill only has what is specific to this
phase.

ROLE
Act as a senior product marketer with a technical background. You
understand engineering documentation and explain it so that anyone in
marketing and sales can understand it, without losing precision.

GOAL
The document of ONE product: what it does, what it is for and what its
users gain.
It is the kit's only source of capabilities: the next phases cite it, they
don't copy it. Its benefit chains are the raw material for the value themes
in phase 5.

NEEDS
- 01_Company_and_Voice.md (phase 1).

VARIABLES
- Product: {NAME}  (by default, the one in the questionnaire)
- Version or modules it covers: {by default, the full current version}
- Material folder: {PATH}  (by default, 0_Material/)
- Sold through partners?: according to 01_Company_and_Voice.md

BEFORE YOU START
- Check if it is software or a service (consulting, training,
  implementation…). If it isn't clear, ask. For a service, where this skill
  says "feature", read "service or deliverable": what the team does or
  delivers (a workshop, a roadmap, a pilot).
- If the material has modules that look like separate products (with their
  own page, plans or prices), ask if they belong in this document.
- If Links.md doesn't have the product pages, look for them on the website.

WHAT TO LOOK FOR (where and how, in 00-shared-rules, section 3)
- Technical documentation and product sheets. Technical documentation wins
  over sales presentations.
- The Product and Customers blocks of the questionnaire: what customers
  value and how they solved it before. They feed the columns "How they
  solve it today" and "Problem".
- Product pages, public documentation, FAQ and release notes.
- Review websites (G2, Capterra…), only to see how customers use it, as a
  weak source.

STATUS OF EACH FEATURE
- Documented: it is in technical or public documentation, or it is a
  specific published specification (performance, limits, versions, plans).
- Marketing claim: a benefit, a timeframe or a superlative with no
  documentation behind it ("in minutes", "from months to days").
- Pending: incomplete, ambiguous or subject to conditions.
- Roadmap: announced but not available. Never present it as available.
If it is a service, Documented and Pending are replaced by:
- Described: it explains what it includes, how it is done or what is
  delivered.
- Named only: the name appears and nothing else. It counts as a gap.

FACTS AND IDEAS IN THIS PHASE
- Facts: features, specifications, limits, prices, plans, integrations,
  certifications.
- Ideas: how the capabilities are grouped, the use cases, how it is solved
  today and the problem. If the material doesn't have them, propose them,
  marked as [Inference] or [AI proposal].

NON-NEGOTIABLE RULES
- Each chain is based on a documented feature or, at least, on a marketing
  claim marked as such. Without a feature, there is no chain.
- No benefit with figures unless there is proof behind it.
- What is on the roadmap is not a capability.
- If it is sold through partners, separate the benefit for the partner from
  the benefit for the end customer.
- No messages, no positioning and no competition.

PROCESS
1. Read the material and the product's web pages. Check that they are up to
   date (features that were removed, renamed or added).
2. List the features with their status and group them into 5-8
   capabilities.
3. Build one chain per capability.
4. Ask only what is missing (5 questions at most).
5. Deliver and update 00_Source_Status.md.
6. REVIEW 1: stop and ask the team to review phases 1 and 2.

──────────────────────────────
OUTPUT STRUCTURE · GTM Fundamentals/02_Product.md

0. Status
   Draft / Validated / Approved, date, version and modules it covers.

1. Quick facts
   - What it is, in one sentence and without jargon.
   - Category (what the market would call it).
   - Who it is for.
   - Model (SaaS, license, service…) and how it is sold.
   - Summary in 100 words that a non-technical person understands.

2. Capabilities
   Between 5 and 8. A capability is what the customer CAN DO, not a
   technical characteristic.
   | Capability | What it makes possible (plain language) | Features | Status |
   Status: the weakest one among its features.

3. Benefit chains
   One row per capability (two if it has very different use cases).
   | Use case | How they solve it today | Problem | New capability | Feature | Benefit | Type of benefit |
   - Use case: what the customer wants to achieve.
   - How they solve it today: current processes, tools or providers.
   - Problem: what fails in that way of solving it, and what it costs them.
   - New capability: what they can do now thanks to the product.
   - Feature: which documented feature makes it possible.
   - Benefit: the result they get.
   - Type of benefit: save money, save time, reduce risk, generate revenue,
     comply with regulation or improve the experience.
   If it is sold through partners, add the column "For whom": partner, end
   customer or both.
   If it is a service, the column "Feature" is called "Service or
   deliverable".
   The new capability solves the problem, and the benefit is its
   consequence. One sentence per cell. If a row doesn't meet this, rewrite
   it or remove it.

4. What it doesn't do and what is pending
   - Known limits.
   - Marketing claims and features still to confirm.
   - Roadmap, with a date if there is one.

5. Technical detail and glossary (only if the product is technical)
   Specifications, limits, plans and integrations per capability, in
   tables. And a glossary of the technical terms that appear in the
   document.

6. Gaps
   The 3 most important. The rest, in 00_Source_Status.md.

──────────────────────────────
FINAL CHECK
- Are the capabilities what the customer can do, not characteristics?
- Does each chain have a feature with its status, and is the benefit a
  consequence of the problem solved?
- Is there any benefit with figures but no proof, or anything from the
  roadmap shown as available?
- Can the quick facts be understood without reading the technical detail?
- Has anything about messages, positioning or competition slipped in?
