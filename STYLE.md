# QA Wolf docs style guide

> This file is a copy, kept in sync from QA Wolf's writing guides. To change a rule, say so in your pull request instead of editing it here.

Rules for writing and editing QA Wolf's docs pages. Each comes from a problem the docs actually had.

## 1. Where a page goes

Each tab has one job. Find the tab by what the page is for, then its group:

| The page… | Tab | Groups |
|---|---|---|
| gets a new reader started, or defines QA Wolf's terms | **Start** | Quick start (the home page, `index.mdx`), Why QA Wolf? (`why-qa-wolf.mdx`), Guides, and the Glossary |
| explains a feature a customer uses, one QA Wolf would market | **Features** | Agents, Run Orchestration, Members and Access |
| shows how to test one function of the reader's app | **Solutions** | One per function, such as Camera, Payments, or Email & SMS |
| covers a kind of app a reader might doubt QA Wolf can test | **Solutions** | Mobile, Desktop |
| connects QA Wolf to another tool, or gets something into QA Wolf to test | **Integrations** | One per kind of tool, such as CI/CD, Issue Trackers, or QA Wolf CLI, plus Legacy Triggers |
| gives the fields, functions, or endpoints that code uses | **References** | Flow Conventions, one per `@qawolf` package, Loops, REST |
| is about working with QA Wolf's team on a Full Service contract | **Full Service** | Working with Wolves |

- **Features:** one page per feature, meaning something a customer uses and QA Wolf would market, such as coverage mapping, AI investigation, or loops. A task done with the features isn't one (fixing bugs with your coding agent is an integration), and neither is plumbing. A feature page has the shape of Coverage Mapping and QA Wolf MCP: what the feature does, how it works, and an FAQ for the questions a reader brings, such as whether they can turn it off. It's organized around what the reader wants to get done, not the feature's parts, and it says what each use gets them in a concrete sentence ("the result shows on the pull request before it merges"), never an advertisement.
- **Solutions:** the function comes first and the platform under it. Camera holds its Android, iOS, macOS, Windows, and Electron pages, and not every function has every platform. The exception is a kind of app: a framework or a platform, such as Flutter, Electron, a browser extension, or a Mac or Windows desktop app. It gets its own page when a reader would have reason to believe something about it makes their app less testable, or to question whether QA Wolf supports it, and those pages are grouped by platform under Mobile and Desktop.
- **Integrations:** the instructions for hooking QA Wolf up to the reader's tools (Jira, Xray, GitHub, a coding agent) or for getting something into QA Wolf, such as a build or a connection to a private network. Setup walkthroughs, like deployment testing, go here. Starting a VPN tunnel from inside a flow is part of how a test works, so it's a Solutions page under Networking, while connecting QA Wolf's infrastructure to your network is Integrations › VPN. Everything about legacy triggers sits in Legacy Triggers, for the teams still on them.
- **References:** field, function, and endpoint detail. A tool's task pages and its reference go to different tabs: the QA Wolf CLI's guides are in Integrations, and its commands are in References.

Two more things decide where content goes:

- **A feature that's part of something else nests under it,** as a section or a child page, instead of becoming a new page or group. Giving the agent a task (Run AI) and tags are sections of the Loops page, and Smart Smoke Suites, a kind of loop, is a page under Loops.
- **Pages aren't merged or split to change the count.** Two pages that do different jobs stay apart, however alike they look.

## 2. Facts come from the product, never from another docs page

Docs pages fall out of date, so a page is never evidence of how QA Wolf works. Check behavior, endpoints, tool and package names, and install steps against the shipped code and packages, or the live tools, before writing them. When something can only be sourced from another page, say so and treat it as unverified. Reading a page to decide what to edit is fine.

Copy every identifier a reader or an agent will paste (a command, a flag, an environment variable, a path) from the shipped package, character for character. To a person `QAWOLF_API_URL` and `QAWOLF_HOST_URL` look alike, but an agent will use whichever one the page says.

## 3. A change reaches every page that leans on it

When a feature changes, the docs change everywhere it shows up, not only on its own page. Before the change is done, list what it touches:

- **The words it renames or retires,** and every page that still uses them, across the whole docs.
- **What's now a kind of it.** When triggers became loops, a schedule, PR testing, and a Smart Smoke Suite each became a kind of loop, and the pages about them had to say so. A kind of something, or a property of it such as a run's status, isn't its own Glossary entry. It's listed under the thing.
- **The Glossary, the navigation, and the pages that link in.**

Read those pages as a reader arriving cold would, and fix what no longer fits, in the same pull request or the next one. Check the open pull requests on those pages first, so the fix doesn't collide with someone else's.

## 4. Public wording only

The docs repo is public, so pages, examples, commit messages, and pull request descriptions use customer-facing words. No internal feature-flag names, internal file paths, chat links or IDs, or customer names, in examples included.

## 5. One word per concept

Use the canonical term everywhere in prose. Identifiers in code (type names, field names) keep their own spelling, and only the sentences around them change.

| Concept | Use | Not |
|---|---|---|
| A sequence of test steps | **flow** | test, test case, workflow (except a literal field or type name, such as `workflowsInRunCount`) |
| The account-level container | **workspace** | team |
| A QA Wolf test environment (staging, production) | **environment**, or **ephemeral environment** on first use on a page about the ones CI creates | |
| The object `createXClient(...)` returns | **client**, named for its package ("the testkit client") | instance |
| Workspace-level automation that runs flows on a deployment or a schedule | **loop** | trigger as a noun. "Trigger" is fine as a verb ("a deploy triggers a run") |
| The per-environment automation that loops replaced | **legacy trigger**, the only noun use of "trigger" | old trigger, legacy loop |
| A loop action that gives QA Wolf's agent instructions to carry out | **give the agent a task**, with the app's label where the reader needs to find it: "give the agent a task (Run AI)" | Run AI as the name in prose, "runs AI", a Run AI loop |
| How an operation reports failure | **throws** if it throws, or **returns a `failed` or `aborted` outcome** if it returns a result | one word for both: testkit throws and `@qawolf/ci-sdk` doesn't, so say which |
| Arrange, Act, Assert | **Arrange-Act-Assert (AAA)** the first time on a page, then **AAA** | Arrange, Act, Assert; a bare AAA before it's spelled out |

The table is for the people writing the docs. A page defines a term by what it is ("A legacy trigger is the automation that came before loops"), never by quoting the table ("As a noun, trigger means a legacy trigger").

Where packages really differ, say so. Testkit throws and `@qawolf/ci-sdk` returns outcomes, and some config types are named `Options` and others `Config` because those are the exported names. Don't make the prose sound consistent at the cost of being wrong.

## 6. Cut the filler

Delete these. The sentence usually gets shorter and clearer with no other change.

- "Current behavior from the implementation:", "The implementation accepts…": state the fact.
- "Current" or "currently" as a reflexive hedge ("the current code exposes this", "there is no top-level helper today"). If something is unstable, say how, in a `<Note>`: "This may change before v1."
- "It's worth noting that…", "This is because…", and "Reach for X when…" in place of a direct instruction.
- Sentences about the page itself: "This page explains…", "The sections below describe…".
- An opening that repeats the `description`, which Mintlify shows under the title. Start with what the description doesn't say. A `<Check>` below it states the prerequisite, not the description again.
- The reason behind a requirement. "Use a token with the **Maintainer** role. Developer tokens can't create pipeline checks on protected branches." loses its second sentence, since the reader only needs to pick Maintainer. What happens if the reader skips a step isn't a reason, and it stays, in a `<Warning>`.
- A "for example" on a condition the reader already recognizes. "If your GitLab instance blocks outbound HTTPS (for example, an air-gapped installation)" ends at "HTTPS".

## 7. One idea per sentence

A sentence with more than one subordinate clause (a "which", a second "so", a parenthetical and a dash) gets split: the fact first, then the consequence.

- Before: "QA Wolf runs Android flows on ephemeral emulators — a fresh emulator is provisioned for each run and discarded when it finishes, so every run starts from a clean, predictable state with nothing carried over from a previous one."
- After: "QA Wolf runs Android flows on ephemeral emulators. A fresh one is provisioned for each run and discarded when it finishes, so nothing carries over from a previous run."

## 8. Active voice

Name the actor, usually "you", QA Wolf, or the function: "QA Wolf base64-encodes attachments before sending the request", not "attachments are base64-encoded before the request is sent". Passive is fine when the actor doesn't matter: "the file is stored in team storage".

## 9. Say "you" to the reader

A page that tells the reader what to do (a walkthrough, troubleshooting, a next step) says "you". Reference entries, such as signatures and field tables, can stay impersonal. Either way, a page keeps one voice: a troubleshooting page doesn't switch between "you" and impersonal fragments from one entry to the next.

## 10. First person: the product is third person, the service team is first

Choose by the subject of the sentence, not the tab it's on.

- **QA Wolf the product is third person.** What the platform does on its own, such as running flows, re-signing an app, or storing artifacts, names it: "QA Wolf re-signs your app", never "we re-sign your app".
- **QA Wolf's team is first person, on Full Service pages.** Sentences about people doing work for the reader take "we": "we generally start with the most complex flows." A Full Service page still says "QA Wolf runs your flows in parallel", because that's the platform.
- **No "we" as a vague authority.** "We recommend" is the product speaking, so state the requirement or name the product.
- **"Your team" and "our team" stay apart,** most of all in a table of who does what.

## 11. The Oxford comma, always

Every series of three or more takes the serial comma ("A, B, and C"), in body copy, titles, descriptions, and link text. When an item has its own "and", split the sentence instead of stacking commas.

## 12. Section order

Nothing on a page points ahead to its own explanation.

- **Define before you use.** A term, an example, or a rule ID appears after the section that defines it. Move the definition up or the reference down.
- **Keep a promise next to its payoff.** When a section points at something ("the rules table below", "consider splitting the flow instead"), what it points at comes right after it.
- **Constraints before the how-to,** in plain text near the top, never in a collapsed accordion. Which files you can upload comes before the upload.
- **The concept before the mechanics.** When a page is about a shape, such as the Arrange-Act-Assert structure every flow follows, lead with the shape and then the syntax that builds it.
- **The most on-topic section first.** On "Share logic across flows", passing data between flows comes before environment variables.
- **The title is a promise.** A title that names an action ("Upload files") gets a section that shows the action, not only a link to it.

## 13. Headings: sentence case, the left rail in title case

Every heading is in sentence case. Every left-rail label is in title case, so they all match: each group's name in `docs.json` and each page's `sidebarTitle`. Title case follows Chicago: capitalize the first and last words and every major word, and lowercase the articles, conjunctions, and prepositions between them ("Fix Bugs with Your Coding Agent", "Set Up a Project"). Names keep their own spelling (iOS, GitHub, `@qawolf/flows`). A page's `title` is its heading, so it stays in sentence case, and a page whose title isn't title case sets a `sidebarTitle`.

A troubleshooting heading names the exact symptom: an error message or a command in backticks, exactly as it appears (`` `outcome` is `"failed"` ``), or else a short sentence-case phrase. Never title-case an error message.

## 14. Heading levels and anchors

The frontmatter `title` is the page's H1, so the body starts at `##`:

- **`##`** — a section.
- **`###`** — a subsection.
- **`####`** — the deepest heading, used sparingly. Below it, use a bold lead-in on a paragraph.

Never open a page at `###`, and never skip a level.

Only `##`, `###`, and `####` get an anchor and an entry in "On this page". Deeper headings, `<Step>` titles, and `<Accordion>` titles get neither, so a heading's level also decides whether readers can link to it. An anchor comes from the heading's text, so renaming a heading breaks links to it and changing its level doesn't. A placeholder keeps its angle brackets in the anchor (`` `build upload <file>` `` becomes `#build-upload-<file>`), and the link check doesn't catch a dead in-page anchor, so link the parent section or read the real `id` off the preview.

## 15. Steps: only what the reader does themselves

A page says what a feature does, what it needs (access, permissions, limits), and what to ask the agent for. It doesn't explain the app's screens, whether in steps, a table, or a sentence: which button to select, what to pick in a dialog, how to answer a question in each tool. QA Wolf's agents do that work in the app, and a click path goes stale every time a screen changes. One line saying where the reader sets something up is fine: "Go to **Settings → Integrations** to connect GitHub or GitLab."

Steps are for what the reader does themselves: installing an app in another tool, creating a key, setting an environment variable, or running a command.

- **When the order matters, use `<Steps>`,** inside the section whose procedure it is. Two REST calls where the second uses the first's output count.
- **Never write a procedure another way:** as numbered headings ("## Step 1"), a plain numbered list, or a chain in prose ("Turn on X, then install Y").
- **When the order doesn't matter,** as in a checklist, an either/or, or a single item, use bullets or prose.
- **A numbered list of the system's own order,** such as a fallback order, isn't a procedure and stays a plain numbered list.
- **In one page's `<Steps>`, every `<Step>` has a `title` or none does.**

## 16. Callouts: one job each, one at a time

- **`<Check>`** — a prerequisite the reader needs before starting, such as an API key, a setting, or an earlier step, and nothing else.
- **`<Warning>`** — something that breaks, fails silently, or gives a wrong result if it's ignored. If skipping it only leaves the reader less informed, it isn't a warning.
- **`<Note>`** — a fact worth knowing that isn't dangerous to miss, such as a default, an edge case, or a limit.
- **`<Tip>`** — optional advice the reader is fine without.

Never put one callout right after another. If two facts both feel callout-worthy, one of them isn't, so make it body copy or merge the two.

## 17. Examples: labeled and self-contained

Every standalone code sample gets its own "Example:" line ("Examples:" for several), unless it continues a sentence that ends in a colon.

A made-up example is fine when it stands on its own and makes the point better than the page could without it. It never carries through a page. Readers scan docs, and an example set up at the top that later sections lean on makes them read the whole page to follow any part of it. Say what the feature does in general terms, and give each example its own section's context.

## 18. Reference entries: fragments, term lists, and return values

- **Field and parameter tables:** a capitalized fragment ending in a period, in the same register down the table. "Overrides the environment URL. Available in tests as `process.env.URL`.", not "This field overrides the environment URL that is used, and it is available in tests as `process.env.URL`."
- **Term lists** outside a table take one shape, `- **Term** — definition.`, with definitions as parallel as a table's. Never make the bolded term the sentence's subject (`**Arrange** sets up state.`), and never use paragraphs separated by blank lines. An item too long to bullet wants a table or its own heading.
- **Return values** get their own sentence: "Starts Android automation for the active flow. Returns:", not "`launch()` starts Android automation for the active flow and returns:".

## 19. Write for coding agents too

Coding agents read these docs through the QA Wolf MCP, the `qawolf-cli` agent skill, or by fetching a page, and they act on what they find.

- **Name the machine-readable forms where an agent would use them:** any page as Markdown by adding `.md` (`docs.qawolf.com/quick-start.md`), `/llms.txt` for the index, and `/llms-full.txt` for the full text. Quick start's "For coding agents" section is the model.
- **Address the agent when it's the one acting:** "In CI or an agent sandbox, set `QAWOLF_API_KEY` instead."
- **Only where an agent does the task,** such as CLI and MCP setup, or anything an agent automates or would fetch on its own. A line for agents on a page about reading maintenance reports is noise.

## 20. `keywords` and search

`keywords` frontmatter feeds the page's schema.org data, which external search engines read. On this site it doesn't add a `<meta name="keywords">` tag, and it doesn't affect the docs' own search. Three other things do:

- **The term on the page.** Site search indexes the rendered text. `OpenVPN`, `IPSec`, `Tailscale`, and `Twingate` stay findable on the VPN page because its method table names them.
- **`boost`,** in frontmatter or on a navigation group, multiplies a page's search ranking. Mintlify recommends 0.1 to 10.
- **`searchable: false`** takes a page out of site search and the AI assistant, but not external search. `noindex: true` takes it out of everything.

What earns a keyword:

- **The category, in every phrasing,** shared across a group's pages: `bug tracker`, `issue tracker`, `defect tracking`.
- **Aliases and abbreviations the copy doesn't use:** `ADO` and `AzDO` for Azure DevOps Boards, `Jira Cloud` for Jira.
- **Names a catch-all page covers without mentioning them:** `Trello`, `Bugzilla`, and `ClickUp` on the webhook page.

Not the title's words, which the title already carries, and not invented aliases: four real search terms beat ten guesses. A term that matters enough to search for usually belongs on the page.
