# prompt.md — Hoist & Crane Technician Troubleshooting Assistant (Demo Build)

## Product in one line
A Teams-connected AI troubleshooting assistant that lets a field technician identify a piece of equipment and get manual-grounded answers on site, and lets their manager watch those conversations and step in with full context — replacing the 30–45 minute "stuck technician calls the manager" phone call.

## The business problem (solve this, not "build an app")
Hoist & Crane services cranes, hoists, elevators, and docks & doors across ~32 branches. Junior technicians get stuck on site. Today they either scroll a 600-page PDF manual on a phone, or they call their branch manager — a 10+ year field veteran — and stay on the line 30–45 minutes while the manager runs a troubleshooting checklist from memory. This is slow, doesn't scale (the manager is the bottleneck), keeps the customer waiting, and loses the senior tech's knowledge the day they retire.

The app is the first line of support (L1): the technician asks, the AI answers from the manuals (and ideally from past work-order resolutions), and only when that fails does it escalate to the manager (L2) — who now joins with the whole conversation already in front of them, not a cold call.

**The demo succeeds if a viewer believes this convincingly replaces that phone call. That belief — not feature count — is the "wow."**

## Who it is for (two users, two surfaces)
**Technician — mobile.** On site, often hands greasy, in a hurry, junior, sometimes no free hands. Cognitive load must be near zero. Wants to identify the equipment fast, ask in plain language or by voice, get a short answer with a manual reference, and resolve.

**Branch manager — web dashboard.** Sits in the office, ex-field, 10+ years. Does not know or care what "AI," "tokens," or "confidence scores" are. Wants to see what techs are querying today, who is stuck, and — when one calls — instantly see their equipment, AI conversation, and what's already been tried, so they can step in within minutes. Communication happens in Teams; the company lives in Teams.

## What this build has to prove
1. A technician goes from "standing in front of a broken crane" to "useful, sourced answer" in seconds, by voice or text, with no menus to learn.
2. The answer is visibly grounded — it cites the manual page it came from (like Gemini's sources), so a skeptical user trusts it. People don't trust AI; show your work.
3. A manager can pick a technician and read the entire live conversation with enough screen real estate to actually follow it, then reach that technician in Teams in one tap.
4. Document onboarding is visibly AI-driven — the manager watches the AI parse a manual and is shown what it extracted, which they confirm or correct before it is indexed (human in the loop).
5. At least one capability the client did not ask for lands as a pleasant surprise (see Differentiators).

This build is for the **internal gate (Nick / Suraj / Omkar) first.** It only goes to the client (Matt + their QA leadership) after it clears that gate.

## Hard constraints — what we do NOT have (build the demo around these)
- **NetSuite is disconnected.** No ERP, no work-order data, no customer records, no equipment master list from NetSuite. The client only accepts native NetSuite integrations handled by their own consultants — out of scope for a demo. Do not show any screen that implies a live ERP connection.
- Because there is no work order, equipment identity cannot come from a job. It comes from the technician on site.
- We do not know for certain the equipment has QR codes. Assume every unit has *some* physical nameplate/tag with model + serial that a photo + OCR could read. (Validate with client.)
- The client is anti-Microsoft-lock-in beyond Office + Teams, security-conscious, no shadow IT, no loose spreadsheets. Don't lean on Power BI / Fabric in the story. Teams is fair game and expected.

## Real vs. faked (decide this before building)
Everything below is **simulated** for the demo:
- **AI responses:** scripted, canned flows for the two hero scenarios (see Demo Script). Do not depend on live RAG on stage — one hallucination kills the demo. Optionally wire a single live LLM-over-sample-manuals path as a clearly secondary "free typing" mode.
- **Manual parsing/indexing:** animation plus pre-written extracted attributes.
- **Equipment tag OCR and QR scan:** return a canned, correct result — behind a confirmation step (see UX rules).
- **Past work-order learning:** canned "similar past resolution" reference.
- **Teams integration:** mocked UI (a Teams-style channel view and a "Message in Teams" action) — not a real Microsoft Graph integration.
- **All technician names, queries, recency, dashboard data:** seeded. Simulate **one branch manager's team of ~20 technicians,** 3–4 currently active.

Be honest about what's simulated when asked. Faking silently and getting caught destroys credibility with this buyer.

## Scope — what to build

### Mobile (technician)
1. **Identify equipment — exactly three options, nothing more:**
   - One universal field: type model *or* serial number, with predictive text.
   - Scan QR code.
   - Capture equipment-tag photo (OCR).
   After any path, a **confirmation screen** shows the identified unit (model, optionally an image); the technician taps Confirm before proceeding. Don't assume the scan/OCR was right.
2. **AI advisor — a single chat interface** (like ChatGPT/Gemini). Type or speak; the AI answers in plain prose with **inline, tappable manual references** that open the cited page. Multi-turn. Voice input clearly available (hands-free). A few **suggested-prompt chips** at the bottom (e.g., "Common faults," "Won't lift," "Strange noise") that can adapt over time from query history — taps, not cards full of pre-generated content.
3. That's the technician app. Past sessions exist but are folded/below the fold, not competing with the three identify options. Profile/notifications/sign-out live in a Settings area, and the work area is named **"My Work,"** not "Profile."

### Web (branch manager)
1. **Dashboard:** front and center = **live / today's technician queries** (what's happening in the field now) and **top queries** (training signal). No KPI cards for savings, callbacks, response time, AI credits, or total queries.
2. **Technicians view (merged — one place, not two):** the manager's technicians with equipment, current/last query, and **recency** (active now / 24h / 2d / 5d). Tight rows, no wasted whitespace, readable text. No confidence column.
3. **Technician detail = the full conversation.** Clicking a technician opens their AI chat history as the primary content, with room to scroll the whole exchange (equipment, every prompt and answer, steps tried). One tap to **Message in Teams** to reach that technician. The manager reads the AI thread; they communicate via Teams — they do not type into the technician's AI thread.
4. **Document management (in Settings, not a hero feature):** upload a manual → **visible AI-parsing animation** → an **extraction summary the manager confirms or edits** (detected document type, title, equipment, revision, page count) → then it indexes. Basic library afterwards: open, replace, delete, filter by type/equipment. Manuals and Teams setup are one-time activities and live in Settings.

### Differentiators (the unasked-for "wow" — show at least one, label as simulated)
- **Work-order learning:** in a hero answer, cite not just a manual but a past resolution ("Seen on 3 prior jobs for this model — resolved by …"). This is the value beyond "just a manual library." Pending client approval to share work-order history.
- **Teams-native framing:** position the experience as living inside Teams — AI Q&A in a channel, manager monitoring and step-in from Teams. The client already lives in Teams and explicitly asked for Teams integration.

## Removed from the previous version (delete — do not carry forward)
- Multiple AI result **cards** (separate confidence card, safety-warning card, interactive checklist card) → replace all with one chat conversation.
- Numeric **confidence scores** as a UI element — on the dashboard, as a per-technician column, or on simple lookups. The AI may express certainty in prose where natural; it is not a metric or a card.
- KPI cards: annual savings, callback reduction, average response time, total AI queries, AI credits used.
- "Open architecture / no vendor lock-in" marketing copy anywhere in the UI.
- The standalone, prominent **Library** tab for technicians (manuals reached through AI answer references instead). *[Tension — client mentioned wanting library access; validate before fully cutting.]*
- **Equipment-type dropdown** on document upload (AI detects it; human confirms on the summary).
- **Equipment-type selector** for technicians (model/serial only).
- "Recent sessions" cluttering the technician home (fold/move).
- Separate "My team / service overview" page distinct from active field support (merge into the one technicians view).
- Multiple rows of KPIs and any metric a warehouse manager wouldn't recognize or care about.
- **Cut roughly half of what existed.** If it doesn't serve the technician's question, the manager's step-in, or the AI-driven onboarding, it's gone.

## Non-negotiable UX rules
- Chat, not cards. Conversation is the interaction model on both surfaces.
- Three identify options on mobile. Not five.
- Human-in-the-loop confirmation everywhere the AI could be wrong: equipment identification (scan/OCR), document extraction, before anything is indexed.
- Manual references are inline, tappable, with visible sources.
- Manager detail view gives the conversation real estate; the technician list does not hog the screen with whitespace.
- One-time setup (documents, Teams) lives in Settings. Home screens show only what's used daily.
- "Profile" is not a label for settings — the technician's area is "My Work"; settings is Settings.

## Demo script (build to these two walkthroughs)
**A — Technician resolves alone.** Tech opens app → scans tag → confirms it's a Model B800SS crane → asks by voice "it won't lift past halfway" → AI replies in chat with a short diagnosis, cites the manual page (tappable), and notes a similar past job's resolution → tech follows it → resolved. No manager needed. Under a minute of interaction.

**B — Escalation with context.** A different tech is stuck after several turns → calls the manager → manager opens the dashboard, sees that tech is active, clicks them → reads the full conversation and what's been tried → taps Message in Teams → guides them to resolution. The manager never had to ask "what's going on" — the context was already there.

These two flows are the demo. Everything built should serve them.

## Acceptance criteria
- [ ] Mobile home shows exactly three identify options and nothing competing with them.
- [ ] Each identify path ends in a confirmation screen before proceeding.
- [ ] AI advisor is a single chat with inline, tappable manual references and a working voice-input affordance.
- [ ] No confidence cards, checklist cards, or safety cards anywhere.
- [ ] Manager dashboard leads with live/today's queries and top queries; none of the removed KPIs appear.
- [ ] Technician list and detail are one connected flow; detail shows the full conversation with room to scroll; recency is visible.
- [ ] "Message in Teams" appears in the technician detail view.
- [ ] Document upload shows a visible AI-parsing step and an editable extraction summary the user confirms before indexing.
- [ ] Documents and Teams setup live under Settings, not on a home screen.
- [ ] At least one differentiator (work-order learning or Teams-native framing) is visibly present and labeled as simulated.
- [ ] Hero scripts A and B run end to end with no dead ends.

## Build notes (for Claude Code)
- Match the existing project's stack and conventions; do not re-scaffold. Inspect only the files relevant to the screens being changed before editing.
- This is a redesign toward simplicity, not a feature addition. When in doubt, remove.
- Keep all simulated data in clearly named seed/mock modules so it's obvious what's faked.
- No live ERP/NetSuite calls. No real Teams/Graph integration. No browser-storage dependencies.
- Make the AI feel alive cheaply: typing indicators, a short parsing animation, streamed-looking answers. Don't over-engineer the simulation.
- Commit at each working milestone (equipment-identify flow, advisor chat, manager dashboard, manager detail + Teams, document onboarding) so iterations are reversible.

## Assumptions I locked, and questions you must answer
**Locked for now** (change these and the spec shifts): scripted AI for hero flows; one manager's view of ~20 techs; equipment categories = crane / hoist / elevator / docks & doors; equipment has a readable physical tag; work-order learning and Teams shown as mocks.

**Get these from Suraj/Matt** (business questions, not implementation ones):
1. Do techs carry phones/tablets on site, and is connectivity reliable inside basements / steel structures? (Affects voice and any offline expectation.)
2. Do the units actually have nameplates/tags with model + serial that OCR could read?
3. Will the client allow uploading historical work-order resolutions? (Their segregation-of-duties / security stance may block the differentiator.)
4. When a tech is stuck today, do they call their branch manager, or a central support desk? Is "manager as L2" the real escalation path?
5. How many technicians does one branch manager actually oversee?
6. Who is in the demo room on the client side, and what specifically makes *them* say "build it"? (Matt leans data/IT; the end-user manager may not be present.)
