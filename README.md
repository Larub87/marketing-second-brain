# Marketing Second Brain

Eight Claude skills that take a B2B marketing team from a folder with its
material to a sales pitch, with everything in between documented,
connected and with its sources.

Made for small and medium companies that sell B2B, have a sales team and
need to build this fast.

## What you get

| Phase | Document | Answers… |
|---|---|---|
| 1 · Company and voice | `01_Company_and_Voice.md` | Who are we, what can we prove, and how do we sound? |
| 2 · Product | `02_Product.md` | What does the product do, and what do its users gain? |
| 3 · Ideal customer | `03_Ideal_Customer.md` | Who are our best customers, and who makes the buying decision? |
| 4 · Market and alternatives | `04_Market_and_Alternatives.md` | What other options does the customer have, what's changing, and what is nobody seeing? |
| 5 · Positioning and messaging | `05_Positioning_and_Messaging.md` | What value do we give that others don't, to whom, and how do we say it? |
| 6 · Sales pitch | `06_Sales_Pitch.md` | What do we say in the first sales meeting? |

Plus two skills that don't build a document: `marketing-second-brain` guides you through the phases, and `00-shared-rules` holds the rules every phase follows.

The team reviews three times: after phases 2, 4 and 6.

## Where your Marketing Second Brain lives

The rule: one folder only, and one copy of each document. If there are two
copies, Claude will end up reading the wrong one.

Put it where your team already works:
- Google Workspace → a folder in Google Drive.
- Microsoft 365 → a folder in SharePoint or OneDrive.
- If you work alone, a folder on your computer or your Obsidian vault also
  works.

Inside, the kit creates two folders: `0_Material/` (what the team adds)
and `GTM Fundamentals/` (what Claude builds).

## How Claude works with your folder

Choose the way you feel most comfortable with:

**1. Claude chat or Project, with a connector (the simplest)**
Connect Claude to Google Drive or Microsoft 365 and work from the chat.
Claude reads your material straight from the folder. If the connector
lets it save, it saves each document there. If not, you download the
document and save it in the folder yourself. Don't upload copies to the
project: the folder is the source.

**2. Claude desktop app, with the folder connected**
Sync the Drive or SharePoint folder to your computer and connect it to
the app. Claude reads and saves straight into it, with no terminal, and
the team sees it right away.

**3. Claude Code (the most automatic)**
Same as the previous one, but from Claude Code: it works on the synced
folder (or your Obsidian vault), creates the folders and saves each
document on its own.

In company accounts, connectors and installations are usually turned on
by an admin.

*Note on Notion:* you can also use the kit with the Notion connector from
the chat. The documents would be pages instead of files. This has not been
tested.

## How to install the skills

1. Download the kit:
   - **Claude chat or app:** download the eight .zip files from the
     [latest release](https://github.com/Larub87/marketing-second-brain/releases/latest).
     One per skill, ready to upload.
   - **Claude Code:** green **Code → Download ZIP** button, or clone the
     repository if you use Git.
2. Install all eight skills, including `00-shared-rules`: every phase
   needs it.
   - **Claude chat or app:** upload each .zip as a skill in Claude's
     settings. Turn on code execution and file creation.
   - **Claude Code:** copy the folders into `.claude/skills/` inside your
     folder, or into `~/.claude/skills/` to have them in all your
     projects.
3. Turn on web search: phases 3 and 4 use it the most.

## Language

The skills are written in simple English. The documents are written in
your team's language.

## How to start

1. Choose where your folder lives and install the skills (see above).
2. Tell Claude: "Start the Marketing Second Brain".
3. The guide skill gives you a `0_Material/` folder to prepare, with no
   confidential data:
   - Your company website.
   - The documents you already have: decks, product sheets, brand
     guidelines.
   - A questionnaire to share across the team. The most important block
     describes your 5 ideal customers, without names, and why you win and
     lose deals.

   If you prefer to prepare it before, you'll find it in
   `skills/marketing-second-brain/template/0_Material/`: start with
   `START_HERE.md`.
4. Before it starts, it shows you a traffic light: which phases have
   enough material, and what is missing for the rest.
5. From there, it guides you phase by phase. Everything it builds stays in
   one folder, `GTM Fundamentals/`, with the documents numbered from 00 to
   06.

## How the kit works

- **Facts are never invented, ideas are proposed.** Every fact has its
  source. What is missing is said. What the AI proposes stays marked until
  the team validates it.
- **First what your team knows, then the internet.** What your team knows
  about its customers is worth more than any report. And you don't need to
  share any confidential data.
- **Honest about the competition.** Each alternative has its real
  strength, including doing nothing.
- **Alive.** You can run any phase again in update mode when the product,
  the market or what customers say changes.

## References

The kit is inspired by the work of these authors, in our own words. It is
not affiliated with any of them and does not include their materials:
- April Dunford (*Obviously Awesome* and *Sales Pitch*): competitive
  alternatives, positioning and pitch structure.
- Jobs to Be Done (Bob Moesta): the moments that trigger a purchase.
- Adele Revella and Gartner: how a B2B buying committee decides.
- Andy Raskin: the change story.

## Repository structure

```
README.md
LICENSE
skills/
  marketing-second-brain/    The guide skill: start here
    template/0_Material/     The folder the team prepares
  00-shared-rules/           Shared rules, map and setup
  01-company-voice/
  02-product/
  03-ideal-customer/
  04-market-alternatives/
  05-positioning-messaging/
  06-sales-pitch/
```

## Author and license

Created by Laura de Castro
([Purpose & Prompt](https://lauradecastro.substack.com)).

Released under [CC BY 4.0](LICENSE): you can use it, adapt it and share
it, including for commercial purposes, as long as you credit the author.
