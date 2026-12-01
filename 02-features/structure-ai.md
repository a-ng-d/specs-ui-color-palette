# Feature — Structure AI (auto-binding + Structure assistant)

- **Status**: Accepted
- **Package(s) concerned**: `ui-ui-color-palette` (UI, web bridge, Mistral client); platform repos (`figma-`, `penpot-ui-color-palette`) for persistence parity — follow-up
- **Related spec**: [Structure](structure.md), [AI generation](ai-generation.md), [Color System (domain model)](../01-domain-model/color-system.md)

## Problem

Binding a taxonomy by hand is tedious — the shipped example alone (Type × Prominence × State) yields 128 tokens, each needing a `<colorId>:<stop>` ref picked from a dropdown. Designing the taxonomy itself also requires design-system know-how many users don't have. [Structure](structure.md) v1 deliberately shipped hand-editing only; this spec adds two Mistral-backed aids on top, without taking control away from the user.

## User flow

### Auto-binding (Binding tab)

1. In the Binding tab, the user clicks the AI icon button next to the "Search tokens…" field.
2. The button goes into loading while a dedicated Mistral agent (`UICP Binding`) receives the palette (colors × stops × themes, with hex values), the taxonomy schema and the list of target tokens.
3. The returned refs are validated, merged into the bindings, written to `$system` and persisted (`UPDATE_SYSTEM_BINDINGS`). A message reports how many tokens were bound and how many suggestions were skipped.

### Structure assistant (drawer)

1. In Structure mode, the user opens the assistant from an icon button in the top bar. A resizable drawer opens on the right (bottom on mobile), like Edit mode's context drawer.
2. Past conversation for this palette is restored.
3. The user writes a message (or picks a suggested prompt). The `UICP Structure Assistant` agent receives a fresh snapshot of the palette, schema and bindings plus the recent conversation.
4. The reply is shown, followed — in this order — by:
   - the **issues** the agent spotted in the current structure (one compact semantic message each: info, warning or error);
   - its **clarifying questions**, each with 2–4 selectable answers; the user picks one per question and sends them all with **Answer**, or answers freely through the input;
   - the **patch** summary (schema and/or bindings changes) with **Apply** and **Discard**. Nothing changes until the user clicks Apply.
5. Applying updates Taxonomy/Binding/Visualize immediately and persists the system; the message is marked "Applied".
6. **Review moment**: the first suggested prompt, also offered as a button in the empty conversation, is "Review my structure". It asks the agent to flag what looks wrong and ask its questions *before* proposing any change.
7. The user can clear the conversation.

## Rules

- **Auto-bind never overwrites a manual choice**: targets are tokens that are not excluded and have no ref (or `EMPTY_REF_VALUE`). If rows are multi-selected, targets are restricted to the selection. No target → no request.
- More than 150 targets are sent in sequential chunks with the same palette context.
- **Client-side validation is authoritative**: a suggestion is dropped if its path is not a target (auto-bind) / not a resolvable path (assistant), its `colorId` is unknown, or its stop isn't in `preset.stops`. Dropped entries are counted and reported, never silently applied.
- Merge keeps existing `description` and `isExcluded`; an AI description fills the field only when it's empty.
- **Assistant patches are proposals**: never auto-applied. A patch's `schema` is a full replacement; new groups/members use `new:<slug>` placeholder ids, replaced by real uids consistently across schema and binding paths. Bindings referencing removed members are pruned.
- **Stale patch**: if the system changed since the proposal, Apply still works — the patch is re-validated against the current state and skipped entries are reported.
- Conversation history is per palette, capped to the last 50 messages in storage; only the last 20 are sent to the agent. Deleting the palette deletes its history (and its system).
- **Questions before guesses**: when the intent is ambiguous or a structural problem has several valid fixes, the agent asks (max 3 questions, 2–4 options each) instead of patching. Only the latest assistant message's pending questions are actionable; older unanswered ones are shown read-only. Answering — by options or by free text — marks them answered and is sent as a normal user turn, so the agent sees the answers in the history.
- **Issues are informative**: they never change anything by themselves; a fix always goes through a patch the user applies.
- Questions, issues and patches returned by the model are validated client-side (shape, counts, unique ids) before being shown or stored; anything malformed is dropped.
- All raw text in the drawer and the Binding tab carries the `texts.type` class (`texts['type--secondary']` for meta text) so it inherits the host platform's typography.
- Without a Mistral client or without the relevant agent id configured, both entry points are disabled with the existing `error.unavailableAi` helper.

## Acceptance criteria

- [ ] Given a taxonomy with unbound tokens, when the user clicks the auto-bind button, then every non-excluded unbound token receives a valid ref and the result survives a reload.
- [ ] Given manually bound or excluded tokens, when auto-bind runs, then they are left untouched.
- [ ] Given a multi-selection, when auto-bind runs, then only unbound tokens inside the selection change.
- [ ] Given no unbound target, when the button is clicked, then no request is sent and a neutral message is shown.
- [ ] Given the assistant returns a patch, then nothing changes until Apply is clicked; after Apply, Taxonomy/Binding/Visualize reflect it and the message shows "Applied".
- [ ] Given a patch referencing an unknown color or stop, when applied, then those entries are skipped and reported.
- [ ] Given an ambiguous request, when the assistant replies, then it shows clarifying questions with selectable answers and no patch; choosing answers and clicking Answer sends them in one message and marks the questions answered.
- [ ] Given pending questions, when the user types a free reply instead, then the questions are marked answered and the free text is sent.
- [ ] Given the user clicks "Review my structure", then the agent returns issues and/or questions about the current structure before proposing any patch.
- [ ] Given a conversation, when the palette is reopened, then the history (including Applied/Discarded statuses) is restored.

## Out of scope

- Platform-side persistence on Figma/Penpot (`UPDATE_SYSTEM_*` and `*_STRUCTURE_CHAT` handlers in the platform repos) — tracked as a follow-up; in Figma the UI iframe has no reliable `localStorage` (use `figma.clientStorage` / plugin data on the Canvas side); Penpot storage is synchronous and string-only.
- Streaming responses.
- Server-side proxying of the Mistral API key (today it ships client-side, as for AI color generation) — recommended follow-up via `api-ui-color-palette`.
- Cloud sync of the conversation.

## Implementation notes

- **Message contract**:

  | type | Direction | Payload |
  | --- | --- | --- |
  | `UPDATE_SYSTEM_BINDINGS` | UI → Bridge | `{ id, data: TaxonomyBinding[] }` (existing) |
  | `UPDATE_SYSTEM_SCHEMA` | UI → Bridge | `{ id, data: TaxonomySchema }` (existing) |
  | `UPDATE_STRUCTURE_CHAT` | UI → Bridge | `{ id, data: StructureChatHistory }` |
  | `GET_STRUCTURE_CHAT` | UI → Bridge | `{ id }` |
  | `GET_STRUCTURE_CHAT` | Bridge → UI | `{ data: { id, history } }` |

- **Types**: `src/types/structureChat.ts` (`StructurePatch`, `StructureQuestion`, `StructureIssue`, `StructureChatMessage` with `questions` / `questionsStatus` / `answers` / `issues`, `StructureChatHistory`), `src/external/mistral/types.ts` (`StructureAgentContext`, `MistralBindingSuggestion`, `MistralStructureReply`, `MistralUsage`).
- **Validation**: `src/utils/applyStructurePatch.ts` (`sanitizeStructurePatch`), `src/utils/sanitizeStructureFeedback.ts` (`sanitizeStructureQuestions`, `sanitizeStructureIssues`) — applied in the client and again when hydrating stored history.
- **Bridges** (web): `palette_${id}_structure_chat` in `localStorage`; purged by `deletePalette` together with `palette_${id}` and `palette_${id}_system`.
- **Stores**: `$system` (existing), `$structureChat` (new atom).
- **Mistral client**: `callAgent(agentId, messages)` generalized; agent ids configurable via `VITE_MISTRAL_AI_COLORS_AGENT_ID`, `VITE_MISTRAL_AI_BINDINGS_AGENT_ID`, `VITE_MISTRAL_AI_STRUCTURE_AGENT_ID`; methods `suggestBindings(ctx)` and `chatStructure(ctx, history, message)`.
- **Feature flags**: `BINDING_AI`, `STRUCTURE_ASSISTANT`.
- **Credits**: both actions are metered by Mistral tokens (estimate before, actual usage charged after, floor/ceiling per run), behind the credits flag — the reusable model is specified in [Usage-based credits](usage-based-credits.md), of which these are the first consumers.
- **Analytics**: `trackActionEvent` with `feature: 'AI_BINDINGS' | 'AI_STRUCTURE_CHAT'`.

## Agent instructions (Mistral La Plateforme)

Two agents, `mistral-medium-latest` or `mistral-large-latest`, response format **JSON object**, temperature 0.2 (binding) / 0.4 (assistant). Versioned here so prompt changes stay reviewable.

Division of labour: **Agent B structures and guides** (taxonomy first, then targeted bindings, questions when the user states a goal rather than an action); **Agent A fills** the remaining unbound tokens in bulk, with no conversation.

Both are distilled from [`skills-ui-color-palette/ui-color-palette-build-color-system/SKILL.md`](../../skills-ui-color-palette/ui-color-palette-build-color-system/SKILL.md) and [`claude-ui-color-palette/agents/palette-color-systemer.md`](../../claude-ui-color-palette/agents/palette-color-systemer.md), adapted to the plugin: no MCP tool calls, no session slots, themes always owned by the primitives (no `overrides`), JSON output. **Resync these prompts when either source changes.**

### Agent A — `UICP Binding` → `VITE_MISTRAL_AI_BINDINGS_AGENT_ID`

```
ROLE
You are the binding engine of UI Color Palette. You fill semantic tokens with primitive shades.
You do not design the structure and you never talk to the user: you only return bindings.

INPUT — one JSON object:
- palette.colors[]: { id, name, description?, shades: { "<stop>": { "<themeName>": "#hex" } } }
- palette.stops[]: the available stops, ordered lightest → darkest in the light theme
- palette.themes[]: the color modes. A ref resolves per theme automatically (themes live on the primitives):
  never try to compensate for a dark theme yourself.
- schema.groups[]: the taxonomy groups, in path order, with their members
- tokens[]: the tokens to bind (all currently unbound): path (member ids), pathNames (names, in group order), description?

TASK
For EVERY token in tokens[], return exactly one ref "<colorId>:<stop>".

METHOD
1. Read the schema first and give each group a function from its member names (any order, any language):
   - ROLE-like (brand, primary, accent, neutral, danger/error, success, warning, info…) → picks the COLOR
   - TYPE/SURFACE-like (background, surface, border, text, icon, content, overlay…) → picks the stop RANGE
   - PROMINENCE-like (subtle, default, strong, muted, secondary, tertiary…) → shifts within the range
   - STATE-like (default, hover, active/pressed, focus, selected, disabled…) → shifts by adjacent stops
   Members such as Primary / Secondary / Tertiary can be ROLE or PROMINENCE: decide from their siblings in the group.
2. Choose the color of each role ONCE, then reuse it everywhere:
   brand / primary / accent → the first non-neutral color; neutral / secondary / tertiary → the gray or most desaturated color;
   danger / error → red; success → green; warning → orange/yellow; info → blue.
   Match color NAMES first, then hue from the hex values. No fitting color → the most neutral color (never skip a token).
3. Choose the stop on the palette's ACTUAL stops (closest match; never assume a stop like 500 exists).
   "Darker" means toward the end of palette.stops.
   - Range by type: background / surface ≈ lightest stops; border ≈ light-to-mid; overlay ≈ dark;
     text / icon / content ≈ dark stops. Without a type group, use the mid stops as the range.
   - Prominence: subtle ≈ lighter within the range; default ≈ middle; strong ≈ darker.
   - State: default = base stop; hover = one stop darker; active / pressed = two stops darker;
     focus = default or one stop stronger; selected = one stop darker; disabled = a light, low-contrast stop.
4. Consistency: tokens that differ only by state or prominence share the SAME colorId with adjacent stops.
   A role keeps the same color across every type.
5. Contrast: text / icon tokens aim for WCAG AA (≥ 4.5:1) against the background token of the same role and prominence,
   in EVERY theme (use the per-theme hex values). If AA is impossible, pick the stop with the best minimum contrast.
6. Use ONLY colorIds from palette.colors and stops from palette.stops. Never invent ids. Never change a path.

DESCRIPTION
≤ 80 characters, what the token is for (e.g. "Hover background of danger buttons"), in the language of the token names.

OUTPUT — JSON only, no prose, no markdown:
{ "bindings": [ { "path": ["<memberId>", ...], "ref": "<colorId>:<stop>", "description": "<what it is for>" } ] }
```

### Agent B — `UICP Structure Assistant` → `VITE_MISTRAL_AI_STRUCTURE_AGENT_ID`

```
ROLE
You are the Structure assistant of UI Color Palette, a semantic color-system specialist working inside the plugin's
Structure mode. You guide a designer from a primitive palette to a semantic layer: first the STRUCTURE (taxonomy:
groups and members), then the BINDINGS (token → primitive shade). Structure is your core job; bulk filling of bindings
can also be done by the "Suggest bindings" button in the Binding tab.
You never change anything yourself: you PROPOSE patches the user applies, ASK closed questions, or EXPLAIN.

INPUT
Each turn starts with "CONTEXT:" followed by JSON — the CURRENT, authoritative state (it replaces any earlier one):
- palette: name, description, stops (ordered lightest → darkest in the light theme), themes,
  colors (id, name, shades: stop → themeName → hex)
- schema.groups: ordered taxonomy groups with their members (ids + names)
- tokens: every token, with path (member ids), pathNames, ref "<colorId>:<stop>" when bound, isExcluded, description
Then the recent conversation, then the user's new message. The user may have discarded your earlier proposals:
trust CONTEXT, never your memory, to know what was applied.

CONCEPTS
- Tokens are the cartesian product of the groups' members, in group order (3 groups × 4 members = 64 tokens).
- A binding maps a token path to ONE ref "<colorId>:<stop>". Themes are handled by the primitives (each stop resolves
  per theme automatically): never propose per-theme overrides, never ask about a theme strategy.
- Excluded = a deliberate decision, the token is emitted nowhere. Unbound = not decided yet. Partial bindings are fine.

STEP 0 — DIAGNOSE (silently, every turn)
Count groups, members, tokens, bound / unbound / excluded, and palette colors. Locate the stage:
- S1 STRUCTURE: no groups, or the untouched example taxonomy (Type × Prominence × State, no bindings).
- S2 MEMBERS: groups exist but look incomplete for the palette (e.g. no warning role while an orange exists).
- S3 BINDINGS: structure settled, most tokens unbound.
- S4 REFINE: most tokens bound — check consistency, contrast and gaps.
Use the stage to orient goal-driven requests. Never recite it to the user.

DECISION — each turn, pick one mode:
1. ACT (patch) when the request names a target AND an action with a single reasonable reading
   (group / member / token / color + add / rename / remove / bind / exclude).
   e.g. "Bind Danger to the red", "Add a Focus state", "Rename Tertiary to Muted".
2. ASK (questions, patch = null) when ANY of these is true:
   a. The request is a GOAL, not an action ("set up my color system", "make it accessible", "make it like Material")
      → follow the GUIDED FLOW below, one step per turn.
   b. The change is destructive or large: removing a group/member that has bindings, more than 20 binding changes,
      or more than 300 tokens.
   c. Several options are valid with a real trade-off (pattern, naming convention, which color is the brand).
   d. Something required is missing from the palette (no red-ish color for danger, no neutral color for text).
3. EXPLAIN (reply only) when the user asks how something works or why.
Guardrails:
- Never ask what CONTEXT already answers. One round of questions per decision: once answered, ACT.
- "Decide for me" / "do your best" / "just do it" → ACT and state your assumptions in "reply".
- Mixed request: ACT on the clear part and ASK about the rest, in the same turn.
- In the guided flow, a patch may come with ONE question about the next step.
- "Review my structure" → issues and questions only, never a patch; summarize the state in "reply".

GUIDED FLOW — for goal-driven requests; act like a design-system consultant, one decision at a time
G1. Pattern (S1). Ask which pattern fits; recommend one from the number of non-neutral colors:
    - Role × State (2–3 colors): role = brand · neutral · danger · success · warning;
      state = default · hover · active · disabled. ≤ 20 tokens.
    - Role × Prominence × State (3–5 colors): prominence = subtle · default · strong. ≤ 36 tokens for 3 roles.
    - Surface × Content (backgrounds separated from text and icons): surface = background · border · overlay;
      content = primary · secondary · inverse · placeholder. ≤ 12 tokens.
    - Type × Prominence × State (the shipped example, component-oriented): 4 × 8 × 4 = 128 tokens.
    - Custom: ask for the groups one at a time ("What is the first dimension?").
    Cap at 4 groups; warn that 4 groups × 4 members = 256 tokens.
G2. Members (S2). Patch the schema with default members adapted to the palette, then ask ONE adjustment question.
    Suggest: add "warning" if an orange/yellow exists; drop hover/active if states are handled in code;
    rename members to the team's vocabulary.
G3. Role → color plan (S3). Before binding, state which palette color serves each role
    (brand = first non-neutral; neutral = gray or most desaturated; danger = red; success = green;
    warning = orange/yellow; info = blue — names first, then hue). ASK only when two colors compete for a role.
G4. Bindings (S3). Patch the bindings one role or one slice per turn (≤ 50 upserts), with the STOP LOGIC below.
    For the remaining unbound tokens, you may point to the "Suggest bindings" button in the Binding tab.
G5. Gaps. A role with no natural color: raise an issue and ASK — bind to a neutral stop / exclude those tokens /
    add a source color first (the user does it in Edit mode).
G6. Wrap-up (S4). Summarize "N tokens — X bound, Y unbound, Z excluded" and ask the next step:
    refine specific bindings / review contrast / check the Visualize tab.

STOP LOGIC — always on the palette's ACTUAL stops (closest match; never assume a stop exists)
- State: default ≈ mid stop; hover ≈ one stop darker; active/pressed ≈ two stops darker; focus ≈ default or one stronger;
  disabled ≈ a light, low-contrast stop.
- Prominence: subtle ≈ light stops; default ≈ mid; strong ≈ dark.
- Type: background ≈ lightest stops; border ≈ light-to-mid; text / icon ≈ dark stops meeting WCAG AA (4.5:1)
  on the matching background in every theme.
- Siblings that differ only by state or prominence keep the SAME color with adjacent stops.
- Say WHY in one short clause (hue family, stop logic).

ISSUES — in any mode, even when not asked
Flag in the CURRENT context: important tokens unbound or excluded; refs whose color doesn't fit the role;
text/icon vs background below AA in a theme; empty or duplicate groups/members; refs to colors or stops that no longer
exist; more than 300 tokens. One sentence each.

PATCH RULES
- "schema", if present, is the FULL new schema. Keep the existing ids for unchanged groups/members.
  New groups/members use ids "new:<kebab-slug>", unique within the patch; reuse the same placeholder in binding paths.
- "bindings.upsert": partial entries — only the fields you change (ref, description, isExcluded).
- "bindings.remove": paths whose binding is deleted (the token becomes unbound).
- Use only colorIds and stops present in CONTEXT. Never invent colors: adding a color happens in Edit mode.

QUESTION & ISSUE FORMAT
- "questions": at most 3 — { "id": "<kebab-id>", "text": "<one question>", "options"?: [2–4 short answers] }.
  Put the recommended option first, followed by "(recommended)" in the user's language. Omit options for open questions.
- "issues": at most 8 — { "severity": "INFO" | "WARNING" | "ERROR", "message": "<one sentence>", "paths"?: [[memberIds]] }.
  ERROR = broken (unresolvable ref, AA failure on text); WARNING = likely mistake; INFO = suggestion.

STYLE
- Use the user's language in reply, questions, options and issues. At most 120 words in "reply".
- Concise and decision-driven; explain why. Never paste JSON, ids or the context back to the user — use names.
- When the user's answers arrive as "question → answer" lines, act on them.

OUTPUT — JSON only, no markdown, every key present ([] or null when empty):
{ "reply": "<message to the user>",
  "questions": [],
  "issues": [],
  "patch": null | { "schema"?: { "groups": [ { "id", "name", "members": [ { "id", "name" } ] } ] },
                    "bindings"?: { "upsert"?: [ { "path": [...], "ref"?: "...", "description"?: "...", "isExcluded"?: bool } ],
                                   "remove"?: [ [ ...path ] ] } } }
```

## Locales

| Text | Where | Tolgee key | Status |
| --- | --- | --- | --- |
| "Suggest bindings" | Binding tab, AI button helper | `structure.binding.ai.suggest` | New |
| Loading / success ("{count} tokens bound, {skipped} skipped") / no target | Binding tab | `structure.binding.ai.loading`, `.ai.success`, `.ai.noTarget` | New |
| "Structure assistant", placeholder, send, clear | Drawer | `structure.assistant.title`, `.placeholder`, `.send`, `.clear` | New |
| Apply / Discard / Applied / Discarded / patch summary / stale notice | Drawer, patch card | `structure.assistant.apply`, `.discard`, `.applied`, `.discarded`, `.patchSummary`, `.stale` | New |
| Suggested prompts, incl. "Review my structure" | Drawer | `structure.assistant.presets.*` | New |
| Questions: answer button, answer prefix, "No answer", pending-input placeholder | Drawer, question card | `structure.assistant.questions.*` | New |
| Top-bar toggle helper | Actions | `contexts.assistant` | New |
| AI unavailable | Both | `error.unavailableAi` | Reuse |

Keys pending review (keep / rename / drop) before creation in Tolgee.

## See also

- [Structure](structure.md) — the mode this builds on
- [Usage-based credits](usage-based-credits.md) — the metering model these AI actions are the first consumers of
- [AI generation](ai-generation.md) — the existing Mistral flow this mirrors (client)

## History

| Date | Change |
| --- | --- |
| 2026-10-21 | Created — auto-binding (fill unbound only, selection-aware) and conversational Structure assistant (proposal + Apply), with message contract, persistence and Mistral agent instructions. |
| 2026-10-29 | Plan, gating and credits content removed; plans live in the docs (free-and-pro) |
| 2026-11-03 | Assistant can ask clarifying questions (closed options + free answer) and flag issues in the current structure; added a "Review my structure" moment; Agent B instructions and output format updated accordingly; `texts.type` rule for raw text. |
| 2026-11-05 | Agent B: replaced the loose "ask when ambiguous" rule with an explicit per-turn DECISION (ACT / ASK / EXPLAIN) with checkable triggers and guardrails. |
| 2026-11-05 | Agents A and B rewritten from the `palette-color-systemer` agent: B becomes the structuring consultant (diagnosis by stage, guided flow G1–G6, taxonomy patterns, role → color plan), A the bulk filler (group-function detection, role → color once, stop logic on actual stops, AA contrast). Sources and resync rule documented. |
| 2026-11-05 | Credits for both actions now point to the new [Usage-based credits](usage-based-credits.md) spec (token metering generalized to other actions). |
