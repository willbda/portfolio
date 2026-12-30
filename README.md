# David Williams — Portfolio

Four projects, one common thread: each started with a problem I wanted solved.

- **A grant intelligence platform** I built for me and my colleagues at ServeMinnesota — replacing hours of manual cross-referencing with structured queries, and a web app that makes years of institutional knowledge quickly and deeply queryable for non-technical colleagues.
- **Happy to Have Lived**, an app on the App Store that starts from what you value, helps you set goals that serve it, and keeps a record of what you did. It grew out of a practice I have followed since spring 2025.
- **Ample Margin**, a departure planner built with time blindness in mind. It tells you when to start getting ready, when to leave, and how fast you would need to go.
- **An ambient three-slot intention keeper** for iOS, iPadOS, watchOS, and macOS. Three short lines — the few things you want to keep in front of you today — visible from the lock screen, the watch face, and the menu bar, so you walk past them rather than open the app.

I'm a self-taught programmer with a Ph.D. in Philosophy. Each of the projects began from a workflow I was close enough to see clearly. Details about my background, stack, and how to reach me are at the bottom of this page.

## What's Here

### `grant-management-system/`

**A grant intelligence platform for a team managing a public-funding portfolio.**

*Status: built between spring 2025 and mid-2026 for the development team at ServeMinnesota, and wound down when I left in July 2026. It worked, but I had not earned the institutional buy-in that would have carried it forward, so I documented it and handed it over for the team to decide what to keep. What follows describes the system as built. All screenshots are rendered against a synthetic mock database — no real funder, staff, or program names appear.*

Before this system, answering "which funders support literacy programs in Hennepin County?" meant hours of manual cross-referencing across a CRM, a spreadsheet, and a shared drive full of nested folders. Preparing for a funder meeting meant opening six tabs and hoping you remembered which subfolder had last year's report. Prospecting meant gut instinct and institutional memory.



#### What it does

The system consolidates grant data from four sources — Google Sheets task tracking, a Bloomerang CRM, thousands of documents on a shared drive, and IRS 990 filings — into a single SQLite database with full-text search, geospatial queries, and analytical views.

A development officer uses it to:
- Search across thousands of narrative documents by keyword and see highlighted snippets
- Ask which funders have historically supported a specific program area, and how much they gave
- Map service sites against funder territories to find geographic alignment
- See team workload distribution, deadline heatmaps, and win rates by fiscal year
- Track the full lifecycle of an opportunity from prospect through award to report

A program director or executive can use the same data for a different purpose — portfolio concentration analysis, pipeline value against fiscal-year targets, win rates year over year — without needing a custom report. The Pareto view at the bottom of the walkthrough is one example: the chart and the SQL that produced it are displayed side by side so the user can see exactly what claim is being made. This pattern is currently a development convenience, but I expect it to be useful for non-technical analysts who want to see — and sometimes tweak — the underlying logic.

#### A walkthrough

| | |
|---|---|
| ![Dashboard](grant-management-system/screenshots/01-dashboard.png) | **Dashboard.** Tasks across the active pipeline, ordered by deadline. The header totals summarize pending requests and active awards so the team starts each day with a single view of where their attention needs to go. |
| ![Opportunity — awarded](grant-management-system/screenshots/05-opportunity-awarded.png) | **A funded opportunity, stitched across sources.** The record timeline shows proposal submitted → awarded → interim report, each row originating in a different system. The file drawer on the left is the matching folder from the shared drive, linked to the opportunity automatically. |
| ![Opportunity — prospect](grant-management-system/screenshots/04-opportunity-prospect.png) | **A prospect under evaluation.** The same layout, earlier in the lifecycle: a concept memo extracted from a proposal draft shows on the right, along with the funder's service area, to help decide whether to pursue. |
| ![Map — site partners](grant-management-system/screenshots/07-map-site-partners.png) | **Geographic alignment.** Service-site locations rendered against funder territory polygons. Click a county cluster to see which partners sit inside a specific funder's footprint — useful for prospecting and for fit arguments in proposals. |
| ![Documents — extracted text](grant-management-system/screenshots/09-documents-extracted-text.png) | **Full-text search across the document corpus.** Every PDF, .docx, .xlsx, and .pptx in the shared drive is text-extracted and indexed. Previews render inline so the user rarely needs to open a file to find what they're looking for. |
| ![Portfolio Pareto](grant-management-system/screenshots/10-portfolio-pareto.png) | **An analytical view with its query.** The Pareto curve shows portfolio concentration — the top handful of funders account for most awarded dollars. The SQL that produced it sits directly beneath, so the reader can see exactly what the chart is claiming. |

Additional views: [opportunities list](grant-management-system/screenshots/02-opportunities-list.png), [team workload analysis](grant-management-system/screenshots/06-team-workload.png), [document browser](grant-management-system/screenshots/08-documents-browser.png).

#### The core design problem

The four source systems use different vocabularies, different structures, and different identifiers for the same things. A funder might appear as "Gates Foundation" in the spreadsheet, "Bill & Melinda Gates Foundation" in the CRM, and live inside a folder called `Gates_2025/`. A proposal status might be "1. Awarded" in one system and "awarded" in another. A single grant application can span a task-tracker row, three CRM interaction notes, a folder of drafts, and an eventual award letter — none of which know about each other.

The system's job is to make those related records *act* like one thing without flattening the differences between them.

The approach is **config-driven** rather than code-driven. Field mappings, status translations, and program lookups live in database tables. Adding a new source means adding rows, not writing Python. The same ETL SQL handles every source because the variation is all in the config.

On top of the normalized facts, **domain entities** provide the business model. Organizations have canonical identities with alias resolution. Opportunities group related records across systems. The database enforces these relationships; the application code trusts them.

#### Architecture highlights

The two ideas most worth calling out:

**Two-tier fact table pattern.** Every record from every source becomes a header row plus a small set of child rows (titles, statuses, dates, amounts, programs, notes). A CRM interaction and a Writing Schedule task look nothing alike as source shapes, but they normalize into the same hierarchy. New sources don't require schema changes; nullable columns don't accumulate; queries against the header table work across everything.

**SQL views as the structural contract between database and application.** All multi-table reads go through views. A Python `ViewTable` class fuses the typed dataclass and the SQL metadata into a single declaration — column mismatches are caught at construction time, not at query time. The composable `Query` builder and `ColRef` DSL then let analytical code reference columns symbolically instead of by string.

**Stack:** Python 3.12, Flask, SQLite (WAL mode), SpatiaLite, Jinja2, Alpine.js, Plotly, Leaflet

#### What I'm working on next

The structured data layer solves one half of the problem — records and their relationships. The other half lives inside the narrative documents themselves: mission statements, theories of change, outcome evidence, program descriptions, refined over a decade by dozens of colleagues across hundreds of proposals and reports. I've created a pipeline that allows for efficient full-text search over that material, but this is still limited to keywords, lemmas, and stems. 

Before writing a new proposal, we review past work — to reconcile our language with the current state of our programs, to reuse what has already been refined, and to avoid re-answering questions that similar funders have asked before. Wording across proposals is different enough that a grantwriter responding to a new RFP typically has to remember which past proposal contained the best version of the most relevant answer. I've been working to reduce this cognitive overhead by extending the current system with natural language processing. I intend to make our institutional knowledge queryable by meaning, not just by surface wording.

The core problem is ontological. *"What is your mission statement,"* *"state your organizational mission,"* and *"briefly describe the purpose of your organization"* are three funders asking the same question. You and I know that; conveying that knowledge at the level of the data requires really understanding something durable about the question being asked. Until the system can represent that sameness, the answer stays scattered across a decade of submitted proposals in varying phrasings.

The plan:

1. **A taxonomy of recurring prompts** — funder questions clustered by the underlying thing being asked, not by surface wording.
2. **A canonical-answer registry** — for each prompt class, the current best version of our answer, with provenance back to the documents that refined it over time.
3. **Retrieval-augmented drafting** — given a new funder question, the system proposes the closest canonical answer, the three prior submissions it derives from, and a starting draft the writer can revise rather than write from scratch.

This is a direct continuation of the impulse behind GMS: make a decade of institutional knowledge legible and reusable, rather than locked in the muscle memory of whoever happens to still be on the team.

#### Explore further

- [`architecture.md`](grant-management-system/architecture.md) — system design, data model, query DSL, and design decisions
- [`etl-pipeline-overview.md`](grant-management-system/etl-pipeline-overview.md) — how data flows from raw sources to structured, searchable records
- [`sample-queries.sql`](grant-management-system/sample-queries.sql) — analytical queries against the database, including the Pareto query shown above


### Happy to Have Lived

**A goal-planning app that starts with what matters, not what's due.**

*On the [App Store](https://apps.apple.com/app/id6755055036), free, in English, French, German and Spanish.*

Happy to Have Lived starts with a question: what do you value? You name what matters to you, set goals that serve it, and set down what you did. Over time you can notice how what you do connects to what matters. There are no points to earn and no streaks to protect.

#### Why this exists

The app grew out of a practice I have been running on myself since spring 2025. Every ten weeks or so I pick a theme, set a small number of goals, keep track, and look back. It held up well enough that I wanted to give it a proper home beyond a spreadsheet and a Dataview dashboard.

The design comes from what I noticed about habit apps and trackers: they were good at reminding me to do things, and said little about whether those things were worth doing. Happy to Have Lived turns the order around. Values come first, goals serve values, actions serve goals, and looking back shows whether daily life and stated values are in the same room.

A **season** is a stretch of time with a name and a theme: ten weeks, a semester, the months until a move. It is long enough for real progress and short enough that the end is in sight.

#### What it does

- **Name what matters.** A value can be as specific as being present with your kids or as broad as integrity, in your own words.
- **Give a season its shape.** Choose the goals that belong to it. When it ends, decide which to carry on, which to rest and which are finished, and keep one thing to remember.
- **Hold what you expect of yourself.** Goals, milestones, commitments and obligations are kept apart, and you name your own measures.
- **Set down what you did.** Log an action and link it to one goal or several. Workouts, sleep, mindful minutes and mood entries can come in from Apple Health.
- **Look back.** See where your time went, which values it served, and what you wrote along the way.
- **Close at hand.** Home Screen widgets, Apple Watch, Siri, Shortcuts and Spotlight.

There is no account, no advertising and no analytics in the app. ([Privacy policy](happy-to-have-lived/privacy-policy.md), [support](happy-to-have-lived/support.md))

#### Screenshots

All screenshots use an invented season.

| Now | Plan | Reflect |
|:-:|:-:|:-:|
| ![Now](happy-to-have-lived/screenshots/iphone/01-now.png) | ![Plan](happy-to-have-lived/screenshots/iphone/02-plan.png) | ![Reflect](happy-to-have-lived/screenshots/iphone/03-align.png) |
| What you owe and what you are working toward | This season and its goals | Where your time went |

| Look back | Close the season | A card to keep |
|:-:|:-:|:-:|
| ![Look back](happy-to-have-lived/screenshots/iphone/04-record.png) | ![Close the season](happy-to-have-lived/screenshots/iphone/05-close-season.png) | ![A card to keep](happy-to-have-lived/screenshots/iphone/06-card.png) |
| Finished goals, past seasons, your words | Carry on, rest or finished | Something to share, if you like |

**On Apple Watch**

| Goals | Log an amount | Logged |
|:-:|:-:|:-:|
| <img src="happy-to-have-lived/screenshots/watch/01-goals.png" alt="Goals" width="200"> | <img src="happy-to-have-lived/screenshots/watch/02-log.png" alt="Log an amount" width="200"> | <img src="happy-to-have-lived/screenshots/watch/03-logged.png" alt="Logged" width="200"> |
| The season at a glance | Count it where you are | Undo if you need to |

**On iPad**

| Now | Plan |
|:-:|:-:|
| ![Now](happy-to-have-lived/screenshots/ipad/now.png) | ![Plan](happy-to-have-lived/screenshots/ipad/plan.png) |
| Today | The season |

#### Architecture

This is the project where I went deep on Swift and domain modeling. Unlike Ample Margin (where I prioritized shipping), Happy to Have Lived is where I practiced building a real data model from first principles — asking what a goal actually *is*, what it means for a value to connect to an action, how to represent progress without flattening it into a percentage.

Three-layer Swift Package Manager structure with normalized SQLite models (via SQLiteData, built on GRDB), a centralized `@Observable` DataStore that bridges database observation to SwiftUI, and on-device language generation via Apple Intelligence. The database pushes changes, the store holds state, views react automatically.

**Stack:** Swift 6.2, SwiftUI, SQLiteData, GRDB, CloudKit, HealthKit, WidgetKit, WatchConnectivity, Apple Intelligence (Foundation Models), App Intents

### Ample Margin

**A departure planner for people who lose track of time.**

*On the [App Store](https://apps.apple.com/app/id6759641102) under its first name, RunningBehind. The screenshots below show Ample Margin, the next version, which is waiting for App Store approval.*

"Leave in 15 minutes" is easy to say and hard to feel. Ample Margin works backward from when you need to arrive and tells you when to start getting ready, when to leave, and how fast you would need to go.

#### Why this exists

Someone close to me lives with time blindness. The problem isn't not knowing when to leave. It's that "20 minutes" and "2 minutes" feel the same until it's two minutes too late. A pace is something your body understands: an easy stroll, a brisk walk, almost a jog.

#### How it works

You pick a place, say when you need to arrive, and choose how you are travelling. The things you do before leaving count too: shoes, keys, water bottle. Add them as steps, check them off, and the app keeps the leave-by time honest. Once you're moving, it shows your estimated arrival and your pace against the pace you need. It never scores you and never scolds.

**Key features:**
- Get-ready and leave-by times, with the pace needed
- A checklist of steps, each with its own length
- Your own travel modes and paces, such as "With the dog"
- Lock Screen Live Activities and Apple Watch
- Calendar events, if you connect them, suggest places you're already going
- A history of where you've been and where the time went

#### Screenshots

All places and trips shown are invented.

| Plan | Getting ready | On the way |
|:-:|:-:|:-:|
| ![Plan](ample-margin/screenshots/iphone/01-plan.png) | ![Getting ready](ample-margin/screenshots/iphone/02-getting-ready.png) | ![On the way](ample-margin/screenshots/iphone/03-on-the-way.png) |
| When to start and when to leave | Steps counted in | Pace now against pace needed |

| Lock Screen: a step | Lock Screen: on the way |
|:-:|:-:|
| <img src="ample-margin/screenshots/iphone/04-lock-ready.png" alt="Lock Screen: a step" width="300"> | <img src="ample-margin/screenshots/iphone/05-lock-journey.png" alt="Lock Screen: on the way" width="300"> |
| The next step, with a Done button | Arrival at a glance |

| Pick a place | Places | Modes | History | One journey |
|:-:|:-:|:-:|:-:|:-:|
| ![Pick a place](ample-margin/screenshots/iphone/06-pick-a-place.png) | ![Places](ample-margin/screenshots/iphone/07-places.png) | ![Modes](ample-margin/screenshots/iphone/08-modes.png) | ![History](ample-margin/screenshots/iphone/09-history.png) | ![One journey](ample-margin/screenshots/iphone/10-journey-detail.png) |
| Recent and saved | Kept close | Your own paces | Where you have been | Where the time went |

**On Apple Watch**

| A step | Start | On the way |
|:-:|:-:|:-:|
| <img src="ample-margin/screenshots/watch/01-step.png" alt="A step" width="200"> | <img src="ample-margin/screenshots/watch/02-start.png" alt="Start" width="200"> | <img src="ample-margin/screenshots/watch/03-on-the-way.png" alt="On the way" width="200"> |
| Check it off | When to get ready | When to arrive |

**On iPad**

| Plan | Getting ready | On the way |
|:-:|:-:|:-:|
| ![Plan](ample-margin/screenshots/ipad/plan.png) | ![Getting ready](ample-margin/screenshots/ipad/ready.png) | ![On the way](ample-margin/screenshots/ipad/journey.png) |
| Plan the trip | Work through steps | Follow along |

#### Built with AI

Ample Margin was built primarily through prompting — Claude Code writing Swift while I focused on product decisions, scope discipline, and shipping. This was a deliberate choice: unlike the Grant Management System, where I went deep on architecture and data modeling, here the goal was to define a narrow feature set, get to the App Store, and learn what it takes to maintain a shipped product.

What I practiced: describing intent clearly enough to produce usable code, recognizing when generated code was structurally wrong even when it compiled, and saying no to features that didn't belong in v1.

Currently used daily by the person I built it for.

**Stack:** Swift 6.2, SwiftUI, GRDB, SQLite, MapKit, Core Location, EventKit, ActivityKit, WatchConnectivity

Read more: [`building-with-ai.md`](ample-margin/building-with-ai.md) — prompting strategy, what I learned, and the user story. [Privacy policy](ample-margin/privacy-policy.md).

### Just These Things

**An ambient three-slot intention keeper for the things you want to walk past, not open an app to find.**

Just These Things holds three short lines — *be kind*, *finish the letter to dad*, *walk slowly*. They appear on the iPhone lock screen, the Apple Watch face, the iPad lock screen, and the Mac menu bar. The same three slots, in five densities, none of them shouting. You don't open the app to be reminded; you walk past them.

#### Why this exists

I keep ending up with a single working note that gets shorter as the day goes on — the few things I want to keep in front of me. Reminders apps are good at scheduling and bad at *standing*; widgets are good at standing and bad at being editable; sticky notes are good at standing and editable but only if you happen to be at your desk. I wanted something that did all three: small, persistent, edited from anywhere, present on every surface I look at.

The product commits to **three slots**. Not a list, not a stack, not a project — a shelf. When the shelf is full, replacing one means deciding what comes off, and that small editorial decision is the point.

#### Screenshots

| A blank page | Three things |
|:-:|:-:|
| <img src="just-these-things/screenshots/01-empty.png" alt="A blank page" width="300"> | <img src="just-these-things/screenshots/02-three-things.png" alt="Three things" width="300"> |
| Begin whenever you're ready | Kept where you can see them |

#### How it works

The contents of the three slots live in a SwiftData store synced through the user's private CloudKit database, so the same three lines appear on every signed-in device within seconds. The watch gets a separate, denormalized read model pushed via WatchConnectivity — fast to render on the small surface, written to its own SwiftData container so widget timeline reloads don't contend with the main app's writes.

Editing is intent-driven. The same `SetSlotIntent` backs the in-app editor sheet, Siri ("set thing two to *finish the letter*"), the Shortcuts app, and Spotlight — one App Intent, one validation path, one place where the cardinal voice rules live. Slot indices translate at the boundary: the user thinks 1-based (i / ii / iii); the repository is 0-based.

The brand and the app are designed together. Newsreader italic, ink on bone paper, three earth-tone dots between square brackets — the bracket as the holding shape, the contents as the few things. The icon decomposes into layered SVGs for Icon Composer so the bezel light, depth, and Liquid Glass treatment apply consistently across iOS 26 and macOS 26.

**Stack:** Swift 6.2, SwiftUI, SwiftData (+ CloudKit), AppIntents, WidgetKit, ActivityKit, WatchConnectivity, Icon Composer

Not released yet. The iPhone app works; the widgets, watch and iCloud sync are built and still need testing on real devices.

[`privacy-policy.md`](just-these-things/privacy-policy.md)

## Technical Stack

- **Languages** — Python, SQL, Swift
- **Backend and data** — Flask, SQLite, SpatiaLite, GRDB
- **iOS** — SwiftUI, HealthKit, AppIntents, ActivityKit, MapKit
- **Frontend** — Jinja2, Alpine.js, Plotly, Leaflet
- **AI-assisted development** — Claude Code in daily production use; prompting strategy and scope discipline

## About Me

I was Development Manager at ServeMinnesota from 2021 to 2026. The systematization instinct was there from the beginning: first as Word documents and shared spreadsheets, then — starting in 2025 — as real tools. I taught myself JavaScript, then Python, SQL, and Flask; later Swift and domain-driven design. GMS is the fullest expression of that work so far.

My supervisor described the through-line in my 2025 review better than I could: *"I see your drive for learning and process improvement — regularly noticing pain points and asking yourself and others how we might adjust our processes to reduce those pain points and find better approaches."* The systems I build are infrastructure for team capability, not side projects. I also recognize my growing edge: thinking about structure can make simple things slow, and it's easy to get absorbed in a solution's internals when what's wanted is a plain explanation and a clear next step. I work on it.

In October 2024, I defended my Ph.D. in Philosophy at Johns Hopkins (*Six Attempts to Make Sense*). The philosophy background is part of how I approach software: I treat the vocabulary of a problem as something that deserves care before any code is written against it.

Native English, fluent French. Based in Geneva, Switzerland.

I learn domains by inhabiting problem spaces and asking questions; I build systems by modeling them honestly. My work sits at the intersection of data infrastructure, domain-driven design, and clear writing.

[LinkedIn](https://www.linkedin.com/in/williamsbdavid/) | williamsbdavid@gmail.com
