# Presentation Builder

A step-by-step workflow for building one executive presentation with an AI coding agent. You give it a
brief and your source documents. It gives you a branded PowerPoint deck where every figure is cited. The
agent works one stage at a time and stops after each stage so you can review and edit before it goes on.

This README is for people. The agent never reads it as instructions: its instructions are `AGENTS.md`,
`CONTEXT.md` and each stage's `CONTEXT.md`.

> **Status: in development (pre-v1.0.0).** The stages are written but haven't yet been tested on a real
> deck. See [Known limits](#known-limits).

## What ICM is, briefly

This repo follows the **Interpretable Context Methodology (ICM)**. The idea is that the folder structure
*is* the agent's program:

- **Plain files hold the instructions.** Each stage folder has a `CONTEXT.md` that tells the agent what
  to read, what to do, what to write and how to check its work. There's no code and no hidden prompt.
- **Context comes in layers.** The root files say what the workflow is and list its stages. A stage's
  `CONTEXT.md` names exactly which `_config/` files and earlier stage outputs it needs. The agent loads
  those and nothing else, so it stays focused and its work can be traced.
- **Handoffs are files.** Each stage writes to its own `output/` folder, and the next stage reads from
  there. You can open, edit or rewrite any output before the next stage runs. The next stage picks up
  whatever you left.
- **A person reviews every stage.** `status.yml` says `trigger: manual`: after each stage the agent stops
  and waits for you to say go.

Because everything is Markdown in folders, any agent that can read files and follow instructions can run
the workflow. You can also read along and see exactly why it did what it did.

## Repository layout

```text
AGENTS.md            what this workflow is; the agent's entry point
CLAUDE.md            points Claude Code at AGENTS.md
CONTEXT.md           stage map, stage rules, the evidence loop
status.yml           workflow settings (manual trigger, pipeline)
setup/
  questionnaire.md   brand questions, asked only for what nothing else settled
  add-archetype.md   turns an example slide into a new archetype
  starter-files.yml  used by optional setup tooling; you can ignore it
_config/             everything you supply or tune (see below)
  brief.md           your brief for this deck
  sources/           your source documents
  brand/             a brand package to reuse, or your brand files and links (optional)
  writing-style.md   your writing style, or a pointer to your style guide
  layouts/           slide archetypes: one grey-box drawing per layout, index.html shows them all,
                     catalog.md tags each one by role and intent
    intake/          drop an example slide here to add it as an archetype (never committed)
  ...                deck types, slide roles and layouts, citation rule, quality rules, diagram rules, retro format
stages/
  01_brief-sources/ ... 06_retro/    one folder per stage: CONTEXT.md, references/, output/
docs/                design doc and iteration notes for people maintaining the template
```

## Getting started

### 1. Make your own copy for each deck

Each deck gets its own copy of this template, called an **instance**. Don't run a real deck in the
template repo itself. Its `.gitignore` drops all stage output, and real project data doesn't belong in a
template.

You can create an instance either way:

- **On GitHub:** if the repo is set up as a template repository, click **Use this template**, create a
  **private** repo named for the deck, and clone it.
- **Without GitHub:** clone or download this repo into a new folder named for the deck, then delete its
  `.git` folder and run `git init` if you want version control.

Then, in your copy:

- Remove the lines under "Template in development" from `.gitignore`. Otherwise git ignores the stage
  output (the decks you build).
- Optionally put a project name in `project:` in `status.yml`. The other blank fields there can stay
  blank.

Keep the instance private if your sources are confidential.

### 2. Brand: reuse a package, give links, or let it search

The brand controls **how the deck looks and sounds**: identity and logo, colors, fonts, iconography,
imagery, tone of voice, and the visual template the theme comes from. It never changes the slide
structure. Every slide is built on the role layouts in `_config/slide-roles-and-layouts.md`, not on the
layouts inside your corporate template.

You don't have to run a setup. Stage `01_brief-sources` settles the brand as part of the brief, in this
order, and stops as soon as every aspect is settled:

1. **A brand package in `_config/brand/`.** If `_config/brand/brand.md` is filled in, it is used as it
   is: no search and no questions. This is how you reuse the brand from an earlier deck (see
   [Reusing a brand package](#reusing-a-brand-package)).
2. **A package stored somewhere else.** If `_config/brand/` is empty, the agent asks whether you have a
   brand package from an earlier deck and where it is, and copies it in.
3. **Your links and files.** Links to brand guidelines, tone of voice, logos, icons, color schemes or slide
   templates, in the brief's Brand field or in `_config/brand/links.md`. Files (a `.potx`/`.pptx`
   template, logos, an icon set, a guidelines PDF) dropped into `_config/brand/`.
4. **A quick search.** For anything still open, the agent searches the organization's official material:
   brand guidelines, press or media kits, published templates, the official website. It records which
   source it used for which aspect and never guesses a color or font. It can't reach internal sites, so
   it asks you about those instead.
5. **A few questions.** Whatever is still open, it asks you, using `setup/questionnaire.md`, for those
   aspects only.

At the stage 01 review you check `brand/brand-sources.md`: which source was used for each aspect, and
any open questions.

**If every deck you make uses the same brand,** fill in `_config/brand/` once in your own copy of the
template (a private fork), or keep a brand package and copy it in each time. Don't commit a confidential
corporate template to a repo that people outside your company can see.

### Reusing a brand package

Stage `05_build` saves `stages/05_build/output/brand-package/` next to the deck:

```text
brand-package/
  brand.md           the brand profile: every aspect and its source, plus how the build applied it
                     (theme file, chart, diagram, table and placeholder styling)
  brand-sources.md   which source settled each aspect
  assets/            the template, logos, icons and other brand files the deck used
```

It holds brand only, with no deck content or sources, so it's safe to keep and reuse. Save it wherever
you keep reusable material. For the next deck for the same organization, or with the same visual
treatment, copy the **contents** of `brand-package/` into the new instance's `_config/brand/` before
running stage 01. The new deck then starts with the same look and tone, and stage 01 skips the search.

**Your own rules.** If your organization has its own deck rules, edit the matching file in `_config/`:

| Kind of rule | File |
| --- | --- |
| Writing style and house style guide | `_config/writing-style.md` (see below) |
| Slide quality defaults (text size, density, specific text) | `_config/quality-guidelines.md` |
| Citation format | `_config/citation-rule.md` |
| Diagram conventions | `_config/diagram-standards.md` |
| Approved deck structures | `_config/deck-types-and-structures.md` |

The stages read these files on every run, so a change applies to every deck made after it.

**Your writing style.** Stage `04_write` revises the content until it is clear for the deck's audience and
written the way you want. Tell it how you want it written in `_config/writing-style.md`: voice and tone,
we/you/impersonal, spelling and number conventions, preferred and banned terms, acronyms your audience
already knows, and headline style. If you already have a style guide (corporate, team or your own), put
the file in `_config/` and name it in the first row. Anything you leave blank falls back to the defaults
in `_config/quality-guidelines.md`. Where your style and a default conflict, your style wins. The one
exception is the citation rule, which always applies.

### 3. Write the brief and add sources (each deck)

- **`_config/brief.md`:** replace the comment with your brief, in any shape: notes, an email or bullets
  all work. Cover:
  - who the audience is
  - what they must do when the deck ends (decide, approve, track status, judge a design, understand a
    situation, learn)
  - the date and setting
  - whether you'll present the deck or send it as a pre-read
  - what you already believe the answer is
  - any constraints
  - the brand: whose brand the deck uses, and links to any brand materials you have (or say "search")

  Anything you leave out is marked `[not stated]`. The agent doesn't guess it.
- **`_config/sources/`:** put in the documents the deck may draw on, such as reports, data exports,
  architecture docs and meeting notes. To use web pages, list their URLs in `_config/sources/links.md`.
  These are the **only** facts the deck may use. If something isn't in a source, the agent leaves a
  visible `[figure needed: ...]` placeholder rather than making up a number.

## Pointing your AI agent at it

Open the **instance folder** (the folder that contains `AGENTS.md`) as your workspace. Don't open a
parent folder. Each stage refers to other files by paths relative to its own folder, and the agent finds
its entry point at the root.

| Agent | How it picks up the workflow |
| --- | --- |
| Claude Code (CLI or VS Code / JetBrains extension) | Start it in the instance folder (`cd <instance>` then `claude`, or open the folder in the IDE). It loads `CLAUDE.md`, which loads `AGENTS.md`. |
| OpenAI Codex CLI, OpenCode, Cursor, GitHub Copilot agent mode, other tools that read `AGENTS.md` | Open the instance folder as the project or workspace. These tools read `AGENTS.md` at the root. |
| Any other agent or chat tool | Tell it first: *"Read AGENTS.md, then CONTEXT.md, and follow them."* It must be able to read and write files in the folder. |

Then run one stage at a time:

```text
Run stage 01_brief-sources.
```

The agent reads `stages/01_brief-sources/CONTEXT.md`, does the work, writes to that stage's `output/`
and stops. Review the output and edit it in place if needed. Then ask for the next stage. If a session
loses track of where it is, ask it to reread `AGENTS.md` and `CONTEXT.md` and list which stage outputs
already exist.

The build stage, `05_build`, has to create a `.pptx` file. Make sure your agent can do that, for
example with Python and `python-pptx`, or with a PowerPoint skill or plugin.

## The workflow

```text
01 Brief & sources -> 02 Ghost deck -> 03 Mockup & gaps -+-> 04 Write (quality loop) -> 05 Build -> 06 Retro
        ^                                                |
        +------- gaps open: add sources, rerun 01-03 ----+
```

The deck is built **argument first**:

1. The storyline is fixed before any slide is designed.
2. Every block on every slide is given a job.
3. Content is written from cited sources only.
4. Brand is applied last.

### Stage by stage

| Stage | What it does | What it needs (inputs) | What it produces | Your check before the next stage |
| --- | --- | --- | --- | --- |
| `01_brief-sources` | Turns your brief into a structured brief with a one-sentence key question, then logs every source and pulls usable facts with page references and verbatim excerpts. Settles the brand: existing package, your links, a quick search, then questions | `_config/brief.md` (including the Brand field), `_config/sources/`, `_config/brand/` (plus deck types, citation rule) | `brief.md`, `source-register.md`, `brand/` (profile, sources, assets) | Is the key question the one the audience actually has? Is the ask right? Skim the facts for misreads. Check the brand sources and answer any open questions. |
| `02_ghost-deck` | Writes the storyline: one row per slide with its role, its intent and a full-sentence headline that makes a claim; figures only from the fact table. Lists the archetypes that fit each slide | 01's `brief.md` and `source-register.md` (plus deck structures, slide roles, archetype catalog) | `ghost-deck.md` | Read only the headlines. Would the audience know what to think and do? Reorder, rewrite or cut. |
| `03_mockup-gaps` | Picks a layout for each slide, labels every block (point, form, evidence status, source), draws a grey-box mockup starting from each layout's archetype, and lists missing evidence | 01 and 02 outputs (plus slide layouts and archetypes, diagram standards, quality rules) | `mockup.md`, `mockup.html`, `gaps.md` | Open `mockup.html`, read `gaps.md`. Either **gather and loop** or **accept and fill** (see below). |
| `04_write` | Writes the content of every block from facts in the register only, with a superscript citation on each figure, source footers and speaker notes. Then runs a quality loop: reviews and revises every line until it is clear for this audience, in the brand's tone and your writing style, without changing a fact | 03's `mockup.md` and `gaps.md`, 01's register, brief and brand tone of voice, `_config/writing-style.md` (plus citation rule, quality guidelines) | `deck-content.md`, `write-log.md` | Spot-check at least three figures against the register. Read a few slides as the audience would, then the log: undo any revision that changed meaning. |
| `05_build` | Builds the deck: role layouts, your brand theme, native charts and diagrams, live footer links, speaker notes; then checks it against the quality rules and saves a reusable brand package | 04's `deck-content.md`, 03's `mockup.md`, 01's brief and `brand/` | `<deck-name>.pptx`, `build-check.md`, `brand-package/` | Open the deck, read the headlines in slide sorter view, and click three footer links. Save the brand package for reuse. |
| `06_retro` | Records what worked, what each stage's instructions got wrong, how many loop rounds ran, and which layouts were missing; proposes layouts to add to the archetype library | all stage outputs | `retro.md`, `layout-candidates/` | Edit it. It feeds the next version of the template. |

### The evidence loop

`03_mockup-gaps` usually ends with open gaps. Each row in `gaps.md` is a specific request, for example a
particular figure for a particular slide, from a likely source. You then do one of two things:

- **Gather and loop.** Add what the gap list asks for to `_config/sources/`. Then rerun `01`, `02` and
  `03` in order: new sources get registered, headlines change if the evidence changes them, and the gap
  list is redrawn. A rerun replaces that stage's output.
- **Accept and fill.** Mark each remaining gap "accept as placeholder" in `gaps.md`, then run `04_write`.
  Accepted gaps stay visible in the finished deck so nobody presents them by accident.

Research to fill gaps happens outside this workflow. Bring the results back as sources.

### Slide archetypes

`_config/layouts/` holds one grey-box archetype per slide layout (L01 to L20): title and ask, executive
summary, claim and one chart, options comparison, roadmap, status scorecard, current versus target, and
so on. Open `_config/layouts/index.html` in a browser to see them all. Stage 3 starts every mockup slide
from its layout's archetype, so mockups look the same from deck to deck. The rule for each layout is its
row in `_config/slide-roles-and-layouts.md`.

**Tags.** `_config/layouts/catalog.md` tags every archetype:

| Tag | What it holds |
| --- | --- |
| Roles | the slide roles it serves |
| Intents | what a slide using it is there to do, from a fixed vocabulary: `prove-claim`, `compare-states`, `choose-option`, `explain-flow` and so on |
| Evidence form | the form it shows the evidence in |
| Deck types | the deck types it suits |
| Use when | one line that tells it apart from similar archetypes |

Stage 2 tags each slide in the ghost deck with an intent and lists the archetypes whose role and intent
match, best first, or `none`. Stage 3 picks from that list. As the library grows, every new archetype
gets tagged, so later ghost decks find it automatically.

The library grows from real decks. When a slide needs a layout the library doesn't have, stage 3 draws
it from scratch and marks it `new layout`. If it works, or you reshape an existing archetype in a way
worth keeping, stage 6 saves that frame, without the deck's content, in
`stages/06_retro/output/layout-candidates/`. To add it to the template:

1. Put the frame in `_config/layouts/`, named for its ID. A new layout takes the next free number (L21,
   ...). A variant of an existing one takes a letter (L03b).
2. Add its row to `_config/layouts/catalog.md` with its tags (the retro proposes them). If it needs an
   intent the vocabulary doesn't have, add the intent there with a definition.
3. Add its block spec to `_config/slide-roles-and-layouts.md`.
4. Open a pull request on the template.

The retro also proposes tag changes, for example when you chose an archetype the ghost deck didn't list.

### Adding an archetype from a slide you like

If you find a slide whose layout works (in another deck, a report or a website), you can add its
structure to the library:

1. Put the slide in `_config/layouts/intake/` as a screenshot, a PDF page or a `.pptx`. Optionally add a
   short note on what you liked about it. The folder is gitignored, so the original is never committed.
2. Ask your agent: *"Add the slide in `_config/layouts/intake/` to the archetype library, following
   `setup/add-archetype.md`."* Your agent needs to be able to read images, or `.pptx` files, for this.
3. The agent breaks the slide down in `intake/breakdown.md`:
   - the headline pattern;
   - each block's job, form and share of the slide;
   - the reading order;
   - what gets the emphasis;
   - how dense it is;
   - the one-line messaging pattern (for example "claim, then one comparison that proves it, then the
     consequence").
4. It maps the slide to a role and intents from the catalog. Then it compares it with the closest
   existing archetypes and decides one of:
   - a **variant** of an existing one (L03b);
   - a **new** archetype (L21);
   - a **tag change** to an existing archetype that already has this structure;
   - **not worth adding**.
5. It drafts the grey-box archetype and its proposed catalog and block-spec rows in `intake/`, and stops.
   Open the draft and check it.
6. When you approve, it adds the archetype to `_config/layouts/`, the catalog, the block specs and the
   index page, and you open a pull request on the template.

The archetype keeps only the structure and the messaging pattern. The slide's text, numbers, logos,
colors and fonts are replaced with placeholders, so it's safe to add a slide from another company's deck.
Run this in the template repo (or your own copy of the template) so every later deck gets the new
archetype.

Archetypes are structure only. They carry no brand, so one library serves every brand.

### The citation rule

Every number, date, name or factual claim on a slide has a superscript that points to a footer line on
the same slide. Each footer line gives the source document's title and link. Nothing is invented at any
stage. See `_config/citation-rule.md` for the full rule and its edge cases.

## Known limits

- `05_build` names the file it must produce but not the tool that produces it. Trial runs will decide.
- The brand search needs an agent with web access. Without it, or for internal brand sites, stage 01
  asks you instead.
- The five citation edge cases (E1 to E5) in `_config/citation-rule.md` are proposals that haven't been
  confirmed yet.
- The reading-density defaults in `_config/quality-guidelines.md` are starting values, not values taken
  from a published source.
- `docs/design.md` links to reference pages hosted on claude.ai. They may not open from every account.
  The workflow doesn't depend on them.

## Improving the template

Record lessons from each deck in its `06_retro` output. Make changes to the template itself through a
branch and a pull request. Keep project, client and personal data out of the template repo.
