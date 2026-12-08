# Business app design spec

Version 1.0. One document for a coding agent building a UiPath business app on Apollo Vertex. Read all of Part 1 and Part 3 before designing. Look things up in Part 2 as you build.

Apollo Vertex is UiPath's design system for business-user experiences. This spec is for apps generated in Cartographer. It says how to use Vertex to lay out an app; the product spec says what the app contains.

| Part | What it holds | Rule numbers |
| --- | --- | --- |
| **Part 1. Rules** | How to structure the app: setup, levels of information, navigation, templates, surfaces, density, grouping, actions, feedback, states, components, text, AI output, a self-check, and review rounds. | L, N, P, SF, D, G, A, F, E, C, T, AI, R |
| **Part 2. Patterns** | Which arrangement of Vertex components to use for each screen and feature. | 3.1 to 9.4 |
| **Part 3. Apollo Vertex rules** | Every usage rule the Apollo Vertex documentation states, as read at one version. | V1 to V124 |

**Which source wins.** The skills that ship with the installed version of Apollo Vertex come first. Part 3 is a snapshot of the same guidance and comes second. Part 1 comes third, except where a rule in Part 1 says it departs from Vertex on purpose.

Numbers and limits in Part 1 come from the reference apps listed at the end of Part 2. They are limits, not targets.

**Screen size.** These apps are designed for laptop and larger screens, from 1280 px wide, and must also work on a tablet, from 768 px wide. Phone layouts are out of scope: do not design, build or test them (SF7).

**Vocabulary.** This spec uses Vertex's four layers. A **template** is the floor plan of a kind of page and declares its **regions**. A **surface** is a panel that fills a region and owns how it resizes, collapses and scrolls. A **pattern** is the ready-made content on a surface. A **component** is a basic part such as a button or an input.

## Part 1. Rules

### How to work

Follow these seven steps in order.

1. **Make sure you are on the latest Apollo Vertex.** Do this every time you start work on an app, including before a revision. Check the version the project has against the current published `@uipath/apollo-vertex`. If the project has none, or an older one, install or update to the current version by following Vertex's own setup: its `setup` skill, or the agent prompt on its Getting started page. That installs the peer dependencies, imports the stylesheet and sets up the Vertex agent skills. Then read the skills that ship with that version, because components and rules change between versions. If the setup step that registers the skills is refused, read them from the package itself, in `node_modules/@uipath/apollo-vertex/skills`, and carry on. Write the version you built on at the top of `NOTES.md`. The person using Cartographer never installs anything by hand. If setup fails, stop and report what failed. Do not continue on a partial install or an older version.
2. **Read the inputs.** The process knowledge (OKF), the product spec, and this document. Load the Apollo Vertex skills `use-vertex-components` and `vertex-component-catalog`. They are part of this spec. Use only what the installed version exports and documents.
3. **Write the screen plan** (see Levels of information) before writing any UI code. Save it as `SCREEN-PLAN.md`.
4. **Pick a pattern for every screen and feature** from Part 2. Use the order of preference in rule C2.
5. **Build.**
6. **Run the self-check** at the end of Part 1 and fix what fails. Check the running app, not only the source: as each role, open every page, every tab, every collapsed region, every sheet and dialog, and read the text stored in records (activity, messages, history). Do not report a check as passed for a place you did not open. Record anything you could not satisfy in the gaps log (see Components).
7. **Run the review rounds** (see Review rounds). Ask the user how many before you start building.

### What each document decides

| Decided by | What |
| --- | --- |
| **Apollo Vertex** | Every component, variant, colour, type size and spacing value. You build only with what Vertex ships. |
| **The product spec** (with the OKF) | Which users the app serves. Which pages and sections it has. Which features, and their priority. The level of each item on each screen. What each screen is about and the order of the user's task. Which fields are table columns. Which screens have action buttons. What the home page contains. |
| **This spec** | The app shell. The templates and their regions. How much each region holds. How content is grouped and ordered when the product spec does not say. How states, errors and AI output are shown. |

- Where the product spec is silent, decide from the OKF and record what you chose in the gaps log.
- Where the product spec asks for more than a limit here allows, **the limit in this spec wins.** Keep everything the product spec asks for in the app: move what does not fit down one level (D5), so it is still reachable, and record the conflict in the gaps log. Never drop a feature to meet a limit.
- Where the product spec names components to build with, treat that as a suggestion. Vertex and this spec decide components.

Do not assume a case-management app. Choose the kind of app the process needs.

### Levels of information

Every item on a screen has one level. The product spec assigns levels. If there is no product spec, or it does not cover a screen, assign them yourself using the tests below.

| Level | Test | Where it goes |
| --- | --- | --- |
| **Primary** | The user cannot do the job on this screen without it. | Always visible, in the header and the main area. |
| **Secondary** | It supports the decision, but the user can start without it. | Visible in the designated secondary area. It must not compete with primary content. |
| **Tertiary** | It is reference, needed occasionally. | On request: behind a tab, a side panel, an expand or a menu. |

A level belongs to an item **on a given screen**. The same item can be primary on a detail page and a single column in a list.

#### The screen plan

For each screen, write a table like this before building. It is the hand-off between the product spec and the layout.

| Screen | Template | User | Job on this screen | Primary | Secondary | Tertiary | Primary action |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Request | Detail | Clinical coordinator | Decide whether the record meets the policy | Patient, service, date of service, criteria with verdicts | Evidence document, agent summary | Activity, full request details | Approve and submit |

- **L1.** Every screen has exactly one job, stated in one line. If you need "and", split the screen.
- **L2.** Every item on a screen appears in exactly one level column.
- **L3.** If the product spec assigns a level, use it. Do not promote or demote items on your own judgment.
- **L4.** If a region cannot hold everything assigned to its level, apply the overflow rule (D5) and note it.

### Navigation

- **N1.** Use the Vertex shell. With **three or fewer** top-level sections, use the top bar (`variant="minimal"`). With **four or more**, use the sidebar (the default). Count the sections in the screen plan before choosing. Use `ApolloShell` as shipped unless N6 applies. Choose one shell form for the whole app, so it does not change when the user switches role: count the sections of the role that has the most.
- **N2.** No more than five sections at the top level. When a role needs more, keep the sections it uses every day at the top level, in the product spec's order, and put the rest in labelled groups below them (for example "Insights", "Admin"). Sections inside a group do not count toward the five.
- **N3.** Order sections by how the user starts their day: the overview or home first, then the work lists, then reference and settings last.
- **N4.** Unless the product spec asks for it, do not add a second list of the same records under another name. If two sections would show the same records to the same user, merge them into one list with a filter or a tab. When the product spec does ask for a second list, it must group or filter the records in a way the first list cannot, and P15a applies to its counts.
- **N5.** Every section must serve a feature in the product spec or a step in the process. Nothing else gets a section.
- **N6.** The signed-in user, theme, language and sign-out live in the shell's user menu. Do not add a second user area. When the app lets a user switch role or view, that switch is the first item in the user menu ("Switch role"), above theme and language. The switch lists every role the product spec names. A role that this build does not include is shown disabled, with "Not in this build" beside it. `ApolloShell` has no slot for an extra menu item, so an app with a switch composes its shell from the Vertex `Sidebar` parts (pattern 3.2), follows T7 for the page background, and records it in the gaps log. `ApolloShell` also requires sign-in, which a sample build does not have. In a build without sign-in, show Sign out disabled with the reason beside it (A4). Show Language with the languages the build has.
- **N7.** Name a section after what it holds, in the user's words. Two sections must not have names a user could confuse.

### Templates

Every screen uses one of three templates. Do not combine templates on one screen. A page that the product spec gives several lists (for example Team, Agents and Channels) is one list template per section, under underline tabs (pattern 4.5).

#### List template

A table of records, one per row. Opening a row goes to a detail page.

- **P1.** A table of records (`DataTable`) is the whole page. Opening a row goes to a detail page. Do not show an open record beside a table. This does not apply to a table that is part of the record's own content, such as the line items of an order or the failed examples of an evaluation: that is a static `Table` inside the work card. A short record, such as a configuration item or a feedback entry, may open in a drawer (`Sheet`) over the list instead of on its own page. Never in a panel beside the table.
- **P2.** Up to **six** columns. Up to **eight** when the job of the screen needs it, with the reason in the gaps log. Never more than eight. Count every visible data column; a selection column and a row-menu column do not count.
- **P2a.** Each cell is a single line with one value. No second line, no stacked identifier under a name, no wrapping. If a column needs two values, it is two columns or one of them moves to the detail page. Exception: a cell that holds the evidence for a decision made on the same screen, such as the reason a check failed, may wrap to two lines.
- **P2b.** The product spec and the process knowledge (OKF) decide which fields are columns, including whether an identifier is one. Use what they say. Where they are silent, include a field only if the user needs it to pick the next record, leave out anything that reads the same on every row, and list the columns you chose in the gaps log so a subject-matter expert can correct them. A field that is not a column stays findable through search and visible on the detail page.
- **P2c.** Cells hold short values: a name, a date, an amount, a status. No descriptions or sentences in a cell. When the product spec asks for a sentence in a list, show one truncated line and give the full text on the page or sheet the row opens.
- **P2d.** When the table is too narrow for its columns, hide the lowest-priority columns behind the column chooser. Do not wrap, shrink the text or scroll sideways.
- **P3.** One status badge per row, plus at most one flag. No other badges in a row. If a row needs a further marker, it is plain text in its own column.
- **P4.** Above the table: a search field and up to three filters. Further filters go in a "More filters" sheet. Optionally one strip of up to four counts. When there are more than four groups to count, use one `Select` whose options carry their counts. Every filter control has a visible label. A filter that was applied from somewhere else, such as a count card or a link on Home, shows in the toolbar as a button that clears it.
- **P5.** If the page has a primary action, it is at the end of the `PageHeader`. Whether it has one comes from the product spec (A1).
- **P6.** Column choice and row menus are tertiary.

#### Detail template

One record or one piece of work. This is where work is done.

The template has two fixed regions and four optional ones. Switch on only the optional regions the task needs.

| Region | Fixed or optional | Holds | Level |
| --- | --- | --- | --- |
| **Header** | Fixed | What the record is and where it stands | Primary |
| **Main** | Fixed | The work | Primary |
| **Header summary** | Optional | A short band of facts, counts and recent activity under the header | Secondary |
| **Start panel** | Optional | Moving between items: a work queue, or navigation within the record | Secondary |
| **End panel** | Optional | What supports the decision: a source document, context, activity, an assistant | Secondary |
| **Drawer** | Optional | Detail on request, opening over main | Tertiary |

- **P7.** **Header**, in this layout by default:
  - at the start: the name, the identifier under it, a one-line description, then one line of up to four inline facts (for example created, due, last modified, assignee);
  - at the end: up to four labelled facts that say where the record stands (for example status, priority, stage, SLA);
  - below: one row of actions. At most one primary button, which takes the user to the record's open work (for example "Action needed: 4"). Up to two secondary buttons for actions on the whole record (for example add an action, pin). A destructive action, such as closing the record, as an outline button at the far end.
  - Decisions on a specific piece of work, such as approve or reject, are not in the header (A3).
  - You may use another header layout when the product spec or related documents call for it. Record the reason in the gaps log.
- **P8.** **Main**: one work card that serves the job of the screen. The primary action sits at the foot of this card, next to the choice it acts on (A3).
- **P9.** **Optional regions.** Each one must earn its place: name in `SCREEN-PLAN.md` what the user needs from it while doing the work in main. Start with none. One side panel is normal. Use both the start panel and the end panel only when the task needs to move between items and consult supporting content at the same moment, and record the reason in `SCREEN-PLAN.md`. Never more than one panel on each side.
- **P9a.** **Start panel.** For moving between items. When people work through a queue of actions, messages or requests one at a time, the queue is the Vertex `Inbox` pattern in the start panel, with the open item in main (V95). A queue used this way runs beside the header, from the top of the page, not inside the page below the header. Use a list template instead when records are compared across columns, sorted or paged.
- **P9b.** **End panel.** For what supports the decision in main. It must not repeat what main or the header already shows (D6).
- **P9c.** **Inside a panel,** modules are either stacked or tabbed. Do not mix the two in one panel. Stack up to three modules; use tabs for more, up to four tabs on one row. A fifth becomes a button in the panel header that opens a drawer.
- **P9d.** **Drawer.** A `Sheet` over main, for tertiary detail: a document, a long form, full history.
- **P9e.** **No charts in a side panel.** At panel width chart labels are cut off. Show the same figures as rows, largest first.
- **P10.** **Sections of a record.** Below the header, use tabs when the record has several distinct areas, as a case does (overview, details, actions, documents, activity). **No more than seven tabs.** The first tab is the overview. The product spec decides which areas a record has. A record with one job has no tabs. When the product spec asks for more than seven, the lowest-priority area becomes a button in the header that opens a drawer. On a record with tabs, the header summary (P11) sits at the top of the overview tab.
- **P10a.** **Two kinds of tabs, never swapped.** Tabs that switch between sections of a record are underline tabs. Tabs that filter one list or switch between two views of the same thing (for example All, Waiting, Done; or Invoice, Purchase order) are the tab group. Both are styles of the Vertex `Tabs`. Look up the underline style in the `vertex-component-catalog` skill; do not restyle `Tabs` yourself. If the installed version does not have it, the install is out of date: update Vertex (How to work, step 1).
- **P11.** **Header summary.** Up to three columns: details (up to seven facts), status (up to four counts and the AI summary), and recent activity (up to six entries). It can collapse, and starts collapsed when there is work to do in main. If `PageHeader` cannot show the header's facts without cutting them off, keep the name, identifier and description in `PageHeader` and put the facts in one band of labelled facts directly under it (pattern 5.1). Record it in the gaps log.
- **P12.** Inside the work card, up to three filters in a tab group.

#### Dashboard template

How the operation is going, for a manager. For a home page, use P17 to P19.

- **P13.** One headline insight with its trend, stated as a sentence.
- **P14.** Up to four metric cards and up to three charts. When the product spec asks for more, split the page into sections under underline tabs, each within these limits.
- **P14a.** One chart per row. Give categories short names that fit. A chart with more than one series has a key above it naming each series, in the theme's chart colours.
- **P15.** Every figure opens the records behind it. Where a chart cannot be clicked, give its card one "Open records" link per bar or series.
- **P15a.** **A figure and the list it opens must agree:** the same records and the same count. Where two views count differently on purpose, say so in one line on the page.
- **P16.** Filters for period and type are tertiary.

#### Home page

The first screen a role sees. It uses the dashboard template with the layout below. The product spec decides what it contains; this is the baseline when the product spec gives content but no layout.

- **P17.** At the top, one row of up to four counts for this role. Each count opens the records behind it (P15). If the product spec asks for a headline, it is one sentence above the counts.
- **P18.** Below the counts, the list of what this user needs to do next, across the full width. This list is the primary content of the page. Each row opens the work. For a role that oversees the work and has no queue of its own, such as a manager or director, the main content is where the work stands: the distribution the product spec asks for, as rows or one chart, each opening the records behind it.
- **P19.** Nothing else unless the product spec asks for it. If it does, add at most two more sections below the main content, within the dashboard limits (P13, P14). A home page answers "what do I do next" or, for a role that oversees, "where does the work need me". It is not a full dashboard.

### Surfaces

A surface is the panel that fills a region. Each kind behaves one way on every screen of the app.

- **SF1.** Main always keeps the most width, and is never narrower than 560 px. The end panel sits beside main only when the window is 1440 px or wider. Below that it opens as a drawer over main, with the same show and hide control. The start panel sits beside main from 1024 px, and below that it opens as a drawer too.
- **SF2.** Every side panel can be collapsed and reopened with a visible, labelled control (for example "Hide queue" and "Show queue"), and remembers its state for that user.
- **SF3.** Side panels can be resized by dragging. Main and each panel scroll on their own. The header does not scroll away with them.
- **SF4.** Spacing belongs to the surface, not to the pattern placed on it. A pattern looks the same whichever surface holds it.
- **SF5.** Name and place regions by **start** and **end**, never left and right, so a layout mirrors correctly in a right-to-left language (G5). Where a Vertex component only takes a physical side, as `Sheet` does, use its default side and record it in the gaps log.
- **SF6.** Vertex is adding surfaces and templates as components. Until the installed version has them, compose surfaces from `ResizablePanelGroup`, `Collapsible`, `Sheet` and `ScrollArea`.
- **SF7.** **Screen size.** Design for laptop and larger windows first, from 1280 px wide. The app must also work on a tablet, from 768 px wide. Phone layouts are out of scope: do not add them and do not test below 768 px.
  - At every width from 768 px up, nothing overflows the window or is cut off.
  - On a tablet, both side panels are drawers (SF1), tables hide their lowest-priority columns behind the column chooser (P2d), and regions laid out in columns, such as the count strip and the header summary, wrap onto more rows.
  - Use Vertex's grid and breakpoints for this (V20, V21), and let the Vertex shell and components respond to width as shipped. Do not write a separate tablet design.
  - Nothing depends on hover, because a tablet has none. Anything shown in a tooltip is also reachable by opening the item.

### Density

- **D1.** A screen shows primary content first. A user should be able to name the job of the screen within a few seconds.
- **D2.** A table of records never shares a screen with an open record (P1). On a detail page, show the work in main and switch on only the regions the task needs (P9). Many open panels are a sign that tertiary content has been promoted.
- **D3.** Stay within the capacities under Templates. They are limits, not targets. Use fewer when the content allows.
- **D4.** Long content goes behind progressive disclosure: a tab, a side panel, an expand or "show more".
- **D5.** **Overflow.** When a level holds more than its region allows, move the lowest-priority items down one level and record what you moved in the gaps log. Do not shrink text or add a second region.
- **D6.** Do not repeat the same fact in two regions of one screen.
- **D7.** **Keep the page balanced.** Do not leave a large empty area beside short content. Let a section span the full width, or place two short sections side by side. Do not add content to fill space.

### Grouping and order

How content is arranged inside a region. These are principles, so they hold for any customer's app.

- **G1.** **Group by the thing the facts describe.** A patient's facts together, a payer's facts together, an order's facts together.
- **G2.** **Order groups by the task.** What the user must look at or decide first comes first. The product spec states the order of the task; where it is silent, take it from the process steps in the OKF and record it in the gaps log.
- **G3.** **Order inside a group the same way everywhere:** what it is, where it stands, when it is due, who owns it, then detail.
- **G4.** **Keep one thing together.** Do not split one thing's facts across two regions, and do not put two things in one group without a heading for each.
- **G5.** **Follow the reading order of the language.** The most important item is at the start and the top. Use start and end, never left and right, in layout and in code: logical classes such as `ms-`, `ps-` and `text-start`. A layout must still read correctly when mirrored for a right-to-left language.
- **G6.** A group has a heading when a region holds more than one group. A group holds up to seven facts.

### Actions

- **A1.** At most one primary action per screen. The product spec and related documents decide which screens have action buttons. A screen with nothing to act on has no primary action.
- **A2.** Name an action with a verb and its object, so the user knows what will happen: "Submit to payer", not "Retry now" or "Continue". When the product spec gives a bare label ("Accept", "Dismiss", "Reassign"), add the object ("Accept suggestion", "Reassign action") and note the change in the gaps log.
- **A3.** A decision sits next to the content it acts on: at the foot of the work, directly below what the user is judging, with the primary button first and the alternatives beside it as outline buttons. A button that only takes the user to their work can sit in the detail header (P7). On a list or dashboard page a primary action is at the end of the `PageHeader`. On a form it is the footer. An action does not move between screens of the same type, and it is not repeated in a second place. On a long piece of work, the footer that holds the decisions stays in view at the bottom of main while the content scrolls.
- **A4.** If the user cannot take an action, say why next to it. Do not hide it or leave it disabled without a reason. This holds for every unavailable decision, not only the primary one.
- **A5.** Destructive actions ask for confirmation in an `AlertDialog` (Part 3, Choosing a component). So does any action that closes or ends a record or discards the user's changes, wherever it appears, including at the foot of a work card and in the user menu. When the confirmation needs a reason or any other input, use a `Dialog` that holds the form, with a destructive submit button: Vertex keeps `AlertDialog` for confirm or cancel only.
- **A6.** Every item in a work list states its next step.
- **A7.** Confirm a completed action with `Sonner`. Everything else follows States, errors and alerts (E1 to E7). The reason an action is blocked (A4) is an `Alert` next to that action.

### Feedback and progress

From the Laws of UX (https://lawsofux.com/).

- **F1.** **Respond at once.** Every click shows a result within about 400 milliseconds. If the work takes longer, show a `Skeleton` or `Spinner` straight away, or apply the change optimistically and correct it if it fails. (Doherty Threshold)
- **F2.** **Show progress toward the goal.** A record that moves through stages shows where it is and how much is left, for example a stage strip with "2 of 6 complete". A work queue shows how many items remain. (Goal-Gradient Effect) When the stage names do not fit, label the current stage and show the count ("3 of 6 complete"). The full list of stages is one click away, not on hover.
- **F3.** **Keep unfinished work in view.** Show the count of open items where the user will see it: on the navigation item for the queue and in the detail header. Do not hide open work behind a tab with no count. (Zeigarnik Effect)
- **F4.** **Finish well.** When the user completes a piece of work, confirm it (A7), say what happens next, and take them to the next item in the queue. A closed record states its outcome at the top. (Peak-End Rule)
- **F5.** **Be forgiving with input and do the work for the user.** Accept dates, amounts and names in the forms people type them. Prefill what the system already knows. Give every choice a sensible default. Validate inline and say how to fix it. (Postel's Law, Tesler's Law)
- **F6.** **Help at the point of need.** No instruction pages or onboarding walls. Put a short line of guidance where the user acts: in an empty state, beside a blocked action, under a field. (Paradox of the Active User)
- **F7.** **Give the user fewer things to choose between.** When a step offers ways forward, offer no more than three and preselect the recommended one. (Hick's Law, Choice Overload) When the product spec lists more than three, the rest go under one "More outcomes" menu.

### States, errors and alerts

An error must never block or crowd a task the user can still complete.

- **E1.** Decide which kind of message it is before choosing how to show it.

| Kind | Example | How to show it |
| --- | --- | --- |
| **Stops the task** | A required field is missing; the user has no permission for this step | An `Alert` at the action it blocks, with the reason and what to do. It stays until fixed. |
| **Task still possible another way** | An outbound fax service is down, and the user can phone instead | One `Alert` banner under the header that the user can dismiss, plus a short warning at the point where the affected action is taken. |
| **Informational** | A background update finished | A `Sonner` toast, or nothing. |

- **E2.** **One banner at most.** If several system issues are open, show one banner with a count and a link to the list (V64). A banner is the Vertex `Alert` at full width under the header, never a hand-built box.
- **E3.** **A dismissed banner stays dismissed** until the state changes. The warning at the point of action stays for as long as the issue lasts, so the user is told when it matters.
- **E4.** **A banner must not permanently push the work down the page.** It can be dismissed, and it is one or two lines (V62).
- **E5.** **Say what the user can do.** Every error names the way forward: retry, another route, or who to contact (V60, V62).
- **E6.** **Nothing to show, loading, and failed to load** use `Empty`, `Skeleton` and `Alert` with a retry (V10). An empty state says why it is empty and offers the next action.
- **E7.** **Be honest about what happened.** Do not confirm something as sent, saved or delivered when it was only queued or has failed.

E2 to E4 depart from Vertex on purpose. Vertex keeps an unresolved error on screen until it is resolved (V58). Here the banner can be dismissed and the warning moves to the point of action.

### Components: Apollo Vertex only

Apollo Vertex is the only source of UI. This spec says how to arrange Vertex components. It never replaces them.

- **C1.** Every control, surface, badge, table, chart and feedback element is imported from `@uipath/apollo-vertex`. Follow the `use-vertex-components` skill for how to use and adapt them, and the `vertex-component-catalog` skill to choose one.
- **C2.** **Order of preference.** Use a Vertex component as documented. If it almost fits, use its documented props, variants and sizes. If no single component fits, compose several Vertex components using a pattern in Part 2. Stop there.
- **C3.** **Never build something new.** If Vertex has nothing for the need, use the nearest documented component, or compose documented ones, and record it in the gaps log. Do not style a `div` or `span` to look like a component. The same holds for a Vertex pattern that needs a live service the build does not have: build the view from basic components and record it.
- **C4.** `className` is for layout and spacing (width, grid, gap, margin, padding), and for text only as Text and surfaces (T1 to T7) allows. Do not use it to give a component a new background, border, radius or shadow.
- **C5.** Use the theme's semantic tokens only. No hex values, no raw palette classes such as `bg-blue-500`.
- **C6.** Do not invent a badge, tag, pill or chip. Use `Badge` with its documented variants and statuses, as listed in Part 2, pattern 10 (Status badges).
- **C7.** A badge states a status. It is not a label, a count or decoration. Each status has one meaning across the app.
- **C8.** No other UI library, no raw Radix primitives, no copied component source.
- **C9.** **Forms** are built with the Vertex `Form` and its bound fields, not wired by hand (V98). This covers anything the user submits, including a form in a dialog or a sheet and the decisions on a work card. Filters and table selection are not forms. Until `Form` has a file field, use `Input type="file"` inside a `Field`.
- **C10.** **Every string the app writes goes through translation** (V102). No sentences built from fragments (V103). That covers interface text and the text the app writes into records, such as activity entries and status changes: store a key with its values, for example `activity.reassigned` with `{from, to}`, and translate it when shown. Text that people type, messages that were sent, and record content such as names, reasons and comments are data, shown as written.

#### The gaps log

Keep one log in `NOTES.md` under the heading "Gaps log". It is how missing pieces get back to the people who can add them. Use this table, one row per gap.

| Type | What was needed | Screen | What I did instead | Why |
| --- | --- | --- | --- | --- |
| Vertex component | A metric card that can be selected | Referrals | `MetricCard` with a click handler | The count strip filters the table |

- **Type** is one of: Vertex component, Vertex pattern, Vertex guidance, Design spec, Product spec conflict, Product spec silent.
- Record a page that could not follow a template as type "Design spec".
- Never put a customer's data in the log. Describe the need, not the record.

### Text and surfaces

Vertex has no text component, so text is styled with the Vertex type scale and colour tokens only (V37 to V40).

- **T1.** Use only these text classes: `text-xs`, `text-sm`, `text-base`, `text-lg`, `text-xl` for body, and the heading scale in V37. No other sizes, and no custom line heights or letter spacing.
- **T2.** Text colour is `text-foreground` for content and `text-muted-foreground` for labels, captions and metadata. No other text colours, except the status colour a Vertex component applies itself.
- **T3.** **A labelled fact** follows the Vertex type scale (V38): the label in `text-sm text-muted-foreground`, above or beside the value in `text-sm text-foreground`. Use this one treatment for every labelled fact on a page: the header, the header summary, panels and the work card. Do not style the same kind of fact two ways. Vertex typography takes priority over any reference app.
- **T4.** Timestamps and metadata are `text-xs text-muted-foreground`.
- **T5.** One page title (`PageHeaderTitle`), then card titles (`CardTitle`), then section headings inside a card at `text-sm font-semibold`. No more than these three levels on a page, and each level looks the same wherever it appears. The page title is the same size on every page, including beside a panel: set `PageHeaderTitle`'s documented size where a narrow container would shrink it.
- **T6.** Use bullets for a list of items, not a run of sentences.
- **T7.** **Page background and cards.** Use one `Card` variant for every card in the app. With `ApolloShell` as shipped, the shell draws the page background: do not set one, and use the default `Card`. With a composed shell (N6), set the page to `bg-muted` and use `Card variant="solid"`, so cards have a visible edge. Never mix the default and solid cards.

### AI output

- **AI1.** Mark AI output with `Badge status="ai"` labelled "AI generated", and prompt review with `AiCaveat`, whose text is used verbatim: "The output is AI generated. Please review." (V75, V76). Mark a group once, not every item in it (V71).
- **AI2.** An AI summary is up to three sentences, followed by at most one recommended action.
- **AI3.** Show how sure the agent is with the `ConfidenceSignal` component. Do not invent another indicator.
- **AI4.** A suggestion is shown as a recommended action or a pre-selected option with a plain text label. Do not add a "Suggested" badge.
- **AI5.** Every claim an agent makes about a record links to its source in that record.
- **AI6.** Nothing an agent proposes is applied until a person confirms it. The person's decision sits beside the agent's.

### Self-check

Run this before you finish. Each line names the rule it checks.

- [ ] The project is on the current published Apollo Vertex, and the version is at the top of `NOTES.md` (step 1).
- [ ] `SCREEN-PLAN.md` exists and covers every screen (step 3).
- [ ] Every check below was made in the running app, as each role, with every tab, collapsed region, sheet and dialog opened (step 6).
- [ ] Every screen has one job in one line (L1) and at most one primary action (A1).
- [ ] Every feature in the product spec has a home, and every section serves a feature or a process step (N5).
- [ ] No two sections list the same records for the same user (N4).
- [ ] The overview or home is the first section (N3). There are five or fewer top-level sections, with the rest in labelled groups (N2).
- [ ] The shell is the Vertex shell: `variant="minimal"` with three or fewer sections, the sidebar with four or more (N1). One user area. A role or view switch, if the app has one, is the first item in the user menu (N6).
- [ ] Every table has six columns or fewer, or up to eight with the reason in the gaps log (P2). Every cell is one line with one value, except evidence for a decision on the same screen (P2a). Columns come from the product spec, or are listed in the gaps log (P2b).
- [ ] On every detail page the decision is at the foot of the work card and nowhere else, and stays in view while the content scrolls (A3, P7). Every unavailable decision says why (A4). Every decision that ends a record asks for confirmation (A5).
- [ ] Every labelled fact on a page uses the same treatment (T3), and text uses only the allowed sizes and colours (T1, T2).
- [ ] No table shares a screen with an open record (P1, D2). Every optional region on a detail page has its reason in `SCREEN-PLAN.md`, and no side has more than one panel (P9).
- [ ] Section tabs and filter tabs are not swapped (P10a).
- [ ] Panels collapse, resize and scroll the same way on every screen. Main is at least 560 px wide. The end panel is a drawer below 1440 px and the start panel below 1024 px (SF1 to SF3). Nothing overflows or is cut off at 1280 px or at 768 px, and nothing depends on hover (SF7).
- [ ] Facts are grouped by the thing they describe and ordered by the task (G1 to G4). No `left` or `right` in layout code; start and end only (G5, SF5).
- [ ] Every message is the right kind: at the action if it stops the task, one dismissible banner if the task is still possible, a toast if informational (E1 to E4). Nothing is confirmed as done that was not (E7).
- [ ] Everything the user submits uses the Vertex `Form` (C9). App-written text is stored as keys and translated; no raw keys or placeholders show anywhere, including in record history (C10).
- [ ] Every region is within its capacity (P2 to P19). Home is counts, then the main content (P17 to P19). No page has a large empty area beside short content (D7).
- [ ] Every figure opens records, and the count on the figure equals the count in the list it opens (P15, P15a).
- [ ] Every card in the app uses the same `Card` variant (T7).
- [ ] Where the product spec asked for more than a limit allows, the limit held, nothing was dropped, and the conflict is in the gaps log.
- [ ] Every UI element is imported from `@uipath/apollo-vertex`, with no other UI library and no copied component source (C1, C8).
- [ ] No hand-built controls. Search the app source for raw `<button`, `<input`, `<select`, `<table` and `<dialog` outside Vertex imports; there should be none (C3).
- [ ] No invented styling. Search for hex colours and raw palette classes such as `bg-blue-`, `text-red-`; there should be none (C4, C5).
- [ ] Every badge is a Vertex `Badge` with a documented variant or status, and each status has one meaning (C6, C7).
- [ ] Every action label has a verb and an object (A2).
- [ ] AI output is marked, short, sourced and confirmed by a person (AI1 to AI6).
- [ ] `Sonner` only confirms completed actions (A7).
- [ ] Every action responds at once (F1). Staged records and queues show progress and what is left (F2, F3). Completing work confirms it and moves to the next item (F4).
- [ ] The gaps log in `NOTES.md` lists every overflow (D5), every gap in Vertex (C3) and every conflict with the product spec.

### Review rounds

The self-check is the builder checking its own work. A review round is someone else checking it. The first build of an app works; the review rounds are what make it usable, so do not skip them.

One round is one review followed by one revision.

- **R1.** **Ask the user how much effort to spend.** Ask once, before building, and give these three choices. Each round adds roughly the time and cost of the first build again.

| Effort | Rounds | What the user gets |
| --- | --- | --- |
| Low | 1 | The problems that stop work are found and fixed once. |
| Medium | 2 | The fixes are checked, and narrower problems are found. |
| High | 3 | The most thorough result. The most time and cost. |

- **R2.** If nobody is there to answer, run two rounds and say so in `NOTES.md`. Never run more than three.
- **R3.** **The reviewer is a separate agent that starts fresh.** It has not seen the build conversation, the source code, `NOTES.md` or any earlier review. It gets the product spec, this spec and the running app. The builder never reviews its own work. If you cannot start a separate agent, tell the user, and do not call what you ran a review round.
- **R4.** **The reviewer uses the running app in a browser as each role,** the way that person would do their work. It opens every page, tab, collapsed region, sheet and dialog.
- **R5.** **The reviewer writes its review to `reviews/round-N.md`:**
  - numbered findings in priority order: what stops a user from doing their work, what is confusing, and what the product spec asks for that is missing;
  - which findings are blockers. A blocker stops work or is unsafe. Nothing else is a blocker;
  - every rule in the self-check that the app breaks. A conflict or gap the builder recorded in the gaps log is not a break;
  - one last line: READY or NOT READY.
- **R6.** **The builder gets the review word for word** and revises. Fix blockers first, then broken rules, then the other findings. For anything left unfixed, write the reason in `NOTES.md`.
- **R7.** **After each revision,** repeat step 1 (latest Apollo Vertex) and step 6 (self-check), update the gaps log, and save a snapshot of the app.
- **R8.** **Stop early** when a review ends READY.
- **R9.** **Report at the end,** to the user and under "Review rounds" in `NOTES.md`: for each round, the reviewer's verdict and number of blockers as written before the revision, what the revision fixed and what it left. Then the rules still broken, the known issues left open, and the gaps log. A verdict is always the reviewer's. The builder does not give its own.

### Laws of UX and where this spec applies them

All 30 laws on https://lawsofux.com/ were checked against this spec. None contradicts it. The table says which rules carry each law.

| Law | In short | Where it is applied |
| --- | --- | --- |
| Aesthetic-Usability Effect | A polished interface is judged easier to use | Vertex used as shipped (C1 to C8); one treatment per kind of element (T3, T5) |
| Choice Overload | Too many options overwhelm | F7; up to three filters (P4); at most one primary action (A1) |
| Chunking | Group information into meaningful units | Page regions (P7 to P11); settings in titled sections (V27, V28) |
| Cognitive Bias | Judgment is skewed in predictable ways | A person's decision sits beside the agent's, and nothing is applied unconfirmed (AI6); sources and confidence are shown (AI3, AI5) |
| Cognitive Load | Every element costs mental effort | Capacities per region (P2 to P14); no repeated facts (D6) |
| Doherty Threshold | Respond within about 400 ms | F1 |
| Fitts's Law | Big, near targets are quicker to hit | Decisions at the foot of what they act on (A3); destructive actions set apart (P7) |
| Flow | Uninterrupted focus on the task | Work queue with the item beside it (P9a); toasts never block (V46 to V51) |
| Goal-Gradient Effect | Effort rises as the goal gets closer | F2 |
| Hick's Law | More choices, slower decisions | F7; AI suggestions as a preselected option (AI4) |
| Jakob's Law | People expect it to work like what they know | Vertex templates and patterns (Part 2); the same placement on every screen of a type (A3, N6) |
| Law of Common Region | A shared boundary reads as a group | One card per job (P8, P9); one card variant per page (T7) |
| Law of Proximity | Near things read as related | Actions next to their content (A3); a blocked action's reason beside it (A4) |
| Law of Prägnanz | People read the simplest form | Three templates, not mixed (Templates); one job per screen (L1) |
| Law of Similarity | Things that look alike read as alike | One labelled-fact treatment (T3); each status has one meaning (C7) |
| Law of Uniform Connectedness | Connected things read as related | Timeline rows joined by a line (V86); stage strip (F2) |
| Mental Model | People act on how they think it works | Sections named in the user's words (N7); the kind of app follows the process |
| Miller's Law | Working memory holds about seven items | Seven tabs at most (P10); seven facts in a band (P11); six columns, eight at most (P2) |
| Occam's Razor | Prefer the simplest option that works | Limits are not targets (D3); every section must earn its place (N5) |
| Paradox of the Active User | People start using, they do not read | F6 |
| Pareto Principle | A small share of things does most of the work | Primary content first (D1); columns chosen for picking the next record (P2b) |
| Parkinson's Law | A task fills the time allowed | F5; work lists state the next step (A6) |
| Peak-End Rule | An experience is judged by its peak and its end | F4 |
| Postel's Law | Accept input liberally, output carefully | F5 |
| Selective Attention | People notice only what serves their goal | One status badge per row (P3); AI expression used sparingly (V73); alerts beside what they concern (V54) |
| Serial Position Effect | First and last items are remembered best | Home first, settings last (N3); overview is the first tab (P10); primary button first (A3) |
| Tesler's Law | Complexity has to live somewhere; take it off the user | F5; automation's findings are shown ready to confirm (AI6) |
| Von Restorff Effect | The one different thing is remembered | One primary button (A1); one glow per view (V72) |
| Working Memory | People hold little in mind while working | The detail header stays with every tab (P7); a queue item names its record (pattern 4.4) |
| Zeigarnik Effect | Unfinished tasks stay on the mind | F3 |

## Part 2. Patterns

Each pattern says when to use it, which level of information it carries, which Apollo Vertex components build it, and which reference app shows it. Every pattern is an arrangement of Vertex components. Nothing here is a new component. If a pattern names a component you cannot find in the `vertex-component-catalog` skill, use the nearest one that exists and record it in the gaps log (rule C3).

### 1. Feature to pattern map

Use this to place a feature from the product spec. If a feature is not listed, use the fallback in pattern 2.

| Feature in the product spec | Template | Pattern |
| --- | --- | --- |
| Task list or work list | List | 4.1 List page, filtered to what needs this user |
| Case list or record list | List | 4.1 List page |
| A record a person works on | Detail | 5.1 Detail page with a header summary |
| Insights dashboard | Dashboard | 6.1 Dashboard page |
| Suggestions or requests to decide one at a time | Detail | 4.4 Work queue |
| A manager page with several lists | List | 4.5 Page with several sections |
| Review against rules or criteria | Detail | 7.1 Findings with a human decision |
| Exception to resolve | Detail | 7.2 Exception card |
| Reconciliation or comparison of two sources | List | 4.3 Comparison list |
| Intake of a new request | Detail | 7.4 Intake form |
| Conversational agent | Any | 8.3 Ask AI panel |
| Collaboration, comments, notes | Detail | 9.2 Comments, tertiary |
| Audit trail or activity | Detail | 9.1 Activity timeline |
| Connection to another system | Settings | 9.3 Connection card |

### 2. Fallback: place a feature by its shape

When a feature is specific to one vertical and not in the map, decide what shape it has and use the matching pattern.

| The feature is mainly… | Use |
| --- | --- |
| Many records to scan, sort or pick from | 4.1 List page |
| Two sources compared row by row | 4.3 Comparison list |
| One record to read, judge and act on | 5.1 Detail page |
| Evidence weighed against rules | 7.1 Findings with a human decision |
| Something that went wrong, with ways to fix it | 7.2 Exception card |
| Numbers and trends over time | 6.1 Dashboard page |
| Information the user supplies in steps | 7.4 Intake form |
| A back-and-forth with an agent or a person | 8.3 Ask AI panel, or 9.2 Comments |

If nothing fits, compose from the regions of the detail template (header, main, optional panels) using Vertex components only, keep to the capacities in Part 1, and record the feature in the gaps log as a missing pattern (rules C2 and C3).

### 3. App shell

#### 3.1 Shell

- **Build with:** `ApolloShell`, as shipped. It provides the page background, theme, language and user menu.
- **Three or fewer top-level sections:** `variant="minimal"`, a top bar. It leaves the full width for tables.
- **Four or more:** the default sidebar. Up to five top-level sections (N2), with labelled groups below.
- **Reference:** the lending apps use the top bar; the case app prototype and the billing dispute portal use the sidebar.

#### 3.2 User menu and role switch

- **User menu:** theme, language and sign-out, at the bottom of the sidebar or the end of the top bar. One user area only.
- **Role or view switch:** the first item in the user menu, "Switch role", opening a list of roles (N6).
- **Build with:** `Avatar` and `DropdownMenu` inside a shell composed from the Vertex `Sidebar` parts, because `ApolloShell` has no slot for an extra menu item. Set the page to `bg-muted` and use `Card variant="solid"` (T7). Record it in the gaps log.

### 4. List page patterns

#### 4.1 List page

- **Level:** the table is primary. Search and filters are secondary. Column choice and row menus are tertiary.
- **Build with:** `PageHeader` for the title and the one primary action; `DataTable` with `onRowClick`; `FilterDropdown` with its `column` prop for filters. This is the Vertex list page template (V24).
- **Holds:** up to six columns, eight with a recorded reason (P2). One line and one value per cell (P2a). Short values only (P2c). One status badge and at most one flag per row (P3). Search plus up to three filters (P4).
- **Choosing columns:** start from what the user needs to pick the next record: who or what it is, what it is waiting on, when it is due, its status. Use the product spec's columns when it names them (P2b).
- **Too narrow:** hide the lowest-priority columns behind the column chooser (P2d).
- **Row order:** by what the user must act on first, for example due date. State the order in the column header.
- **Opening a row** goes to a detail page. Do not open the record beside the list (P1).
- **Reference:** lending Loans list; case app Cases list.

#### 4.2 Count strip

- **Use when:** a few counts help the user decide where to start, for example "Due today".
- **Level:** secondary.
- **Build with:** `MetricCard`, up to four in one row (P4). A count can act as a filter on the table below. Show the active count as a filter button in the table toolbar that clears it (P4). Use `Card`'s documented `selectable` and `selected` props on the count only if the card keeps the same variant as every other card in the app (T7). Otherwise leave the card as shipped and record it in the gaps log.
- **Reference:** Loan Setup Loans list; case app Cases list.

#### 4.4 Work queue

- **Use when:** people work through a queue of actions, messages or requests one at a time (P9a).
- **Template:** detail, with the start panel switched on.
- **Start panel:** `Inbox` for the queue, with search or filters in `InboxToolbar`. It runs beside the header, from the top of the page.
- **Queue item:** a title, up to three short lines, and one status badge with at most one flag (P3).
- **Main:** a header with up to four labelled facts, the content being judged, then the decision at its foot: the primary button first, alternatives as outline buttons (A3).
- **End panel:** only if the user must consult supporting content while deciding, with the reason in `SCREEN-PLAN.md` (P9).
- **Also for:** suggestions or requests decided one at a time, with the decisions at the foot of the open one.
- **A manager's view of the team's queue:** a tab group in `InboxToolbar`, for example "My work" and "Team overdue".
- **Width:** the end panel is a drawer below 1440 px, and the queue below 1024 px (SF1).
- **Not for:** records compared across columns, sorted or paged. Use 4.1.
- **Reference:** case app Actions page.

#### 4.3 Comparison list

- **Use when:** each row compares two sources, for example what was authorized against what is scheduled.
- **Build with:** `DataTable` with the two sources in adjacent columns and one result column using a status badge.
- **Rule:** rows that differ are flagged by the status badge only. Do not colour whole rows and add badges as well.

#### 4.5 Page with several sections

- **Use when:** the product spec puts several lists on one page, for example Team, Agents and Channels.
- **Build with:** one `PageHeader`, underline tabs for the sections, and one list template (4.1) per section.
- **Rule:** each section has its own search, filters and columns. Do not stack two tables on one page.

### 5. Detail page patterns

#### 5.1 Detail page with a header summary

- **Header (primary):** `PageHeader` parts in the default layout (P7): back button; name, identifier and one-line description in `PageHeaderTitleGroup`; one line of up to four inline facts; up to four `PageHeaderField` facts at the end; then the action row, with a destructive action as an outline button at the far end.
- **Header summary (secondary):** a `Collapsible` `Card` in up to three columns (P11):
  - details: up to seven labelled facts;
  - status: up to four counts and the AI summary (8.1);
  - recent activity: up to six entries (9.1).
- **Main (primary):** one `Card` that serves the job of the screen, with up to three filters in a tab group (P12). The decision is in its `CardFooter`, directly below what it acts on, primary button first (A3).
- **Header band:** when `PageHeader` would cut the facts off, keep the name, identifier and description in `PageHeader` and put the facts in one band of labelled facts directly under it, wrapping onto a second line when needed (P11).
- **Labelled facts:** one treatment everywhere on the page (T3).
- **End panel (secondary):** content that supports the decision, as stacked or tabbed modules (P9b, P9c). Collapsible (SF2).
- **Reference:** lending QA/QC loan record; Loan Setup loan record.

#### 5.2 Detail page with sections

- **Use when:** the record has several distinct areas, as a case does (P10).
- **Build with:** `PageHeader` as in 5.1, then `Tabs` with up to seven tabs. The first tab is the overview, with the header summary at its top (P10).
- **Tabs:** underline tabs for the sections of the record (P10a).
- **Rule:** each section is laid out as main with an optional end panel. Sections are for separate areas of a record, not for hiding overflow.
- **Reference:** case app case record.

#### 5.3 Detail on request

- **Side panel:** `Sheet`, for a record's details, a long form or a document, while the page stays in view.
- **Short focused task:** `Dialog`.
- **Confirming something destructive:** `AlertDialog` (A5).
- **A few extra facts:** `Collapsible` or "show more".

### 6. Dashboard patterns

#### 6.1 Dashboard page

- **Headline (primary):** one sentence stating the main trend, with its figure and comparison (P13).
- **Metric cards (secondary):** up to four `MetricCard` (P14).
- **Charts (secondary):** up to three, one per row, using `LineChart`, `BarChart` or `DistributionChart` (P14, P14a). Each chart card has an "Open records" link per bar or series (P15).
- **Rule:** every figure opens the records behind it (P15).
- **Reference:** lending QA/QC dashboard.

#### 6.2 Home page

- **Counts (secondary):** one row of up to four `MetricCard` for this role (P17).
- **Headline:** one sentence above the counts, only if the product spec asks for it (P17).
- **What to do next (primary):** a `Card` across the full width holding the user's open work as `Item` rows or a `DataTable`, most urgent first. Each row opens the work (P18).
- **For a manager or director:** the main content is where the work stands, as rows or one chart, each opening the records behind it (P18).
- **More sections:** only if the product spec asks, at most two, below the list (P19).
- **Reference:** case app Home.

### 7. Work patterns

#### 7.1 Findings with a human decision

- **Use when:** an agent has checked a record against rules, criteria or a checklist, and a person confirms.
- **Each finding shows:** what was checked, the agent's result as a status badge, a short reason, the source, and the person's decision controls beside it (AI5, AI6).
- **Build with:** `Item` rows or a `DataTable` inside the work card; `Badge` for the result; `Button` or `ToggleGroup` for the decision.
- **Rule:** group findings by section and show a count of those that need attention. Show one section open at a time when there are many.
- **Reference:** Loan Setup review findings; lending QA/QC review checklists.

#### 7.2 Exception card

- **Use when:** automation stopped and a person must resolve it.
- **Shows, in order:** what automation found, what differs, the ways to resolve it with one recommended (AI4), and the primary action.
- **Rule:** the ways to resolve are a `RadioGroup`. The recommended one is pre-selected and labelled in plain text.

#### 7.3 Work list item

- **Each item states:** who or what it is about, the next step (A6), and when it is due.
- **Rule:** the next step is text, not a badge.

#### 7.4 Intake form

- **Build with:** `Form` fields. Use `FormWizard` only when the intake has more than one step, and make sure each step's fields are validated before the user moves on (V100). One short step with more than seven fields is one form with labelled field sets, in a `Sheet`.

### 8. AI patterns

#### 8.1 AI summary

- **Shows:** up to three sentences, at most one recommended action, and the line "AI generated. Please review." (AI1, AI2).
- **Build with:** `Badge` with the AI status to mark it; `Alert` for the recommended action.
- **Reference:** lending QA/QC loan record, "Review status".

#### 8.2 Confidence

- **Build with:** `ConfidenceSignal` (AI3). Place it beside the result it describes.
- **Rule:** one confidence indicator per result. Do not also show a percentage and a coloured bar.

#### 8.3 Ask AI panel

- **Use when:** the product spec asks for a conversational agent.
- **Build with:** `AiChat` inside a `Sheet`, opened from one button in the header.
- **Level:** tertiary. It never replaces the primary content of a screen.
- **Reference:** case app case record, "Ask AI".

#### 8.4 Feedback on AI output

- **Build with:** `FeedbackVoteWidget`. One per AI summary, not one per sentence.

### 9. Supporting patterns

#### 9.1 Activity timeline

- **Build with:** `TimelineMarker`, `TimelineRowLayout`.
- **Shows:** who or what did each step (automation, agent, person, outside party), newest first, up to six entries before "show more" (P11).
- **Markers:** the AI marker is only for entries an agent produced. Automation, rule checks and system steps use the neutral marker (AI1).
- **Level:** secondary in a header summary; tertiary as a full history.

#### 9.2 Comments

- **Level:** tertiary. A tab or a side panel on the record.
- **Build with:** `MessageThread`.

#### 9.3 Connection card

- **Use when:** the app reads from or writes to another system.
- **Shows:** the system name, whether it is connected, when it last synced, and one action to connect or fix it.
- **Where:** a settings section, last in the navigation (N3).
- **Reference:** billing dispute portal, "UiPath connection".

#### 9.4 Empty, loading and error states

- **Build with:** `Empty` when there is no data, `Skeleton` while loading, `Alert` for an error with what the user can do next.

### 10. Status badges

Use `Badge` only, with these statuses (C6 and C7).

| Status | Meaning | Examples |
| --- | --- | --- |
| success | Done, passed, cleared | Approved, Ready, Resolved |
| info | In progress, no action needed | Processing, Waiting on payer |
| warning | Needs a person's attention | Needs review, At risk |
| error | Failed or blocked | Error, Denied, Breached |
| ai | Produced by an agent | AI generated |
| outline variant | Neutral label with no status | Low priority |

One status badge per row or per item. If an item needs two, the second is a flag with an icon and a word, not a second badge.

### 11. What to avoid

These all appeared in agent-built apps before this spec existed.

- **A table, an open record and its evidence on one screen** (D2). Open the record on its own page, or use the work queue pattern (4.4).
- **Two sections listing the same records** under different names (N4).
- **The overview last in the navigation** (N3).
- **Invented badges and bubble tags**, including a "Suggested" badge (C3, C6, AI4).
- **Several badges on one row** (P3).
- **Action labels that do not say what happens**, such as "Retry now" (A2).
- **A hand-composed shell.** It loses the page background and the user menu (N1).
- **Two-line table cells** (P2a).
- **A decision button, such as Approve, in the header, away from what it acts on** (A3).
- **The same kind of fact styled two ways on one page** (T3).
- **A toast for an error or a blocked action** (A7).
- **The same fact shown in the header, the header summary and a panel** (D6).

### 12. Reference apps

Use these to see the patterns in place. Follow their structure and restraint, not their content.

- Lending QA/QC: https://uipath-lending-solution.vercel.app/qaqc/
- Lending Loan Setup: https://uipath-lending-solution.vercel.app/loansetup/
- Billing dispute portal: https://uipathlabs.uipath.host/billing-dispute-portal
- Case app prototype: https://uipathdesign.uipath.host/maestro-case-app/
- Apollo Vertex: https://engdogfood.staging.uipath.host/apollo-vertex/

## Part 3. Apollo Vertex rules

- **Source:** the Apollo Vertex docs in the public `UiPath/apollo-ui` repository, `apps/apollo-vertex/content/docs` (95 pages), plus the three agent skills shipped in the package and the repository's `DESIGN-CONTEXT.md`.
- **Read at:** commit `b486591`, 19 November 2026, package version 2.9.0. **This is a snapshot.** The latest builds used 3.2.0, and this part has not been re-read against it. Where the skills shipped with the installed version differ, they win.
- **Docs site:** https://engdogfood.staging.uipath.host/apollo-vertex/
- **What counts as a rule:** a statement that says when to use something, when not to, or how. API tables and code samples are not repeated. Use the `vertex-component-catalog` skill for exports and props.
- **Each rule names its source page** in brackets.

### Using components

Source: the `use-vertex-components` skill.

- **V1.** Before writing any markup that renders a control, surface or feedback element, find the Vertex component for it and import it from `@uipath/apollo-vertex`.
- **V2.** If a component almost fits, adapt it with its props, `variant`, `size`, `className` or `asChild`. Do not fork or copy it.
- **V3.** If no single component fits, compose several Vertex components. A new app-level component is fine only when it is built from Vertex components and adds app logic, not new styling of basic elements.
- **V4.** Never build your own button, input, select, dialog, menu, tooltip, table, tabs, card or similar primitive.
- **V5.** Never add another UI library (MUI, Chakra, Ant Design, Headless UI) or raw Radix primitives. Never copy shadcn/ui source into the app.
- **V6.** If Vertex has nothing for the need, stop and say what is missing before building it.
- **V7.** Use built-in variants first. Use `className` for layout and spacing, with `cn()` from the package when classes must merge.
- **V8.** Use the theme's semantic tokens (`bg-primary`, `text-muted-foreground`, `border-destructive`). No raw colours such as `bg-blue-500`, and no hex values.
- **V9.** Use `asChild` to give a router link the look of a Vertex component.
- **V10.** Do not build an empty, loading or error state by hand. Use `Empty` for nothing to show, `Skeleton` or `Spinner` for loading, and `Alert` for errors.
- **V11.** If a variant is missing, say so. Do not copy a component to add one.

### Choosing a component

Source: the when-to-use guidance on each component page.

| Need | Use | Not |
| --- | --- | --- |
| The user triggers an action | `Button` | `Switch` for on/off settings; `ToggleGroup` for picking one of a few modes or views [Button] |
| Confirm a destructive or irreversible action | `AlertDialog` | `Dialog`, which is for forms and other content [Alert Dialog] |
| A short, focused task the user must finish or dismiss | `Dialog` | `Sheet` for long forms, a record's details, or when the page must stay in view; `Popover` for a few controls anchored to a trigger [Dialog] |
| View or edit a record, a long form, filters or settings while the page stays in context | `Sheet` | `Dialog` for short tasks needing full attention; `Drawer` on small screens [Sheet] |
| A panel on a small screen that slides up and closes with a swipe | `Drawer` | `Sheet` on desktop [Drawer] |
| A list of records with sorting, filtering, search, pagination, selection or column choice | `DataTable` | `Table` for small static data [Data Table] |
| Small static data such as a summary or comparison | `Table` | `DataTable` once users sort, filter, search, page or select [Table] |
| Feedback that must stay visible, needs action, or was raised by the system | `Alert` | `Sonner` for a brief confirmation [Alert] |
| A brief confirmation of what the user just did | `Sonner` | `Alert` for blocking errors, validation, anything needing input or raised by the system [Sonner] |
| A list, table, search or page with nothing to show | `Empty`. Say why it is empty and offer the next action. | `Skeleton` while loading; `Alert` when loading failed [Empty] |
| A queue of messages or requests worked one at a time, read beside the list | `Inbox` | `DataTable` when records are compared across columns, sorted or paged; `Sidebar` when the list is navigation [Inbox] |
| A conversation of several messages to read and act on | `MessageThread` | `AiChat` for chatting with an assistant; `Timeline` for a list of events [Message Thread] |
| A filter in a table toolbar or at page level | `FilterDropdown` [Filter Dropdown] | |
| AI confidence | `ConfidenceSignal` [Confidence Signal] | |

### Shell and navigation

Source: Shell pattern, Sidebar.

- **V12.** `ApolloShell` provides the app chrome: navigation, header, theme toggle, language toggle and the user profile menu. Pages and templates are intended to render inside it. [Shell, List page, Settings]
- **V13.** The shell has two forms. The default has a collapsible sidebar. `variant="minimal"` gives a horizontal header instead of the sidebar. [Shell]
- **V14.** Navigation items take a `path`, a `label` and an icon. A group sets `path` for the prefix and `to` for the link, and holds sub-items. [Shell]
- **V15.** Only the most specific matching item is highlighted. A landing page stays inactive while a section under it is open. [Shell]
- **V16.** Navigation labels are translation keys. [Shell]
- **V17.** Theme, language and sign-out live in the user profile menu. The shell does not offer a slot for other items there. [Shell]
- **V18.** Pass `locales` to list only the languages the app supports. With one locale the language menu is hidden. [Shell]
- **V19.** Icon-only navigation is an anti-pattern: label everything or provide always-visible tooltips. [DESIGN-CONTEXT]

### Page layout

Source: Grid, Spacing, List page template, Settings template.

- **V20.** Pages use a 12-column grid on desktop (from 1024px), 8 on tablet (from 640px) and 4 on mobile. [Grid]
- **V21.** Gutters are 16px (`gap-4`) at every breakpoint. Page margins are 16px on mobile, 24px on tablet and 32px on desktop (`px-4 sm:px-6 lg:px-8`), which matches the default `PageHeader` padding. [Grid, List page]
- **V22.** Compose a grid as a container for margins, a grid wrapper for columns and gutters, and children that span columns. [Grid]
- **V23.** All spacing is a multiple of the 4px base unit. [Spacing]
- **V24.** **List page template.** From top to bottom: `PageHeader` with the title and contextual actions, a row of metric cards, then a `DataTable` with search, column filters and pagination. [List page]
- **V25.** Metric cards span the 12 columns evenly: two cards at 6 columns each, three at 4, four at 3, six at 2. [List page]
- **V26.** Pass `onRowClick` to `DataTable` to make rows open a detail view. [List page]
- **V27.** **Settings template.** One vertically stacked form at a readable width (7 of 12 columns on desktop, full width below), in titled sections, with a right-aligned footer: an outline "Reset to defaults" and a primary "Save changes" that stays disabled until something changes. [Settings]
- **V28.** Each settings section starts with a heading and a description, then its fields. Sections are 32px apart. [Settings]
- **V29.** A field stacks label, description, then control. Use horizontal orientation for `Switch` rows, with the label left and the switch right, and vertical for everything else. [Settings]
- **V30.** Pair two short fields side by side from tablet up. [Settings]
- **V31.** When settings have several sub-sections, give each its own route with vertical `Tabs` or a sidebar as a left rail. [Settings]

### Page header

Source: Page Header.

- **V32.** `PageHeader` holds, left to right: an optional back button, the title with an optional description, metadata fields as label and value pairs, and actions on the right. [Page Header]
- **V33.** The description is one line and truncates. [Page Header]
- **V34.** Use `PageHeaderCollapsibleActions` so buttons move into an overflow menu when space is tight. Use `PageHeaderActionsOverflow` for actions that are always in the menu. [Page Header]
- **V35.** The top-right corner is reserved for primary calls to action across solutions. [In-product notifications]

### Typography

Source: Typography.

- **V36.** Three font families, each mapped to a Tailwind font utility. Do not introduce others. [Typography]
- **V37.** Heading scale: H1 48px bold, H2 36px bold, H3 30px semibold, H4 24px semibold, H5 20px semibold, H6 16px semibold. [Typography]
- **V38.** Body scale and its use:

| Size | Class | Use |
| --- | --- | --- |
| 20px | `text-xl` | Lead paragraphs and feature callouts |
| 18px | `text-lg` | Introductory text or longer reading |
| 16px | `text-base` | The default for paragraphs and UI copy |
| 14px | `text-sm` | Labels, captions, helper text and secondary information |
| 12px | `text-xs` | Timestamps, metadata and fine print |

- **V39.** Subdued text uses the `muted-foreground` token. Primary text uses `foreground`. [Colors]

### Colour and surfaces

Source: Colors, Card, Theme.

- **V40.** Colours are semantic tokens used through Tailwind classes. Surfaces: `background` for the page, `card` for cards, `popover` for popovers and dropdowns, `muted` for subdued surfaces. [Colors]
- **V41.** Status colours come from the tokens `info`, `success`, `warning` and `destructive`. [In-product notifications, List page]
- **V42.** Shadows come from the shadow tokens. Do not write custom shadows. [Colors]
- **V43.** `Card` is frosted glass by default. Use `variant="solid"` for a flat card with a solid background and border. [Card]
- **V44.** A card can be selectable (`selectable="standard"` or `"ai"`). It renders as a button and shows a glow on hover and when selected. [Card]
- **V45.** The shell sets the page background, including its light and dark treatments. [Shell source code, not a docs page]

### Notifications

Source: In-product notification guideline, Alert, Sonner.

#### Which one

- **V46.** `Sonner` is a floating, transient message tied to something the user just did. `Alert` is inline, anchored to content, and can persist or block.
- **V47.** Use `Sonner` to confirm a completed action when the feedback is short, non-blocking and needs no action.
- **V48.** Do not use `Sonner` for errors that block progress, anything needing user input, form validation, persistent guidance, or events the system raised without a user action. Use `Alert`.
- **V49.** Use `Alert` when feedback must stay visible in context, shows validation errors or warnings, relates to a specific form or section, requires action, or has no user action to tie to.
- **V50.** A system event with no related UI, such as a failed background sync or a session timeout, is a persistent full-width `Alert` directly below the main header.
- **V51.** If the message blocks progress, never use `Sonner`.

#### Placement

- **V52.** `Sonner` appears top-centre, dismisses itself after 5 seconds, has a close icon, and is never persistent.
- **V53.** Floating notifications must not cover the top-right (primary actions) or the bottom-right (chat).
- **V54.** An `Alert` sits inline, near the UI it relates to, and stays until resolved or dismissed.

#### Alert style

- **V55.** Default (tinted) for routine information, background updates, blocking errors and unresolved issues. Not dismissible.
- **V56.** Accent (outline) for contextual warnings, guidance, acknowledged states and unresolved requirements. When unsure, use default.
- **V57.** Do not mix the two styles in one context.
- **V58.** Make an alert dismissible when it is low priority or already acknowledged. Keep it persistent when it reports an error to resolve, needs input, or gives ongoing context. Never rely on dismissal for a critical blocker.
- **V59.** Statuses: `info` for general updates, `success` for completed tasks, `warning` for potential issues, `error` for failures and blockers. They mean the same as the `Badge` statuses.

#### Content

- **V60.** A notification says what happened, why it matters and what to do next.
- **V61.** Title: short, the most important information, no full stop. For an error, say what failed.
- **V62.** Body: two lines at most. Do not repeat the title. An error message must say what the user can do. Never truncate critical or actionable content.
- **V63.** No bold in body text. If emphasis is needed, use quotation marks.
- **V64.** No bulleted or numbered lists in a notification. For several items, put the count in the title ("3 required documents missing"), show the items as inline chips or a comma-separated string on one row, and add "Show all" for overflow.
- **V65.** One link per notification, at the end, one or two words ("View details", "Retry", "Fix"). No links inside body text.
- **V66.** If more explanation is needed, give a short summary and one "View more" link to a dialog or page.
- **V67.** An alert that can trigger a direct action has one action button, inside the description area.
- **V68.** An alert reflects the current state. When the user resolves an item, update the count, remove the item, and dismiss the alert when nothing is left. Do not hard-code alert content.

### AI expression

Source: AI Toolkit (Visual Expression, Legal), Badge, Button, Card, Confidence Signal, Timeline.

#### Principles

- **V69.** Match the expression to the moment: a quiet tag marks provenance, a glow highlights a recommendation, the full mark signals a judgment call.
- **V70.** Disclose in proportion. A tag is enough to show where something came from. A recommendation should point out what to check. An action should ask before it runs.
- **V71.** Mark the group once, not every control.
- **V72.** Pair a glow with a label, and limit it to one best match per view.
- **V73.** Use the AI expression sparingly. It only reads as special when most of the UI stays neutral.
- **V74.** Keep the AI mark visible wherever AI is at work. Do not tuck it behind a hover.

#### Components

- **V75.** Mark AI-generated content with `Badge status="ai"`, labelled "AI generated", paired with the AI mark. [Badge, Legal]
- **V76.** Prompt review with `AiCaveat`. Its default text is used verbatim: "The output is AI generated. Please review." It belongs on recommendation, action and AI-content surfaces. [Legal]
- **V77.** Show where the AI's information came from with a source line, for example "From [sources]". [Legal]
- **V78.** AI-initiated actions use the `Button` variants `ai`, `ai-soft` or `ai-outline`, paired with the AI mark. [Button]
- **V79.** Gradients: `--ai-gradient-strong` for marks, icon fills and glows, never under text. `--ai-gradient-fill` for badges and buttons with white text. `--ai-gradient-text` for gradient text. `--ai-gradient` for surface tints. [AI Toolkit]
- **V80.** The mark has two fills: the gradient for expressive moments, and a solid fill for dense or small contexts. [AI Toolkit]

#### Feedback and chat

- **V80a.** Collect feedback on AI-generated content with `FeedbackVoteWidget`: thumbs up and down, with an optional comment. Its labels are required and must be translated. It owns its layout, so wrap it in a container to position it. [Feedback Vote Widget]
- **V80b.** A conversational assistant uses `AiChat`. Copy is always available on a message; feedback, regenerate and edit appear only when wired. [AI Chat]

#### Confidence

- **V81.** Show confidence with `ConfidenceSignal`. It answers "can you act on this, or should you pause?" [Confidence Signal]
- **V82.** `variant="min"` (icon only) in tight spaces where it repeats: dense cards and table cells. `variant="max"` (icon and label) when confidence is the main decision signal: report headers and single-item detail views. [Confidence Signal]
- **V83.** Medium and low confidence must carry a `nextStep`, so the user always has somewhere to go. [Confidence Signal]
- **V84.** The `unknown` level means the system does not know. Use it instead of guessing. [Confidence Signal]
- **V85.** Play the `animateIn` animation once, when the value first resolves. Never loop it. [Confidence Signal]

#### Timeline

- **V86.** An activity trail of human and agent steps uses `TimelineMarker` and `TimelineRowLayout`. Ten marker variants cover people, completed steps, queued, suspended, in progress, failed, cancelled and done, each in a full and a compact size. [Timeline]
- **V87.** Map the app's own states to marker variants in the app. Keep domain concepts out of the timeline. [Timeline]

### Data display

Source: Data Table, Filter Dropdown, charts, Metric Card, Inbox, Message Thread.

- **V88.** `DataTable` is the primary pattern for data views. Manage its state with `useDataTable`. [Data Table, DESIGN-CONTEXT]
- **V89.** Table toolbar filters target columns directly through `FilterDropdown`'s `column` prop. [List page, Filter Dropdown]
- **V90.** With nothing selected, a filter's trigger shows "All". Search appears in a filter automatically at 8 or more options. [Filter Dropdown]
- **V91.** An icon-only filter trigger needs an `aria-label`. [Filter Dropdown]
- **V92.** Row status uses `Badge` with a `status` (`success`, `info`, `warning`, `error`), so colours follow the theme. [List page]
- **V93.** Chart choice:

| Question | Chart |
| --- | --- |
| A single number: how many, total, average | `KpiChart` or `MetricCard` |
| A breakdown by category: by status, by region | `BarChart` |
| A trend over time for one metric | `LineChart` |
| Two metrics over the same time axis | `MultiLineChart`. Exactly two. For three or more, use several charts. |
| How values are spread: a histogram | `DistributionChart` |
| Individual records | `TableChart` or `DataTable` |

- **V94.** `MetricCard` shows a label, a value, and an optional trend with a percentage. Set `isLowerBetter` when a falling number is good, such as response time or error rate. Use `MetricCardSkeleton` while loading. [Metric Card]
- **V95.** `Inbox` groups items by day, marks unread and selected items, and pairs with a detail pane in a `ResizablePanel` for a master-detail layout. Controls that need room, such as tabs or search, go in `InboxToolbar`. [Inbox]
- **V96.** `MessageThread` shows the newest message first and expanded, with older messages collapsed. Actions on notices, messages and the thread header share one shape, and the first action is the primary button. [Message Thread]
- **V97.** Carousels are an anti-pattern: low discovery and false hierarchy. Infinite scroll is an anti-pattern in task-oriented screens. [DESIGN-CONTEXT]

### Forms

Source: Form, Form Wizard, Field, Settings template.

- **V98.** Build forms with `Form` and its bound field components (`TextField`, `SelectField`, `CheckboxField` and so on). Do not wire inputs by hand. [Form]
- **V99.** Errors show inline, per field. [Form]
- **V100.** A multi-step form uses `FormWizard`. Each step validates its own fields before the user can advance, and the "Next" button is a submit. A step with a condition is skipped and dropped from the stepper when the condition fails. [Form Wizard]
- **V101.** Modals for complex tasks are an anti-pattern: they trap users, remove context and limit undo. [DESIGN-CONTEXT]

### Text and localization

Source: Localization.

- **V102.** Every user-facing string goes through translation. No hard-coded text in components.
- **V103.** Never build a sentence from several strings, or from a string plus a variable word. Use one string with placeholders, such as "Assigned to {{name}}".
- **V104.** Counts: next to a heading, tab or chip, write "Changes (3)". In other text, write the noun first: "Selected items: 3". Do not write "file(s)" or plural logic.
- **V105.** A different state is a different string: "No filters set" and "Filters set: 3".
- **V106.** Do not reuse a string because the English matches. "Open" on a button and "Open" as a status are different.
- **V107.** Format dates, numbers, units and percentages for the app's language, not the browser's.
- **V108.** Never filter, sort or compare on a translated label.
- **V109.** Leave room for longer text. Translations run up to 40% longer than English. Avoid fixed widths and truncated labels.

### Design principles and anti-patterns

Source: `DESIGN-CONTEXT.md` in the repository. This is the Vertical Solutions design team's context file, not a page on the docs site.

#### Principles

- **V110.** Build trust through transparency: show logic, sources and confidence, so users can verify what happened and why.
- **V111.** Design for anticipation, not reaction: timely, contextual, explainable proactivity.
- **V112.** Flow above all: no context switching, and meaningful interruptions only.
- **V113.** Purpose-built: task-focused, not platform-structured, and understandable in seconds without knowing UiPath.
- **V114.** Adaptive depth, consistent simplicity: the same design language from novice to expert.
- **V115.** Humans have the final say. Show the work and earn autonomy.
- **V116.** Primary actions are large and close to the user's attention. Destructive actions are small and far away.
- **V117.** Reduce the choices at each step.
- **V118.** Every element costs mental effort. Remove what does not serve the task.

#### Anti-patterns

- **V119.** Text walls. If a screen needs that much explanation, the design is not working.
- **V120.** Settings as a dumping ground for decisions not made.
- **V121.** Also listed above: carousels (V97), icon-only navigation (V19), modals for complex tasks (V101), infinite scroll in task screens (V97).

#### Chat

- **V122.** Two chat models. **Immersive:** a near-full-viewport conversation in the minimal header shell, thread centred at about 60% width, input pinned to the bottom. For orientation, guided setup, triage and high-stakes decisions. **Embedded co-pilot:** a chat panel fixed at about 280px beside a live workspace in the sidebar shell. The panel never reflows.
- **V123.** Users must always be able to type freely. Suggestion chips should be editable before sending.
- **V124.** The bottom-right corner is reserved for chat. [In-product notifications]

### What Vertex does not say

These are not in the Vertex docs at this commit. Part 1 decides them.

- **When to use the minimal header instead of the sidebar.** The Shell page says only that the variant exists. The repository's design context links the minimal header to immersive chat. The rule of a top bar for three or fewer sections is a team convention.
- **How many columns a table should have,** and whether cells may wrap or stack two lines. The list page template has five single-line columns.
- **A record or detail page.** There is a list page template and a settings template, and no template for one record.
- **An overview or dashboard page.**
- **Where a page's primary action sits** relative to the content it acts on, beyond "top-right is reserved for primary calls to action".
- **Type sizes for a label and its value,** beyond the body scale in V38.
- **A role switch.** The shell's user menu has no slot for one.
- **Charts whose bars open records,** a selectable metric card, a text component, and a flag component. The agent recorded these as missing in the part two build.

### Pages with no usage rules

These pages document an API only. They were read and contain nothing to add here: Accordion, Aspect Ratio, Avatar, Breadcrumb, Button Group, Calendar, Carousel, Chart, Checkbox, Collapsible, Combobox, Command, Context Menu, Date Picker, Dropdown Menu, Feature Flags, Hover Card, Input, Input Group, Input OTP, Item, Kbd, Label, Menubar, Navigation Menu, Pagination, Popover, Progress, Radio Group, Resizable, Scroll Area, Select, Separator, Skeleton, Slider, Spinner, Switch, Tabs, Textarea, Toggle, Toggle Group, Tooltip, Icons, Logos, Theme, Loading Data, Mutating Data, Data Formatting, Getting Started, Solution Tests.
