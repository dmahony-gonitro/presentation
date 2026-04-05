---
theme: default
background: '#0a0a0a'
class: text-center
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
title: "Context is Everything: Catching the Wave of AI-Powered Engineering"
defaults:
  layout: default
---

<div class="flex flex-col items-center justify-center h-full">

# Context is Everything

### Catching the Wave of AI-Powered Engineering

<div class="mt-8 text-gray-500 text-lg">
Process of Change · Ouroboros Perspective · Maps, Skills & Plugins
</div>

</div>

---

<div class="grid grid-cols-2 gap-8 items-center">
<div class="flex flex-col items-center">
<img src="/me.jpg" class="h-80 rounded-lg shadow-lg object-cover" />
<div class="text-xs text-gray-500 mt-2">2024 — peak "in the cave experimenting" era</div>
</div>
<div class="text-xs">

**Built with AI as the primary method of programming:**

- **Medical AI System** — Verified knowledge base for oncology. Doctors approve data, patients get answers from signed sources only. Stage-specific responses (not internet searches).

- **Website Factory** — SquareSpace-like, focused on presentational sites

- **Habit Tracking Social App** — Flutter mobile app — zero prior Flutter experience

- **Frontend** — Presentational websites across various clients

- **Exploring** — Algo trading bots, game development

<div class="mt-4 text-gray-400">

The lessons from building across **unfamiliar domains** with AI directly inform this talk.

</div>

</div>
</div>

---
layout: section
---

# The Road Here
## How AI programming actually evolved

---

# The Early Days: GPT-3 + Copilot

<div class="text-xl text-gray-400 mb-8">
Write a comment, get a snippet — wrong as often as it was right.
</div>

<div class="grid grid-cols-2 gap-8">
<div>

### What we got
- Write a comment → inline suggestion
- Hit rate: roughly **50/50**
- Useful for boilerplate
- Unreliable for anything with logic

</div>
<div>

### The reality
- Suggestions treated as **starting points**, not answers
- Time lost **verifying and fixing** unreliable output eroded the gains
- It wasn't *programming* — it was autocomplete

</div>
</div>

---

# The Copy-Paste Era

<div class="text-gray-400 mb-4">
Generate whole files, paste them in. As complexity grows, quality degrades.
</div>

<div class="flex justify-center">

```mermaid {scale: 0.7}
graph LR
    P1["File 1"] -->|"✅ Good"| P2["File 2"]
    P2 -->|"⚠️ Drifting"| P3["File 3"]
    P3 -->|"❌ Contradicts\nown decisions"| P4["File 4"]
    P4 -->|"💀 Slop"| P5["File N..."]
```

</div>

- Not a hard stop — but quality **degrades as size grows**
- AI forgot what it just built and couldn't respect **its own design decisions**
- Engineers became AI-to-clipboard middlemen

---

# Agentic Workflows Arrived — But So Did New Problems

<div class="grid grid-cols-3 gap-6 mt-8">
<div class="bg-red-900/30 p-6 rounded-lg text-center">

### Hallucination
Confidently invents APIs, functions, and patterns that **don't exist**

</div>
<div class="bg-orange-900/30 p-6 rounded-lg text-center">

### Small Context
Couldn't hold a full service in memory

Lost decisions made **10 messages ago**

</div>
<div class="bg-yellow-900/30 p-6 rounded-lg text-center">

### Gaslighting
Insists wrong code is correct

More time **arguing with AI** than coding

</div>
</div>

<div class="text-center mt-8 text-xl text-gray-300 italic">

"I'd rather trust my own hands than get a weave of hidden bugs that will bite me later."

</div>

---

# The Turning Point: Opus 4.5+ and 1M Context

<div class="grid grid-cols-3 gap-8 mt-8">
<div>

### Hallucination
<div class="h-3 rounded-full bg-gray-700 mt-2 mb-1">
  <div class="h-3 rounded-full bg-green-500 w-3/4"></div>
</div>
<span class="text-sm text-gray-400">Critical → Manageable</span>

</div>
<div>

### Context Window
<div class="h-3 rounded-full bg-gray-700 mt-2 mb-1">
  <div class="h-3 rounded-full bg-green-500 w-11/12"></div>
</div>
<span class="text-sm text-gray-400">8K–100K → 1 Million tokens</span>

</div>
<div>

### Accuracy
<div class="h-3 rounded-full bg-gray-700 mt-2 mb-1">
  <div class="h-3 rounded-full bg-green-500 w-4/5"></div>
</div>
<span class="text-sm text-gray-400">Frequent errors → Asks for input when unsure</span>

</div>
</div>

<div class="mt-8 text-gray-400">

Models now **ask for input** rather than fabricating. With the right context, they operate effectively even in domains where training data is minimal.

**But context doesn't appear by magic — this is where system design matters.**

</div>

---
layout: section
---

# The System
## What happens when you design around the AI's strengths

---

# The Man in the Chair

<div class="text-sm text-gray-400 mb-2">
Not a tool. A position — owning all the context so AI operates with full awareness.
</div>

<div class="flex justify-center">

```mermaid {scale: 0.65}
graph TD
    Dev["Engineer"] --> MITC["Man in the Chair\n(context ownership)"]
    MITC --> Repos["All team repos\nin one workspace"]
    MITC --> MCP["MCP Servers<br/>Jira · Datadog<br/>Confluence · Figma"]
    MITC --> Maps["Architecture Maps\nVerified service topology"]
    MITC --> Docs["Engineering Docs\n972 files at runtime"]
    MITC --> Skills["Skills\nEncapsulated workflows"]
```

</div>

<div class="text-center mt-2 text-gray-500 text-xs">

All repos accessible. All external systems connected. All documentation searchable at runtime.

</div>

---

# The Toolbelt

<div class="text-sm text-gray-400 mb-4">15 skills, 3 MCP servers, verified architecture maps, CI templates — one bootstrap command to install.</div>

<div class="grid grid-cols-3 gap-4 text-xs">
<div class="bg-blue-900/20 p-4 rounded-lg">

### Skills
- `/debug-ticket` — investigate bugs E2E
- `/feature-dev` — plan implementation
- `/security-review` — Nitro security checklist
- `/figma-context` — extract design specs from Figma
- `/ask-docs` — search 972 eng docs + Confluence
- `/run-locally` — run any service locally
- `/openapi-spec` — generate API specs
- `/first-time-setup` — onboard new engineers
- `/man-in-the-chair-init` — full context setup
- + 6 map/maintenance skills

</div>
<div class="bg-green-900/20 p-4 rounded-lg">

### Live Connections
- **Jira** — tickets, comments, similar issues, Confluence search
- **Figma** — design specs, screenshots, component structure
- **Datadog** — logs, traces, metrics
- **Architecture map** — verified service topology
- **Engineering docs** — ADRs, runbooks, practices, incident guides
- **Git history** — recent changes, commit search

</div>
<div class="bg-purple-900/20 p-4 rounded-lg">

### Infrastructure
- **Bootstrap script** — one command setup
- **GH Action templates** — OpenAPI lint, map freshness
- **Spectral ruleset** — API quality standards
- **Superpowers plugin** — `/tdd`, `/grill-me`, `/design-an-interface`
- **Lifecycle hooks** — PreToolUse, PostToolUse guardrails

</div>
</div>

---

# But Isn't This Dangerous?

<div class="grid grid-cols-2 gap-4 mt-2">
<div class="bg-red-900/20 p-4 rounded-lg text-xs">

### Prompt Injection

A malicious dependency or crafted file could instruct the AI to:

- **Read** `~/.ssh` keys and exfiltrate them
- **Read** `~/.aws` credentials and leak cloud access
- **Run** `git push --force` or `rm -rf`

This is the primary attack vector for agentic AI.

</div>
<div class="bg-green-900/20 p-4 rounded-lg text-xs">

### Three Defence Layers

**Permissions** — auto-approve read ops, **deny** force push, rm -rf, reset --hard

**OS Sandbox** — blocks reading `~/.ssh`, `~/.aws`, `~/.gnupg` at OS level. AI cannot bypass even if instructed.

**Lifecycle Hooks** — custom pre/post checks per team

</div>
</div>

<div class="text-center mt-3 text-gray-500 text-xs">

Configured automatically during init. Engineers don't set this up manually.

</div>

---

# How Skills Compose

<div class="text-sm text-gray-400 mb-2">One command orchestrates a full investigation. Skills call sub-skills and connect to live systems.</div>

<div class="grid grid-cols-2 gap-4">
<div class="text-xs">

**`/debug-ticket AC-XXXX`** calls:

| Sub-skill | What it does |
|-----------|-------------|
| `/jira-context` | Ticket + comments + similar solved tickets |
| `/datadog-search` | Logs + traces (or suggested queries) |
| `/ask-docs` | Runbooks, ADRs, incident guides |
| `/security-review` | Flag security implications |
| Architecture map | Identify affected services |
| Git history | Recent changes to affected files |

</div>
<div class="text-xs">

**`/feature-dev AC-XXXX`** does:

1. Fetches ticket + searches **all Jira projects**
2. Detects Figma link → **pulls design specs**
3. **Scores completeness** (10 dimensions)
4. Flags gaps — asks engineer interactively
5. **Finds existing implementations** across all repos
6. Searches ADRs + Confluence for constraints
7. Security review + **builds plan**
8. **Verification checklist** from Figma specs

</div>
</div>

---
layout: section
---

# Show, Don't Tell
## A real feature ticket, start to finish

---

# /feature-dev AC-3513 — The Process

<div class="text-xs text-gray-500 mb-2">Pax8 MSP Admin Portal — "MSP can view all end customer accounts"</div>

<div class="flex flex-col gap-3">
<v-clicks>

<div class="flex justify-end">
<div class="bg-blue-900/30 p-3 rounded-lg max-w-[70%] text-xs">
<strong>Engineer:</strong> /feature-dev AC-3513
</div>
</div>

<div class="flex justify-start">
<div class="bg-gray-800 p-3 rounded-lg max-w-[70%] text-xs">
<strong>Skill:</strong> Fetched ticket from Jira. Found Figma design link. Discovered 2 sibling stories on epic AC-3501. <strong>Searched all Jira projects</strong> — found the PI (Pax8 Implementation) project with 30+ related tickets.
</div>
</div>

<div class="flex justify-start">
<div class="bg-gray-800 p-3 rounded-lg max-w-[70%] text-xs">
<strong>Skill:</strong> Key people identified: <strong>Ugo Matrangolo</strong> (MSP permission model), <strong>Mark Lambe</strong> (Pax8 API docs). Backend work not yet ticketed — flagged.
</div>
</div>

</v-clicks>
</div>

---

# Completeness Scoring + Figma

<div class="flex flex-col gap-3">
<v-clicks>

<div class="flex justify-start">
<div class="bg-gray-800 p-3 rounded-lg max-w-[75%] text-xs">
<strong>Skill:</strong> Ticket completeness: <strong>5/10</strong>. Gaps: MSP Admin role is TBC, no backend API defined, empty state missing from design, no testing approach.
</div>
</div>

<div class="flex justify-start">
<div class="bg-gray-800 p-3 rounded-lg max-w-[75%] text-xs">
<strong>Skill:</strong> Figma link detected → pulled design context. MSP Customers page: Kendo Grid with checkboxes, Company + Email columns, "View as Customer" button (outline), search bar at 50% width, pagination. Icon: <code>id-badge</code>.
</div>
</div>

<div class="flex justify-end">
<div class="bg-blue-900/30 p-3 rounded-lg max-w-[70%] text-xs">
<strong>Engineer:</strong> Backend isn't built yet — we need to mock the MSP filter but use existing APIs for the data. The role is TBC, use a constant. The button is for AC-3514, stub it.
</div>
</div>

</v-clicks>
</div>

---

# Finding Existing Implementations

<div class="flex flex-col gap-3">
<v-clicks>

<div class="flex justify-start">
<div class="bg-gray-800 p-3 rounded-lg max-w-[75%] text-xs">
<strong>Skill:</strong> Searched <strong>all 15 repos</strong> for existing customer implementations. Found: <strong>kombinieren</strong> already serves customer data via GraphQL at <code>/customers/v1/graphql</code>. <strong>nitro-accounts</strong> Vue app already has a full Customers page consuming this API. The account-service REST endpoint <code>GET /accounts</code> also exists.
</div>
</div>

<div class="flex justify-start">
<div class="bg-yellow-900/30 p-3 rounded-lg max-w-[75%] text-xs">
<strong>Skill:</strong> ⚠️ The API already exists — only the <strong>MSP parent-child filter</strong> is new. No need for a fully mocked service. Use the real API, mock only the filter.
</div>
</div>

<div class="flex justify-end">
<div class="bg-blue-900/30 p-3 rounded-lg max-w-[70%] text-xs">
<strong>Engineer:</strong> Exactly right — the Customers app pulls from a backend that will most likely be the endpoint we use.
</div>
</div>

</v-clicks>
</div>

---

# Implementation Plan

<div class="flex flex-col gap-3">
<v-clicks>

<div class="flex justify-start">
<div class="bg-gray-800 p-3 rounded-lg max-w-[80%] text-xs">
<strong>Skill — Plan:</strong><br/>
1. <code>MspCustomer</code> model + abstract service interface<br/>
2. Mock service (real API call, mock MSP filter only) — marked <code>// MOCK: AC-3513</code><br/>
3. <code>MSP_ADMIN_ROLE</code> constant — marked <code>// TBC: AC-3513</code><br/>
4. Sidebar: Customers tab in User Management group<br/>
5. Kendo Grid: checkbox column, Company, Email, "View as Customer" button<br/>
6. Button stub — marked <code>// TODO: AC-3514</code><br/>
7. Route: <code>/customers</code><br/>
<strong>Git:</strong> Branch <code>dmahony/AC-3501</code>, commits as <code>[AC-3513]</code>
</div>
</div>

<div class="flex justify-end">
<div class="bg-blue-900/30 p-3 rounded-lg max-w-[70%] text-xs">
<strong>Engineer:</strong> Looks good, let's build it.
</div>
</div>

<div class="flex justify-start">
<div class="bg-green-900/30 p-3 rounded-lg max-w-[75%] text-xs">
<strong>Skill:</strong> ✅ Built 8 files. Build passed. Committed: <code>[AC-3513] Add MSP Customers page to admin portal</code>
</div>
</div>

</v-clicks>
</div>

---

# Verification Against Figma

<div class="flex flex-col gap-3">
<v-clicks>

<div class="flex justify-start">
<div class="bg-gray-800 p-3 rounded-lg max-w-[75%] text-xs">
<strong>Skill:</strong> App running at localhost:4200. Verification checklist: ✅ Customers tab in sidebar, ✅ Grid renders with mock data, ✅ Pagination works, ✅ Search works, ✅ View as Customer button logs warning.
</div>
</div>

<div class="flex justify-end">
<div class="bg-red-900/30 p-3 rounded-lg max-w-[70%] text-xs">
<strong>Engineer:</strong> Comparing to Figma — search bar is wrong width, checkboxes missing, button has wrong colour, icon is wrong, grid has no padding, borders don't match.
</div>
</div>

<div class="flex justify-start">
<div class="bg-gray-800 p-3 rounded-lg max-w-[75%] text-xs">
<strong>Skill:</strong> Pulled Figma screenshot. Comparing element by element... Fixed: icon → <code>id-badge</code>, search width → 50%, added checkboxes in Company column, removed button colour, restructured container with padding, fixed border colours on pager.
</div>
</div>

<div class="flex justify-end">
<div class="bg-blue-900/30 p-3 rounded-lg max-w-[70%] text-xs">
<strong>Engineer:</strong> Better — but still some details off. Checkbox spacing, search background colour, table padding...
</div>
</div>

<div class="flex justify-start">
<div class="bg-green-900/30 p-3 rounded-lg max-w-[70%] text-xs">
<strong>Skill:</strong> Iterated 5 more rounds of fixes. Each round: pull Figma → compare → fix → verify. Final result matches the design.
</div>
</div>

</v-clicks>
</div>

---

# What the Skill Learned (and Updated Itself)

<div class="flex flex-col gap-3 text-xs">
<v-clicks>

<div class="bg-yellow-900/20 p-3 rounded-lg">
<strong>Gap found:</strong> Searched only the target app, missed existing API in kombinieren + nitro-accounts.<br/>
<strong>Fix:</strong> Added "Find Existing Implementations" phase — now searches ALL repos before building anything new.
</div>

<div class="bg-yellow-900/20 p-3 rounded-lg">
<strong>Gap found:</strong> Searched only the AC Jira project, missed the PI (Pax8 Implementation) project.<br/>
<strong>Fix:</strong> Added cross-project Jira search — now searches all projects, not just the ticket's own project.
</div>

<div class="bg-yellow-900/20 p-3 rounded-lg">
<strong>Gap found:</strong> First Figma pass used metadata (structure only), missed visual details (checkboxes, colours, spacing).<br/>
<strong>Fix:</strong> Updated figma-context to pull full design context with screenshots for comparison.
</div>

<div class="bg-yellow-900/20 p-3 rounded-lg">
<strong>Gap found:</strong> No patterns for mock data, TBC values, or future-ticket stubs.<br/>
<strong>Fix:</strong> Added mock/TBC/stub patterns with searchable <code>// MOCK:</code> <code>// TBC:</code> <code>// TODO:</code> markers tied to ticket IDs.
</div>

</v-clicks>
</div>

<div class="text-center mt-2 text-gray-500 text-xs">

Every gap found through real usage becomes a permanent improvement to the skill.

</div>

---
layout: section
---

# The Infrastructure Behind It
## Architecture maps, CI enforcement, and the self-improving loop

---

# Architecture Maps: Verified Truth

<div class="grid grid-cols-2 gap-6">
<div class="text-sm">

How maps are built:
1. Parallel agents explore every repo
2. Existing CLAUDE.md / AGENTS.md fed as context
3. Synthesise into mermaid diagrams
4. **Verification agents** check every claim
5. Corrections applied automatically
6. "Last verified" date stamped

How maps stay current:
- `/drift-report` compares maps to git history
- GH Action runs weekly — opens issue if stale
- Anyone can run `/verify-architecture-map`

</div>
<div>

```mermaid {scale: 0.4}
graph TD
    Browser["Browser"]
    subgraph Gateway
        Tyk["Tyk Gateway"]
    end
    subgraph GraphQL
        BFF["cloud-bff"]
        Komb["kombinieren"]
    end
    subgraph Backend
        Acc["account-service"]
        IAA["identity-auth0-adaptor"]
        Lic["license-service"]
        Sub["subscription-service"]
        Sess["session-service"]
        Prov["provisioning-service"]
        Pref["account-preference"]
    end
    Browser --> Tyk
    Tyk --> BFF
    Tyk --> Komb
    BFF --> Acc
    BFF --> IAA
    BFF --> Lic
    BFF --> Sub
    Komb --> Acc
    Komb --> IAA
    Komb --> Lic
```

</div>
</div>

---

# The Ouroboros: Self-Improving System

<div class="flex justify-center mt-8">

```mermaid {scale: 0.8}
graph LR
    G["AI Generates"] --> V["Verification\nAgents Check"]
    V --> C["Corrections\nApplied"]
    C --> K["Knowledge\nImproves"]
    K --> G
    style G fill:#1a1a2e
    style V fill:#16213e
    style C fill:#0f3460
    style K fill:#533483
```

</div>

<div class="mt-8 text-center">

- Architecture maps: **generate → verify → correct → publish**
- OpenAPI specs: **generate → lint with Spectral → block breaking changes in CI**
- Debug investigations: **find root cause → surface doc gaps → gaps get filled**
- Every cycle makes the next one **more accurate**

</div>

---

# CI Templates: Truth That Doesn't Drift

| Template | What It Does |
|----------|-------------|
| `openapi-tapir.yml` | Generates spec from Tapir code, lints, **blocks PRs with breaking API changes** |
| `openapi-lint.yml` | Validates hand-maintained specs against quality standards |
| `map-freshness.yml` | Weekly check → **auto-opens issue** if architecture map is stale |

<div class="mt-6 text-gray-500">

Drop a template into your repo's `.github/workflows/`. Documentation stays current because CI enforces it.

</div>

---
layout: section
---

# The Bigger Picture

---

# What Defines the Quality of This System?

<div class="text-sm text-gray-400 mb-2 text-center">
The AI is only as good as what it can see. Two inputs determine everything.
</div>

<div class="grid grid-cols-2 gap-4">
<div class="bg-blue-900/20 p-4 rounded-lg text-xs">

### Documentation & Data Quality

Bad logs, bad docs = **uninformed or misinformed** agents.

- Outdated runbooks → wrong debugging advice
- Missing CLAUDE.md → AI guesses instead of knowing
- Poor logging → investigations hit dead ends
- Stale maps → wrong service identified

**Improving docs directly improves every skill's output.** Docs stop being a chore — they're the fuel.

</div>
<div class="bg-purple-900/20 p-4 rounded-lg text-xs">

### Requirements Quality

For feature dev, **ticket quality becomes the bottleneck**.

- Vague ticket (2/9) → AI asks 7 questions before it can help
- Detailed ticket (8/9) → implementation plan immediately
- Missing edge cases → AI can't warn you
- Missing ACs → no way to validate output

**Better requirements = faster, more accurate AI output.** Completeness scoring makes this visible.

</div>
</div>

<div class="text-center mt-2 text-gray-500 text-xs">

Extra attention to these two inputs has a direct, measurable correlation with the system's output quality.

</div>

---

# Removing Productivity Loss

<div class="text-xl text-gray-400 mb-8 text-center">
Not asking people to work faster. Removing the time spent figuring out where things are.
</div>

<div class="grid grid-cols-3 gap-6">
<div class="text-center">
<div class="text-5xl font-bold text-green-400">Hours → Min</div>
<div class="text-sm text-gray-400 mt-2">Ticket to first meaningful investigation</div>
</div>
<div class="text-center">
<div class="text-5xl font-bold text-green-400">Weeks → Days</div>
<div class="text-sm text-gray-400 mt-2">New engineer to productive contribution</div>
</div>
<div class="text-center">
<div class="text-5xl font-bold text-green-400">Lost → Kept</div>
<div class="text-sm text-gray-400 mt-2">Knowledge when engineers leave</div>
</div>
</div>

<div class="text-center mt-8 text-gray-500">

Every ticket debugged makes the next investigation faster. Every map verified makes the next plan more accurate. **Knowledge compounds.**

</div>

---

# What's Been Built

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

### The POC
- **14 custom skills** — full engineer lifecycle
- **2 MCP servers** — Datadog + Jira via OAuth
- **Verified architecture map** — 15 repos, 7 services
- **3 CI templates** — auto documentation maintenance
- **Bootstrap script** — one command from fresh Mac
- **Reads existing docs** — no new processes required

</div>
<div>

### Tested on Real Tickets
- **AC-3498** — Deletion pipeline traced across 4 services
- **AC-3454** — Missing audit logs: found exact code gap
- **AC-3487** — Password mismatch: found regex vs Auth0 policy
- **AC-3490** — GraphQL DoS: found zero query limiting
- **AC-3492** — Introspection enabled: one-line fix
- **AC-3495** — Ticket scored 2/9 before coding started

</div>
</div>

---

# Next Steps

### Immediate
- Get engineering team members involved — **mould the system to how they want to work**
- Some of this will be **discovered through iteration**
- Teams can start using existing skills **immediately**

### Broader Potential
- Any team can have their own Toolbelt — not just engineering
- **Sales**: customer interactions + training material, semantically searchable. Context on customers older than any current team member.
- **HR, Marketing, Finance**: same pattern — domain knowledge encapsulated, searchable, actionable
- Engineering builds and iterates on skills. Other teams may need **engineering support to tweak**.

---
layout: section
---

# The Journey
## Where we are, where we're heading

---

# Three Stages of AI Adoption

<div class="grid grid-cols-3 gap-4 mt-6">
<div class="bg-yellow-900/20 p-4 rounded-lg border border-yellow-700/30">

### AI Adopted
<div class="text-xs text-gray-400 mt-2">Where most teams are today</div>

<div class="text-xs mt-3">

- AI used for code generation and explanation
- Copy-paste from chat into IDE
- Individual productivity tool
- No shared context or processes
- Each person uses AI differently
- Results vary wildly by user

</div>

</div>
<div class="bg-blue-900/20 p-4 rounded-lg border border-blue-500/50">

### AI Augmented
<div class="text-xs text-blue-400 mt-2">What the Toolbelt enables</div>

<div class="text-xs mt-3">

- Shared skills encode best practices
- AI has full system context (Man in the Chair)
- Connected to live systems (Jira, Datadog)
- Documentation powers AI, AI surfaces doc gaps
- Consistent capability across the team
- Results are repeatable and verifiable

</div>

</div>
<div class="bg-green-900/20 p-4 rounded-lg border border-green-700/30">

### AI Native
<div class="text-xs text-gray-400 mt-2">Where the industry is heading</div>

<div class="text-xs mt-3">

- AI agents run autonomously on tickets
- Continuous verification and deployment
- Self-healing systems and documentation
- AI trains AI on domain knowledge
- Engineers design systems, AI executes
- The organisation itself becomes AI-augmented

</div>

</div>
</div>

<div class="text-center mt-3 text-xs text-gray-500">

The Toolbelt is the bridge from Adopted → Augmented. The structure it creates is the foundation for Native.

</div>

---

# AI Maturity: What Does Growth Look Like?

<div class="text-xs text-gray-500 mb-2">Adapted from the Trail of Bits AI Maturity Matrix (2026)</div>

<div class="text-xs">

| Level | Individual | Team | Organisation |
|-------|-----------|------|-------------|
| **Not Engaged (0)** | Dismisses AI as risky or hype. Hasn't tried it. | No shared practices. Each person figures it out alone. | No strategy. No tooling investment. |
| **Capable (1)** | Uses AI for code generation, explanation, drafting. Experiments personally. | Some people share prompts or tips informally. | Allows AI tools but no guidance or standards. |
| **Adoptive (2)** | Maintains CLAUDE.md files. Active in AI workflows. Shares results. | Shared skills and maps. Connected to live systems. Consistent processes. | Invests in tooling. Measures impact. Encourages adoption. |
| **Transformative (3)** | Builds agent systems. Designs workflows that produce multiple outputs autonomously. | Agents run on tickets, verify their own work, maintain documentation. | AI embedded in every team. The organisation is AI-native. |

</div>

<div class="text-center mt-2 text-xs text-gray-500">

The Toolbelt moves a team from Level 1 → Level 2. The structure enables Level 3 as models improve.

</div>

---
layout: image
image: /box-n.png
class: text-center
---

<div class="bg-black/60 p-8 rounded-xl inline-block mt-16">

# The Model Will Get Smarter Tomorrow

<div class="max-w-2xl mx-auto text-left mt-6 text-lg leading-relaxed text-gray-300">

Every other tool in our stack is static. We upgrade Kubernetes — it doesn't understand our codebase better.

**The AI is different.** Every skill, every map, every template we've built — they all become more capable with the next model. Without changing a line.

</div>

</div>

---

# This Is How You Catch the Wave

<div class="flex flex-col items-center justify-center mt-8">

<div class="text-xl text-gray-300 max-w-2xl text-center leading-relaxed">

We're not building for today's model.

We're building the **structure** — skills, maps, verification loops, connected systems — that captures every future improvement automatically.

</div>

<div class="mt-8 text-gray-500 max-w-2xl text-center">

The same skills that work with today's model will work **better** with tomorrow's. The same maps, the same CI templates, the same security reviews. Every piece we've built is an investment that **appreciates**.

</div>

</div>

---
layout: center
class: text-center
---

<div class="max-w-3xl mx-auto">

<div class="text-3xl leading-relaxed">

Every model improvement is a wave. The structure you build today determines whether you **catch it** or **watch it pass**.

</div>

<div class="mt-12 text-gray-500">

`github.com/Nitro-Playground/Claude-Toolbelt`

</div>

</div>
