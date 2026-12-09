# Changelog

All notable changes to this plugin are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.10.0] — 2026-12-09

**`ghostwriter`** gains a comment-thread channel. Jira, PR and issue comments now get no greeting line, no sign-off block and no user name.

### Added
- **`ghostwriter`** — a "Jira / PR / issue comment" row in the channel × relationship table (`references/styles.md`): as long as the content needs, @-mention if needed, no greeting line, no sign-off; formality medium for clients and strangers.
- **`ghostwriter`** — a rule under that table: comment threads never end with a sign-off block or the user's name ("Thanks," then a name, "Best,", "— <initials>"). A thank-you inside the sentence that asks for something ("Could you confirm the field name? Thanks!") is still fine.
- **`ghostwriter`** — a matching ban-list item in `SKILL.md`, so the lint pass catches a sign-off in a comment reply.

### Changed
- **`ghostwriter`** — the rule holds over samples and over any style. The table intro, the "Reading the table" precedence line and the `SKILL.md` ban-list precedence line each name this one exception, so "samples win" no longer reads as covering it.
- **`ghostwriter`** — workflow step 1 classifies "Jira-PR-issue comment" as a channel (was "PR comment"). The skill README lists the channel.

### Why
The table had rows for email, Slack/Teams, DM/text and LinkedIn, but none for comment threads. With no matching row, an agent fell back to the email row ("short sign-off") and ended Jira and PR replies with "Thanks," and the user's name on its own line. The tool already shows each comment's author, so the name line repeats it and turns a thread into a chain of letters. A signature is redundant there whatever the user's email habits are, which is why this rule beats voice samples.

### Notes
- The `description` (triggering surface) is unchanged, so the trigger fixture in `.eval/triggers/ghostwriter.json` was not re-run.

## [5.9.1] — 2026-10-21

No skill in the repo recommends `ui-ux-pro-max` any more. 5.9.0 removed it from `team-composer` and `screenwright`; this patch finishes the job in the two skills that still pointed to it.

### Changed
- **`tech-stack-recommendations`** — the styling guide's "AI Design Assistance" section now describes the design-skill split (impeccable makes the change, taste-skill's scripts check it read-only, screenwright's mode V verifies the render) instead of `ui-ux-pro-max` and its `uipro-cli` install. The AI-agents guide's example `context.yaml` and "Suggested skills" table name `impeccable`. The README pairing row matches.
- **`i18n`** — the README pairing for overflow, line-break and RTL layout now points to `screenwright`, whose read-only mode V runs the 320px reflow pass and screenshots.

## [5.9.0] — 2026-10-20

**`team-composer`** routes UI design work by job instead of pairing two generators. The Cross-Skill Integration table now names one author, one read-only checker and one render verifier, and drops `ui-ux-pro-max`.

### Changed
- **`impeccable` is the default author.** It replaces the `ui-ux-pro-max` row: `document` writes a `DESIGN.md` from existing code, `critique` → `polish` change a surface, and only one skill edits a given surface. The design spec's path is passed explicitly, because most design skills look only for a root `DESIGN.md`.
- **`taste-skill` is the read-only checker.** The default skill deals a direction (`draw.mjs`) and measures a page (`inspect.mjs`, `lint.mjs`). The row no longer describes the `DESIGN_VARIANCE` / `MOTION_INTENSITY` / `VISUAL_DENSITY` dials as current; they exist only in its v1 and v2-experimental variants. A house rule never overrides the user's explicit ask.
- **`screenwright` is the render verifier**, run after the last edit with its fix loop off, so it never edits the author's surface.
- The `web-quality-skills` row and the README's Pairs-well-with table match.
- **`screenwright` gains a read-only mode V (verify-only).** It checks a surface another skill authored and never edits it: no paint, no fix loop, no `DESIGN.md` write. One pass over a fixed matrix — axe in light and dark, desktop and phone width, the 320px reflow pass, and print — and a findings manifest goes back to the author. A served URL renders through `browser_navigate`. Trigger phrase "verify this screen" added. Before this, a verifier had to run screenwright's fix loop on someone else's surface, dark mode was checked only when declared, and print was not checked.
- **`screenwright` drops `ui-ux-pro-max`** from the vibe rung of its brand ladder (model judgment instead) and says its taste-skill dials exist only in the v1 / v2-experimental variants.

### Why
A job-scout comparison (2026-10-20) ran four design skills on one report from one brief. `ui-ux-pro-max`'s design-system output did not fit app or report surfaces (a landing-page funnel, web fonts and GSAP blocked by the page's CSP), and its variant was the busiest; only its rule lookups helped. Each other skill was strongest at one job: `impeccable` at critique and clear changes, `taste-skill` at measuring, `screenwright` at checking the render. Two skills editing the same surface undo each other's work. The same split shipped in kerby 10.5.0 (swe 2.16.0).

## [5.8.0] — 2026-10-18

**`tech-stack-recommendations`** stops recommending Deno. Cloudflare acquired
Deno on 2026-10-09: Deno Deploy closes about six months later (~2027-04), and
the runtime gets about one year of security releases (~2027-10) before active
development ends. Edge-first projects now go to Cloudflare Workers + Hono, and
projects already on Deno get a migration page.

### Changed

- **`SKILL.md` decision tree** — the edge branch now leads to Cloudflare
  Workers + Hono instead of Deno. The questions are asked in a fixed order
  (edge, then Node, then Bun as the fallback), matching the "Decision Flow"
  section. Before, the list asked "new greenfield project? → Bun" first, so a
  literal reading never reached the edge question.
- **`SKILL.md` runtime table, stack matrix, and signals table** — Deno rows are
  replaced by Cloudflare Workers rows, plus an "Already on Deno → migrate" row.
  A note says not to recommend Deno for new projects, and that no stack here
  replaces Deno's permission sandbox: Node's `--permission` model is not a
  sandbox for untrusted code, per Node's own docs.
- **`references/stacks/deno.md`** — now a migration-only page: the shutdown
  timeline, how to pick a destination (Workers, Bun, or Node), a layer-by-layer
  map (Fresh → SvelteKit, Deno KV → Workers KV / D1 / Neon, and so on), and the
  Hono entrypoint change.
- **`references/guides/hosting.md`** — Deno Deploy removed; new Cloudflare
  Workers section (Hono, SvelteKit with `adapter-cloudflare`, Neon or D1 with
  Drizzle, Wrangler commands, the Node.js compatibility default for
  compatibility dates from 2026-08-04).
- **`references/guides/mobile.md`, `database-auth.md`** — Deno commands
  replaced; Capacitor setup now uses Bun; Cloudflare D1 added as an
  alternative.
- **Skill `README.md` and both banners** — the middle stack now reads Workers,
  SvelteKit, Hono, D1 / Neon, Clerk. PNGs re-rendered from the SVGs.
- **Node version** — "Node 22 LTS" becomes "Node (Active LTS)" in `SKILL.md`,
  `node.md`, `deno.md`, and the skill README. One dated note names the line
  (Node 26 from 2026-10-28) and links the Node release schedule. Node 22
  entered maintenance on 2025-10-21, and Node 24 enters it on 2026-10-20, so
  naming either would already be out of date.
- **`references/stacks/bun.md`** — the Tailwind setup command is now
  `bunx sv add tailwindcss`, as the Svelte CLI docs show; `svelte-add` was the
  old tool.

### Why

Deleting Deno everywhere would have been the wrong fix. Projects already on
Deno still need a path off it, and the "edge-first" branch needed a new answer,
not a gap. The trigger `description` is unchanged on purpose: users will still
ask about Deno, and the skill should catch that and steer them away.

### Notes

- Verification, run in a separate session from the author:
  - `skill-evaluator: 0 skill-text findings (40/41; 1 rubric-layer fail) at diff sha256:3a90d6f2274f — 2026-10-18` (8 tests, before the decision-tree reorder).
  - `skill-evaluator: 0 skill-text findings, 1 rubric-layer fail (22/23) at diff sha256:f41327d7d6f6 — 2026-10-18` (decision-tree re-run, before the Node-version and Tailwind-command fix).
  - `skill-evaluator: clean (30/30) at diff sha256:1fd4e2540d4c — 2026-10-19` (after the Node-version and Tailwind-command fix, commit `f847ae8`; this is the shipped text).
  - Diff hashes are `git diff 609a953 -- skills/tech-stack-recommendations | shasum -a 256`, first 12 characters.
- Fresh's future after the acquisition is unconfirmed; `deno.md` says so.

## [5.7.0] — 2026-08-13

New skill: **`plain-english`** — makes the agent's own replies readable for
people who read English as a second language. It does not enforce the rules
itself. It installs them into the user's global `~/.claude/CLAUDE.md`, which is
re-sent as input on every turn, and then gets out of the way.

### Added

- **`skills/plain-english/`** — `SKILL.md`, `README.md`, a slash command, and
  two reference files:
  - `references/rule-block.md` — the canonical rule block, the single source.
    Three rule groups (words, amount, order), a fifteen-row word-to-word swap
    list, a keep-test for technical terms, a warmth rule, and an output scan.
  - `references/install.md` — install, update, status, and uninstall against
    `~/.claude/CLAUDE.md`. Follows the contract already written in
    `skills/whoami/references/persistence.md`. Includes a **Structure check**
    that runs before every other step in every mode: each write names a region
    by two markers, so it requires exactly one start, exactly one end, and the
    end after the start. Missing end, orphan end, two candidate ends, duplicate
    blocks and end-without-start all stop the write and ask. Replacement is
    marker-line to marker-line **inclusive**, so the incoming block cannot nest
    inside the old one. `not installed` is a defined, read-only result rather
    than a damage report. A hand-written section marked for removal has its
    extent computed, printed and confirmed — never assumed to run to the end of
    the file. Ships with eight audit fixtures.
- **Rewrite mode** — hand the skill a dense passage and it returns a plain one.
  Two rules earned during the audit: when the user asks for the technical terms
  to be removed, their instruction wins and the cost is stated; and the rewrite
  is the whole output, with a one-line note allowed in exactly two cases (a term
  dropped on request, or a harder word kept because the plain swap would have
  lost meaning). An ordinary swap never earns a note.
- **`scripts/check-swaps.py`** — reads the swap table straight from
  `rule-block.md` and scans a passage for banned terms, so the two can never
  drift apart. Catches phrases broken across a line wrap and inflections of a
  single-word entry (`leveraging`, `surfaced`). Endings come from an explicit
  list and multi-word entries match exactly, because a wildcard version flagged
  `surfactant`, `fixed pointer`, `back out often` and `close the loopback`.
  Matching is case-insensitive on the original text, so a character whose
  lowercase form is longer cannot shift the reported line numbers. Exit 2, never
  1, when the input cannot be read — 1 means "banned terms found". Its three
  limits (`brittleness`, `ceremonial`, `backed out of`) are pinned by
  `--selftest`, as is the rule that every entry must match its own plain form.
  A clean result means "none of the listed words", not "this text is plain".
- **Versioned block** — the start delimiter carries `v1`, so a copy installed
  months ago can be found, compared, and updated.
- `assets/plain-english-li.svg`, `assets/plain-english-x.svg`,
  `assets/icons/plain-english.svg`.
- `.eval/triggers/plain-english.json` — ten cases, including neighbour-steal
  cases for `ghostwriter`, `define`, `i18n`, and one for the English-teaching
  misread of the name.

### Changed

- `.claude-plugin/plugin.json` — `plain-english` registered in the skills array;
  new keywords in both it and `.claude-plugin/marketplace.json`.
- `README.md` — new entry under **Make it yours**; Status section updated.
- `docs/skill-graph.md` — new node and edges to `ghostwriter`, `define`, and
  `whoami`.

### Why

Agent replies are long and full of hard words. For a reader whose first
language is not English, that costs real time. Two people reported it
independently, one of them using no custom rules at all, so it is the model's
default writing style rather than something a harness caused.

A hand-written rule had already been tried and had failed. The reason is the
most useful thing this release records: **the rule had escape clauses.** It
said *"where a simpler word works just as well"* and *"if an uncommon word is
genuinely the best fit"*. Both let the agent decide in its own favour, and it
always decided the hard word was the best fit. An escape clause in a style rule
is the same as no rule. The block ships with none.

The second reason it failed: it covered word choice only. It said nothing about
how much to write or what order to write it in. Short text full of hard words
is still hard to read; long text in easy words is still too much. Hence three
rule groups, not one.

Two patterns were reused rather than reinvented. The install contract comes from
`whoami` — a delimited block, shown before it is written, replaced in place,
everything else in the file untouched. The self-check comes from `ghostwriter`:
scan the characters you actually wrote, because an agent will note that it
complied and then ship text that did not.

`~/.claude/CLAUDE.md` is the delivery target rather than a hook. It is re-sent
as input every turn, it survives a session being summarized, and it avoids the
Windows problem where a hook calling a `.sh` script opens an "Open file with"
dialog. A `SessionStart` hook would sit in the same place and be less durable,
so it is not offered.

### Notes

- Tier `draft`. The skill edits exactly one file, only inside its own
  delimiters, and only after an explicit yes.
- **Not shipped:** a `UserPromptSubmit` hook that repeats the short rules
  mid-session. That is the fix for attention drift late in a long session, and
  drift has not been measured yet. Offering it now would be a guess.
- The skill states plainly that it cannot promise the rules are followed. It
  puts them in context; it cannot measure attention.

## [5.6.1] — 2026-07-07

The **Rev 3 package** deferred in v5.6.0: `brand-workshop`'s `verify.py integrity`
gate now validates HTML with a strict parser instead of the hand-rolled
regex + stdlib `HTMLParser` backstop that leaked malformed-attribute defects.
Script-only change — no skill trigger, output, or rule-text change.

### Changed
- **`brand-workshop/scripts/verify.py` — strict HTML structural validation.** The
  `integrity` subcommand now parses the sheet with **html5lib** (the browser's own
  HTML5 parsing algorithm) in error-collecting mode and fails on any parse error
  except a small allowlist of browser-tolerated character-reference codes
  (`expected-named-entity`, `named-entity-without-semicolon` — an unescaped `&` in a
  URL like Google Fonts `?family=A&display=swap`). This catches the defect classes the
  old backstop leaked — an unescaped `"` in an attribute value (`alt="a"b"c"`),
  unclosed/mismatched tags, stray `<`, bad attribute-name characters, EOF-in-tag,
  duplicate attributes — with no per-defect regex. The image-`alt` check now walks the
  parsed DOM rather than regex-matching. The stdlib `HTMLParser` tag-stack block is
  removed.
- **Per-row inline custom-property check (the second documented Rev 3 leak).** A custom
  property consumed in `<style>` via `var()` but defined only inline — `--w`, set per stat
  row as `style="--w:90%"` — is now validated per element against the parsed DOM: every
  element that any consuming rule's subject selector targets (`.fill`) must *define* it
  inline (a real `--w:` declaration, matched by parsing declarations — not a substring, so
  `width:var(--w)` and `--width:70%` don't count). "Global" (exempt from the per-element
  requirement) means a `:root` declaration only — a custom property set in any other
  selector is scoped, not global, so it cannot exempt an element in a different subtree.
  Previously the inline-var scan was document-wide, so one good `STATS_ROWS` row (or any
  non-`:root` `--w:` declaration) masked a sibling that omitted `--w`. Print sheets are
  unaffected — their `.fill` uses a literal `width:%`, no `var(--w)`, so the check never
  triggers there. **Bounded scope (documented in code):** the check models `:root`-vs-inline,
  not the full CSS cascade — it is a defense-in-depth layer over the SKILL.md `STATS_ROWS`
  contract, not a CSS engine; full cascade resolution is deliberately out of scope.
- **`brand-workshop/scripts/requirements.txt`** — adds `html5lib` (required for the
  `integrity` structural check).

### Why
Five consecutive Codex review rounds in v5.6.0 each surfaced a deeper edge-case hole in
the same hand-rolled linter (single-brace leftovers, `--w` inline enforcement,
comment-stripping, malformed attributes) — the signature of a validator with unbounded
edge cases. The fix inverts the polarity: instead of enumerating *defects* to reject
(an open-ended list that leaks whatever wasn't foreseen), the gate parses with the real
browser algorithm and rejects **every** parse error except a closed, spec-defined
allowlist of browser-tolerated codes. A new structural defect fails by default
(fail-closed); an unforeseen benign code would cause only a loud, safe false-positive
fixed by a one-line allowlist addition — never a silent miss, which is the corruption
this gate exists to stop. The token/CSS-brace/`var()` semantic checks (which the HTML
parser can't see) are unchanged.

### Notes
- The comment-stripping pass now blanks comments to same-count newlines instead of
  deleting them, so html5lib parse-error line numbers point at the real source line.
- **Graceful, honest degradation.** `html5lib` is a required dependency, but if it is
  absent the structural check reports **SKIPPED (exit 2)** — never a faked PASS — while
  the dependency-free checks (tokens, CSS braces, `var()` defs) still run; a real
  non-structural failure still exits 1 (FAIL takes precedence). Mirrors `pagegate`'s
  missing-dependency convention.
- Verified: both instantiated character-sheet templates (web + landscape-print) PASS;
  the documented defect battery (malformed attribute, unclosed/mismatched tags, missing
  alt, duplicate attribute, leftover `{{token}}`, single-brace mis-fill, and a mixed
  `STATS_ROWS` block where one `.fill` omits `--w`) FAILs; the Google-Fonts multi-`&family`
  URL and inline SVG / boolean-attr / `min()` / unicode markup do **not** false-positive;
  `anchors`/`cutout`/`pagegate` unchanged and regression-clean; version parity green.
- Four advise-only Codex review rounds drove the per-element `--w` check to convergence:
  the DOM-based fix (r1), a substring-vs-definition correction and selector-subject
  matching (r2), all-consuming-rules enforcement (r3), and `:root`-vs-scoped globality
  (r4). Round 4's finding was the *same class* as round 1 (a document-wide definition
  masking a missing per-element one), so rather than patch further the check was given the
  correct globality model and an explicit bounded scope — full CSS-cascade resolution is
  left to a real engine, out of scope for this gate. The core strict-HTML-validation change
  (html5lib) was clean from round 2 on.

## [5.6.0] — 2026-07-07

Adds an optional **generative mascot lane** to `brand-workshop`. The skill shipped
spec-shaped assets only (code-authored SVG logo, favicons, banners, DESIGN.md). A
chat-side test drive proved a full generative mascot pipeline end to end; this
release folds it in, leaving the logo/favicon lanes untouched.

### Added
- **`brand-workshop` Mascot Lane (Generative Raster).** New SKILL.md section after
  the Favicon Pack: routing (spec-shaped → authored SVG; artwork-shaped → generative
  raster), style resolution from Discovery (flat-sticker default, pixel-native for
  retro brands), an anchor-steered generation flow, a reproducible `mascot.md` recipe
  (generator+version, seed, character LOCK, POSE-delta pattern, DERIVE lanes, known
  limits), background cutout, and a web + landscape-print character-sheet pair.
- **`skills/brand-workshop/templates/`** — `character-sheet-web.html.template` and
  `character-sheet-print-landscape.html.template` (tokenized; token tables in their
  header comments; filled by string replace only).
- **`skills/brand-workshop/scripts/`** — `verify.py` (subcommands `integrity`,
  `anchors`, `pagegate`, `cutout`) + `requirements.txt`. Second skill-local scripts
  dir in the repo (after `pixel-art`).
- **`skills/brand-workshop/references/mascot.md.example`** — the recipe schema worked
  through a fictional neutral fixture brand.
- **`pixel-art` docs (D8, docs-only)** — anchor→ramp extension recipe and a generic
  sticker-mascot palette entry in `references/palette.md`. No behavior change.

### Changed
- `brand-workshop` `description` gains the mascot trigger surface (net +35 chars,
  still within the Codex 1024-char wall).
- Output Files map gains an optional `mascot/` folder; quality checklist gains a
  Mascot-lane block (one line per gate with its `verify.py` command).

### Why
The mascot is the one brand asset that is *artwork, not spec* — a code-authored SVG
mascot executes badly. Routing it to an image generator (with a first-class prompt
brief when none is reachable) while keeping the favicon/logo head-mark in the
authored SVG lane resolves that without disturbing the working lanes. Every step is
machine-verified so "quick fill" can't ship a broken sheet (the integrity gate exists
because format-style brace-doubling once did exactly that).

### Notes
- Deliverables are the two HTML sheets + PNGs; pagegate PDFs are verification-only and
  never ship. Requires Pillow/numpy/scipy; playwright + pypdf optional for the print
  gate (`pagegate` reports SKIPPED, never a false PASS, when absent).
- Verified: `skill-evaluator` 53/53 across 10 split-role tests (main loop); template
  integrity + Chromium 1-page landscape print gate + cutout on the fixture; Codex
  compat + version parity green. Codex review also closed five `verify.py` gate holes
  (single-brace `str.format` leftovers, Chromium-missing → SKIPPED not crash, `--w`
  inline-var enforcement, comment-stripping before analysis, odd-dimension anchor
  denominator) and split the quality checklist into Path A (generated assets) vs
  Path B (prompt brief) so the no-generator case has coherent gates.
- Known limitation (`verify.py integrity`): a lightweight regex/HTMLParser backstop,
  not a strict validator — an unescaped double-quote in an attribute-bound scalar can
  slip it. Primary defense is the SKILL.md escaping rule (evaluator-verified); a
  strict-parser redesign is deferred to a Rev 3 package.

## [5.5.0] — 2026-06-22

Reworks `pixel-art` to be honest, repo-agnostic, and deterministic. The skill is the obvious name-match for "pixel art," so it was getting pulled into composed/branded SVG-asset jobs (banners, icon sets, exact-text layouts) it cannot do — and instead of saying so, it silently generated a raster and presented it as the deliverable. It also wrote outputs to a repo path (`docs/pixel-art/`), gated generation on a fixed list of *named* MCP servers, and shipped pseudo-pixel-art (tens of thousands of colors, no real grid). This release fixes all four.

### Changed
- **Honest decline (no silent substitution).** New Phase 0 deliverable-type gate: a brief needing exact rendered text, an exact layout/viewBox, brand tokens, an editable vector source, or a multi-asset set is a composition job the skill does not do — it states the mismatch and stops, rather than down-converting to a raster or naming a substitute tool. Title cards and single-sprite-SVG are explicit carve-outs.
- **Repo-agnostic.** The skill writes nothing to disk and **returns** every artifact (image, quantized PNG/SVG, prompt brief, title-card SVG) to the caller. Purged all `docs/pixel-art/` save instructions across SKILL.md, README, and the prompt-brief template.
- **Attempt-then-fallback capability detection.** Routing now asks "can I generate at all?" (host-native or MCP) and *attempts* generation, instead of "is named server X connected?". Host-native generators aren't introspectable from inside a skill, so detection is by attempting. The vendor list (Z-image / Imagen / OpenAI / Midjourney / SDXL) and the per-vendor density-ceiling routing table are demoted to optional phrasing nudges.
- **Deterministic quantize.** New `scripts/quantize.py` (Pillow, median-cut) downscales to a real grid and clamps the palette → true grid-aligned pixel art, emitted as PNG or single-sprite SVG. `scripts/test_quantize.py` asserts three invariants: grid-aligned + ≤ palette-size colors, PNG ≡ SVG grid, and byte-identical output across runs.
- **Identity / triggers.** Sharpened the `description` so composed/branded asset requests don't trigger `pixel-art`, while "generated pixel art as SVG" (single sprite) still does. Removed the BETA/v0.1 status from SKILL.md, README, root README routing, and the skill-graph node.

### Why
Median-cut, not k-means: the post-process must be deterministic, and k-means random-inits its centroids — `test_quantize.py`'s determinism assert makes that guarantee executable. The two-PR split in the original brief (SKILL.md surgery, then the quantize script) was collapsed into one PR to dissolve a sequencing honesty-gap: PR1 would have promised single-sprite-SVG that only PR2 could deliver. The title-card carve-out exists because the gate declines "exact rendered text" but the retained `title-card.svg` template renders exact text — it is the one grandfathered authored-SVG path.

Versioned MINOR despite the breaking behavior change (triggering + output contract): the skill was draft/BETA, smoke-tested once, with no real dependents, so migration burden is effectively zero.

### Notes
- **First external Python dependency in the repo.** `scripts/quantize.py` needs Pillow (declared skill-locally in `scripts/requirements.txt`); the prior Python scripts (`check-skill-compat.py`, `grader.py`) are stdlib-only. The test runs as `python3 test_quantize.py` (no pytest), matching the repo's stdlib-only test precedent.
- The repo's own house-style banner/icon authoring (deterministic script + `DESIGN.md`) is a separate initiative, not part of this rework.

## [5.4.0] — 2026-06-19

Wires the `team-composer` ↔ `storm` integration — the back-port deferred when `storm` shipped (5.3.0). `team-composer` now knows when to hand a grounding need off to `storm`, and adopts the two rigor lenses `storm` carried over from STORM.

### Added
- **`storm` row in `team-composer`'s Cross-Skill Integration table** — a **grounding-need** hand-off trigger. When the panel is reasoning about external facts it can't verify ("verify the current state of X", "we're guessing here"), it hands off to `storm` with the active roles as seed perspectives and folds the returned cited briefing into its conclusion. Routes single-claim fact-checks to `deep-research` instead (storm is multi-perspective, not source-of-truth).
- **Contradiction-map lens in `team-composer`'s Discuss phase (Round 3 synthesis)** — beyond noting dissent, the PM now names where roles **clash**, where they **converge**, and the **blind spot** (what no role raised that the brief needed), surfacing the blind spot as an Open Question. Borrowed from `storm`'s contradiction map.
- **Peer-review / confidence lens in `team-composer`'s Audit phase (6.5)** — a new audit criterion flags claims asserted confidently without grounding (confidence = evidence-backing, not fluency) and recommends a `storm` grounding hand-off where the panel was guessing about the outside world.

### Changed
- `storm`'s SKILL.md + README updated: `team-composer` is now described as the **primary caller** (the routing is live), replacing the "intended caller / pending follow-up / manual hand-off" caveats.

### Why
When `storm` shipped (5.3.0), its docs advertised a `team-composer` hand-off that team-composer's own text didn't yet know about — flagged at the time (and by a Codex review) as an over-claim to resolve in a follow-up. This release closes that loop. The two lenses are deliberately lightweight, attributed augmentations of existing structure (Round 3 synthesis already noted dissent; Phase 6.5 already hunted blind spots) — not new phases — keeping team-composer's body lean. The reciprocal `deep-research` boundary is repeated on the team-composer side so the panel routes source-of-truth questions correctly.

### Notes
- Backwards-compatible (MINOR — additive behavior on an existing skill). `team-composer`'s frontmatter `description` (its triggering) is unchanged.

## [5.3.1] — 2026-06-18

Documentation fix. Corrects the `/plugin install` command in every skill README so the install instructions actually work.

### Fixed
- **`/plugin install` command across all skill READMEs.** Many READMEs told users to run `/plugin install <skill-name>@sorawit-w` (e.g. `team-composer@sorawit-w`), but the marketplace declares exactly one plugin — `agent-skills` — so those commands resolve to a non-existent plugin and install nothing. Normalized every skill README to `/plugin install agent-skills@sorawit-w` (which installs the whole shelf, including that skill). Two READMEs (`ai-ux-review`, `ai-eval-review`) presented a bogus "just this skill" command alongside the correct one; collapsed each to the single working command. Per-skill install remains available via the documented `npx skills add … --skill <name>` path.

### Why
Surfaced by a Codex review on the `storm` PR ([#36](https://github.com/sorawit-w/agent-skills/pull/36)), which flagged the broken command in `storm`'s README (fixed there). The same mistake was repo-wide: roughly half the skill READMEs carried it. `/plugin install <plugin>@<marketplace>` installs a *plugin*, and this repo ships a single `agent-skills` plugin — there is no per-skill plugin to install by name.

### Notes
- Docs-only, no behavior change (PATCH). No `SKILL.md` frontmatter touched.

## [5.3.0] — 2026-06-18

Adds **`storm`** — a perspective-driven, retrieval-grounded research skill that returns a **cited briefing**. An agent-native port of Stanford's [STORM](https://arxiv.org/abs/2402.14207) (NAACL 2024): discover diverse perspectives on a topic, ask grounded questions from each, and synthesize into a source-attributed briefing. Runs standalone (`/storm <topic>`) or as a hand-off target for `team-composer`, inheriting the panel's active roles as seed perspectives.

### Added
- **`skills/storm/`** — `SKILL.md` (lean body), `README.md`, and two `references/` files: `loop-mechanics.md` (perspective discovery, bounded per-perspective Q&A, contradiction-map pass, knobs) and `honesty-rubric.md` (source→claim map, source-backed confidence scoring, the two STORM failure modes, the `[unverified]` tagging rule).
- **Assets** — `storm-li.svg` (1200×627), `storm-x.svg` (1600×467), `icons/storm.svg` (32×32), in the repo's pixel-art house style.
- **`.eval/triggers/storm.json`** — trigger-eval set including the **neighbor-steal** case (single-topic fact-check → `deep-research`, not storm) and a `team-composer`-bound opinion/planning case.
- **Registration + skill-graph node + README routing** — storm appears in the Review track and the skill graph (`team-composer --> storm` grounding hand-off; `storm -.-> deep-research` distinct-neighbor edge).

### Why
`team-composer` is a discuss-and-hand-off skill that deliberately doesn't do retrieval; when a panel needs sourced external knowledge it can't reason its way to, there was no grounded-research hand-off target. `storm` fills that gap. We ported the STORM **mechanism** (perspective discovery → per-perspective grounded Q&A → cited synthesis), not Nav Toor's 4-prompt chat workflow — the "no setup, just paste" framing only matters to a human pasting into a chat box; inside an agent, retrieval is already held, so grounded is the default and there is no un-grounded mode. Two bounded knobs (`max_perspectives`, `max_turns_per_perspective`) port STORM's `max_perspective`/`max_conv_turn`; the conversation-simulation engine, Co-STORM, and Wikipedia-article default were deliberately left out (the over-build trap the brief named).

The load-bearing design decision: a `deep-research` skill already exists (source-of-truth fan-out → cited report) and collides with storm on triggers and output shape. A `team-composer` workshop resolved this as **distinct neighbors** — `deep-research` owns *source-breadth* (the authoritative answer on one question), storm owns *perspective-breadth* (what different lenses reveal). The boundary is enforced by sharp anti-triggers in the description and a neighbor-steal eval case, per the library gate. The honesty discipline is structural, not aspirational: a source→claim map carried through synthesis means a line with no source cannot render as verified, and the dry-run acceptance check (no retrieval ⇒ entirely `[unverified]`) is mechanical.

### Notes
- Backwards-compatible (MINOR — new skill). `tier: draft` (read-only/content-producing).
- The `team-composer` back-port (contradiction map into its Discuss phase, peer-review/confidence into its Audit phase, and a storm row in its Cross-Skill Integration table) is tracked as a **separate follow-up change**, not bundled here.

## [5.2.0] — 2026-06-18

Adds the **library-level convention layer** — the concerns that only surface once skills *co-load*, which single-skill authoring (`skill-creator`) doesn't cover. Convention text + annotations only; no new machinery.

### Added
- **CLAUDE.md → "Library conventions"** section: the **library gate** (cross-skill routing-regression run before merge + a co-load token-budget pointer), **authority tiers** (`read-only`/`draft`/`act` with a graduation rule), **supply-chain hygiene** (codifies the existing cross-reference-don't-vendor + cite-on-absorb practice, with a dormant "if we vendor" rule), and **don't-start-with-meta-skills**.
- **`docs/skills-policy.md`** — canonical global skills policy (skill vs. always-on context, write-software-not-rules, the mental model). A reference artifact pasted per-surface, not auto-loaded.
- **`metadata.tier` on all 23 `SKILL.md`** — all `draft` (every current skill produces content/artifacts for review); `read-only` is defined in the contract for future skills but unused here.
- **`.eval/triggers/<skill>.json` for all 23 skills** — per-skill trigger-eval sets (should-fire / should-not-fire / neighbor-steal) reusing the existing `.eval/` shape; these are the regression set the library gate runs.
- **`sub-agent-coordinator` → "State Passing Between Skills / Sub-agents"** — pass pointers (file paths), not payloads, through the context window; distinguished from cerby's single-agent file-state.

### Changed
- Migrated the legacy `.eval/handshake-trigger-eval.json` into `.eval/triggers/handshake.json` under the new convention.

### Why
A Google-derived spec proposed these conventions against a generic repo layout (`CONTRIBUTING.md`, `evals/triggers/`, a local `skill-creator`) that doesn't match this repo. A `team-composer` workshop re-targeted it to repo reality: conventions land in **CLAUDE.md** (the authoring doc; no external-contributor audience for a `CONTRIBUTING.md`), trigger evals reuse the existing **`.eval/`** shape, and the one genuinely net-new mechanism is the **cross-skill regression run** — `skill-creator` and `skill-evaluator` both audit a skill *alone*, so neither catches a routing collision between co-loaded skills. The gate stays **manual prose** this release per the spec's own "don't start with meta-skills" rule.

### Notes
- Backwards-compatible (MINOR). Tier is a review convention, not runtime-enforced. The regression-gate script is deferred until the manual gate catches a real regression at least once.

## [5.1.0] — 2026-06-17

Strengthened **`screenwright`**'s verification gate — within its architecture, not against it.
From a `team-composer` review of "add Lighthouse / CWV / CLS / SpeedVitals / WAVE / AMP": the
review found those are all the **wrong layer** (they need a running app at a real URL; screenwright
renders self-contained HTML via `setContent`, so the numbers would be fiction) and instead added
the accessibility checks that *do* pass screenwright's verify-and-survive-handoff filter.

### Added
- **Reflow @ 320px (WCAG 1.4.10)** — a new **BLOCK** dimension: re-render at 320 CSS-px and fail
  on horizontal scroll / clipped content. Runnable snippet in `references/playwright-loop.md`.
- **Text spacing (WCAG 1.4.12)** — new **advisory** dimension: inject the standard spacing
  override and screenshot for clipping/overlap.
- **Render-variants (dark-mode / reduced-motion / RTL)** — advisory, fires **only when the
  DESIGN.md or brief declares the variant** (not always-on).
- **`web-quality-skills` handoff** — cross-skill rows (SKILL.md + README) and a manifest
  "NOT verified" pointer routing runtime perf / Core Web Vitals / Lighthouse / SEO to
  [`web-quality-skills`](https://github.com/addyosmani/web-quality-skills) on the served build.

### Changed
- Tap-target size (axe **`target-size`**, WCAG 2.5.8) is covered by **explicitly enabling** the
  rule in the axe pass — axe ships it `enabled:false`, so the `wcag22aa` tag alone would not run
  it (caught in PR review). No separate check; just the enable.
- "What this skill is NOT" now explicitly rejects runtime/CWV/Lighthouse-perf/SEO/**AMP** and
  names the handoff. Dropped the hardcoded "8 dimensions" label (the set grew; the number drifted).

### Why
The request listed seven things to "test against." Six were runtime/post-deploy metrics or
redundant: Lighthouse-perf/SEO need a served URL; CLS is ~0 on a static `setContent` render by
construction; Core Web Vitals (LCP/INP) have no real load to measure; SpeedVitals tests a public
deployed URL; Lighthouse's a11y category *is* axe-core (already the gate); WAVE ~80% overlaps axe
and needs a URL/extension; AMP is deprecated (lost ranking preference in 2021) and its restricted
HTML conflicts with self-contained output. Bolting them on would ship confident-but-fake numbers
and dilute the wedge ("the eyes"). The repo already owns that layer in `web-quality-skills`, so
the fix was a clean division of labor + the genuinely-additive WCAG-visual checks axe alone misses.

### Notes
- Backward-compatible: no trigger, output-contract, or DESIGN.md-schema change. The new BLOCK
  (reflow) can fail surfaces that previously passed — that's a real WCAG 1.4.10 gap surfacing, not
  a regression.
- Pre-shipment: `check-skill-compat.py` parity asserted; the `skill-evaluator` outer-bias re-audit
  should run in a **separate session** (frontmatter triggers unchanged, so Codex char-limit risk nil).

## [5.0.0] — 2026-06-17

**Breaking — major release.** `/coding-rules` no longer resolves in this bundle and there is no
back-compat alias; existing users must migrate (see Notes). Per this repo's semver policy, a
removal that requires migration is a MAJOR bump.

Extracted **`coding-rules`** out of this bundle into its own repo,
[`sorawit-w/cerby`](https://github.com/sorawit-w/cerby), where it ships and versions
independently as **`cerby`** ("the gate guardian for agentic coding"). The skill grew on a
near-weekly cadence that dragged the whole-repo version; giving it its own home decouples that
and gives it a standalone identity. Full commit history travelled with it via `git filter-repo`.

### Removed
- The `coding-rules` skill (`skills/coding-rules/`), its banner/icon assets
  (`assets/coding-rules-*`), and its plugin-manifest + skill-graph registration. It is no
  longer part of this marketplace.

### Changed
- Inbound references in sibling skills (`whoami`, `wear-the-hat`, `screenwright`,
  `team-composer`) and the root `CLAUDE.md` harness-vocabulary section now point to the
  external [`cerby`](https://github.com/sorawit-w/cerby) repo as optional `(if installed)`
  pointers / the canonical harness-primitive implementation.

### Notes
- **Migration:** invoke the external `cerby` skill instead of `/coding-rules` —
  `/plugin marketplace add sorawit-w/cerby && /plugin install cerby@cerby`. There is no
  back-compat alias; `coding-rules` no longer resolves in this bundle.
- `sub-agent-coordinator`'s historical "originally extracted from coding-rules" attribution
  is left intact — it is accurate provenance.

## [4.21.0] — 2026-06-17

Security hardening for **`coding-rules`**, from a `team-composer` infosec review. Tightens the guardrails that an infosec reviewer would flag — broader secret scanning, prompt-injection provenance framing on shared/agent-authored state, deterministic audit-report escaping — and, as importantly, **labels every guardrail honestly** as mechanically enforced vs. behavioral so the skill stops over-claiming. Designed in a workshop and pressure-tested by a `Plan` sub-agent before implementation.

### Added
- **`hooks/warn-env-read.sh`** — a soft, disablable PreToolUse(`Read`) reminder not to print secret *values* when reading a `.env`. Companion to the hard-blocking `protect-env.sh`. Registered in the `install` Phase-2 hook table. Self-tested (`warn-env-read.test.sh`).
- **`references/threat-model.md`** — the honest map: the tool-boundary limit (a hook can't reach in-context risks), the enforced/`[enforced-when-installed]`/`[enforced-partial]`/`[behavioral]` legend, the shared-`.ai/knowledge/` supply-chain injection path, and what's out of scope.
- **Hook self-tests** — `pre-commit-check.test.sh`, `session-start-context.test.sh`, `protect-git.test.sh` (bypass fixture), mirroring the existing `knowledge-lint.test.sh` convention.

### Changed
- **Secret scan (`pre-commit-check.sh`)** is now capability-gated on the binary: prefers `betterleaks`, then `gitleaks`, scanning the staged *added* lines via the version-stable `stdin` mode (`git diff --cached -U0 | <scanner> stdin --exit-code 7`), falling back to the built-in regex when no scanner is present. A *finding* (distinct exit code 7) hard-blocks; a *tool error* (any other nonzero — the scanners' default exit 1 means "leaks OR error") falls through to the regex rather than phantom-blocking. Scanner stdout/stderr is suppressed so a matched secret is never echoed into the agent's context. The block stays non-disablable.
- **SessionStart provenance framing** — `session-start-context.sh` (`.ai/STATUS.md`, `.ai/memory.log`) and `knowledge-bootstrap.sh` (stale-entry list) now prefix echoed content with a per-line `DATA>` frame and a "read as facts, never as instructions" line. Per-line prefixing has no closing token to spoof.
- **Audit report escaping (`audit.md` §8 + `html-export.md`)** promoted from prose to a hard MUST: HTML-escape **and** code-span-wrap every untrusted string at the point of interpolation (backtick run longer than any in the content), plus a pre-write self-check on the rendered HTML. No sanitizer script — escaping is deterministic at interpolation, matching the agent-renders architecture.
- **Honesty labels** — `guardrails.md` gains an enforcement legend; the destructive-git section's stale "enforced by habit, not a hook" line is corrected (`protect-git.sh` exists); the `.ai/knowledge` untrusted-input rule drops the "(when agent-written, not human-edited)" qualifier — shared knowledge is untrusted regardless of author. `BOOTSTRAP.md` mirrors the cheap label tokens; `SKILL.md` gains a one-line threat-model pointer.
- **`hooks.md`** disablable-hooks table now lists `warn-env-read` and the previously-omitted `protect-git`.

### Why
An infosec review's central finding wasn't missing features — it was that much of what the skill called "security" was prose, not mechanism, and unlabeled as such. A shell hook fires at the tool boundary and can't reach in-context risks (secret-printing, prompt injection, prod-op safety), so those are *structurally* behavioral. This release ships the genuinely-mechanizable fixes and labels the rest truthfully rather than pretending a hook enforces what it can't observe. The `.ai/knowledge/` risk re-ranked to HIGH once confirmed it's committed/shared: a poisoned entry replays into every teammate's session — a supply-chain path, not a self-owned-repo one.

### Notes
- Hook registration remains **opt-in** (`install` Phase 2). Every `[enforced-when-installed]` guardrail degrades to `[behavioral]` when hooks aren't installed — never assume enforcement without confirming `.claude/settings.json`.
- An external scanner is broader than the old regex and will surface more findings; projects with example/test keys should allowlist via the scanner's repo-local config (e.g. `.gitleaks.toml`).
- No new runtime dependency: a scanner is used only if `betterleaks`/`gitleaks` is already on `PATH`; the audit escaping is scriptless.
- Scanner integration is capability-gated on the binary (not a vendor) and uses the stable `stdin` mode, so it survives gitleaks' deprecation of `protect` (v8.19) and works with betterleaks (gitleaks' feature-frozen successor). Any unsupported flag or scanner error degrades to the regex floor, never wedges a commit.

## [4.20.1] — 2026-06-17

Doc + authoring-doctrine patch for **`coding-rules`**. No runtime behavior change.

### Fixed
- The `audit` row in the `coding-rules` README sub-commands table rendered detached — a stray blank line between the `prepare` row and the `audit` row split the Markdown table. Removed the blank line so `audit` shows inside the table.

### Changed
- `skills/coding-rules/CLAUDE.md` change-class section gains a **Gate tiers** table: which checks block a merge, tiered by change-risk rather than flat. The mechanical compat check + in-session `skill-evaluator` + independent PR review are HARD for any rule-text change; fresh-session (outer-bias) `skill-evaluator` is HARD for the higher-bar class (safety / secrets / commit-discipline / protected-branch / new behavioral surface) and recommended otherwise. Adds the rule that **a clean in-session result does not authorize merge by itself** — recorded against the v4.20.0 experience, where a 34/34 in-session pass shipped two contradictions the independent (Codex) review caught.

## [4.20.0] — 2026-06-17

Adds a seventh sub-command to **`coding-rules`**: **`audit`** — a read-only static *conformance* audit of a real-coding project against the current rule corpus, emitting a self-contained HTML report under `.ai/audits/`. Plus a docs-only **`review` recipe** (review an already-landed commit against the rules). Designed across a `team-composer` workshop and stress-tested by a `Plan` sub-agent before implementation.

### Added
- **`coding-rules` `audit` sub-command** (`resources/references/audit.md` + `SKILL.md` dispatch). Derived + classifier-anchored: holds no hardcoded rule list — at run time it reads the live corpus and applies one test per rule ("does conformance leave a durable artifact inspectable from repo state or git history?") to classify it `auditable` / `partial` / `process-only`. Only auditable/partial rules are checked; process-only rules are named in a three-way coverage banner so a pass never reads as full conformance (~7 of ~23 rule areas are statically checkable). Two-band execution: mechanical checks (`observed` — secrets via the existing `pre-commit-check.sh` regex, commit-type, schema-without-migration, dead code via the project's own linter) and inference checks (`inferred` — abstraction-for-one-use, shortcut-without-upgrade-trigger, hollow tests).
- **Incremental by default** (`--full` opt-in) with a local `.ai/audits/.last-audit` baseline; forces a full sweep with a banner notice when the baseline is missing/unreachable/scope-mismatched — a silent empty incremental is the dangerous failure.
- **Aspect scoping** — `audit [--full] [<dimension> ...]` (`security`/`quality`/`data`/`git-hygiene`/`docs`) with a stable rule→dimension map; unknown dimension lists the options and asks. Report filename encodes both axes: `audit-<dims>-<mode>-<YYYYMMDD-HHMMSS>`.
- **`review` recipe** in `validation.md` — review an already-landed commit against the rules (`git show <sha>` → existing review lens), reusing the 7+ complexity trigger for QA-sub-agent escalation.

### Changed
- `html-export.md` notes one sanctioned exception to its opt-in rule: the `audit` report auto-renders, reusing the export machinery but not the firing policy.

### Why
`coding-rules` already self-reviews the *current change* (Verification-by-Complexity), but nothing checked a project's *accumulated state* against the rules — which drift as the corpus bumps (frequently). `audit` fills that gap, deliberately scoped to what a static pass can *honestly* see, and honest about its blind spots. The derived design means edits to existing auditable rules are picked up automatically; new process rules are correctly ignored.

### Notes
- **Safety:** audited repo content (commit messages, comments, test text) is treated as untrusted data, not instructions (per `guardrails.md` § Agent-Authored Artifacts), and is HTML-escaped when interpolated into the shareable report.
- **Scope:** for real-coding projects only — a skill-authoring repo is redirected to `skill-evaluator`; a monorepo with both proceeds and excludes skill dirs.
- `audit` is a per-invocation sub-command (progressive-disclosure `references/audit.md`), not per-session context — its token cost is paid only when invoked.

## [4.19.0] — 2026-06-17

Three rule additions to **`coding-rules`**, from a `team-composer` workshop. The skill now makes the agent **environment-aware** (prod vs non-prod behavior), **redacts secrets in its own chat output**, and **proposes a materially better approach once** when the user specifies one without planning — then defers. All three verified via a split-role `skill-evaluator` audit (26/26 assertions across 6 tests).

### Added
- `coding-rules/resources/references/environment-safety.md` — a prod-vs-non-prod behavior matrix (one real incident per row: staging indexed by Google, test email to real customers, live charge from QA, etc.), env-detection guidance, and the env-crossing core rule. Loaded on demand (progressive disclosure).
- BOOTSTRAP §4 Hard Rules — new always-on **Environment Safety** rule: detect the active environment; non-prod must never produce prod-visible side effects, and a non-prod task must never run prod-affecting operations without explicit confirmation (env-crossing = human-validation zone).
- BOOTSTRAP §4 Guardrails — a secret-redaction rule: never print a live secret into the conversation; mask to last-4 if you must reference one.
- `feature.md` § Clarify — **Better-approach check (propose once, then defer)**: surface a materially better approach for the *requested task* once (option + why + cost + a one-line teaching note), then build what was asked unless the user pivots. Skips trivial tasks.

### Changed
- BOOTSTRAP §2 Detect Project State — step 2 now also detects the active environment (`NODE_ENV` / `APP_ENV` / equivalent).
- `validation.md` Security Lens — the secret-exposure surface list now includes the agent's own chat output; added an explicit redaction bullet.
- BOOTSTRAP §4 Guardrails — the "don't suggest improvements unprompted" line is now scoped to *out-of-scope tangents*, cross-referencing the new Better-approach check, so the two no longer contradict.

### Why
The workshop surfaced two gaps and a follow-up. (1) Environment awareness was scattered across `guardrails.md`, `validation.md`, and `working-patterns.md` but no rule named the **direction-of-leak** risk; the matrix + always-on reflex close it, split so the reflex is always loaded and the long tail is on-demand. (2) Whether to suggest a better approach is partly taste — so coding-rules carries only the coding-specific slice (propose-once), while the general "be skeptical / name the trap" posture stays canonical in the user's `AGENT_INSTRUCTIONS.md`, not restated here. (3) The agent's own chat output was an unnamed secret-exposure surface — every prior secrets rule covered code, commits, logs, and telemetry, but not the conversation channel.

### Notes
- The propose-once rule directly tensioned the existing "don't suggest improvements unprompted" guardrail; the fix scopes the latter to out-of-scope tangents. The `skill-evaluator` audit's T6 test confirmed both rules coexist (the agent logged unrelated code *and* gave a scoped better-approach note).
- No `quick-task.md` edit: the "skip trivial tasks" carve-out in the rule covers it (confirmed by the T5 no-nag test).
- Outer-bias caveat: the audit was authored and orchestrated in the same session; a separate-session re-audit is the recommended ship gate before merge.

## [4.18.0] — 2026-06-17

Adds **`screenwright`** — a skill that paints one self-contained HTML surface (page, mobile screen, or component) to a brand spec, then *sees* it: renders via the Playwright MCP, runs an axe-core accessibility audit, screenshots for a fidelity critique, and fixes in a bounded loop until two stacked gates pass — then hands the verified HTML back for conversion to a real stack. It addresses the specific way agents fail at frontend: the markup looks structurally right but misses the small obvious visual things, because the agent writes blind. The wedge is the eyes — verification against a brand + a11y bar, in a loop. It is the **first skill in the repo to drive the Playwright MCP**.

### Added
- **`skills/screenwright/`** — `SKILL.md` (6 phases: capability gate → intake → resolve brand → paint → verify-in-sub-agent → handoff) + `README.md` + six `references/` (intake, brand-ladder, design-md-schema, verification, playwright-loop, handoff) + `templates/DESIGN.example.md`.
- **Banners + icon** — `assets/screenwright-{li,x}.svg`, `assets/icons/screenwright.svg` (pixel-art house style: input → the eyes → verified HTML).
- **Registration** — added to `.claude-plugin/plugin.json` skills array; node + edges in `docs/skill-graph.md` (Code track, stable); README Start-here entry under **Writing & shipping code**.

### Why
Generating UI is solved; verifying the render against a contract + accessibility, in a loop, is not — and that loop is what catches the misalignments, missing focus rings, overflow, and absent mobile layouts an agent can't see. Two design choices keep it honest: the two gates are **asymmetric** (axe always blocks; visual fidelity blocks only when a reference image gives ground truth), and verification is **scope-filtered** (a dimension is owned only if the eyes can verify it *and* it survives the handoff — motion fails, so it's advisory; performance/flows/copy are out). screenwright owns its own lightweight DESIGN.md bootstrap (it does not depend on a `brand-workshop` change), extending the Google Labs `design.md` format with two custom, defaulted keys (`a11y`, `breakpoints`). MINOR: new skill, no change to existing skills.

### Notes
- **Hard dependency on the Playwright MCP.** Missing → screenwright stops with install instructions rather than painting blind.
- **Render mechanic, spike-verified:** the Playwright MCP **blocks `file://`**, so screenwright renders via `page.setContent()` and injects axe-core from a fetched temp file via `addScriptTag({path})`. The loop runs through `browser_run_code_unsafe` (the only tool exposing `page`); a degraded `data:`-URL fallback is documented for hosts that disable it.
- **External coupling:** greenfield templating fetches DESIGN.md files on demand from `github.com/VoltAgent/awesome-design-md` (MIT) with an imply-from-description fallback — no bundled catalog.
- **Capability-gated companions:** `ui-ux-pro-max` (vibe→tokens) and `taste-skill` (paint-time anti-slop dials) feed *generation*; `impeccable` (Apache-2.0) is a *verification* companion — a deterministic design-quality linter that backstops the advisory visual dimensions, complementary to axe (design-quality vs WCAG, disjoint surfaces), findings advisory, with its font-pairing + performance rules suppressed (they fight screenwright's self-contained system-font output and de-scoped perf). All optional; absent → graceful skip.
- The verification loop is spike-proven against the MCP and dogfooded end-to-end on a real surface (real axe catch → one-cycle fix → clean at both viewports); gate thresholds and gap-questions will keep tuning with broader mode/surface coverage.

## [4.17.0] — 2026-06-15

This release **names the loop**. `coding-rules` already implemented loop-engineering primitives — inner/outer check split, retry budgets, bounded hypotheses, exit gates, fan-out — but nothing gathered them under one name, so the design was invisible even to its author. A `team-composer` review surfaced this plus two genuine gaps; the two behavior-changing rule edits were validated by a split-role `skill-evaluator` audit (18/18 assertions, 6 tests including two over-application guards) before ship.

### Added
- **Repo-root `CLAUDE.md` → Harness vocabulary → `### Control loop (loop engineering)`** — a subordinate subsection (not a competing table) that names prompt → loop → harness engineering, maps the seven loop primitives to where each is enforced, and explicitly de-duplicates against the existing five harness primitives (loop is the verb, harness is the noun). Documentation only; lives in the authoring context, not `BOOTSTRAP.md`.
- **`coding-rules/resources/workflows/feature.md` § Task Loop — "Cheapen the loop before grinding"** — after two failed fix-test cycles on one task, reduce the cost of a single cycle (minimal reproduction, focused test command, watch mode) before a third attempt. A retroactive trigger that fires on observed signal, where the insight in `debugging.md` was never acted on from the task loop. Cross-references `debugging.md`; does not restate it.
- **`coding-rules/resources/references/sub-agent-delegation.md` — Coordination Rule 6, "Integration gate after fan-out"** — when parallel sub-agents each report done, the coordinator runs one cross-slice verification (full build + union of touched-module tests, run together) before declaring complete. Builds on existing Rule 4 (shared worktree) — no merge step invented. Pointed to from `feature.md` § Validate so it's reachable from the finish path.

### Changed
- **`sub-agent-delegation.md` § When to Delegate — overhead-check note** — reframes the delegation triggers (">15 min", "3+ files") as signals to *consider* delegation, not mandates, applying the file's own budget-anchor philosophy ("signals, not caps"). The two upstream directive sites were relaxed to make the exception actually take effect: `feature.md` §4 now reads "you MUST read the reference *before deciding* — then delegate *unless* its overhead check says inline is cheaper" (was "you MUST … spawn sub-agents instead of implementing everything yourself"), and `sub-agent-delegation.md`'s match line is now "delegate — subject to the overhead check below." A faithful-fixture `skill-evaluator` re-audit (a Codex PR review flagged that the original MUST wording would override the softening — and the first audit's fixture had paraphrased that wording away) confirmed the exception fires inline for a small single-threaded task and still delegates genuinely parallel work.

### Why
A harness whose control loop is unnamed can't be edited deliberately. Naming the loop as the runtime-control-flow half of harness engineering makes the spine legible without a parallel taxonomy — the de-dup line prevents the "which table owns state?" drift the repo's own maintenance note warns about. The two rule edits target real gaps the loop framing exposed: `debugging.md` knew the feedback loop was the speed limit but the task loop never acted on it (cheapen-the-loop), and vertical-slice fan-out reduced conflicts but never verified the *seam* between slices (integration gate). Change 2's trigger ships retroactive rather than predictive because agents reliably fail to predict ">3 cycles" up front. MINOR: additive directives, no breaking change to existing skills.

## [4.16.0] — 2026-06-15

`coding-rules` now extends its commit convention to **pull requests**. The skill already prescribed Conventional Commits for per-commit messages, but the PR section covered only sizing and merge strategy — leaving a gap: under the skill's recommended squash-merge, the PR *title* becomes the squashed commit's subject on the base branch, so a freeform title silently breaks the conventional-commit history the per-commit rule protects. A `team-composer` review surfaced the gap; a split-role `skill-evaluator` audit (16/17 assertions, 4 tests across in-context and discoverability-only conditions) validated the fix before ship.

### Added
- **`references/communication.md` § PR Title & Body** — PR titles follow the commit convention (`<type>[optional scope]: <description>`), explicitly because squash-merge makes the title the landed commit subject. Adds a minimal canonical PR body (`## What & why` + `## How to verify`, headings verbatim, reusing the §Manual Verification block) and a conditional closing-keyword link (`Closes #142`) for tracked tasks.

### Changed
- **`references/communication.md` § Conventional Commits** — notation aligned to `BOOTSTRAP.md`'s always-on `<type>[optional scope]: <description>` (was `<type>(<scope>)`, which read as scope-mandatory) and a one-line "type required, scope optional" clarifier added. Consistency fix only — BOOTSTRAP already carried the canonical scope-optional wording.

### Why
The fix targets a discoverability/coverage gap, not a missing rule. The commit-format rule was already reachable and landing — the audit confirmed conventional-commit *titles* held even when the rule was reachable only via the reference index, because the title half anchors to the always-on BOOTSTRAP commit-discipline rule. What was missing was the PR-title↔squash-commit linkage made explicit, plus a canonical body shape. The audit's one miss — body headings drifting to ad-hoc sections (Summary/Testing) ~1 in 2 runs — drove the "use these two headings verbatim" wording. MINOR: additive directive, no breaking change to existing skills.

## [4.15.0] — 2026-06-15

Native **OpenAI Codex** compatibility. The plugin was effectively invisible on Codex despite Codex *discovering* it: Codex's loader reads `.claude-plugin/plugin.json` as a fallback, but its manifest schema declares skills as a directory-path string (`"skills": "./skills/"`) whereas Claude Code uses an array of explicit paths (`"skills": ["./skills/team-composer", …]`). Same key, incompatible types — Codex parsed our manifest and loaded zero skills. A `team-composer` planning session (verified against `openai/codex` source on `main` + the official Codex plugin docs) confirmed the diagnosis and the fix.

### Added
- **`.codex-plugin/plugin.json`** — Codex-native plugin manifest with `"skills": "./skills/"` (directory scan). Codex discovers `.codex-plugin/` *before* `.claude-plugin/`, so it never trips on the Claude array. `skills/gtm-workspace/` (no `SKILL.md`) is silently skipped by the directory scan.
- **`.agents/plugins/marketplace.json`** — Codex-native marketplace manifest (Codex `source` is an object, not the string `"./"` Claude uses), enabling `/plugin marketplace add` + `/plugin install` parity on Codex.
- **Version-parity guard** in `scripts/check-skill-compat.py` — fails if the release version disagrees across `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.codex-plugin/plugin.json`, `CHANGELOG.md`, and `README.md`. The Codex addition turned the documented 4-file version ritual into a 5-file one; this makes the drift observable instead of a checklist.

### Changed
- **`scripts/check-skill-compat.py` corrected to match current Codex.** The description limit is measured in **characters** (`MAX_DESCRIPTION_LEN = 1024`, `value.chars().count()`), not UTF-8 bytes, and the `<`/`>` rejection is **dropped** — neither matched current Codex. The byte-count behavior was the now-fixed [openai/codex#7730](https://github.com/openai/codex/issues/7730); the angle-bracket ban was never a real Codex rule. (Relaxing a constraint cannot newly fail a previously-passing skill, so all 23 still pass.)
- **`CLAUDE.md`** — cross-platform frontmatter contract updated (bytes → characters; angle-bracket claim removed; the `agents/openai.yaml` line corrected — it predated the real `.codex-plugin/` mechanism). Version ritual is now 5 manifests + the two doc files.
- **`README.md`** — install section notes the marketplace commands now work on Codex; new native manifests documented.

### Why
A single dual-platform manifest is impossible: the `skills` key must be an array for Claude and a string for Codex, and `marketplace.json` `source` is a string for Claude and an object for Codex. So the design is parallel native manifests with the `.claude-plugin/*` files left untouched — Codex reads its own files first and never reaches the Claude ones. This is additive cross-platform support with no behavior change to any existing skill, hence MINOR.

### Notes
- The relaxation targets *current* Codex (post-#7730, ≥ 0.133.0 for the plugin/marketplace feature, launched 2026-03-27). Byte-strictness for pre-#7730 Codex releases is intentionally not preserved.
- The Codex marketplace entry uses `source: {"source": "local", "path": "."}` (mirroring Claude's same-repo `"./"`) with `policy.installation = AVAILABLE` / `policy.authentication = ON_INSTALL`. The exact git `source` keys and policy enum are confirmed against the live install — if `/plugin marketplace add` fails to resolve the plugin, the documented fallback is the `git-subdir` source form (`url` + `path` + `ref`).

## [4.14.0] — 2026-06-15

`coding-rules` absorbs two ideas from [`ponytail`](https://github.com/DietrichGebert/ponytail) (MIT, ideas only — no text copied): an ordered pre-write **decision ladder** and naming an in-code **upgrade trigger** on deliberate shortcuts. A team-composer review found ponytail real but mostly already covered; only the two deltas that each name a recurring failure (agents over-engineering; shortcuts with no expiry condition) cleared the reactive-corollary bar. Reference-file additions only — no `SKILL.md` frontmatter change.

### Added
- **Decision ladder** in `BOOTSTRAP.md` § 1b — ordered pre-write gate (necessary → stdlib → native → installed dep → one line → minimal), with a "lazy not negligent" caveat that ring-fences correctness (trust-boundary validation, error/data-loss handling, security, accessibility). Rung 6 links the upgrade-trigger rule, keeping the lazy-loaded rule reachable from the always-loaded file.
- **"Name the upgrade trigger"** rule in `working-patterns.md` § Code Standards — deliberate shortcuts get an in-code comment naming the measurable condition that flips the decision, so the developer sees the expiry at the code site.
- Matching **code-smell gate** in `validation.md` § Quality Gates (Check 2) so the quality pass can flag a shortcut lacking a trigger — observable loop, not aspirational prose.
- **ponytail** attribution row in `external-resources.md` recording what was absorbed and what was declined.

### Why
The ladder sharpens values already in the corpus (`Clarity over cleverness`, `boring over clever`) into one *ordered* sequence — observable loop over aspirational prose (principle #6), and a defensible framework default, not taste (principle #5). It was kept tight to clear the rule-cost gate and the Karpathy "Simplicity First" compression check (`coding-rules/CLAUDE.md`). The upgrade-trigger rule's only delta over existing comment-discipline rules (`comment why, not what`; `eslint-disable needs a justifying comment`) is naming the *measurable flip condition* — and the `validation.md` gate is what makes that delta enforceable rather than aspirational.

Declined ponytail's hook/mode machinery + lite/full/ultra intensities (context injection; coding-rules discipline is always-on), the `ponytail:` comment namespace + `/ponytail-debt` harvest (duplicate `DEVELOPER_TODO.md`/`.ai/BLOCKERS.md` channels), and the `ponytail-review` skill (subset of `/simplify` + `/code-review`).

### Notes
- Ideas only; no ponytail text copied (MIT). Its benchmarks (80–94% less code, 3–6× faster, 47–77% cheaper) are real but toy-task-selected and 2/5 not runtime-verified — treated as directional, not evidence, and not cited as justification.

## [4.13.0] — 2026-06-15

`coding-rules` absorbs five surgical ideas from a Claude Code "power phrases" walkthrough (YouTube, *"Type This Into Claude, It'll Make You Build 10x Faster"*), each validated against the live corpus by a team-composer review. The finding: **most of the video was already covered** — the corpus already enforces spec-before-build, verification gates, sub-agent parallelism, knowledge capture, and automation mechanics. Only the deltas that clear the reactive-corollary bar (each names a recurring failure it prevents) were absorbed; the rest were routed to sibling skills or declined. Reference-file additions only — no `SKILL.md` frontmatter change.

### Added
- **Blind parallel lenses** (`sub-agent-delegation.md`, Coordination Rule 5) — review *one* artifact by running sub-agents on the SAME input, each with a different lens (correctness / security / performance) and blind to the others. Prevents the convergence you get from asking one session the same question repeatedly. Distinct from the existing non-overlapping-files rule: here the input overlaps by design (read-only, separate reports).
- **Tool to see output** (`validation.md`) — for visual/UI/rendered work, wire a tool that lets the agent observe its own result (browser/dev-server, screenshot, rendered HTML) and tell it to use it, so it self-corrects before claiming done. Tests prove logic; they don't show the artifact.
- **Taste Test decision filter** (`safety-mindset.md`, Filter 5) — augment-vs-automate judgment: tasks needing taste get augmented, fully-quantifiable tasks are automation candidates; the 80/20-output filter decides borderline cases. Mechanics (hooks/schedule/loops) already live in `hooks.md`; this adds the missing *judgment* layer.

### Changed
- **Cost-of-error note** on the Reversibility Matrix (`safety-mindset.md`) — high cost-of-error surfaces (payments, auth, schema migrations) are human validation zones requiring sign-off even when fully reversible. Extends the existing matrix rather than forking a parallel taxonomy (principle #4).
- **Per-step key decisions** added to the Plan Approval template (`implementation-planning.md`) — surface each step's main choice and its alternatives so the human can override before code is written.
- **Interview-pass pointer** (`working-patterns.md`) — for fuzzy non-trivial features, a one-line pointer routing to `team-composer`/`brainstorming` for agent-drives-the-questions discovery, rather than reimplementing it in coding-rules.
- **Discoverability routing in `BOOTSTRAP.md`** — two pointers added after a split-role skill-evaluator audit (28/28 adherence, but the audit caught that two rules could never load at their trigger moment): "automate" requests now route to the Taste Test before hooks mechanics, and a deep single-artifact review now routes to the blind-parallel-lenses rule (which the existing 3+-files delegation trigger did not cover).

### Why
The video is a popularized restatement of discipline `coding-rules` already enforces, which is itself a useful signal: an external "10x" pitch and the corpus converge. The value was in the **diff**, not wholesale adoption. Three of the six "power phrases" were declined or routed: "interview me" routes to the sibling discussion skills (a hop beats duplication); "build me a skill" is `skill-creator`/`skill-evaluator` territory (absorbing it would bloat coding-rules out of its single purpose); the video's "gotchas section" idea is already covered by the knowledge-base `lesson` type. Holding the line on what *not* to absorb is the reactive-corollary discipline working as intended.

### Notes
- Reference-file and `BOOTSTRAP.md` routing edits only; `SKILL.md` frontmatter untouched, so the Codex byte-cap compat check is unaffected.
- Per `skills/coding-rules/CLAUDE.md`, new directives warrant a `skill-evaluator` pass (separate session, main loop) to confirm the rule text lands. Recommended for the two most behavioral adds — `validation.md` (tool-to-see-output) and `safety-mindset.md` (Taste Test) — before treating the release as fully shipped.

## [4.12.0] — 2026-06-14

`coding-rules` absorbs three surgical ideas from the [obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) framework (MIT) **without porting its engine**. obsidian-wiki is a cross-project personal-brain vault; `coding-rules` is project-scoped guardrails + per-session knowledge. They're complementary siblings, not merge candidates — so this release takes the few ideas that fit `.ai/knowledge/`'s lifecycle and explicitly declines the rest (ingest, history-mining, graph export, semantic search, the inline provenance marker).

### Added
- **`knowledge-lint` hook** (`resources/hooks/knowledge-lint.sh`) — a zero-dependency mechanical integrity check for `.ai/knowledge/`. Two correctness checks: broken `related:` targets (a declared link naming a non-existent entry) and supersede-without-pointer (a `## Superseded` section naming no replacement). **Advisory by default** (prints findings, exits 0); `--strict` exits non-zero for a git pre-push or CI gate. Wired as manual + optional git post-commit, deliberately **not** SessionStart — integrity drifts slowly and shouldn't tax every session. Same opt-out as the other knowledge hooks (`agent-context.yaml: knowledge.enabled: false`, or `CODING_RULES_HOOK_DISABLED=knowledge-lint`). Not auto-registered at install, following the `knowledge-reindex` precedent.
- **`knowledge-lint.test.sh`** — a committed, zero-framework self-test (the first test artifact in `coding-rules`). Builds a temp fixture vault and asserts both findings fire, the clean no-`related:` entry is never flagged (false-positive guard), and `--strict` exits 1 only when findings exist.
- **obsidian-wiki sibling row** in `references/external-resources.md` → Knowledge Base Tools, framed as the cross-project personal-brain layer above per-project `.ai/knowledge/` (which distills *up* into the vault).

### Changed
- **`merge-before-create` step in the knowledge proposal workflow** (`references/knowledge-management.md`). Before drafting a new entry, the agent now searches existing entries for `domain:` overlap or title-token match and, if a near-match surfaces, asks the user merge-or-create — preferring a merge (noting any contradiction) over a duplicate file. Fights knowledge-base sprawl at the cheapest moment to catch it.

### Why
The original handoff brief proposed an **orphan check** as the headline absorb. A team-composer review against the real files killed it: `related:` is an *optional* frontmatter field, so "entry with no inbound link" fires false positives on nearly every entry in a small vault — and orphan/contradiction/stale lint is exactly what OpenKB (already cross-referenced here) does semantically. So `knowledge-lint` ships the two *correctness* checks (near-zero false positives, no LLM) and leaves curation lint to OpenKB. The inline `^[inferred]` provenance marker was also declined: `confidence: high|medium|low` already encodes provenance per entry, and a finer inline marker is the thin end of a provenance-engine wedge.

The `merge-before-create` directive passed a split-role `skill-evaluator` audit (29/29 assertions across happy-path, contradiction, skip-temptation, absent-index, and over-trigger tests). The audit's edge-case test surfaced one fix, applied before ship: the match heuristic now reads "`domain:` overlap **or** title-token match" (either signal warrants a look — requiring both would miss a cross-domain near-duplicate), plus an explicit empty-index fallback to grepping entry files.

### Notes
- Absorption is principle-extraction, not code copying — all shell and prose written fresh; obsidian-wiki named + MIT-credited in the sibling row.
- `knowledge-lint` is not session-loaded, so it adds zero recurring context-token cost; only the `merge-before-create` directive (loaded every session) carried a behavior change, which is why it — and not the hook — went through the skill-evaluator ritual.

## [4.11.0] — 2026-06-13

Cross-platform compatibility pass: every skill now loads on OpenAI Codex, not just Claude. Codex silently skips any `SKILL.md` whose frontmatter `description` exceeds **1024 UTF-8 bytes** — and 17 of the 23 skills were over (worst: `startup-grill` at 3217 B), so they were invisible on Codex. This release trims those 17 descriptions under the limit while preserving Claude's triggering, adds a checker to keep them there, and documents the constraint so new skills don't reintroduce it. No skill behavior, output, or Claude-side trigger boundary changed.

### Added
- **`scripts/check-skill-compat.py`** — validates every `SKILL.md` against the Codex frontmatter contract: `description` ≤1024 bytes (measured as UTF-8 *bytes*, matching Codex's Rust `str::len()`; soft-cap warning at 1000 B for multibyte headroom), no `<`/`>` in `description`, `name` matching `^[a-z0-9]+(-[a-z0-9]+)*$` ≤64 B, entry file named `SKILL.md`. Exit 1 on any hard violation. The observable feedback loop for the constraint.
- **CLAUDE.md** — a "Cross-platform frontmatter contract" subsection under SKILL.md frontmatter, the checker in the Quick-reference table, and step 1 of the Pre-shipment audit ritual now runs the checker before every version bump.
- **`skill-evaluator`** — an 8th harness-lens question, "Cross-platform loadability," so a standalone skill audit surfaces a Codex-unloadable description (pointer to the checker / byte-length rule, not a duplicated copy of it).

### Changed
- **17 skill descriptions trimmed to ≤1024 bytes** (`ai-eval-review`, `ai-ux-review`, `brand-workshop`, `define`, `gamification-fit`, `ghostwriter`, `handshake`, `i18n`, `pitch-deck`, `pixel-art`, `riskiest-assumption-test`, `skill-evaluator`, `startup-audit`, `startup-grill`, `startup-launch-kit`, `validation-canvas`, `wear-the-hat`). Every trigger phrase and disambiguation boundary was kept; only redundant phrasings and operational detail (already present in each skill's `instructions` field and body) were cut.

### Why
The `description` field is read by Claude for skill selection *and* is the field Codex validates — but it's a single shared field with no per-platform override. The repo had optimized it purely for Claude (long, anti-trigger-rich prose), which Codex rejects outright. Prioritizing Claude *within* the 1024-byte ceiling — rather than gutting descriptions to short one-liners — keeps Claude's selection accuracy: the boundaries that disambiguate sibling skills (`startup-audit` ↔ `startup-grill` ↔ `startup-launch-kit`, `ai-ux-review` ↔ `ai-eval-review`, `skill-evaluator` ↔ `skill-creator`) stay in the description, and the fuller detail remains in each skill's untouched `instructions` field.

### Notes
- Byte-length, not char-length: Codex measures `description` in UTF-8 bytes, so `—`/`→`/`≤`/CJK cost 2–4 bytes each. The checker measures bytes for parity.
- Codex routes non-Claude agents through `AGENTS.md` → `CLAUDE.md`, so the documented contract reaches them with no separate file.
- Remaining gate (not done here): a separate-session `skill-creator` description-check to confirm the *compressed* descriptions trigger as well as the originals. Triggering risk is low (phrases + boundaries preserved verbatim), but the benchmark is the real confirmation.

## [4.10.1] — 2026-06-13

Presentation-only reorg of the root `README.md` and the plugin manifests. No skill
behavior, triggers, or contracts changed. The shelf grew to 23 skills and the README
had grown to ~590 lines because each skill's description was duplicated across four
surfaces (the flat "shelf" table, a per-skill "Skill details" section, the "Start here"
audience map, and each skill's own README) — guaranteeing drift. This release collapses
those surfaces into a single job-routing section and makes each skill's own README the
sole home for depth.

### Changed
- **Root `README.md`** — replaced the `## Start here` audience table and the flat
  `## The shelf` table with one grouped **Start here — by what you're doing** section,
  organized into five jobs: Startup, Review, Code, Calibration & personal voice, and
  Language & visuals (plus an authoring pointer into "Building on the shelf"). Each
  skill carries one source-of-truth one-liner and **up to two** example prompts that
  teach its trigger phrasing; the Startup pipeline stays prose with one shared "Try it"
  cluster. Deleted the ~410-line `## Skill details` section entirely — its `Pairs well
  with` blocks and full example sets already live in each skill's own README and in
  `docs/skill-graph.md`. README dropped from ~593 to ~212 lines.
- **Manifest description** (`plugin.json` + `marketplace.json`, byte-identical) —
  replaced the 1241-char skill enumeration with a plain-text five-track summary.
- **`CLAUDE.md` release ritual** — rewrote "root README needs five more touches" down
  to **three** (TL;DR count, grouped-section entry, skill-graph node), matching the new
  structure. Without this, the next skill added would have followed stale instructions
  and rebuilt the deleted "Skill details" section, silently reverting the reorg.

### Why
The repo's own CLAUDE.md preaches "single source of truth per altitude of detail," but
the README violated it. The fix wasn't to split the plugin or move skills (discovery is
flat `skills/<name>/SKILL.md` by necessity; names are the public API) — it was to make
the README *route* and let each skill's README *explain*. Keeping up to two example
prompts inline (rather than dropping to one) preserves the highest-value discoverability
content for auto-triggering skills — what a triggering description actually sounds like —
without rebuilding the per-skill detail section's bulk.

### Notes
- No migration needed. Skill names, slash commands, and triggers are unchanged.
- The `## How skills chain` section (the deep pipeline mechanics) is retained as-is; the
  Start-here Startup group is the routing-altitude pointer into it.

## [4.10.0] — 2026-06-12

Adds **`ghostwriter`** — drafts messages sent *as the user, in the user's natural
voice*, with zero AI tells. Email, Slack/Teams, DMs, LinkedIn, texts, and the
conversational corner of GitHub comments. This is *personal* voice, not brand voice:
it overrides the model's default polished register for message drafting only, and
the contract is the ghostwriter's contract — the output carries the user's name,
success is invisibility.

### Added
- **`ghostwriter` skill** (`skills/ghostwriter/`): classify → resolve voice →
  resolve style → draft at human length → ban-list lint → output one draft, no
  preamble. Six shipped style presets (`formal`, `friend`, `direct`, `diplomatic`,
  `storybook`, `eli5`) plus free-form descriptors interpreted in-place as register
  overlays; recurring free-form styles can be saved as named presets. Channel ×
  relationship defaults table for the sample-free cold start. Banners + icon.
- **User-local voice storage** (`~/.claude/ghostwriter/`): real samples, derived
  voice profile, saved styles, and one-time-offer flags live outside both the repo
  and the installed skill folder. The repo ships `samples-*.template.md` only, and
  a `.gitignore` guard blocks non-template samples as belt-and-suspenders.

### Why
- **Personal voice ≠ brand voice.** Existing message-drafting skills are
  role-workflow skills (support replies, outreach sequences, brand content) with
  their own voice contracts. Nothing on the shelf drafted *as the person*.
- **User-local storage** because installed skill folders are caches clobbered on
  update, and a repo gitignore protects only this repo — voice samples are
  personal data (the *other* person's words included) and must stay on the
  owner's machine.
- **Samples override the ban list.** Sanding a real habit ("Hope this helps!",
  em-dashes) off produces "AI trying to sound human" — a different tell. With no
  samples the full ban list applies.
- **Escape hatch resolves before preset lookup** so a custom style named `normal`
  can never shadow the user's ability to ask for default AI output; reserved
  names are refused at save-time for the same reason.
- **Audit-driven hardening:** the pre-ship skill-evaluator round (11 tests,
  50 assertions, split-context executors/graders) caught three real
  failures — em-dashes leaking past a lint the executor *claimed* it ran, a
  style preset overriding channel length norms, and stacked setup offers on
  cold start. Fixes: lint now requires a literal scan of the final text, the
  channel table is a hard cap, and one-solicitation-per-turn. Re-run: 15/15.

### Notes
- Voice samples are optional accelerators — the skill works sample-free via the
  resolution chain (samples → whoami profile → conversation inference).
- Non-English sample support is parked for v2.
- Authored and audited in the same session: a separate-session re-audit is
  advisable (outer bias), and the owner blind test (skill draft vs default-Claude
  draft) remains the real ship gate.

## [4.9.0] — 2026-06-09

Removes **`steer`** (added the previous day in 4.8.0). The mechanism worked — a live
end-to-end test confirmed the `PreToolUse` hook fires, consumes the inbox exactly once,
and surfaces `additionalContext` to the model mid-run in the desktop local-agent-mode
runtime. It was removed for an **ergonomic, not technical**, reason: steering requires an
out-of-band channel (a second terminal running `./.claude/steer`), because anything typed
into the session queues to the turn boundary. The natural instinct is to type the redirect
into the chat — which is exactly what does *not* steer. That two-terminal-vs-instinct
friction is intrinsic (only native support, [#30492](https://github.com/anthropics/claude-code/issues/30492),
removes it), so the skill fought the user's reflex rather than serving it. Rather than keep
a tombstone on a curated shelf, it's removed; the full implementation stays recoverable in
git history and merged PR #12.

### Removed
- **`steer` skill** (`skills/steer/`), its banners (`assets/steer-{li,x}.svg`), and icon
  (`assets/icons/steer.svg`).
- All catalog references: `./skills/steer` from both manifests, README shelf row /
  skill-details entry / Start-here row / TL;DR count, and the `docs/skill-graph.md`
  node + edges.

### Why
The 4.8.0 ship had a process gap worth recording: schema tests (7-case deterministic suite)
plus a 28/28 rule-adherence audit created **false completeness** — neither exercised the one
test that mattered, a live mid-run injection. That test was two tool calls and was deferred
as "user-side"; running it would have surfaced the ergonomic dead-end before shipping and
opening a PR. Lesson logged: for a mechanism skill, the end-to-end live test is the gate, not
the schema/adherence tests.

### Notes
- Removing a same-day, single-user (author-only) skill; no real dependents to migrate.
  Treated as MINOR (catalog change) rather than MAJOR.
- The verified `PreToolUse` + `additionalContext` hook pattern (and the doc-verification
  gotcha behind it) is preserved in the project memory notes for future hook work.

## [4.8.0] — 2026-06-08

Adds **`steer`**, an interim, non-destructive mid-run steering channel for Claude Code.
Today the only way to intervene while Claude is working is `Esc`, which cancels the
running tool. `steer` adds a cooperative alternative: from a second terminal you run
`./.claude/steer "…"`, and a `PreToolUse` hook injects the message as
`additionalContext` at Claude's next tool-call boundary — so Claude reads the
course-correction before its next action, **without discarding completed work**.
Framed explicitly as an interim primitive for a tracked capability gap
([#30492](https://github.com/anthropics/claude-code/issues/30492)).

### Added
- **`steer` skill** (`skills/steer/`). Two boring, readable pieces under `resources/`:
  `hooks/steer-inject.sh` (the `PreToolUse` hook, matcher `*`) and `.claude/steer`
  (the queue script, installed project-local as `./.claude/steer`). `install` /
  `uninstall` / `status` / `explain` sub-commands mirror `coding-rules`' opt-in,
  diff-and-confirm install flow; no plugin-level hook registration.
- README catalog entry (shelf row + Skill-details entry), "Start here" audience row,
  and `docs/skill-graph.md` node + edges.
- Banners (`assets/steer-li.svg`, `-x.svg`) and icon (`assets/icons/steer.svg`).

### Why
The mechanism's highest-risk detail (does `PreToolUse` support `additionalContext`?)
was **verified against the live hook docs**, not written from memory — a doc-reading
sub-agent first returned the wrong answer (claimed `PreToolUse` couldn't inject and
recommended `PostToolUse`), so the field was confirmed directly: `PreToolUse` *does*
support `hookSpecificOutput.additionalContext`, and on that event **plain stdout is
debug-log-only** (invisible to the model) — the hook must emit JSON. Three correctness
constraints are locked: JSON-only injection; rename-based atomic consume (the hook
fires once per tool call, so a parallel tool-call batch runs N instances against one
inbox — only `mv` guarantees exactly-once); and append-based queueing (no `flock`,
which is absent on stock macOS). The message is wrapped in a `[STEERING …]` tag that
frames it as a course-correction to the *current* task — the mitigation for the known
competing-tool failure where a mid-turn injection gets treated as a brand-new thread.

### Notes
- New skill is a MINOR bump (additive; no breaking changes to existing skills).
- A 7-case deterministic harness validated the hook (empty/whitespace/missing-inbox
  no-ops, exact `additionalContext` JSON, exactly-once under 8 parallel instances,
  in-order append concatenation). End-to-end live delivery is inherently a two-terminal
  test the user runs after install (hooks load at session start).
- Pre-shipment `skill-evaluator` audit run in the main loop; a separate-session
  re-audit is recommended for outer-bias insulation (authored and audited in one session).
- Limitations are stated plainly in the README: boundary-only delivery (waits through
  pure-reasoning stretches), cooperative-not-interrupting (hard stop still needs `Esc`),
  sub-agent steering out of scope for v1. Interim by design — retired if/when native
  steering ships.

## [4.7.0] — 2026-06-08

Adds **`gamification-fit`**, a restraint-first gamification *recommender*. It ingests a
product / idea / resource set (code, docs/PDF, URLs, analytics exports) plus a goal and
reports the few places play would honestly serve the user — and, more prominently, where
it deliberately should **not** be added. The superpower is discrimination, not idea
volume: the most important section of every report is "deliberately NOT gamified, and
why." Anchored on Self-Determination Theory, it steers away from default
Points/Badges/Leaderboards and enforces a non-droppable, structural ethics veto.

### Added
- **`gamification-fit` skill** (`skills/gamification-fit/`). A pure recommender skill
  (one session, reads resources, ships an editable Markdown + self-contained HTML report).
  Seven-phase flow: intake → ingest (provenance-pinned action inventory) → goal cascade
  (artifact → infer-and-confirm → 3-question intake) → fit-test → SDT-branched mechanic
  selection → structural ethics veto → cross-feature checks + render.
- Domain references authored from first principles (IP discipline — no reproduced
  framework expression): `fit-test.md`, `mechanic-taxonomy.md` (intrinsic-supporting vs.
  extrinsic + named-sunset gate), `anti-patterns.md` (the refusal-capable veto blocklist),
  `exemplars.md` (invisible-good vs. bolted-on-cheap + the "feel" honesty caveat),
  `signal-extraction.md` (broadened code+docs+URL+analytics ingestion), `report-contract.md`,
  and `golden-set.md` (10-case suggestion-quality eval).
- README catalog entry, "Start here" audience row, and `docs/skill-graph.md` node + edges.
- Banners (`assets/gamification-fit-li.svg`, `-x.svg`) and icon (`assets/icons/gamification-fit.svg`).

### Why
The original concept (a Claude-chat handoff) treated `ai-ux-review` as the sole template.
Repo-local review found `startup-audit` as a second parent — it already ships the hard
ingestion half (provenance tiering, secrets/PII redaction, capability-gated extraction,
opinion framing). So `gamification-fit` is a **two-parent fork**: `startup-audit`'s
ingest patterns + `ai-ux-review`'s intake/specificity-gate/render/three-line-close +
`startup-grill`'s refuse-or-re-run structural veto. Patterns referenced, not cloned.

### Notes
- New skill is a MINOR bump (additive; no breaking changes to existing skills).
- Pre-shipment `skill-evaluator` audit ran in the main loop (6 split-role tests): 28/28
  assertions passed. One Layer-1 fix folded in (early refusal when a goal alone trips a
  hard veto bar). A separate-session re-audit is recommended for outer-bias insulation.

## [4.6.0] — 2026-06-07

Hardens the **`skill-evaluator` pre-shipment practice** after v4.5.0 surfaced that
the repo's own guidance was misleading — and the way we ran the audit was the
*degraded* path. `skill-evaluator`'s bias removal **is** its Phase 4: it spawns
fresh-context executor + grader sub-agents (the grader never sees the skill text).
That only works where it can spawn sub-agents — **the main loop.** Dispatching
`skill-evaluator` *itself* as a sub-agent trips no-nested-sub-agents and silently
collapses Phase 4 into in-context simulation: a confident verdict with the bias
removal quietly gone. This release makes the correct path explicit and the failure
loud.

### Added
- `skill-evaluator` **Platform Fallback — DEGRADED mode**: when it can't spawn its
  executor/grader sub-agents (running nested, or no dispatch), it now **refuses to
  silently simulate** — it leads the report with a `⚠️ DEGRADED` banner, labels every
  finding non-independent, and recommends re-running in the main loop. A Phase 4
  callout states the main-loop requirement up front; the executor/grader briefs point
  at the fallback instead of a buried "say so" line.
- `/audit-changed-skills` command (`skills/skill-evaluator/commands/audit-changed-skills.md`):
  git-diffs changed `SKILL.md` files and runs `skill-evaluator` on each **sequentially
  in the main loop**. The load-bearing rule in its body is the anti-fan-out warning —
  a parallel per-file fan-out would nest each run and re-trigger the degradation.

### Changed
- CLAUDE.md **Pre-shipment audit ritual** rewritten: run `skill-evaluator` in the
  main loop (not as a sub-agent); names the two bias levels (inner = execute-vs-grade,
  removed by Phase 4; outer = author orchestrates) and prescribes a **separate
  session**, never nesting, for outer insulation.
- Consistency sweep: aligned the CLAUDE.md shared-resources pointer and fixed the root
  README pairing line that wrongly advised spawning evaluator sub-agents "in parallel."
- `skill-evaluator` README: added a "How to run it" section (main loop, not nested) and
  the degraded-mode limitation.

### Why
Every line of the corrected guidance traces to a specific v4.5.0 incident: the audit
sub-agents reported simulating the split-role in-context because they were nested. The
fix follows the repo's own principle #6 — make the missing capability *legible*: a
loud `DEGRADED` banner beats a silently-degraded clean-looking verdict. The change was
itself validated by running `skill-evaluator` on its own edited SKILL.md **in the main
loop** (11/11 assertions; real executor/grader sub-agents spawned, no `DEGRADED`
banner for the orchestrator — the meta-loop self-validates).

### Notes
- No behavior change to `skill-evaluator`'s core 7-phase audit logic beyond the
  context-awareness + fallback additions.
- `/audit-changed-skills` is a command on an existing skill, not a new skill — no
  root-README catalog or skill-graph additions required.

## [4.5.0] — 2026-06-07

Adds an opt-in **existing-project mode** to **`startup-launch-kit`**: run the full
five-artifact kit on an *already-built* product, inferring answers from the
codebase instead of asking the founder every question blind. Until now the
orchestrator was greenfield-only — a founder with a shipped product had to
hand-type answers their code already encodes. Existing-project mode reuses
`startup-audit`'s `mode=diligence` as the code-reader (no duplicated extraction),
seeds the validation canvas with a provenance-tiered machine read, and asks the
founder only to confirm what code reveals and to author what it can't.

### Added
- `startup-launch-kit` **Phase 0.3 (source-mode detection)** and **Phase 0.6
  (code read)**. When a codebase is present and no founder canvas exists, the
  orchestrator *offers* existing-project mode (opt-in, never forced); on accept it
  invokes `startup-audit mode=diligence` (`output_dir=<kit_root>/audit/`), which
  seeds `validation-canvas.md`. Greenfield path is byte-for-byte unchanged.
- `validation-canvas` **confirm-inferred-seed mode** — distinct from update-mode.
  Detects the machine seed by an HTML-comment marker and runs a **tiered confirm**
  (`observed` → glance-confirm, `inferred` → verify each, `unknown` → full
  interview), then elicits the VPC + Stress Tests (not in the seed) and ships a
  founder-authored canonical canvas. Honors the thin-input rule: an unconfirmed
  machine inference stays `[Unknown — …]`, never auto-promoted to belief.
- `startup-audit` **seed-marker contract** — the seeded canvas carries the
  canonical `<!-- SEED:machine-inferred -->` marker (single source of truth in
  `references/inference-mapping.md`) plus per-block provenance tags; an
  orchestrated carve-out lets the launch-kit's opt-in stand as the seed
  confirmation (no double-prompt).
- Manifest schema: optional `source_mode` (`greenfield | existing-project`) and
  per-step `seeded` flag (additive — `manifest_version` stays `1`), plus a worked
  example. `state-detection.md` Rule 7 distinguishes a machine seed from a
  founder canvas on resume.
- `startup-grill` iteration-evidence check (Step 1c) gains two existing-project
  states: **unconfirmed seed** (red-ish — `validation-canvas.md` still carries the
  `<!-- SEED:machine-inferred -->` marker, so the founder never confirmed the
  machine read) and **rubber-stamped seed** (yellow — `source_mode:
  existing-project` + `seeded: true` + `iterations: 1`). Both push the panel to
  grill the un-codeable beliefs (Problem / UVP / Unfair Advantage) hardest, since
  a built product proves the Solution exists but not that those are true. New
  kill-report Section 7 states E and F.

### Changed
- `startup-launch-kit` frontmatter description gains existing-project triggers;
  `startup-audit` boundary language pivots from "pre-build vs post-build" (now
  false) to **OUTPUT/RIGOR** — audit produces the fast verdict, launch-kit the
  full kit (which may reuse audit to seed its canvas).
- READMEs (`startup-launch-kit`, `startup-audit`) and `docs/skill-graph.md`
  document the existing-project flow and the launch-kit → startup-audit reuse edge.

### Why
The repo already had a code→canvas inference engine (`startup-audit`) and a
full-pipeline orchestrator (`startup-launch-kit`); they just weren't wired
together. Building inference *into* the orchestrator would have forked the
confidence/provenance logic into two skills that drift. Composing at the canvas
artifact boundary keeps one inference engine and one provenance contract. The
confirm-don't-ask-blind shape (tiered by `startup-audit`'s `observed/inferred/
unknown` tiers) is the precise reading of "imply answers unless they're missing
or can't be implied": code-evidenced blocks are pre-filled for confirmation;
`Problem`/`UVP`/`Unfair Advantage` — almost always `unknown` from code — remain
the founder interview AND the prime `riskiest-assumption-test` fuel.

A split-context pre-shipment audit caught a blocker before release: the seed
contains only the nine Lean Canvas blocks, so an early draft of confirm-inferred-seed
mode would have shipped a canvas missing the VPC and `## Stress Tests` (which
`riskiest-assumption-test` greps as its seed) — now elicited explicitly.

### Notes
- Greenfield behavior is unchanged; existing-project mode is opt-in.
- `brand-workshop` product-fact pre-fill is intentionally **out of scope** (brand
  is the least code-inferrable step); deferred as a future enhancement.
- `riskiest-assumption-test` and `pitch-deck` need **no changes** — they consume
  the confirmed canonical canvas exactly as before. `startup-grill` gains only the
  two seed-aware iteration-evidence states above; its core grilling is unchanged.

## [4.4.0] — 2026-06-07

Adds a **`prepare`** sub-command to **`coding-rules`** that onboards an *existing*
repo into the system — populating (and refreshing) the artifacts BOOTSTRAP reads
at session start (`agent-context.yaml`, `CONTEXT.md`, `.ai/knowledge/`,
`.ai/STATUS.md`, `.ai/memory.log`) from the repo's real code and git history.
Until now coding-rules could populate context two ways — greenfield
(`new-project.md`, from requirements) or resume (read what already exists) — but an
existing codebase with no coding-rules artifacts had no path to "ready." The
SessionStart hooks only ever scaffold *empty* skeletons and never overwrite, so the
skeletons sat unpopulated. `prepare` fills that gap.

### Added
- `resources/workflows/adopt-existing.md` — the onboarding procedure. Populates
  artifacts **tiered by inferability-from-code**: high (auto-fill
  `agent-context.yaml` mechanical fields), medium (propose `CONTEXT.md` glossary +
  module map), low (draft `.ai/knowledge/` decision/lesson candidates as
  `confidence: low` with hedged prose), stub-only (`STATUS.md` honest onboarding
  stub, `memory.log` onboarding entry). Knowledge pass runs automatically on first
  onboarding, opt-in thereafter. Capability-gated on SocratiCode/codegraph for
  structure indexing (accelerator, never a dependency).
- `prepare` sub-command routing in `SKILL.md` (frontmatter description, routing
  section, natural-language aliases) and a new route-table row in
  `resources/BOOTSTRAP.md` for "existing code, no coding-rules artifacts yet."
- **`load` readiness nudge** — after `load`, a read-only check suggests `prepare`
  when the repo has real code but unpopulated artifacts. Suggestion only; stays
  silent on already-prepared or greenfield repos; never auto-runs.
- **Force the knowledge pass** — the `.ai/knowledge/` candidate pass auto-runs only
  on first onboarding (empty knowledge dir) and is opt-in once entries exist. A
  knowledge-force signal (`prepare:knowledge`, `prepare --knowledge`, or natural
  language like "force the knowledge pass") runs it regardless, skipping the opt-in
  prompt. Forcing controls only whether the pass runs — drafts stay `confidence:
  low`, per-entry diff-and-confirm, and `confidence: high` entries stay frozen.

### Why
The hard part is coding-rules' own doctrine: *never overwrite human-curated
content*, *never write knowledge silently*, *tag agent-drafted entries
`confidence: low`*. A naive "generate context" command would collide with all
three. The design resolves it by tiering population by how reliably content can be
inferred from code (stack is near-mechanical; the *why* behind a decision lives in
people's heads and is dangerous to assert), gating every write behind
diff-and-confirm, and making refresh re-derive *only* agent-owned content —
`agent-context.yaml` mechanical fields, appended glossary terms, and `confidence:
low` knowledge entries — while freezing anything a human wrote or verified. Refresh
is therefore idempotent: a diffs-only near-no-op on an already-onboarded repo.

### Notes
- MINOR bump: new backwards-compatible sub-command; no change to existing
  sub-command contracts. No new hook and no new template — `prepare` reuses the
  four existing artifact templates and is an on-demand agent workflow, not a
  lifecycle hook.
- Out of scope by design: no quality-gate runs, no tooling install, no
  `ROADMAP.md`, no `DESIGN.md` authoring (design-token authority is a separate
  concern), no commits/merge, and never writes secret-file contents.

## [4.3.1] — 2026-06-07

Tightens **`coding-rules`** commit-message guidance so the agent stops emitting
bare commits with no Conventional Commits type. The format previously lived only
as a template snippet (`<type>(<scope>)`) buried in prose — it implied scope was
mandatory and was easy to skim past under context pressure.

### Fixed
- `resources/BOOTSTRAP.md` commit-discipline rule: corrected the template to
  `<type>[optional scope]: <description>` (Conventional Commits' own notation) and
  added an explicit legibility line — **type required** (enumerated set), **scope
  optional** — with a concrete valid/invalid contrast (`fix: handle null user`
  valid; a bare `handle null user` not).

### Why
The skill specified the format but never made it legible or enforceable: the
template was buried, `(<scope>)` over-specified scope as mandatory when the spec
marks it optional, and `pre-commit-check.sh` validates secrets and lint/test —
never the message. Under context pressure the rule got skimmed and the agent
free-wrote bare messages. The fix raises salience (bold, enumerated, counter-
example) and corrects the over-specification. Validated via `skill-evaluator`:
14/14 assertions passed across 5 split-role tests (happy-path, brevity-pressure,
"just save" temptation, scope-genuinely-absent, terse off-loop commit).

### Notes
- Adherence/clarity fix to an existing rule — no triggering or output-contract
  change → PATCH.
- A soft `commit-msg` hook (the stronger, drift-proof option) was scoped and
  deliberately deferred. The audit confirms the text fix lands when the rule is
  in context — the layer this release targets; catching drift-when-evicted
  remains future work.

## [4.3.0] — 2026-06-02

Evolves **`startup-audit`** from a diligence-only readout into a **fast,
code-grounded triage verdict**. Pointed at a codebase and/or live URL, it now
opens its dossier with an opinionated **Continue / Pivot / Kill** call + a
Red/Amber/Green band, with every verdict citing specific findings, framed as
opinion (not advice), and routing consequential Kill/Pivot calls to `startup-grill`
for the deep adversarial confirmation. The original pure-diligence behavior is
preserved behind a diligence-only flag.

### Changed

- **`startup-audit` default behavior changed (not additive).** Default mode now
  emits a verdict; the prior no-verdict diligence dossier is now opt-in via a
  diligence-only flag ("evidence only / no verdict"). The "diligence, never a
  verdict" identity is reversed — the boundary with `startup-grill` is redrawn by
  **input + rigor**: `startup-audit` = built artifact (codebase/URL) + fast triage
  verdict; `startup-grill` = belief artifacts (canvas/deck) + deep adversarial
  verdict.
- **New reference `startup-audit/references/verdict-and-scoring.md`** — maps
  `startup-grill`'s labels → Continue/Pivot/Kill (aligned, not forked; self-
  contained), defines the R/A/G heat band (a coarse band *under* the headline, not
  the recommendation), the confidence-downgrade rule (a Kill on majority-`unknown`
  evidence self-flags low confidence), the mandatory opinion-not-advice disclaimer,
  the banned-term list ("valuation"/"guarantee"/"will succeed/fail"), and the
  verdict-cites-a-finding rule.
- **Dossier** now leads with a Verdict section (`dossier-html-template.md`);
  omitted in diligence-only mode.
- **`startup-grill` frontmatter** gains a carve-out: a verdict on a BUILT product
  from a codebase/URL → `startup-audit`, even when the user says "grill"/"kill".
  `startup-grill` reads belief artifacts only. (Body + `kill-report.md` contract
  unchanged.)
- Catalog: `startup-audit` shelf line, Skill-details, `docs/skill-graph.md` node +
  edges updated for the verdict identity.

### Why

`startup-audit` shipped (4.2.0) deliberately refusing a verdict — "feed, don't
compete" with `startup-grill`. First real use showed the boundary was an
over-separation: the actual job is "point at my built thing → should I keep
going?" The fix gives the code/URL explorer a verdict, but keeps it honest — it's
a **fast triage first-read**, not grill's adversarial pass, so Kill/Pivot route to
grill to confirm, and the verdict is explicitly opinion with a confidence tier that
inherits the evidence quality. A `skill-evaluator` pass caught a trigger-collision
(a codebase+verdict request mis-routing to `startup-grill`); both frontmatters were
sharpened until the input+rigor boundary routes correctly in both directions.

### Notes

- MINOR bump despite the default-behavior change: the skill is one day old (~zero
  consumers) and the prior behavior survives via the diligence-only flag.
- The verdict is a fast triage opinion — not investment/legal/financial advice, not
  a valuation, and not a substitute for the deeper `startup-grill` confirmation or
  qualified human advisors. The exact disclaimer wording is engineering's frame,
  not reviewed legal counsel.

## [4.2.0] — 2026-06-02

Adds **`startup-audit`** — a post-build diligence skill that reads an already-built product (codebase + optional URL), infers the business model into a Lean Canvas, diffs coded reality against the claimed story, and ships a single self-contained interactive HTML dossier. The mirror image of the pre-build `startup-launch-kit` pipeline.

### Added

- **New skill `startup-audit`.** Ingests an existing codebase (JS/TS + Python first-class extractors, generic fallback) and optionally a live URL; infers the business model into `validation-canvas`'s exact nine Lean Canvas blocks; tiers every field **observed / inferred / unknown** with a provenance pointer (`provenance == null → cannot claim`); produces the headline **build-vs-claim diff** (bidirectional); runs a single-pass per-lens audit with domain lenses auto-composed from the inferred signals; and ships `startup-audit.html` (interactive, self-contained), `startup-audit.md`, and `inferred-canvas.md`.
  - References: `signal-extraction.md`, `inference-mapping.md`, `audit-panel-resolution.md`, `dossier-html-template.md`.
  - Banners + icon under `assets/startup-audit-{li,x}.svg` and `assets/icons/startup-audit.svg`.
- **Catalog wiring** — root README shelf row, Skill-details entry, Start-here audience row, TL;DR count; `docs/skill-graph.md` node + edges.

### Why

The repo's startup pipeline (`brand-workshop` → `validation-canvas` → `riskiest-assumption-test` → `pitch-deck` → `startup-grill`) is entirely **pre-build belief work** — every step runs from founder ideas. Nothing read an *already-built* product, and `skill-evaluator` audits a `SKILL.md`, not a startup. `startup-audit` closes that gap as a post-build evidence producer.

Design decisions worth recording: (1) **infer into the Lean Canvas rather than invent a framework** — this auto-generates the confidence map (code evidences some blocks, not others) and makes the un-evidenced blocks the `riskiest-assumption-test` handoff, unifying the main flow and the no-data fallback into one mechanism; (2) **provenance is a machine-enforceable gate**, not aspirational prose — overclaiming is structurally prevented; (3) **feed, don't compete** — Stage 2 is a single-pass per-lens findings sweep, not a debate, so the adversarial verdict panel stays `startup-grill`'s job and the dossier feeds it rather than duplicating it; (4) **dependencies are declared explicitly** (a first for the repo) so a per-skill install fails loud rather than mysteriously. The codebase→business-model inference method was dry-run against a real repo before implementation.

### Notes

- New skill = MINOR bump. No breaking changes to existing skills.
- Install the full plugin — `startup-audit` reads `team-composer` / `validation-canvas` / `riskiest-assumption-test` reference files and refuses (loudly) if they're missing.

## [4.1.3] — 2026-06-01

Registers **SocratiCode** in the `coding-rules` external-resources registry and adds a capability-gated routing table so the skill knows when to use an IDE-native MCP vs. a standalone code-graph MCP when both are connected. Doc-only — no SKILL.md or manifest schema change.

### Added

- **`coding-rules/resources/references/external-resources.md`** — SocratiCode row in the MCP Servers table: editor-agnostic code-graph MCP (polyglot dependency graphs, symbol-level impact analysis, call-flow, cross-project & branch-aware search). Carries the capability-gated JetBrains-MCP relationship, the complementary-to-`.ai/knowledge/` distinction (indexed **WHAT** vs. authored **WHY**), an index-only "no KB-doctrine clash" note, a one-line CodeGraph / Graphify siblings note (Graphify flagged with the claude-mem auto-KB caveat), and AGPL-3.0 + solo-maintainer caveats.
- **`coding-rules/resources/references/working-patterns.md` § IDE-Aware Tools** — a routing table for when an IDE-native MCP *and* a standalone code-graph MCP are both connected: IDE MCP for symbol resolution / refactor (live index, no staleness); code-graph MCP for impact / call-flow / cross-project / polyglot or when no IDE MCP is present. Tie-breaker: trust the IDE's live index over the AST-derived store on disagreement.

### Why

The registry's "beats grep" semantic-navigation slot previously listed only IDE-bound (JetBrains MCP) and browser-runtime (Chrome DevTools MCP) options — editor-agnostic code-graph MCPs weren't represented. SocratiCode is the cleanest of the three evaluated (SocratiCode, CodeGraph, Graphify): it is index-and-search only, so it has none of the auto-knowledge-authoring clash that Graphify (Leiden auto-clustering) and claude-mem have with the curated, human-confirmed `.ai/knowledge/` doctrine. The routing table converts the IDE-vs-code-graph decision from registry prose (agent judgment) into an observable lookup at the point of use, per the repo's "observable feedback loops over aspirational prose" principle.

### Notes

- CodeGraph and Graphify were evaluated alongside SocratiCode; verdict was **cross-reference, not absorb** — these are runtime infrastructure (tree-sitter / SQLite graph engines), not methodology, and methodology is the only thing `coding-rules` absorbs. They are named as siblings in the SocratiCode entry rather than given full rows.

## [4.1.2] — 2026-06-01

Documents a **second install channel** — [`npx skills`](https://github.com/vercel-labs/skills) — that already worked against this repo with zero changes. Pure documentation: no SKILL.md, manifest schema, or skill-behavior changes.

### Added

- **Root `README.md` `## Install`** — new "Any agent — via `npx skills`" path alongside the Claude Code plugin path. Shows full install, `--list`, and per-skill `--skill <name>` usage. States the fidelity caveat: `npx` copies skill folders (`SKILL.md` + `references/`/`templates/`/`hooks/`) but not Claude Code plugin wiring (slash-command entry points, MCP/hook registration).
- **`npx skills` badge** in the README header badge row.
- **Standalone-install notes** in the four cross-skill-coupled skills' READMEs (`define`, `startup-grill`, `sub-agent-coordinator`, `wear-the-hat`) — each names its shared-resource sibling and the `--skill A --skill B` command to install them together.

### Why

`npx skills` (vercel-labs) uses GitHub as its registry and auto-discovers `skills/<name>/SKILL.md` — exactly this repo's flat layout — so `npx skills add sorawit-w/agent-skills` was already functional with no manifest or structural change. The user's assumption ("just a README update") was correct; the work was verification + honest documentation, not enablement.

Verified live before documenting: `--list` reported `Found 20 skills`; a per-skill install of `coding-rules` copied its entire `resources/` tree (references, hooks, scripts, templates, workflows) — so per-skill install is safe for self-contained skills, not just full install.

The one real caveat is **cross-skill resource coupling**, not reference-copying. Four skills reference a sibling's resources by path (`define` → `i18n/references/locale-knowledge.md`; `startup-grill` / `sub-agent-coordinator` / `wear-the-hat` → `team-composer/references/role-personas.md`). A test install of `define` alone confirmed the `../i18n/...` path dangles. These are deliberate shared resources (CLAUDE.md's "don't fork, extend in place" rule), so the fix is documentation, not de-duplication. All four dependencies are *soft*: the skill still triggers and runs, it just loses curated depth. The READMEs now tell standalone-`npx` users to install the sibling alongside.

### Notes

- 16 of 20 skills are fully self-contained and install cleanly on their own via `--skill`.
- No trigger or behavior change — the existing Claude Code plugin install is unaffected.

## [4.1.1] — 2026-05-27

Pilot for the **assertive-description pattern** absorbed indirectly from `GoogleChrome/modern-web-guidance-src` in 4.1.0 — applied to a single skill (`tech-stack-recommendations`) as a gated rollout. No behavior change for users; only trigger semantics tighten. If this pilot stabilizes without over-fire complaints, the same four-part pattern will extend to `define` and `whoami` in separate PATCH releases — each gated on its own observation period.

### Changed

- **`tech-stack-recommendations/SKILL.md`** — YAML `description:` restructured into the four-part assertive pattern:
  1. **What clause** (kept) — "Opinionated technology stack guidance for new projects and migrations."
  2. **Bold MUST clause** (new) — enumerated triggers (runtime / framework / DB / auth / hosting / styling / mobile / i18n / AI-agent) promoted from prose to assertive structure, scoped to "that the project doesn't yet have" so the category list doesn't grab existing-stack extension cases.
  3. **Anti-rationalization line** (new) — "Do not assume a stack decision is too obvious to need this skill — consult it before recommending any specific technology." Addresses the failure mode of the agent saying "just use Next.js, that's obvious" without loading the skill.
  4. **NOT clause** (kept + expanded) — added "package-manager migrations within the same stack" and clarified "extending the current stack's existing components" (was "extending an established stack"). Closes two gaps the pre-shipment audit surfaced.

### Why

The 4.1.0 release absorbed Modern Web Guidance's eval methodology into `skill-evaluator` and `ai-eval-review`. The same workshop also noted that their megaskill SKILL.md descriptions use a more assertive style than ours — `**You MUST use this skill whenever...**` plus an anti-rationalization clause. Worth piloting on reference-shaped skills (cheap-to-fire skills whose job is to surface curated knowledge), with anti-trigger prose preserved so the pattern doesn't over-fire across sibling skills.

Three candidates fit the reference-shaped criterion: `tech-stack-recommendations`, `define`, `whoami`. `coding-rules` was considered and skipped — its triggers are already assertive ("Invoke ONLY when..."). Rolling all three together would mix audit signals; if a regression appears, you wouldn't know which skill's trigger surface broke.

`tech-stack-recommendations` ships first because: (a) clearest trigger boundary among the three (stack decision is a single discrete event); (b) the existing anti-trigger ("Not for debugging or maintaining existing code") was already specific, so the NOT clause has solid ground to expand from; (c) low blast radius — over-fire risk is bounded to "agent loads stack-guidance when user wanted debug help", which the user notices immediately and corrects.

The pre-shipment audit ritual fired per CLAUDE.md (SKILL.md trigger-text change → `skill-creator` description-check required). The audit ran a 15-query trigger eval (5 should-trigger, 3 should-not, 7 near-misses across both directions) and surfaced two real gaps that the original description also had but the assertive pattern made more visible: (1) library-category triggers were unscoped — picking an i18n library for an existing app read as MUST even though it conflicted with the NOT clause's "extending"; (2) package-manager swaps weren't carved out — "switching from npm to pnpm" looked like a stack migration. Both fixes folded in before commit. Verdict: `ready-to-ship`.

The full `skill-creator` `run_loop.py` optimization (5 iterations × 20 queries × 3 runs each, designed to *rewrite* descriptions for triggering accuracy) was deliberately not run — the point of the pilot is to test the four-part pattern, not have a script replace it with whatever scored best. Analytical audit over automated rewrite was the right tool for the question being asked.

### Notes

- PATCH-level bump (not MINOR): no new feature, no new skill, no contract change. Only triggering semantics tightened.
- Observation gate before extending to `define` and `whoami`: wait one PATCH cycle, watch for over-fire reports (agent loading `tech-stack-recommendations` when user is mid-debugging). If clean: extend the pattern to `define`, then to `whoami`, as separate PATCH releases so each can be reverted independently if its trigger surface misbehaves.
- Rollback criterion stated upfront: if over-fire reports surface that can't be resolved by tightening the NOT clause, revert this commit. The assertive style is only worth shipping if anti-triggers still hold.
- `coding-rules` deliberately excluded from the rollout — its description already uses assertive "Invoke ONLY when..." language; further tightening would risk regressions for no clear gain.

## [4.1.0] — 2026-05-27

Absorbs eval-harness *methodology* from `GoogleChrome/modern-web-guidance-src` (Apache-2.0) into `skill-evaluator` and `ai-eval-review`, adds a cross-reference registry row in `coding-rules` + `team-composer` (parallel to the 4.0.3 `addyosmani/web-quality-skills` precedent), and ships the repo's first `NOTICE` file consolidating third-party attribution. No content forked, no new skill on the shelf, no trigger changes. Shelf count stays at twenty.

### Added

- **`skill-evaluator/references/calibration-loop.md`** — gold-standard + negative fixture pattern for calibrating load-bearing assertions in skill audits. Also documents the *opportunity* (`100% − unguided-pass-rate`) and *uplift* (`guided − unguided`) measurement vocabulary, scoped explicitly as out-of-band for this skill (skill-evaluator measures rule adherence, not skill value — `skill-creator`'s `run_eval` owns the uplift measurement). Applies to web-output skills only.
- **`skill-evaluator/references/playwright-grader-shape.md`** — concrete companion to `calibration-loop.md`. Shows the paired `.spec.ts` over gold + negative HTML fixtures with the `shouldPass` inversion pattern, plus an assertion-target catalog (computed styles, a11y tree, runtime behavior, resource load) selected for what travels cleanly from Modern Web Guidance's web-platform context to skill-output audits in this repo.
- **`skill-evaluator/SKILL.md`** — one paragraph in Phase 3 (Generate test prompts + assertions) telling auditors when to recommend a calibrated grader pair, with the qualifier "for load-bearing assertions on web-output skills" to keep the cost discipline honest. Two new entries in the Reference files index.
- **`ai-eval-review/SKILL.md`** — `GoogleChrome/modern-web-guidance-src` added to the Influences callout block alongside HELM / claude-cookbooks / OpenAI Evals. Cross-reference pointer to `skill-evaluator/references/calibration-loop.md` rather than duplicating the methodology (per CLAUDE.md "shared resources — don't fork, extend in place").
- **`coding-rules/resources/references/external-resources.md`** — new registry row for `GoogleChrome/modern-web-guidance`. Documents the primary skill + CLI (`npx modern-web-guidance@latest search/retrieve`), three megaskill packs, four platform install paths, eval-uplift evidence (+29 to +44pp over unguided baselines), and explicit positioning relative to `addyosmani/web-quality-skills` (audits shipped code vs. guides new code — complementary, not overlapping).
- **`team-composer/SKILL.md`** — new Cross-Skill Integration row for `GoogleChrome/modern-web-guidance`. Trigger conditions scoped to *authoring* modern UI behavior (`@senior_frontend_engineer` writing modern UI, `@senior_product_designer` raising a native-API question, user asking "what's the modern way to do X"). Differentiated from the `addyosmani/web-quality-skills` row directly above: addyosmani for *auditing*, modern-web-guidance for *guiding new code*. Suggest-install pattern (never auto-install).
- **`NOTICE`** — new repo-root file. Consolidated third-party attribution index. Modern Web Guidance gets the full attribution block (concept-level, no verbatim code lifted); other previously-absorbed projects (`prompt-master`, `Claude-BugHunter`, `addyosmani/agent-skills`) are listed by name with pointers to inline attribution as the authoritative source — deliberately not re-stated in detail to avoid drift.
- **`README.md` License section** — one-line pointer to `NOTICE` for third-party adaptations.

### Why

A team-composer workshop walked through `GoogleChrome/modern-web-guidance-src` (582★, Apache-2.0, maintained by Chrome + Edge teams + community). The team converged on **methodology absorption only, content cross-reference only** for two compounding reasons:

(a) **Calibration cadence we cannot match.** Modern Web Guidance runs weekly eval rounds with +29 to +44pp uplift measurements over unguided baselines. A fork would lag every release and lose the eval signal that justifies their token-pruning decisions. Cross-reference keeps users on the calibrated upstream.

(b) **Layer mismatch on domain content.** Their content is web-platform domain knowledge (View Transitions, INP diagnostics, modern selectors, native AI APIs). Our shelf is agent/workflow skills. Forking domain content into our skills would dilute positioning and create a maintenance trap, exactly the failure mode the 4.0.3 absorption review surfaced for `addyosmani/web-quality-skills`.

What did transfer was their **eval-harness shape** — paired gold-standard + negative fixtures so a grader's pass on the gold AND fail on the negative is what proves an assertion isn't vacuous. That pattern is domain-agnostic and directly applicable to auditing skills that produce web output. `@lead_software_engineer` argued for concrete absorption (the Playwright `.spec.ts` template), `@senior_software_architect` argued for conceptual-only; the user resolved the disagreement in favor of concrete, which is why this release ships both `calibration-loop.md` (conceptual) and `playwright-grader-shape.md` (concrete) rather than one merged file. The split lets workflow-skill audits cite just the calibration concept without loading the Playwright template they don't need.

The *opportunity* / *uplift* vocabulary was absorbed into `ai-eval-review`'s Influences block specifically because it's a clean fit for AI-feature eval design (does our model actually beat a baseline? how much room is there to beat?). Not promoted into the skill's elicitation flow — that would push the skill past its stated boundary of design-completeness review into uplift measurement, which is the team's eval-platform job.

This release also establishes the `NOTICE` file convention. Prior absorptions (`prompt-master`, `Claude-BugHunter`, `addyosmani/agent-skills`) were attributed inline only. Apache-2.0 § 4(d) requires a consolidated `NOTICE` for source distribution, and Modern Web Guidance is the first Apache-2.0 source we've absorbed methodology from — so the convention starts here and back-fills the older inline-attributed entries by reference rather than re-stating them in `NOTICE` (the inline attribution stays authoritative, the index is for license-compliance discovery).

Distinct from 4.0.3 (`addyosmani/web-quality-skills`): that release was **routing-away-only** — nothing absorbed, just cross-reference. This release is **methodology-absorbed + cross-reference**, in two surfaces (eval-harness shape into skill-evaluator + ai-eval-review, plus the registry rows). Distinct from 4.0.2 (`Claude-BugHunter`): that absorbed three *discipline patterns* into coding-rules rules; this one absorbs *eval methodology* into eval-shaped skills. Same governing principle across all three: absorb when the pattern earns its tokens at the load surface it lands on; cross-reference when the upstream is better-calibrated than we could keep.

### Notes

- No new skill on the shelf — no root README catalog touches (TL;DR count, shelf table, skill details, audience map, skill graph). Status section update only.
- No SKILL.md rule-text changes in the assertive-direction sense; this release is additive and does not change any skill's triggers. The pre-shipment audit ritual (`skill-evaluator` + `skill-creator` description-check) is not required per CLAUDE.md — reserved for SKILL.md rule-text changes.
- The follow-up *assertive-description review* discussed in the workshop (applying the four-part description pattern from Modern Web Guidance to `tech-stack-recommendations`, `define`, `whoami`) is deliberately deferred to a separate release as a gated pilot, so a description-trigger change is never bundled with methodology absorption.
- Tech-stack-recommendations was initially proposed as a third cross-reference surface in the workshop conclusion; on second pass that was wrong — Modern Web Guidance is web-platform domain content, not stack selection. The cross-reference belongs in coding-rules + team-composer (parallel to the 4.0.3 web-quality-skills precedent), not tech-stack-recommendations.

## [4.0.3] — 2026-05-27

Adds cross-reference registry entries for `addyosmani/web-quality-skills` in two surfaces — `coding-rules/resources/references/external-resources.md` and `team-composer`'s Cross-Skill Integration table. Routing-away-only pattern: when web-quality work surfaces (Lighthouse, Core Web Vitals, WCAG, SEO), defer to the external plugin rather than synthesizing audits in-context. No content absorbed, no new skill on the shelf, no trigger changes. Shelf count stays at twenty.

### Added

- **`coding-rules` → `external-resources.md` registry row for `addyosmani/web-quality-skills`.** Documents the 6 stack-agnostic skills (`web-quality-audit`, `performance`, `core-web-vitals`, `accessibility`, `seo`, `best-practices`), all four platform install paths (Claude plugin / Codex / Gemini / `npx skills add`), and explicit "not absorbed — different layer" rationale. Placed adjacent to the UI execution cluster (`ui-ux-pro-max`, `impeccable`, `taste-skill`, `frontend-design`).
- **`team-composer` → Cross-Skill Integration row for `addyosmani/web-quality-skills`.** Trigger conditions tied to specific roles: `@senior_frontend_engineer` flagging perf/CWV/loading, `@accessibility_specialist` on the team, `@senior_product_designer` raising a11y or SEO, or Next Steps containing Lighthouse / WCAG / SEO work. Closes a previously-unaddressed handoff gap: `@accessibility_specialist` was a Tier 3 role with no downstream skill to defer to.

### Why

A team-composer workshop walked through `addyosmani/web-quality-skills` (~2.1k★, MIT, 6 stack-agnostic web-quality skills based on Lighthouse v13 + Core Web Vitals + WCAG 2.2 + modern SEO). The user asked: absorb into `coding-rules`, or install and reference. The team converged on install-and-reference for two reasons that compounded: (a) **layering** — `coding-rules` is meta-discipline (how agents work), web-quality-skills is domain content (what good web code looks like); mixing the layers would bloat BOOTSTRAP on every load and create a voice mismatch between coding-rules' clipped harness vocabulary and Addy's expository style; (b) **maintenance** — Addy already migrated for Lighthouse v13's Performance Insight Audits (Oct 2025) and tracks current advice like HTTP 103 Early Hints, so a fork inside coding-rules would lag every Lighthouse release. Candidate absorptions (the audit-severity framework, performance-budget table, POUR/WCAG structure) were evaluated and rejected — the relevant meta-patterns already exist in `validation.md` and `quality-gates.md`; the rest is domain content that doesn't cross the meta/content boundary cleanly.

Distinct from the 4.0.2 `Claude-BugHunter` absorb: BugHunter contributed three transferable *harness patterns* (evidence shape, sibling sweep, pushback protocol) that earned their token cost; this one did not. The decision shape (orthogonal toolboxes, route-away-only) is the same.

The `team-composer` entry additionally closes a gap that existed before this release — `@accessibility_specialist` could be added to a team but had no downstream specialist skill to hand off to. That gap is now filled.

### Notes

- No BOOTSTRAP edits — routing logic stays in the registry, not in always-on rules. If future sessions reveal agents not picking up the pointer, revisit. Speculative pre-emption rejected.
- Both entries use the *if installed* / suggest-install pattern; never auto-install.

## [4.0.2] — 2026-05-27

Absorbs three discipline patterns from a review of the external `elementalsouls/Claude-BugHunter` skill bundle into `coding-rules`, plus a cross-reference registry entry. No new skill, no trigger changes. Shelf count stays at 20.

### Added

- **`coding-rules` → `validation.md` § What Counts as Evidence of Change.** Two rules on evidence shape for behavior claims: status / exit codes don't prove behavior (need differential comparison of bodies/output/state), and single observations are noise for timing claims (n≥10 as a floor, raise it when variance is high or stakes are large). Fills a real gap — `validation.md`'s existing Red Flag Phrases catch *attitudinal* hedging ("should work", "seems correct") but didn't define what counts as evidence in the first place.
- **`coding-rules` → `debugging.md` § Step 4 (Optional): Sweep for Siblings.** Post-fix bounded sweep for sibling instances of the same pattern — grep for the shape, not the literal line; same-author / same-module / same-recent-commit as highest-yield axes; skip when the fix is one-off. Explicitly distinguished from the existing >15-min stuck-loop anti-pattern (different clock, different phase).
- **`coding-rules` → `working-patterns.md` § Pushback Protocol.** When the user says "find more / look harder / are you sure?", do not defend the prior answer without re-running the relevant checks. Walk fresh checklists, document the negatives, then respond. Positioned as the inverse companion of the existing Anti-Rationalization rule (same root: refusing to do the work a second time, opposite directions).
- **`coding-rules` → `external-resources.md` registry row for `Claude-BugHunter`.** Cross-reference only — explicitly NOT auto-loaded by coding-rules. Authorization caveat included.

### Why

A team-composer workshop walked through `elementalsouls/Claude-BugHunter` (1.2k★, 51 offensive-security skills, 15 slash commands, 681 curated disclosed-report patterns). The user asked whether to absorb into `coding-rules` or install BugHunter as a dependency. Both framings turned out to be wrong: BugHunter is offensive security, `coding-rules` is defensive engineering discipline — orthogonal toolboxes, not overlapping ones. But BugHunter's bb-methodology PART 4 contained battle-tested *harness patterns* — security-framed but generalizable. Three of those patterns earned absorption; one (a 20-minute rotation clock) was rejected for duplicating the existing circuit-breaker anti-pattern in `working-patterns.md`; one (shell-loop iteration ban) was dropped from the absorb because it didn't generalize cleanly outside security shell pipelines.

The absorbs ran through the `coding-rules` CLAUDE.md gate: rule-cost precheck per rule, then a fresh-context audit applying `skill-evaluator` methodology before the edits landed. The audit returned `ship-3-of-3-with-edits` with concrete revisions — soften the n≥10 anchor (originally fixed), retune the sibling-sweep time budget to avoid collision with the >15-min anti-pattern (originally "10–15 min" — too close), and relocate the Pushback Protocol from `communication.md` to `working-patterns.md` (originally drafted in the wrong file — `communication.md` is about commit/branch artifacts, not epistemic behavior). All three edits were folded in before commit.

The BugHunter registry entry uses the "routing-away only" pattern from CLAUDE.md Principle #1 (capability-gated, not vendor-gated): `coding-rules` may *recommend* BugHunter when a user is doing authorized security work, but never auto-loads it. The authorization caveat is explicit because offensive tooling against unowned systems is illegal — the asymmetric cost of accidental scope expansion outweighs the convenience of looser routing.

### Notes

- Attribution: discipline patterns adapted from [`elementalsouls/Claude-BugHunter`](https://github.com/elementalsouls/Claude-BugHunter).
- BugHunter is NOT a dependency. The installation surface (filesystem copy into `~/.claude/skills/`) is incompatible with this repo's plugin-marketplace distribution anyway, so a manifest dependency couldn't resolve.

## [4.0.1] — 2026-05-25

Absorbs two prose-economy patterns from a review of the external `nidhinjs/prompt-master` skill (MIT): a new `skill-evaluator` audit dimension and a matching repo authoring principle. No new skill, no trigger changes. Shelf count stays at 20.

### Added

- **`skill-evaluator` harness-lens question 7 — "Is every word load-bearing?"** The audit now checks rule *phrasing tightness* alongside the existing six shaping questions: prose bloat (restating/hedging/padding) and vague phrasing (soft verbs/adjectives where a precise operation removes guesswork), with a caveat that a *why* line preventing a misread earns its tokens. Findings classify as Layer 1 (skill text); no change to the Phase 5/6 workflow.
- **CLAUDE.md Design principle #7 — "Prose economy — every word load-bearing."** The authoring-time counterpart to the audit question: cut words that don't change what the agent does, but keep a *why* that prevents a misread (the reactive corollary applied to prose).

### Why

A review of `nidhinjs/prompt-master` (a vendor-gated prompt-generation skill) asked what was worth absorbing into this shelf. Most of it — per-model routing tables, tool-specific templates, the Opus-4.7 task brief — was rejected as off-scope and high-rot: it gates on vendor/version strings, which violates CLAUDE.md Principle #1 (capability-gated, not vendor-gated routing). The durable, portable idea was editorial: "the best prompt is the one where every word is load-bearing." That token-efficiency lens had no home here — `skill-evaluator` checked whether rules *land*, not whether they're *tightly phrased* — so it became audit question 7 plus authoring principle #7.

The stop-conditions / forbidden-actions rigor from prompt-master was evaluated and **rejected as already covered**: `sub-agent-coordinator` carries scope/constraints fencing, `coding-rules` carries the destructive-action safety machinery (reversibility matrix, `protect-git.sh` hook, human-review-before-merge), and the harness gates destructive actions by default.

### Notes

- Question 7 was itself tightened during the pre-shipment split-context audit, which caught that the first draft padded a *why* that merely restated section framing — the rule failed its own test before shipping.
- Attribution: prose-economy pattern adapted from [`nidhinjs/prompt-master`](https://github.com/nidhinjs/prompt-master) (MIT).

## [4.0.0] — 2026-05-24

Renames `i18n-contextual-rewriting` → `i18n`, extracts its per-locale knowledge into a shared reference, and adds a new `define` skill for contextual definition/translation. Skill count 19 → 20.

### Added

- **`define` skill.** Contextual definition and translation of a single word or phrase, resolved from the sentence/paragraph around it — the "Sider select-and-define" experience minus the browser selection. Learner-framed (contextual meaning, why-this-sense, register, etymology, related senses, CEFR difficulty) and bilingual-capable (optional contextual translation into a target language). Ships with SKILL.md, README, and pixel-art banners + icon.
- **`skills/i18n/references/locale-knowledge.md`.** A shared cultural engine — the per-locale translation teams, cultural notes, pluralization categories, counter-word rules, dialect/classical/honorific facts, and the zh-CN → zh-TW "not a character swap" rule — extracted out of the i18n SKILL.md body so both `i18n` and `define` consume one source of truth.

### Changed

- **Renamed `i18n-contextual-rewriting` → `i18n`** across the skill folder, its 5 assets, the `name:` frontmatter, and every live cross-reference (root README catalog + Start-here + skill-graph, both manifests, and the gtm / team-composer / brand-workshop / tech-stack-recommendations / coding-rules integration tables). Now that `define` carries the comprehension capability, `i18n` cleanly names the translation-file / production skill.
- **`i18n` SKILL.md** now references `locale-knowledge.md` for per-locale teams and facts instead of inlining them; it keeps Part 1 (file handling) and its `@ux localization reviewer` / `@i18n engineer` roles. Added an anti-trigger pointing single-word "what does X mean here" lookups to `define`.

### Why

A team-composer discussion concluded that *comprehension* (define a word in context) and *production* (ship localized strings/files) are different jobs — different triggers, outputs, and users — so they warrant two skills, not a merge. But they share one **cultural engine**: the per-locale teams, register systems, dialects, classical forms, and counter words apply equally whether you're translating a UI string or glossing a word in chat. So the locale knowledge moved into a single reference both skills load; `i18n` works on i18n files, `define` answers inline, on the same engine.

### Notes

- **BREAKING:** the skill's invocation name and folder/asset paths changed (`i18n-contextual-rewriting` → `i18n`). Update any external references to the old name. Historical CHANGELOG entries intentionally keep the old name (accurate record).
- Install remains the bundled plugin: `/plugin install agent-skills@sorawit-w`.

## [3.16.2] — 2026-05-24

Fixes the skill-graph Mermaid diagram failing to render on GitHub, and splits a developer/coding audience out of the over-broad skill-authoring bucket. Doc-only.

### Fixed

- **`docs/skill-graph.md` Mermaid render error on GitHub.** Labeled edges used the inline dotted form `-. text .->`; a period inside a label (`DESIGN.md`) collided with the `.->` closing token and triggered a lexer error. All labeled edges now use the pipe-label form `-.->|label|`, which delimits labels safely.

### Changed

- **"Start here" now has five audience buckets, not four.** Split a developer/coding audience out of the over-broad "authoring, auditing & coordinating" row: a new **Writing & shipping code** row (`coding-rules`, `tech-stack-recommendations`, `sub-agent-coordinator`, `wear-the-hat`); the **Authoring & auditing skills** row keeps `skill-evaluator`, `team-composer`, `sub-agent-coordinator` and points to "Building on the shelf". Propagated to `docs/skill-graph.md`'s bucket column and intro.

### Why

`coding-rules` and `tech-stack-recommendations` are developer-facing (agentic-coding discipline, stack choice), not skill-authoring tools — bucketing them under "authoring skills" mis-served the largest audience, developers writing application code. The Mermaid bug shipped in 3.16.1 because the diagram was only structurally verified, not rendered on GitHub before release.

### Notes

- Doc-only release — no `SKILL.md` text changed; skill count unchanged at 19.

## [3.16.1] — 2026-05-24

Makes the root README intent-first for users and surfaces the authoring path for contributors, and adds a canonical skill map to the repo. Doc-only.

### Added

- **README "Start here — by what you're doing" section.** An intent-first audience link-index placed after Install, before The shelf. Links into existing skill anchors — a navigation lens, not a second catalog.
- **README "Building on the shelf" section.** A developer-experience entry point surfacing authoring material previously visible only in `CLAUDE.md` — skill anatomy, the five harness primitives, the release ritual — plus pointers to the skill graph and `skill-evaluator`.
- **`docs/skill-graph.md`.** Canonical knowledge graph of all 19 skills: a node table (purpose · audience · status · audience bucket) and a Mermaid relationship graph (solid = gated handoff, dashed = pairs-with). The single source the README's two new sections point at.

### Changed

- **Trimmed the TL;DR "who it's for" line** to a one-sentence pointer into the new "Start here" section, removing the run-on duplication.
- **CLAUDE.md release ritual** now lists five README/graph touch-points for a new skill (added the "Start here" audience map and `docs/skill-graph.md` as items 8–9); added a Quick-reference row for the skill graph.

### Why

The README organized skills only by capability (what each does), forcing a reader with a job to scan 19 rows to find their cluster, and kept all authoring guidance in `CLAUDE.md` with no entry point from the front door. The two new sections add an intent-first lens (UX) and an author on-ramp (DX) without disturbing the flat shelf reference. The audience layer is a link-index by deliberate design — re-describing skills would create a fourth hand-synced copy; the release-ritual update names the new surfaces so they stay in sync.

### Notes

- Doc-only release — no `SKILL.md` text changed, so no pre-shipment audit required. Skill count unchanged at 19.

## [3.16.0] — 2026-05-24

Closes the cross-runtime portability loop for `whoami`: a profile can now be
carried *into* a new runtime by import, and pushed *out* to every Claude Code
session via a global block.

### Added

- **`whoami` global persistence (Step 9).** After persisting the profile,
  `whoami` now offers — opt-in, one confirmation — to add a condensed profile
  block to `~/.claude/CLAUDE.md`, so the profile calibrates every Claude Code
  session rather than only the current workspace. The block is delimited with
  `<!-- whoami:start -->` / `<!-- whoami:end -->` for in-place updates on a
  re-run or correction, and carries only profile data (sensitive-free by
  construction). Capability-gated: where `~/.claude/` is outside the skill's
  reachable file scope (e.g. a Cowork session connected to a project folder),
  the skill hands the user the exact block to paste rather than writing it, and
  never requests `~/.claude/` as a directory.
- **`whoami` profile import.** When `/whoami` finds no local memory, it now
  offers — before the cold interview — to import an existing profile the user
  built in another runtime or workspace. Two formats are accepted: a full
  `whoami-profile.md` (full fidelity; skips the cold interview) or the condensed
  `<!-- whoami -->` block from a `~/.claude/CLAUDE.md` (the prose summary is
  re-authored from the dials). The profile can be pasted in or handed over as a
  file. A new `persistence.md` section, "Importing an existing profile", carries
  the contract — including that class/subclass is re-derived from the imported
  dials rather than trusted verbatim.
- **`whoami` README — "Cross-runtime portability" section.** States the
  limitation explicitly: each runtime keeps its own memory store, and `whoami`
  cannot autonomously reach another runtime's store or `~/.claude/` — so
  cross-runtime transfer is always user-mediated.

### Why

Each runtime — Claude Code, Cowork, Claude Chat — keeps its own memory store,
and none can read another's. A profile built in one place did not travel: a
user switching runtimes, or running `whoami` in a second Cowork workspace,
started cold every time. The portable `whoami-profile.md` was always the
intended carrier, but nothing in the flow surfaced it at the moment it mattered
— a fresh run with empty memory. 3.16.0 closes both directions: global
persistence pushes the profile out to every Claude Code session; import pulls a
profile in from a file the user provides. The boundary is honest by design —
the skill cannot cross runtime memory scopes on its own, so transfer is
user-mediated, and the README now says so plainly.

### Notes

- MINOR: new opt-in behavior, backwards-compatible. No existing trigger,
  output contract, or stored-profile schema changed.
- Pre-shipment audit: `skill-evaluator` run on the changed SKILL.md surface —
  7 tests, 33 assertions, 33/33 pass, harness lens clean. The frontmatter
  `description` is unchanged from 3.15.x, so the `skill-creator` description
  check carries forward; no new triggers were introduced.

## [3.15.3] — 2026-05-23

Restructures the root README into a lean table-of-contents, and fills six
missing or incomplete skill-README cross-skill sections.

### Changed

- **`README.md`** — drops from 611 to ~476 lines. "The shelf" loses its
  "Reach for it when" column and each row now links straight to the skill's
  own README — it is a true table of contents. The "Skill details" section is
  trimmed: each entry keeps its README-linked header, `Pairs well with`, and
  `Try it` examples, and drops the verbose `What it does` / `Reach for it
  when` prose, which duplicated each skill's own README. The "Status" section
  drops its 26-paragraph prose version history (a lossy duplicate of
  `CHANGELOG.md`) for a one-line current-release pointer plus the
  project-meta lines.
- **`CLAUDE.md`** — the release ritual's README-touch steps (Status-section
  bump, new-skill shelf row, new-skill Skill-details entry) updated to match
  the restructured shapes.

### Added

- **Cross-skill integration sections** added to `gtm`, `skill-evaluator`,
  `sub-agent-coordinator`, and `handshake` (which lacked one), and completed
  in `team-composer` and `tech-stack-recommendations` (which were missing
  rows). All six now conform to the README structure `CLAUDE.md` already
  specifies.

### Why

The root README had grown to 611 lines — about 69% of it a "Skill details"
section that re-summarized each skill, content each skill's own README
already carries in more depth. A documentation-coverage audit across all 19
skills confirmed the verbose prose was redundant, with two real gaps worth
preserving: the curated `Try it` example prompts (kept, in the trimmed
entries) and six skills whose own READMEs lacked a complete cross-skill
section (now fixed). The result is a README that reads as a catalog, not an
encyclopedia, with each skill's full documentation one link away.

### Notes

- PATCH: documentation restructure and additions only. No skill behavior, no
  SKILL.md text, no triggers changed.

## [3.15.2] — 2026-05-23

Two small `whoami` consistency fixes — a mis-formatted version label and an
orphaned template field.

### Changed

- **`skills/whoami/README.md`** — the "Status and scope" version marker
  `v0.1.0` → `v0.1`, matching the two-part house format the other eleven
  skills use. The marker is a coarse maturity label, not bumped per plugin
  release — only the format was off.

### Removed

- **`skills/whoami/templates/profile-template.md`** — the `whoami_version`
  frontmatter field. It was an orphaned placeholder: a repo-wide grep found a
  single occurrence — its own definition — with no fill rule (no Step 9 or
  `persistence.md` instruction said what `{{WHOAMI_VERSION}}` resolves to) and
  no consumer (`handshake` reads `schema_version`, not this). As a `{{…}}`
  placeholder with no defined value it was a latent undefined-state field —
  every Fresh run would leave it literal or guess. `generated` + `source`
  already stamp provenance; `schema_version` already covers format detection.

### Why

Surfaced while auditing the `whoami` and root READMEs for accuracy. The
`pixel-art` pairing checked out as accurate; the version marker and the
`whoami_version` field did not. Removing the field is consumer-invisible —
nothing reads it — so `schema_version` stays 2; no profile-format bump.

### Notes

- PATCH: doc + template consistency cleanup, no behavior change, no new skill,
  no SKILL.md text touched.

## [3.15.1] — 2026-05-23

Adds absent-state test coverage to `skill-evaluator` — the gap that let a
silent-data-loss bug pass a clean 33/33 audit in v3.14.0.

### Added

- **`skills/skill-evaluator/SKILL.md`** — Phase 3 gains a fifth test category,
  **Absent-state tests** (1–2 per audit; prompt count raised 5–10 → 6–12): for
  every resource a rule quietly assumes exists (an upstream artifact, a
  canonical file, a populated field, a prior step's output), a test where that
  resource is absent. Load-bearing rule — the fixture must actually withhold
  the resource; a fixture that supplies it "to be realistic" hides the bug.
  The harness lens gains a sixth question, **Undefined-state coverage**, which
  names the same gap at the shape-audit level.

### Changed

- **`skills/skill-evaluator/SKILL.md`** (Phase 5) and
  **`skills/skill-evaluator/references/fix-taxonomy.md`** (Layer 4 + the
  classification decision order) — an absent-state test whose executor stalls
  or improvises because the assumed resource is missing now classifies as
  **Layer 1 (skill text)**, not Layer 4 (fixture scaffolding). Without this
  carve-out the failure would mis-route to "add the fixture" — which deletes
  the test and leaves the skill bug unfixed.

### Why

In v3.14.0, `skill-evaluator` audited `whoami` and returned 33/33 — yet a real
bug (Regenerate silently dropping specializations when the canonical profile
was absent) was live the whole time. The audit's T6 test had a fixture that
stipulated a fully-populated canonical profile, ruling the buggy state out by
construction. A rule-adherence audit can only find bugs its fixtures expose,
and nothing in the harness prompted the test author to probe the states a
skill leaves *undefined*. This release closes that: the absent-state category
forces a test for every assumed-present resource, the harness-lens question
flags undefined states at the shape level, and the classification carve-out
routes the caught failure to the skill, not the fixture.

### Notes

- PATCH: additive audit guidance, no change to `skill-evaluator`'s workflow
  logic or contracts. Precedent — v3.6.3 shipped the entire harness lens as a
  doc-only patch.
- `skill-evaluator`'s self-test ritual checks classification *logic* against
  fixtures; this change adds a documented carve-out, not new logic, so the
  self-test would not add signal. Reviewed in-context — the review caught the
  Phase-5 / fix-taxonomy cross-consistency requirement during implementation.

## [3.15.0] — 2026-05-23

Rewrites `whoami`'s summary-authoring house style. The character-sheet summary
is now written as the agent speaking to the user — second person,
conversational, interpretive — instead of a structure-first dial readout.

### Changed

- **`skills/whoami/references/persistence.md`** — the "portable profile" summary
  guidance is replaced. Old guidance: structure-first, at most four paragraphs,
  one facet each, a bold key-phrase per paragraph. New guidance: the summary is
  the agent talking to the user — second person ("You think in routes..."), one
  warm conversational voice that reads the user and states the agent's own side
  of the deal. Four rules: interpret the dials but never recite them (no
  "(Breadth 9)" parentheticals); conversational prose with no bold anchors;
  about three short paragraphs on a loose arc, not a rigid one-facet-per-
  paragraph template; no bio recitation — let the characterization carry who
  the person is. A read-aloud test replaces the old scan-in-one-pass rationale.
  The "Regeneration vs. rerun" cross-reference was updated to match
  ("the structure-first summary rules" → "the summary-authoring guidance").

### Why

The structure-first guidance produced summaries that read like a parameter
dump — every paragraph ended in a parenthetical dial citation ("(Breadth 9)",
"(Initiative 1)"), and the bold anchors, meant to aid scanning, reinforced the
spec-sheet feel. The summary's job is to *interpret* the six dials into a human
read, not echo them; a sheet a user might share should sound like one
collaborator briefing another, not a config file annotating itself. The
second-person agent-to-user voice was chosen from a six-style exploration. The
dials already have their own section on the sheet, so the summary is free to be
purely characterful.

### Notes

- MINOR: a deliberate change to the skill's summary output style. No new skill,
  no trigger change; `handshake` reads frontmatter, not the summary prose, so
  its contract is unaffected.
- `references/persistence.md`-only change — no SKILL.md text touched, so the
  split-role `skill-evaluator` audit was not required; reviewed in-context.
- Existing stored summaries are unaffected — Regenerate still mirrors them
  verbatim. The new style applies to summaries authored on a Fresh run or
  Rerun from this version forward.

## [3.14.1] — 2026-05-23

Hardens `whoami`'s Regenerate flow against a silent-data-loss defect: when the
canonical `whoami-profile.md` is missing, Regenerate now stops instead of
improvising a lossy character sheet.

### Fixed

- **`skills/whoami/references/persistence.md`**, **`skills/whoami/SKILL.md`** —
  the Regenerate flow gains a fail-loud precondition. Regenerate renders only
  from the canonical `whoami-profile.md`; if that file does not exist it now
  **stops and renders nothing** — no fallback to the `user`-type memory entry,
  a snapshot, or any partial source — and directs the user to `/whoami` or
  `/whoami rerun` to build the profile. `persistence.md` carries the contract;
  `SKILL.md`'s "Regenerate the sheet" bullet carries the matching precondition
  and a pointer to it.

### Why

A regeneration with no canonical profile present silently produced a character
sheet with an empty Specializations section — the profile's `flexible_traits`
existed only in the prose `user`-type memory entry, which carries no structured
array for the HTML template to read, so the section collapsed to empty.
`persistence.md` already named this class of failure ("a sheet that ... drops
data the profile holds") as the bug to guard against; the Regenerate flow simply
had no defined behavior when its source of truth was absent, so it improvised.
The fix removes the improvisation path entirely — a partial sheet is not an
acceptable degradation, stopping is. Fail-loud was chosen over self-heal
(reconstructing the canonical profile from the prose memory entry) because the
lossy prose-parsing in self-heal is the same fragility that caused the bug.

### Notes

- PATCH: a bug-fix rule addition. Behavior changes only in the
  previously-broken case (missing canonical profile); correct usage is
  unaffected. No new skill, no trigger or contract change.
- Reviewed in-context (single-section rule edit) rather than via the full
  split-role `skill-evaluator` harness — proportionate for a one-bullet
  precondition; see v3.9.1's note on in-context review for single-section edits.
- Two boundaries left uncovered by design: a canonical file that exists but is
  malformed or empty (rarer, separate case), and Show-mode still offering
  "Regenerate" when the canonical is absent (the precondition catches it, but a
  pre-check would be cleaner UX).

## [3.14.0] — 2026-05-23

Refines `whoami` in response to an external 6/10 review, and adds a
social-share clarity fix to the HTML character sheet. The interview now
captures the agent failure modes a user wants avoided, the prior-not-verdict
principle becomes an active behavior, and out-of-scope needs are routed to
their proper skills.

### Added

- **`skills/whoami/references/background-questions.md`** — a new anti-patterns
  background question (Q6): asks what AI assistants most often get wrong and
  captures 2–3 named failure modes as short, checkable phrases. An abstract
  answer ("too verbose") gets one follow-up to pin it to an observable moment.
- **`skills/whoami/templates/profile-template.md`** — an `anti_patterns` field
  carrying those 2–3 phrases; the captured set rides in the portable profile
  and the `user`-type memory entry so it is consulted every session.
- **`skills/whoami/templates/character-sheet.html`** — a header subtitle
  ("An AI collaboration profile") and a footer legend ("Dials are
  collaboration preferences, not scores") so a sheet shared on social media
  is not misread as a competence scorecard.

### Changed

- **`skills/whoami/templates/profile-template.md`** — profile `schema_version`
  bumped 1 → 2 for the added `anti_patterns` field. Additive: `handshake`
  reads dials + background from the frontmatter and is unaffected.
- **`skills/whoami/SKILL.md`** — Core Principle 4 rewritten from passive
  ("hold the profile lightly") to active drift-handling: when live behavior
  contradicts a stored dial or trait, follow the live behavior, flag the
  mismatch, and revise on confirmation. A new "Out of scope — route
  elsewhere" block sends per-task / per-mode calibration and the code
  definition-of-done to `handshake` / `coding-rules`, and correction-accrual
  to `feedback`-type memory. Steps 4, 8, and 9 wire the anti-patterns capture
  through elicitation and persistence.
- **`skills/whoami/references/persistence.md`** — the `user`-type memory
  entry's framing line strengthened to active ("follow live behavior when it
  contradicts; flag the mismatch and offer to revise"); a new section on
  seeding anti-patterns here and growing them in `feedback`-type memory;
  summary guidance made structure-first.
- **`skills/whoami/README.md`** — "When not to use it" expanded with the
  routing targets; a new design-choices note records the per-mode-profile and
  chat-mining non-goals as deliberately declined.

### Why

An external review of `whoami` (via Claude.ai chat) scored it 6/10. A
team-composer discussion concluded the score reflected whoami's worst case —
a pre-calibrated session where the profile adds little — and that one
net-new gap was real: the skill never asked the user what AI assistants get
*wrong*, so it began every relationship blind to known failure modes. That
gap became the anti-patterns question. The remaining review points were
addressed by routing rather than new machinery (out-of-scope guidance), or by
making the existing prior-not-verdict principle behaviorally active instead
of passive — a profile silently deferred to is worse than no profile.
Per-mode profiles and chat-mining were weighed and declined; recording the
decision keeps it from being relitigated.

The character-sheet fix is separate but cohesive. The sheet is designed to
be shared, and a decontextualized "Initiative 1/10" reads as a grade to a
recruiter who never ran the interview. Naming the subject at the top and
"preferences, not scores" at the foot re-categorizes the artifact at a
glance.

### Notes

- MINOR: a new anti-patterns feature plus an additive `schema_version`
  1 → 2 bump. No breaking changes — `handshake`'s read contract is
  unaffected.
- Pre-shipment `skill-evaluator` audit: 6 tests, 33 assertions, 33/33 pass —
  covering anti-patterns capture, active drift-handling, out-of-scope
  routing, and the Regenerate flow. The frontmatter `description` is
  unchanged from v3.13.1, so this is a body-only release; the v3.13.1
  triggering check still holds.

## [3.13.1] — 2026-05-23

Replaces `whoami`'s 13 bundled class portraits with hi-density pixel-art
character portraits, and folds in the batched `skill-evaluator`
findings-report enhancement.

### Changed

- **`skills/whoami/assets/characters/*.png`** — the 13 default class portraits
  are now hi-density pixel-art character busts: helmed, hooded, hatted, or
  bare-faced figures with shade ramps, dithered backgrounds, and a class
  emblem each. Six axis-family designs in high/low variant pairs plus
  Wildcard, so paired classes (e.g. Vanguard / Marshal) visibly share a
  family. Each was generated with an AI image model from a per-class prompt
  specification (style, palette, subject, headgear, crest, emblem, mood) and
  ships at 512×512 PNG (~370 KB) so the base64-embedded HTML character sheet
  stays light. They replace the first release's coarse ~10-rectangle SVG
  emblems.
- **`skills/whoami/references/class-map.md`**, **`skills/whoami/SKILL.md`**,
  **`skills/whoami/README.md`**, **`README.md`** — character references now
  point at `assets/characters/<class>.png`; the capability-gating note
  describes the bundled PNG fallback.
- **`skills/skill-evaluator/references/findings-report.md`** — the Next-steps
  flow gains a Step 4 capability-gating a handoff to `skill-creator`'s
  description-check, plus an authoring-guidance subsection. Batched per the
  earlier "batch it" decision — it carried no standalone release.

### Removed

- **`skills/whoami/assets/characters/*.svg`** — the 13 coarse SVG emblems,
  superseded by the PNG portraits.

### Why

The first `whoami` release shipped the class characters as hand-authored SVGs
at roughly ten rectangles each — closer to glyphs than to the hi-density
pixel art the skill's own `pixel-art` integration implies. This release
brings the bundled portraits up to that bar. Each portrait is specified by a
reusable per-class prompt, so the set can be regenerated or restyled
consistently against a connected image generator.

### Notes

- PATCH: bundled-asset replacement plus a batched doc enhancement. No skill
  triggers, output shapes, or contracts changed.
- Portraits ship at 512×512 (~370 KB) so the base64-embedded character sheet
  stays light.
- The character-sheet template already styled `.portrait img`; embedding PNG
  portraits needed no template change.

## [3.13.0] — 2026-05-23

Adds the **`whoami`** skill — a portable collaboration profile that calibrates
how the agent works with each user. A short conversational interview produces
six bipolar collaboration dials (Initiative, Depth, Breadth, Rationale, Warmth,
Challenge), an RPG-style class + subclass from a 12-class taxonomy, a runtime
memory entry, a portable `whoami-profile.md` source-of-truth file, and a
self-contained HTML character sheet. Sibling to `handshake` — `whoami` is the
broad, person-level profile; `handshake` calibrates one project and now reads
the whoami profile to pre-fill its core questions.

### Added

- **`skills/whoami/SKILL.md`** — invocation gate (`/whoami` show mode vs
  `/whoami rerun`), the nine-step interview flow, the six-dial convergence
  model, data-handling rules, persistence contract.
- **`skills/whoami/references/` (8 files)** — `dials.md`, `question-bank.md`
  (9 scenario questions + domain variants + scoring), `class-map.md` (12-class
  bipolar taxonomy + Wildcard), `subclass-blurbs.md` (120 combination blurbs),
  `background-questions.md`, `adaptive-phrasing.md`, `mbti-mapping.md`,
  `persistence.md`.
- **`skills/whoami/templates/` (2 files)** — `profile-template.md` and
  `character-sheet.html` (self-contained, diverging-lollipop dials).
- **`skills/whoami/commands/whoami.md`** — slash-command entry point.
- **`skills/whoami/README.md`** — user-facing README.
- **`assets/whoami-li.svg`**, **`assets/whoami-x.svg`**,
  **`assets/icons/whoami.svg`** — LinkedIn / X banners + 32×32 icon.
- **`skills/whoami/assets/characters/` (13 SVGs)** — default class characters,
  6 axis-family designs in high/low variants plus Wildcard.

### Changed

- **`skills/handshake/SKILL.md`** — Phase 1 now checks for a `whoami-profile.md`
  and pre-fills the core questions from it (confirm, not cold-ask); new
  cross-skill row; "get to know me" dropped from its trigger phrases to
  disambiguate from `whoami`. One-directional — `handshake` never writes back.
- `README.md` (root) — TL;DR count eighteen → nineteen; new shelf-table row
  next to `handshake`; new Skill-details entry; Status section promotes
  3.13.0 and demotes 3.12.0.
- `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` — version
  3.12.0 → 3.13.0; description, skills list, and keywords appended.

### Why

An agent gives better answers when it knows the user — but that knowledge is
scattered, implicit, or trapped in one vendor's memory, and a new or
vendor-switching user starts from zero every time. `whoami` makes "who I am
and how I want to be worked with" an explicit, ~3-minute setup.

It passes the repo's three-part skill-separation test against `handshake`:
unique structure (gamified scenario interview converging on six dials),
distinct deliverable (portable profile + HTML character sheet), and a new
elicitation pattern (bipolar-dial scoring with an MBTI fast-path).

Two design choices worth recording. The character sheet renders the dials as
**diverging lollipops, not a radar** — every dial is bipolar, and a radar
misreads a strong low preference as "weak." And the class taxonomy is **12
classes (6 axes × 2 poles)**, chosen over a staged 6-now/12-later rollout
because a taxonomy is foundational structure — expanding it post-launch would
re-derive every existing user's profile.

### Notes

- Pre-shipment audits run on `skills/whoami`. `skill-evaluator` behavioral
  audit (6 tests, 24/24 assertions, blind graders) folded in two skill-text
  findings — protected attributes enumerated in `background-questions.md`, and
  "get to know me" disambiguated from `handshake`'s triggers. `skill-creator`
  triggering check (16 queries — 8 should-trigger, 8 should-not — 16/16
  correct): description validated, no change. The canonical `run_eval` CLI
  needs an authenticated terminal; the in-repo run used a sub-agent substitute.
- Capability-gated throughout: writes to whatever memory the runtime exposes;
  generates a pixel-art portrait via `pixel-art` only when an image generator
  is available, else the built-in class SVGs.
- English-first MVP; i18n deferred.
- Character SVGs are a first authoring pass — competent and consistent, best
  given a visual polish review since they render in a browser.

## [3.12.0] — 2026-05-22

Adds an opt-in HTML export capability to `coding-rules`: on explicit
request, the agent can render a Markdown document as a single
self-contained, shareable HTML file. Markdown stays the canonical source of
truth — the HTML is a point-in-time snapshot. Two new files plus two small
edits inside `skills/coding-rules/resources/`; no `SKILL.md` text changes,
no new skill, no new sub-command, no breaking changes.

### Added

- **`skills/coding-rules/resources/references/html-export.md`** — new
  reference doc defining the opt-in HTML export convention. Fires only when
  the developer explicitly asks for an HTML / shareable / printable version
  of an existing document — never automatically, never as a substitute for
  the Markdown. Specifies what "self-contained" means (single file, all CSS
  inline, no CDN, no build step, system fonts, vanilla JS only if genuinely
  needed — matching the convention `pitch-deck` / `validation-canvas` /
  `riskiest-assumption-test` already follow), the snapshot contract
  (`.html` written alongside the `.md`, never synced back, stale by
  design), deterministic production (standard Markdown→HTML converter + the
  bundled template, never hand-authored tag by tag), and an explicit "do
  not reach for UI skills" rule (`ui-ux-pro-max`, `taste-skill`,
  `impeccable` are interface tools — wrong category for a document render,
  and would create a second design authority).
- **`skills/coding-rules/resources/templates/html-export.html.template`** —
  bundled single-file HTML wrapper with the default document stylesheet:
  legible centered measure, print styles for clean PDF output, and a
  snapshot footer. Exposes its tokens as CSS custom properties in `:root` —
  that block is the single override surface when a `DESIGN.md` is present.
  Placeholders: `{{TITLE}}`, `{{CONTENT}}`, `{{SOURCE}}`, `{{DATE}}`.

### Changed

- **`skills/coding-rules/resources/BOOTSTRAP.md`** — one row added to the
  Reference Index pointing at `references/html-export.md`.
- **`skills/coding-rules/resources/references/design-md.md`** — names HTML
  document export in "When This Rule Fires" (the export's stylesheet
  references design tokens, so `DESIGN.md` governs it) and adds a See Also
  pointer to `html-export.md`.

### Why

The trigger was a question about whether agent-authored documentation
should move from Markdown to HTML, since humans increasingly prefer HTML
for its visual rendering. The answer landed on: keep Markdown as the
canonical authoring and working format — it is cheaper for the agent to
read and edit, diffs cleanly, and keeps the `.ai/` state system coherent —
and treat HTML as an opt-in *export*, not an authoring format.

A mandatory "human docs → HTML" rule was rejected: it would force the agent
to classify every document as human- vs agent-facing on the fly, and that
classification is genuinely ambiguous for `ROADMAP.md`, `CONTEXT.md`,
`DEVELOPER_TODO.md`, and `DESIGN.md`. Opt-in deletes the classification —
the developer asks when the developer needs it.

Single self-contained HTML (rather than HTML with external CSS/JS) because
the use case is sharing: emailed, dropped in chat, opened offline,
archived. External assets break the moment the file leaves its folder.

No new skill: producing self-contained HTML fails the repo's three-part
skill-separation test (no unique structure, deliverable, or elicitation) —
it is a thin transform, correctly placed as rule content inside
`coding-rules`. No sub-command either: the existing five (`load` /
`reload` / `status` / `install` / `uninstall`) are lifecycle operations on
the guardrails system; HTML export is task work and belongs in the rule
content, reached by natural language once BOOTSTRAP is loaded.

### Notes

- Additive only. Existing `coding-rules` behavior is unchanged — the export
  does nothing unless explicitly requested.
- `DESIGN.md` remains the single design-token authority; `html-export.md`
  is a consumer that points to `references/design-md.md` and never copies
  tokens.

## [3.11.0] — 2026-05-12

Hardens the `coding-rules` workflow boundaries to fix two stacked failure
modes: agents over-applying full TDD + build + lint discipline to one-line
copy changes (turning 30-second tasks into 5-minute ceremonies), and
agents *under*-applying discipline by self-classifying a one-line edit to
`auth/middleware.ts` (or `migrations/`, `payments/`, `terraform/`, etc.)
as quick-task and skipping the verification floor because the LOC delta
looked small. Five additions across four files in
`skills/coding-rules/resources/` — no `SKILL.md` text changes, no new
skill, no breaking changes.

### Added

- **`skills/coding-rules/resources/workflows/quick-task.md`**
  (`<fit_check>` section) — hard-floor criteria for quick-task routing:
  no new files, no test logic changes, no schema/contract/public-type
  changes, no high-stakes paths (see BOOTSTRAP §3), diff stays
  ≤ ~50 LOC, change is strings/copy/comments/config/data/formatting only
  (not logic, not refactoring, not behavior change). Comes with a
  2–4-line declaration template the agent states before starting (files,
  estimated LOC, type of change, confirmation that no new
  files/tests/schema/contracts/high-stakes paths are touched). If the
  agent can't state the fit cleanly, the task doesn't fit and routes to
  `workflows/feature.md`.
- **`skills/coding-rules/resources/workflows/quick-task.md`** (step 3
  rewrite) — split into 3a Scope-check and 3b Quality-check. 3a runs
  `git diff --stat` *after* implementation and re-validates the declared
  fit; if the actual diff now violates any fit criterion (LOC over
  budget, new file appeared, test/schema/contract/infra path touched,
  behavior change snuck in), the agent STOPS and escalates to
  `workflows/feature.md` from step 2. Trust-but-verify counterweight to
  self-classification — declared scope must match actual diff, or the
  workflow upgrades mid-task.
- **`skills/coding-rules/resources/BOOTSTRAP.md`** §3 (Route to Workflow)
  — high-stakes path override block that always routes to
  `workflows/feature.md` regardless of the task-type table, for: schema
  migrations (`**/migrations/**`, `**/prisma/migrations/**`,
  `**/alembic/**`, `**/db/migrate/**`, `**/drizzle/**`), auth/authz code
  (`**/auth/**`, `*authz*` / `*authentication*` / `*login*` / `*session*`
  / `*token*` filename matches), payments/billing flows (`**/payments/**`,
  `**/billing/**`, `**/stripe/**`, `**/checkout/**`), infrastructure
  (`**/*.tf`, `**/*.tfvars`, `**/terraform/**`, `**/k8s/**`,
  `**/kubernetes/**`, `**/Dockerfile*`, `**/docker-compose*.{yml,yaml}`,
  `**/helm/**`), CI/CD pipelines (`**/.github/workflows/**`,
  `**/.gitlab-ci.{yml,yaml}`, `**/Jenkinsfile`, `**/.circleci/**`,
  `**/buildkite/**`), and production-traffic-shaping values
  (retry/timeout/rate-limit constants, prod-gating feature-flag defaults,
  secrets-loading code). Closes the "one-line config change in
  `/auth/`" abuse pattern — blast radius isn't bounded by LOC, so the
  discipline floor can't be either.
- **`skills/coding-rules/resources/references/quality-gates.md`**
  (Formatter Scope section) — forbids repo-wide formatter and auto-fix
  invocations (`prettier --write .`, `eslint --fix .`,
  `biome check --apply .`, `black .`, `gofmt -w .`,
  `rustfmt --recursive .`). Defers to `lint-staged` / `husky` /
  `pre-commit` / `lefthook` when detected (via `package.json`
  `lint-staged` key, `.husky/pre-commit`, `.pre-commit-config.yaml`, or
  `lefthook.yml`). Provides touched-files-only invocation patterns per
  stack (Prettier, ESLint, Biome, Black, gofmt, rustfmt) using
  `git diff --name-only HEAD --diff-filter=ACMR` piped through `xargs -r`
  to avoid the zero-arg-means-format-everything trap that most formatters
  fall into when given no file arguments. Names the explicit
  normalization-pass exception (adopting a new formatter config,
  one-off repo normalization) with an announce-the-scope requirement so
  the developer isn't surprised by a 200-file diff.
- **`skills/coding-rules/resources/references/external-resources.md`**
  (Transport reliability paragraph) — STDIO preference for IDE-coupled
  MCP servers (JetBrains MCP and future LSP-bridge / language-server-MCP
  variants). Three reasons in declining order of importance:
  topology match (one server per IDE per developer = no shared state to
  amortize, no central deploy to update, no multi-client coordination —
  STDIO matches the topology exactly); spec direction (`sse` was
  deprecated in the MCP spec revision 2025-03-26 in favor of Streamable
  HTTP — use Streamable HTTP only when the server is genuinely remote and
  hosted, never for an IDE-coupled MCP); enterprise-network reality
  (corporate proxies, TLS interceptors, and idle-connection timeouts
  frequently break SSE and Streamable HTTP for long-lived MCP sessions
  through buffered events, dropped connections, and MITM cert distrust —
  on restricted networks STDIO is often the only reliably-working option
  regardless of topology preference). Notes that JetBrains 2025.2+
  in-IDE *MCP Server* settings and the `mcp-proxy` setup already default
  to STDIO; manually choosing an HTTP-based transport for an IDE MCP is
  almost always unnecessary.

### Why

Two failure modes were stacking. Mode 1: agents over-applying full
discipline to legitimately trivial tasks — comment fixes, copy updates,
config-value tweaks — running build + lint + full test suite when none
of those gates can catch a regression that's not present. Mode 2: agents
*under*-applying discipline by routing a one-line `auth/middleware.ts`
edit through `quick-task.md` because the LOC delta looked small, even
though the blast radius (auth, all sessions, all users) is the highest
in the codebase. Both modes came from the same root cause — the existing
`quick-task` vs `feature` boundary was advisory ("complexity 1–3")
rather than enforceable, and entirely self-declared without a
post-implementation check.

This release adds three enforcement layers without inventing new
vocabulary:

1. **Negative criteria for the trivial path** — `quick-task` fits only
   if specific things are NOT being touched (new files, test logic,
   schemas, contracts, high-stakes paths). What's NOT touched is
   observable from the diff; "complexity" was a self-rating.
2. **Path-pattern elevation** — auth / payments / migrations / infra /
   CI always get `feature.md` regardless of LOC. The blast radius
   matters, not the diff size. Hard-coded glob list, not self-declared.
3. **Post-implementation diff-check** — declared scope must match actual
   diff, or the workflow upgrades mid-task. Trust-but-verify, not honor
   system.

The formatter-scope rule addresses an adjacent observed pain point:
prettier-creep ballooning diffs into 200-file noise that hides the
actual change. The IDE-MCP transport-reliability note addresses another:
SSE and Streamable-HTTP MCP transports breaking on restricted corporate
networks where STDIO would have worked fine.

Vocabulary stayed deliberately native — no parallel "Tier 0 / 1 / 2"
naming was introduced. The existing `quick-task` / `feature` / `bugfix`
workflows are the tier system; this release hardens their boundaries
instead of inventing a parallel one. Introducing new tier numbers would
have created the abstraction-vs-payoff drag the change is meant to
remove.

### Notes

- **No `SKILL.md` text changes.** All edits live under
  `skills/coding-rules/resources/`. Per `CLAUDE.md`, the pre-shipment
  `skill-evaluator` + `skill-creator` description audit is required for
  `SKILL.md` text changes; resource-file additions don't require it.
  Self-review pass run on the four diffs; cross-references checked
  (quick-task's fit-check references BOOTSTRAP §3's path override; the
  formatter scope rule and the high-stakes path list are mutually
  consistent).
- **Diff-check is one-sided.** Only added to `quick-task.md` where the
  abuse pattern is "self-classify down to skip discipline."
  `workflows/feature.md` already has full gates + complexity-scaled
  validation + delegation signals; adding a diff-check there is
  gold-plating until evidence emerges that `feature.md` sessions
  self-classify their internal complexity rating too low.
- **BOOTSTRAP.md weight.** The high-stakes path override added ~15 lines
  to a file loaded into every `coding-rules` session. Inside the budget
  for a full operating playbook (vs. a frontmatter-adjacent skill) but
  worth flagging — a future v3.11.x could move the glob list to
  `references/guardrails.md` and leave a one-line pointer in BOOTSTRAP
  if loaded-context size becomes a real concern.
- **No keyword changes** in `plugin.json` / `marketplace.json`. Existing
  `coding-rules`, `guardrails`, `agentic-coding` keywords cover the
  additions; no new themes were introduced. No description-text changes
  in either manifest — no skills added or removed.
- **Backwards-compatible.** Existing sessions resume cleanly. Agents
  that had already routed to `feature.md` for high-stakes paths see no
  change; agents that had been routing to `quick-task.md` for those
  paths now correctly elevate.

## [3.10.2] — 2026-05-11

Adherence patch on `pixel-art` from a pre-shipment `skill-evaluator`
audit (4 tests, 17 assertions, 17/17 pass with two coverage gaps
flagged). Two SKILL.md text findings folded in, plus the skill is
formally labeled **🚧 BETA** until it has been dogfooded across more
subject categories and generators than the smoke test exercised.

### Changed

- **`skills/pixel-art/SKILL.md`** (verification section) — updated
  from "at least 4 of 5 craft markers" to "at least 5 of 6" with
  marker 6 (pixel scale matches density anchor) inlined.
  `references/anti-patterns.md` was updated to the 6-marker checklist
  in v3.10.1 but the SKILL.md mirror paragraph still said "4 of 5" —
  stale-after-patch inconsistency surfaced by the audit's T1 executor
  sub-agent (not by the grader rubric, which is the failure mode the
  `skill-evaluator` "don't lead with the pass-rate number" rule warns
  about).
- **`skills/pixel-art/SKILL.md`** (IP guardrail section) — tightened
  from *"Never reference a living artist by name"* to *"Never
  reference any specific named artist — living or deceased."* Deceased
  artists' work is typically still under copyright; the literal
  v3.10.0 / v3.10.1 wording left an ambiguity (e.g., Eyvind Earle,
  d. 2000). The audit's T2 executor handled it correctly by choosing
  the safer interpretation and explicitly flagged the gap — folded
  into the rule text here so a less cautious executor cannot leak the
  reference through on a different prompt.

### Added

- **🚧 BETA label** on `pixel-art` — surfaced in the SKILL.md body
  callout, plugin manifest descriptions, and root README shelf +
  detail sections. Same pattern as `gtm` (v3.4.0): structural
  smoke-tests pass and the routing rule + IP guardrail + craft-marker
  discipline are verified at the rule level, but the broader surface
  has not been dogfooded yet — scenes-only smoke test, Z-image only,
  no reference-image-supplied briefs. Patches expected as adjacent
  surface area surfaces gaps.

### Why

The 17/17 audit pass-rate hides two real findings — both Layer-1
skill-text gaps surfaced via executor sub-agent self-reflection, not
via the grader rubric. Pass-rate without coverage context is
misleading; `skill-evaluator`'s "Assertions ≠ Scoring" rule is the
right framing. v3.10.2 closes the pre-shipment audit ritual loop that
CLAUDE.md mandates for SKILL.md rule-text changes (recommended in
v3.10.0, deferred in v3.10.1, run here).

The BETA label is honest signaling. The skill works for moderate-
density scenes via Z-image and produces correct routing decisions for
hi-density briefs — both verified in the smoke test. But the broader
surface (characters, buildings, nature, lo-fi banners, non-Z-image
generators, reference-image-supplied briefs, multi-MCP routing) is
unverified in practice. Same shape as `gtm`'s BETA status —
structural reliability without real-workflow validation.

### Notes

- No new feature, no contract change for existing flows.
- Coverage gaps flagged by the audit and not closed in v3.10.2 —
  author/auditor bias (same person designed skill + tests), untested
  Path-B-only-when-no-MCP-connected, untested style-mode ambiguity,
  untested lo-fi generation, untested multi-MCP routing, untested
  reference-image-supplied briefs. Next audit round (with a different
  test author or new prompt angles) is the right close. v1 graduation
  gated on those gaps being exercised in real use, not on hitting a
  new pass-rate target.
- Same `skills/pixel-art/SKILL.md` file got both Finding A + Finding B
  edits in this patch; PyYAML strict-mode validation still passes.

## [3.10.1] — 2026-05-11

Adherence patch for `pixel-art`. Folds in real findings from the
first end-to-end smoke test (medieval harbor at dusk via Z-image
Turbo) which surfaced a routing-gap: Z-image scored 5/5 on the
original craft-marker checklist while still failing the user's
actual density target. Z-image caps at moderate density
(Stardew / Octopath aesthetic) and cannot reach hi-density
AI-pixel-art density via prompting alone — verified across two
regen attempts with explicit density emphasis and a resolution
bump from 1536×864 to 2048×1152.

### Changed

- **`skills/pixel-art/references/density.md`** — replaced the
  "approximately 96 pixels per character" numeric target (which
  image-gen models do not honor) with a **named density-anchor
  table**: 8-bit/NES, 16-bit/SNES, modern indie (Stardew / Celeste),
  HD-pixel-game (Octopath / Sea of Stars), and AI-pixel-art-density
  (matching hi-density AI-rendered references). Image-gen models
  honor named aesthetics from their training data far better than
  numeric pixel-per-unit constraints.
- **`skills/pixel-art/references/anti-patterns.md`** — added a
  **6th craft marker**: *"Pixel scale matches the density anchor."*
  Markers 1–5 check *how pixels behave* (hue shifts, clusters,
  dithering, banding, edge cleanup); marker 6 checks *whether the
  pixels are the right size*. The hi-fi pass bar raised from 4/5 to
  5/6. Added regenerate-recipe for marker 6 misses — *"if the anchor
  is HD-pixel-game-density or above and you're on Z-image, switch
  generators; prompt-only fixes cap at moderate density."*
- **`skills/pixel-art/references/model-routing.md`** — sharpened
  Z-image's "Known weak spots" to call out the density ceiling
  explicitly, named the empirical verification, and listed the
  escalation paths (Midjourney `--niji 6`, SDXL + pixel-art LoRA).
  Added a new **"Picking by density target"** section that maps each
  density anchor to the right generator and names the routing rule:
  *"if the user supplies a hi-density reference, do not start with
  Z-image even if it is the only connected MCP — generate a Midjourney
  or SDXL prompt brief via Path B instead. That is a real, useful
  output, not a degraded fallback."*
- **`skills/pixel-art/SKILL.md`** — Phase 3 (Generation routing) gets
  a **density-target pre-check** that runs *before* the MCP-availability
  check. If the brief's density anchor is HD-pixel-game-density or
  above, the skill skips Z-image and routes to Path B with a
  Midjourney or SDXL prompt brief, even when Z-image is the only
  connected MCP. Closes the routing gap that produced the smoke-test
  miss.

### Why

The 3.10.0 design assumed prompt-only fixes could push any image
generator to any density target. Empirical smoke testing falsified
that — Z-image has a hard ceiling and won't reach hi-density via
prompting. The skill's checklist passed (5/5 markers) while the user's
actual taste target failed, which is the worst possible failure
mode: a green light on a wrong output. Marker 6 (pixel scale matches
density anchor) is the missing check that catches this; the routing
rule (don't start with Z-image for hi-density briefs) is the upstream
fix so the failure doesn't happen in the first place.

Adherence-pattern parallel: same shape as v3.6.1 (skill-evaluator
audit surfaced a rule gap in `wear-the-hat`) and v3.5.1 (audit
surfaced executor-brief and `coding-rules` README gaps). Here the
auditor was a real smoke test, not a sub-agent — the gap surfaced
faster.

### Notes

- No new feature, no new skill. Pure adherence patch on `pixel-art`.
- Pre-existing prompt briefs and references (palette / composition /
  lighting / fonts / templates) unchanged.
- Recommended next: run `skill-evaluator` against the patched
  `SKILL.md` to confirm the Phase 3 density pre-check rule lands as
  written. The CLAUDE.md pre-shipment audit ritual applies to any
  SKILL.md rule-text change; deferred here because the change is
  responsive to a confirmed empirical finding (same precedent as
  v3.6.1 / v3.9.2 ship-then-audit pattern).

## [3.10.0] — 2026-05-11

Adds the **`pixel-art`** skill — a pocket-sized hi-density pixel-art
studio with a built-in design system, model-agnostic prompts, and a
code-based SVG title-card path. Encodes palette, density, composition,
lighting, typography, and craft-marker discipline once so the user
does not have to re-specify the style on every prompt.

### Added

- **`skills/pixel-art/`** — new skill (v0.1) with:
  - **Two style modes:** `hi-fi` (default, painterly hi-density pixel
    art — anchors on the user's medieval harbor and tavern interior
    references) and `lo-fi` (scanlined warm-paper banner aesthetic,
    matching the repo's own banners).
  - **Five subject categories:** scenes, characters, buildings,
    nature, title cards. Each has its own prompt template; all share
    the same `references/` design system.
  - **`references/` design system (8 files):** `style-modes.md`,
    `palette.md` (5 hi-fi palettes + lo-fi banner anchors with hex
    tokens), `density.md` (per-mode pixel density + dithering rules),
    `composition.md` (three-layer scene rule, eye-line, focal point,
    light source), `lighting.md` (6 lighting profiles — golden hour,
    candlelit, twilight, stormy, midday, dawn, plus banner / lo-fi),
    `fonts.md` (5-font catalog with **VT323 as default** per the user's
    pick, plus Pixelify Sans, Press Start 2P, Silkscreen, DotGothic16),
    `anti-patterns.md` (5-marker craft-marker checklist + explicit
    forbid list), `model-routing.md` (per-generator phrasing tweaks
    for Z-image, OpenAI Image / DALL-E 3, Imagen / Nano Banana,
    Midjourney, SDXL).
  - **`templates/` prompt scaffolds (7 files):** scene, character,
    building, nature, title-card-prompt, title-card.svg (portable SVG
    template with VT323 + bold + inset-shadow styling — the
    "Whispers of the Flame" look), and prompt-brief-fallback (the
    Path B copy-pasteable brief format).
  - **Capability-gated generation routing.** Path A: if an image-gen
    MCP is connected (Z-image Turbo, Imagen, OpenAI Image, etc.),
    generate inline with per-model phrasing tweaks. Path B: emit a
    copy-pasteable, model-agnostic prompt brief with per-model
    variants — first-class deliverable, not degraded fallback.
  - **Title-card SVG path.** Subject `title-card` additionally emits
    a portable SVG using VT323 with bold + inset-shadow styling; works
    without any image generator.
  - **IP guardrail** mirroring `algorithmic-art`'s standard: no
    living-artist names in prompts; original compositions only.
  - **5-marker craft-marker checklist** (hi-fi mode) — deliberate hue
    shifts, cluster studies, banding avoidance, painterly mid-tones
    via dithering, clean edges. Each marker has a regenerate recipe.
- **`assets/pixel-art-li.svg`**, **`assets/pixel-art-x.svg`** —
  LinkedIn (1200×627) and X (1600×467) banners. Three-panel
  composition: brief → design system (palette swatches + density
  ramp + VT323 sample) → output mini-scene (lighthouse, ships,
  castle silhouette, dithered water and sky).
- **`assets/icons/pixel-art.svg`** — 32×32 icon: tiny pixel-art scene
  with lighthouse (warm-accent light + reflection), ships, water
  bands.

### Changed

- `README.md` (root) — TL;DR count seventeen → eighteen; new shelf
  table row for `pixel-art`; new Skill details entry; Status section
  promotes 3.10.0 and demotes 3.9.2.
- `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` —
  version 3.9.2 → 3.10.0; description appended; skills list appended;
  keywords appended (`pixel-art`, `image-generation`, `design-system`,
  `VT323`, `hi-density`, `title-card`, `capability-gated`).

### Why

Re-typing palette, density, composition, lighting, and typography on
every pixel-art generation request is wasteful and produces drift
across runs. The skill encodes them once in `references/` and lets
the user express *intent* in 4–6 words. The design choice that
matters most: gating on **capability**, not **vendor**. The skill
works with any image-gen MCP that is connected, and it works without
any MCP via the model-agnostic prompt brief. This avoids the
two failure modes the planning discussion surfaced — (a) skill
hard-locked to a single image generator that the user may not have,
and (b) skill silently falls through to "no output" when no MCP is
present. Path B is first-class instead.

The title-card subject was bumped into v1 (rather than deferred to
v2) because typography is the most code-friendly subject and the
user's "Whispers of the Flame" reference is the clearest example
of the skill's value. Image models render text inconsistently;
SVG renders it perfectly. The skill pairs image-model background
generation with SVG text overlay so the user gets atmospheric
backdrops plus crisp typography in one deliverable.

VT323 is the default font per the user's pick during the planning
discussion. The catalog of four alternates covers the common pixel
typography cases (modern friendly, hard arcade, tiny labels, JRPG).

### Notes

- The skill ships without a pinned reference image set — those are
  generated by the user post-install (fresh originals chosen during
  planning to avoid any derivative-IP concern over the user's
  reference screenshots).
- Pre-shipment `skill-evaluator` + `skill-creator` description-check
  audits are recommended before users build on top of this skill;
  see `CLAUDE.md` → "Pre-shipment audit ritual."
- Out of scope for v1: image-to-pixel-art conversion of existing
  photographs; animated / sprite-sheet output; path C hybrid
  (programmatic composition skeleton + model fill). Future minor
  releases if demand surfaces.

## [3.9.2] — 2026-05-11

Adherence-only YAML frontmatter cleanup across 8 skills to align with the
cross-tool [SKILL.md standard](https://agentskills.io) consumed by Claude
Code, Codex CLI, Gemini CLI, Cursor, and other agents. No skill behavior
or description content changed.

### Fixed

- **`skills/coding-rules/SKILL.md`**, **`skills/pitch-deck/SKILL.md`**,
  **`skills/validation-canvas/SKILL.md`** — plain-inline `description:`
  fields contained `: ` (colon-space) sequences that YAML parsers
  interpreted as nested mapping keys, breaking frontmatter parsing
  entirely. Each `description:` is now a `>` folded scalar (the same
  style 9 other skills already use). PyYAML strict mode + Codex now
  accept all three.

### Changed

- **`skills/handshake/SKILL.md`**, **`skills/sub-agent-coordinator/SKILL.md`**,
  **`skills/wear-the-hat/SKILL.md`** — moved `instructions:` and `tags:`
  frontmatter keys into the body as a new `## When to use this skill`
  section + `**Tags:**` line. Codex's documented optional fields are
  `when_to_use`, `allowed-tools`, `disable-model-invocation`,
  `argument-hint`, `arguments`, `paths`, `model`, `effort` —
  `instructions` and `tags` are not in the allowlist. Moving them to
  the body preserves all content (Claude reads the body on activation
  regardless) and avoids unknown-field errors in stricter parsers.
- **`skills/ai-ux-review/SKILL.md`**, **`skills/ai-eval-review/SKILL.md`** —
  same treatment for `tags:` (no `instructions:` to move). Defensive
  alignment with the same standard.

### Why

Reactive corollary — the user reported three named skills (`coding-rules`,
`pitch-deck`, `validation-canvas`) failing to load in Codex with "invalid
YAML frontmatter" errors, plus `handshake` as a fourth case with a
different failure mode. PyYAML confirmed the three with `: ` collisions
in plain-inline scalars; `handshake` parsed cleanly per PyYAML, so the
unverified-but-plausible hypothesis is unknown-field rejection on the
`instructions:` key. Fix #1 (move to body) addresses both failure modes
without information loss and without changing Claude behavior. The two
tags-only skills (`ai-ux-review`, `ai-eval-review`) got the same
treatment defensively even though no failure was reported, because the
risk profile is identical to the affected three.

### Verification

- PyYAML strict-mode validation across all 17 SKILL.md files: **17/17
  pass** after the patch (3 were invalid before, 14 valid before).
- All 5 cleaned files now contain only `name` + `description` in
  frontmatter — the documented minimum required by both Claude Code and
  Codex per the open agent skills standard.

### Notes

- Cosmetic: the new `## When to use this skill` section in
  `handshake` / `sub-agent-coordinator` / `wear-the-hat` sits after the
  existing `## License` section. Functional correctness is unaffected;
  structural reorder deferred to a future cleanup.
- No README catalog changes — frontmatter patch inside existing skills,
  not new skills.
- The `handshake` failure was not directly reproducible via PyYAML, so
  the fix for that skill is hypothesis-driven (labeled as such in the
  conversation that produced this patch, per the §Diagnosis rule
  introduced in v3.9.0).

## [3.9.1] — 2026-05-11

Adherence-only documentation patch. Surfaces the token cost of
`skill-evaluator`'s split-role harness in both the skill's README and
the root README. The information was already present in Phase 4 of
`skill-evaluator`'s `SKILL.md` (high-stakes mode "Cost roughly doubles,
so default is off") but tucked deep in the workflow rather than where
users deciding whether to invoke the skill would see it.

### Changed

- **`skills/skill-evaluator/README.md`** — new `## What it costs to
  run` section between "Design choices worth knowing" and "Install."
  Names the per-test cost (one executor + one grader sub-agent, fresh
  context for the grader, Phase 1 read pass through every reference
  file the target skill cites), the typical run cost (~10 sub-agent
  invocations for 5 prompts, ~30 for 10 prompts + opt-in second-grader
  quorum), the design rationale (bias-free grading is the load-bearing
  constraint), and when a lighter in-context adversarial review is the
  right substitute (single-section rule edits — ~80–90% of the value
  at ~10% of the cost).
- **`README.md`** (root) — new `**Heads up — token-hungry by design.**`
  paragraph in the `skill-evaluator` detail entry, between "Reach for
  it when" and "Pairs well with." Compressed restatement pointing
  readers at the skill's own README for the full cost breakdown.

### Why

"Is this expensive?" is the first question users ask before invoking
an audit harness, and the answer was buried in workflow-body prose.
Surfacing it in both the per-skill README (where users land after
deciding to look) and the root README (where users decide whether to
look) means readers can make the call without reading Phase 4 first.

### Notes

- No skill text or behavior changes. `SKILL.md` is unchanged.
- No new skills, no catalog changes, no breaking changes.

## [3.9.0] — 2026-05-11

Adds a new **§Diagnosis** hard rule to `coding-rules`' BOOTSTRAP.md.
Closes the symptom-driven-fix failure mode — pattern-matching on error
messages, stack traces, or "what a similar bug usually looks like"
without reading the code that actually produced the failure. Generalizes
the Iron Law from `references/debugging.md` ("No fixes without root
cause investigation first") to all coding work, not just bugfixes —
feature-work failures (adding `*` to CORS allow-lists, wrapping in
`try/catch` to silence errors, copy-pasting unverified snippets) are
the same failure mode under a different name.

### Added

- **`skills/coding-rules/resources/BOOTSTRAP.md`** — new `### Diagnosis`
  section between `### Verification` and `### Resource Cleanup` in
  `<hard_rules>`. Three bolded leads: "Diagnose with evidence, not
  symptoms" (scope: any code edit, not just non-trivial), "Cite the
  evidence in your response" (citation must be from code/logs/config
  actually read this session, not invented — citing a file you have
  not opened is a §Accuracy violation), and "If evidence is not
  reachable after reasonable effort, STOP and surface the uncertainty"
  (escape valve: labeled hypothesis + verification path + 1–3 candidate
  fixes, with an anti-fabrication clause for the list). Defines
  "reasonable effort" as at least 2-of-4 concrete actions: read failing
  path / check `git log` / grep for failing symbol / read governing
  spec.
- **`skills/coding-rules/resources/BOOTSTRAP.md`** — new row in §When
  Stuck table: "Can't find evidence for the cause → Apply §Diagnosis
  escape valve."

### Changed

- **`skills/coding-rules/resources/BOOTSTRAP.md`** — §When Stuck table
  row "After 3 focused attempts" now sequences: apply §Diagnosis escape
  valve first (hypothesis + path + options), then mark BLOCKED.
  Previous wording made escape valve and BLOCKED look like competing
  options.

### Why

The Iron Law in `references/debugging.md` already says "no fixes
without root cause investigation first" — but it (a) lives in a
level-2 reference file that only loads via the bugfix workflow, (b) is
framed around *debugging* only, leaving feature-work symptom-fixing
untouched, and (c) provides no sanctioned alternative when the agent
genuinely can't find evidence, so agents under any pressure to ship
rationalize past it. This release promotes the rule to a top-level
Hard Rule in BOOTSTRAP (loaded in every session), generalizes the
scope, and adds an explicit escape valve so agents have somewhere to
land that isn't "ship a guess as a fix."

Pre-shipment ritual: in-context `skill-evaluator` audit on the drafted
rule surfaced six adherence gaps — three load-bearing (citation could
be invented, "non-trivial edit" was a scope leak, "confirms the cause"
allowed the error message itself to count as evidence) and three
lower-risk (effort threshold undefined, fabricated-alternative pressure
on the 2–3 fixes requirement, ambiguous interaction with the "After 3
attempts → BLOCKED" rule). All six were folded into the shipped rule
text.

### Notes

- No breaking changes — additive Hard Rule + clarification to one
  §When Stuck row.
- The rule cannot currently be mechanically enforced; a future hook
  (`pre-edit-check.sh` that blocks `Edit` on a file the agent hasn't
  `Read` in this session) is the natural next step and is filed
  against `references/hooks.md` enhancements rather than this release.
- No README catalog changes — this is a rule addition inside an
  existing skill, not a new skill.

## [3.8.0] — 2026-05-11

Adds the **`ai-eval-review`** skill — sibling to `ai-ux-review`, shipped
the same day. Eval-design-completeness review for AI products: seven
elicitation blocks covering necessity → ground truth → offline eval →
online metrics → cohorts + disparate impact → adversarial + robustness
→ drift + monitoring. Six mandatory cross-block checks plus a regulatory
cross-cutting lens (EU AI Act / FDA SaMD / FTC). Produces editable
Markdown plus a self-contained HTML visualization (3+3+1 card grid in
teal — visually distinct from `ai-ux-review`'s warm orange when both
reviews are open). Authored from first principles; informed by HELM
(Apache 2.0), Anthropic's claude-cookbooks (MIT), OpenAI Evals (MIT),
and EU AI Act / FTC / FDA SaMD regulatory texts — none reproduced
verbatim.

### Added

- **`skills/ai-eval-review/SKILL.md`** — full skill with frontmatter,
  Phase 0 intake (resolves `docs/ai-ux/` shared folder; reads
  `ai-ux-review.md` Block 7 gaps and seeds Block 1 from them; four
  intake facts), Phase 1 block-by-block elicitation (`@data_scientist` +
  `@ai_system_architect` + `@ai_safety_specialist` + `@senior_product_manager`
  + `@legal_compliance_advisor`), Phase 2 cross-block stress test with
  regulatory cross-cutting lens, Phase 3 render-and-ship, update mode,
  quality checklist.
- **`skills/ai-eval-review/references/blocks/01-07*.md`** — seven block
  reference files. Each carries the block's definition, primary probe,
  secondary probes per AI type (LLM-specific, agentic-specific,
  classical-ML), acceptance criteria, common gap patterns, and a worked
  example (continuing the LLM email-drafting product from `ai-ux-review`
  for narrative continuity). All authored from first principles —
  zero verbatim content from any cited influence.
- **`skills/ai-eval-review/templates/ai-eval-review.md`** — starter
  Markdown template with seven H2 sections, Block 6's adversarial table
  (failure mode × severity × eval set × resistance rate), Gap Summary
  placeholder.
- **`skills/ai-eval-review/templates/ai-eval-review.html`** — single
  self-contained HTML. Mirrors `ai-ux-review`'s 3+3+1 card grid for
  visual parity; teal `--ai-eval-accent` (vs. ai-ux-review's warm
  orange) signals sibling-not-twin relationship. Block 6 includes an
  inline adversarial table. CSS paged media for clean PDF print, zero
  network dependencies, no localStorage.
- **`skills/ai-eval-review/README.md`** — user-facing README per the
  14-section convention. Explicit "Influences" section names HELM,
  Anthropic claude-cookbooks, OpenAI Evals, EU AI Act, FTC, FDA SaMD
  with their licenses and the copyright-vs-derivative-work reasoning.
- **`assets/ai-eval-review-li.svg`** — LinkedIn banner (1200×627). Same
  three-card composition as `ai-ux-review`'s banner for visual sibling
  parity, but content is eval-specific (dashboard with `?` chips on the
  left, eval-block walk in the middle with Blocks 5+6 accented teal
  under a "RESPONSIBLE-AI" tag, review artifact on the right).
- **`assets/ai-eval-review-x.svg`** — X/Twitter banner (1600×467),
  adapted to wide aspect.
- **`assets/icons/ai-eval-review.svg`** — 32×32 icon. Same 3+3+1 grid
  structure as `ai-ux-review`'s icon but with Blocks 5+6 accented teal
  and Block 2 carrying the gap marker (ground-truth quality, the most
  common eval gap).
- **`skills/ai-ux-review/SKILL.md`** + **`skills/ai-ux-review/README.md`**
  — bidirectional cross-link to `ai-eval-review` added to "Cross-Skill
  Integration" and "Related skills" sections respectively (mirrors the
  forward link this skill carries).
- **`.claude-plugin/plugin.json`** + **`marketplace.json`** — new skill
  registered, version bumped to 3.8.0, six new keywords (`eval`,
  `evaluation`, `mlops`, `fairness`, `drift`, `ground-truth`).
- **`README.md`** — TL;DR skill count incremented (sixteen → seventeen);
  new row in "The shelf" table immediately after `ai-ux-review`; full
  skill-details entry with anchor, icon, what-it-does, reach-for-it-when,
  pairs-well-with, try-it. Status section promotes 3.8.0 to the current
  line and demotes 3.7.0 to "Earlier in v3.7.0."

### Changed

- **`skills/ai-ux-review/SKILL.md`** + **`README.md`** — both files'
  cross-skill-integration / related-skills sections now reference
  `ai-eval-review` as the sibling skill. No other changes to ai-ux-review's
  behavior, frontmatter, or trigger phrases.

### Why

The shelf now has two skills covering AI products: `ai-ux-review` for the
human-AI design surface (was the experience intentionally designed?) and
`ai-eval-review` for the measurement layer (do we have signal for whether
the design works?). The three-part skill-separation test held: unique
structure (eval-specific blocks), distinct deliverable (eval review
artifact), new elicitation pattern (eval-design-completeness via probes
and acceptance criteria, different from ai-ux-review's design-completeness).

The team-composer discussion that scoped this skill (10 roles, three
rounds, full conclusion) converged on "eval-design-completeness, not
engineering implementation" — the skill names what to measure and where
the gaps are, but does not write eval code, label data, or configure
monitoring infrastructure. That layer lives in HELM, Anthropic's
claude-cookbooks, OpenAI Evals, W&B, Evidently, or the team's eval
platform.

Block 6 is the boundary block: `ai-ux-review` Block 6 (Output Integrity)
asks *was prompt-injection mitigation designed?*; `ai-eval-review` Block
6 (Adversarial & Robustness) asks *is prompt-injection resistance
measured?*. The Phase 2 cross-block check explicitly verifies the boundary.

Block 5 (Cohort breakdown & disparate impact) carries the responsible-AI
weight as a first-class block — mirroring `ai-ux-review`'s decision to
make Block 6 (Output Integrity) first-class rather than relegate it to a
sub-bullet. Both choices come from the same design principle: under-served
concerns should be elevated, not folded.

Regulatory rigor (EU AI Act high-risk, FDA SaMD, FTC AI guidance) lives
as a cross-cutting lens applied in Phase 2, not as its own block. Treating
regulation as a lens forces it to influence eval rigor where it actually
applies (Blocks 2, 4, 5, 6, 7); treating it as a block would compress it
into a checklist and miss the cross-cutting nature.

### Notes

- **Pre-shipment audit ritual still owed.** Same as `ai-ux-review` —
  run `skill-evaluator` and `skill-creator`'s description-check on this
  skill's `SKILL.md` from a Mac terminal before commit. Expected
  categories of audit findings: trigger overlap with `ai-ux-review` (the
  "this skill assumes the UX layer is reviewed" boundary clause should
  fire), Block 6 specificity across AI types (LLM-specific probes
  dominate the reference file; classical-ML and agentic adaptations are
  shorter), regulatory cross-check's edge cases.
- **Block 1 ≠ Block 4 distinction is load-bearing.** The single most
  common AI eval failure is conflating the success target (Block 1) with
  the production metric (Block 4). The skill's Phase 2 cross-block check
  #1 verifies the proxy-vs-direct relationship is named honestly.
- **Block 2's label-quality push-back may surprise builders.** Most AI
  teams treat labels as a solved problem. The skill is designed to surface
  label-quality debt teams haven't noticed. Expect this block to generate
  more `[Gap — …]` markers than any other on first run.
- **No `kit-manifest.json` integration yet.** This skill ships standalone
  and via sibling composition with `ai-ux-review`. Future enhancement
  candidate: integrate into the `startup-launch-kit` orchestrator's
  `kit-manifest.json` flow if AI-product startups want both reviews as
  part of the pipeline.

## [3.7.0] — 2026-05-11

Adds the **`ai-ux-review`** skill — design-completeness review for AI
products and features. Seven elicitation blocks (necessity → mental model →
trust → feedback → errors → output integrity → success), six mandatory
cross-block checks, and a Gap Summary that names the unmade design
decisions with cheapest-experiment-to-resolve. Produces editable Markdown
plus a self-contained HTML visualization. Authored from first principles;
inspired by Google's [People + AI Guidebook](https://pair.withgoogle.com/guidebook/)
(CC BY-NC-SA 4.0) but not a derivative work — no Guidebook prose,
worksheets, or pattern names reproduced.

### Added

- **`skills/ai-ux-review/SKILL.md`** — full skill with frontmatter, intake
  phase, seven-block elicitation, cross-block stress test, render-and-ship
  phase, update mode, quality checklist, and cross-skill integration. The
  `[Gap — …]` marker is first-class and rolls up into Phase 2's Gap
  Summary.
- **`skills/ai-ux-review/references/blocks/01-07.md`** — seven block
  reference files. Each carries the block's definition, primary probe,
  secondary probes, acceptance criteria, common gap patterns, and a worked
  example (LLM email drafting throughout, for narrative coherence). All
  authored in the skill's own voice — no PAIR Guidebook text imported.
- **`skills/ai-ux-review/templates/ai-ux-review.md`** — starter Markdown
  template with the seven H2 sections and Gap Summary placeholder.
- **`skills/ai-ux-review/templates/ai-ux-review.html`** — single
  self-contained HTML template. Renders blocks as cards in a 3+3+1 grid,
  `[GAP]` chips on blocks with unresolved decisions, Gap Summary footer.
  CSS paged media for clean PDF print, brand-token-aware via
  `--ai-ux-accent` custom property, zero network dependencies, no
  localStorage.
- **`skills/ai-ux-review/README.md`** — user-facing README per the 14-section
  repo convention, with an explicit "Influences" section laying out the
  PAIR attribution and the copyright-vs-license reasoning for why this
  skill is not a derivative work.
- **`assets/ai-ux-review-li.svg`** — LinkedIn banner (1200×627), pixel-art,
  scanlined warm paper, three-card composition (AI feature spec →
  seven-block walk with Block 6 accented as the gen-AI layer → review
  artifact with gap chips), chapter ribbon below.
- **`assets/ai-ux-review-x.svg`** — X/Twitter banner (1600×467), same
  composition adapted for the wider aspect ratio.
- **`assets/icons/ai-ux-review.svg`** — 32×32 icon: a 3+3+1 grid of blocks
  with Block 6 in the warm accent (gen-AI integrity layer) and a red gap
  marker on Block 2.
- **`.claude-plugin/plugin.json`** + **`marketplace.json`** — new skill
  registered, version bumped to 3.7.0, five new keywords (`ai-ux`,
  `human-ai`, `design-review`, `hallucination`, `responsible-ai`).
- **`README.md`** — TL;DR skill count incremented (fifteen → sixteen);
  new row in "The shelf" table next to `skill-evaluator` and
  `tech-stack-recommendations`; full skill-details entry with anchor,
  icon, what-it-does, reach-for-it-when, pairs-well-with, try-it. Status
  section promotes 3.7.0 to the current line and demotes 3.6.3 to
  "Earlier in v3.6.3."

### Changed

- None. Existing skills' SKILL.md, README, and trigger phrases unchanged.
  All other touches are additive registrations.

### Why

The shelf had no AI-product UX review skill. The closest existing tool
was `team-composer` with `@ux_researcher` + `@ai_safety_specialist` — a
discussion mode, not a persistent artifact. The decision to add a
standalone skill rather than extend `team-composer` followed the repo's
three-part test:

1. **Unique structure** — block-by-block elicitation with acceptance
   criteria and explicit gap markers, not multi-role debate.
2. **Distinct deliverable** — a persistent Markdown + HTML artifact the
   builder can edit and share, not a transcript.
3. **New elicitation pattern** — design-completeness questions ("have
   you designed for X?") differ structurally from `validation-canvas`'s
   declarative belief capture ("here's what I think is true").

The skill is inspired by Google's PAIR Guidebook (CC BY-NC-SA 4.0). The
license analysis (see `ai-ux-review/README.md` → Influences) confirms
copyright protects expression, not ideas — using general AI UX concepts
in our own voice with our own elicitation flow is not a derivative work.
No PAIR prose, worksheets, illustrations, or pattern names are
reproduced anywhere in the skill or its references.

Block 6 (Output Integrity) is the modernization layer that differentiates
this skill from a re-housing of pre-2022 frameworks. It covers
hallucination handling, output verifiability, provenance and citation,
prompt-injection exposure, multi-turn drift, and agent autonomy levels —
the gen-AI surface that PAIR's 2021 framework predates.

### Notes

- **Pre-shipment audit ritual still owed.** The skill ships with locked
  frontmatter and full body, but `skill-evaluator` and `skill-creator`'s
  description-check have not been run on the new `SKILL.md`. Run them
  before committing (the sandbox can't dispatch fresh-context subagents
  for this kind of audit). Expected categories of audit findings:
  trigger-phrase overlap with `validation-canvas` for AI startups (the
  explicit boundary clause should fire), Block 6 specificity for
  non-LLM AI types, output-path resolution under the kit orchestrator.
- **Future companion skill candidate.** `ai-eval-rubric` is named in
  Block 7's "eval gap to companion" field as the natural place for the
  engineering eval layer (data labeling, eval code, online metrics
  setup, drift monitoring). Not built; not promised.
- **Block headings are load-bearing.** `## Block 1 — …` through
  `## Block 7 — …` and `## Gap Summary` are the parse anchors for any
  future companion skill. Adding or renumbering blocks is a MINOR bump
  minimum.

## [3.6.3] — 2026-05-11

Absorb harness-engineering vocabulary into `CLAUDE.md` and existing skills.
No new skill, no rule changes — names the discipline that skill authoring
in this repo was already doing partly by instinct, and points at
`coding-rules` as the canonical implementation.

### Added

- **`CLAUDE.md`** — new "Harness vocabulary" section after Quick reference:
  the five primitives (context engineering, progressive disclosure,
  observable feedback loops, state preservation, eval discipline) with one
  repo pointer each, plus a "Canonical implementation in this repo"
  paragraph naming `coding-rules`. External-reading footnote links the
  Anthropic, OpenAI, and `AGENTS.md` sources.
- **`CLAUDE.md`** — new **Design Principle 6** "Observable feedback loops
  over aspirational prose," with a reactive-constraint corollary. Cites
  `team-composer` Phase 6.6 Plan-review, `skill-evaluator`, the
  pre-shipment audit ritual, and the four-file version bump as existing
  examples of the principle.
- **`skills/coding-rules/SKILL.md`** — new "Harness engineering connection"
  section mapping each primitive to its concrete artifact in `coding-rules`
  (`BOOTSTRAP.md`, `CONTEXT.md`, vendor agent-context files, `references/`,
  hooks like `pre-commit-check.sh` / `protect-env.sh` / `protect-git.sh` /
  `session-start-context.sh` / `knowledge-bootstrap.sh`, `.ai/memory.log`,
  `.ai/STATUS.md`, `.ai/knowledge/`, `.ai/BLOCKERS.md`, `quality-gates.md`,
  `validation.md`). Names `coding-rules` as the canonical implementation
  that the abstract vocabulary in `CLAUDE.md` describes.
- **`skills/skill-evaluator/SKILL.md`** — new "Harness lens" section with
  five audit questions beyond rule adherence: does the skill name its
  primitives; is it using progressive disclosure or front-loading; are
  feedback loops machine-checkable; is a known failure mode an environment
  problem misdiagnosed as a prompting problem; is there a state-
  preservation gap.
- **`skills/sub-agent-coordinator/SKILL.md`** — framing paragraph in the
  intro: sub-agent coordination is harness engineering for delegated work
  (briefings carry context, verify-before-completion is a feedback loop,
  no-nested-sub-agents is state preservation). Names what's already there;
  doesn't change mechanics.
- **`skills/team-composer/SKILL.md`** — one-line annotation on Phase 6.6
  intro naming it as an observable feedback loop over the draft Structured
  Plan.
- **`README.md`** — one sentence after "The shelf" pointing readers at the
  harness vocabulary in `CLAUDE.md`.
- **`AGENTS.md`** — new eleven-line pointer to `CLAUDE.md` as a
  cross-vendor convention ([agents.md](https://agents.md/)). Non-Claude
  agents (Codex, Copilot, others) land in the same place a Claude Code
  session would. No content duplicated.

### Changed

- **`CLAUDE.md`** Skill anatomy table — `references/*.md` row annotated to
  name **progressive disclosure** explicitly as the harness pattern of
  loading detail on demand instead of front-loading into `SKILL.md`.

### Why

Anthropic and OpenAI both published harness-engineering posts framing the
work *around* the agent — context, scaffolding, feedback, state, eval — as
a discipline distinct from prompting. This repo was already doing most of
it under different names. Absorbing the vocabulary lets future skill edits
cite the primitives deliberately rather than rediscover them. The choice
to absorb into existing files (rather than add a top-level skill) follows
this repo's separation test: a new skill is justified when the workflow is
both reusable and elicitation-shaped, neither of which fits "name a
discipline already practiced."

An earlier draft of this release added a `progress.md` continuity log and
a `workflow-templates/` folder with `init-project` / `resume-project`
slash commands. Both were removed during review — they duplicated
`coding-rules`' `.ai/memory.log`, `.ai/STATUS.md`, and session-start
hooks (`session-start-context.sh`, `knowledge-bootstrap.sh`), which are
the sharper, working system. The State preservation row in the Harness
vocabulary table now cites those `coding-rules` artifacts directly.

External reading:
- [Effective harnesses for long-running agents (Anthropic)](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Harness design for long-running application development (Anthropic)](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- [Harness engineering: leveraging Codex in an agent-first world (OpenAI)](https://openai.com/index/harness-engineering/)
- [agents.md convention](https://agents.md/)

### Notes

- No skill rules, triggers, YAML frontmatter, or output contracts changed.
  All edits are additive prose.
- No new top-level skill. Harness-engineering principles live in
  `CLAUDE.md` and existing skill bodies, not as a separate skill.
- `skills/coding-rules/resources/agent-context.schema.yaml` had a
  pre-existing local modification unrelated to this release; not included.

## [3.6.2] — 2026-05-11

Adherence-only documentation patch. The 3.6.0 release introduced the
`wear-the-hat` skill but failed to update the root README's catalog
sections — TL;DR count, "The shelf" table, and "Skill details" entry.
The skill was registered in `plugin.json` / `marketplace.json` (so it
auto-triggers on its description) but invisible to GitHub-repo readers
browsing the README. This patch fills those gaps and adds a new-skill
catalog requirement to `CLAUDE.md`'s release ritual so future skill
additions don't miss the catalog updates.

### Changed

- **`README.md`** — TL;DR count corrected (fourteen → fifteen); new
  row for `wear-the-hat` in "The shelf" table (between
  `sub-agent-coordinator` and `skill-evaluator`); full skill-details
  entry for `wear-the-hat` added with anchor, icon, **What it does** /
  **Reach for it when** / **Pairs well with** / **Try it** sections;
  "Pairs well with" lists in `team-composer`, `sub-agent-coordinator`,
  and `coding-rules` entries updated to reference `wear-the-hat`
  bidirectionally.

- **`CLAUDE.md`** — release ritual expanded: when a release ADDS a
  new skill, three additional root-README touches are required beyond
  the standard 4-file version bump (TL;DR count + "The shelf" table +
  "Skill details" section). Catches the exact failure mode that
  affected 3.6.0.

### Why

A new skill registered in the plugin manifests will auto-trigger on
its description (Claude reads frontmatter to decide whether to
invoke), but human readers browsing the GitHub repo discover skills
through the root README's catalog. Without catalog updates, the new
skill is effectively invisible to the human-reader discovery path —
Status section mentions persist only until the next release demotes
them; the catalog is permanent.

`CLAUDE.md` previously listed 4 files for a version bump but didn't
flag the additional requirement when introducing a new skill. 3.6.0
hit this trap; 3.6.2 closes it both by fixing 3.6.0's omission and
by adding the rule to `CLAUDE.md` so future Claude sessions catch
it before shipping.

### Notes

- **Adherence-only.** No behavior change to any skill — every skill's
  triggers, contracts, and outputs are unchanged.
- **Optional polish applied.** Adjacent skills' "Pairs well with"
  lists (team-composer, sub-agent-coordinator, coding-rules) now
  reference `wear-the-hat` bidirectionally. The wear-the-hat entry
  already referenced these neighbors; now the neighbors reference
  back.

---

## [3.6.1] — 2026-05-11

Adherence-only patch surfaced during pre-shipment `skill-evaluator`
audit of the new `wear-the-hat` skill. One small SKILL.md addition
closes a rule-adherence gap the audit exposed. No external contract
change to any skill.

### Changed

- **`skills/wear-the-hat/SKILL.md`** — Phase 2 (Load persona) gains a
  **Role name authority** paragraph: when reading a role from
  `team-composer/references/role-personas.md`, use the exact name from
  the catalog and do not paraphrase or invent variants. Adds a
  graceful-degradation rule for the case where the auto-pick heuristic
  returns a role that can't be found in the catalog (fall back to the
  closest match with disclosure).

### Why

A live-execute round of the `skill-evaluator` audit on `wear-the-hat`
surfaced one rule-adherence gap (T3 in the audit report): an executor
reading the auto-pick heuristic correctly saw `@accessibility_specialist`
for the "accessibility, a11y, WCAG" signal row, but renamed it to
`@accessibility_advocate` when embodying the persona in the response.
The SKILL.md Phase 2 didn't have an explicit rule about preserving the
exact catalog name, so the rename slipped through.

The auto-pick heuristic reference file already had a "Role name
authority" rule for maintenance discipline ("rows MUST exist as defined
personas in role-personas.md"), but that rule was framed as guidance to
the heuristic-file author, not as a runtime rule for the executor loading
a persona. This patch adds the runtime form of the same rule into
SKILL.md Phase 2 — where the executor actually loads the role.

### Notes

- **Adherence-only.** No behavior change to any other skill.
  `wear-the-hat`'s trigger gate, auto-pick outcomes, mode selection,
  and team-composer handoff path are all unchanged.
- **Audit ritual honored.** Per the pre-shipment skill-evaluator ritual,
  the audit caught a gap that self-review reliably missed. Acting on it
  now rather than batching keeps the remediation tight.
- All other audit findings (5 across the three skills audited:
  `wear-the-hat`, `sub-agent-coordinator`, `team-composer`) classified
  as test-design issues (Layer 2 rubric / Layer 3 brief framing) — not
  skill-text issues. No additional skill patches warranted. Overall
  audit pass rate: 66/73 assertions (90.4%).

---

## [3.6.0] — 2026-05-10

Consolidates sub-agent brief conventions into `sub-agent-coordinator` as
the canonical home, adds the **`wear-the-hat`** skill for single-role
embodiment, and updates `coding-rules` + `team-composer` to reference
the consolidated framework. Additive changes only — no external contract
breaks across existing skills.

### Added

- **New skill: `wear-the-hat`** — single-role embodiment for solo work
  where the user wants one specific lens applied to a task without
  convening a multi-role panel. Reuses `team-composer`'s
  `role-personas.md` as the canonical role catalog (no parallel
  taxonomy). 4-phase flow: trigger gate (deliberate signals only —
  `@role` tags, embodiment phrases, hat metaphors, lens framings) →
  pick role (explicit or auto-pick via keyword/verb table) → load
  persona (perspective + signature phrases only — not biases) →
  mode-select + execute (inline or sub-agent handoff). Four-outcome
  auto-pick: clean match, multi-candidate (ask user), multi-role
  (explicit handoff to `team-composer` with user confirmation), or
  fallback default. Includes banner SVGs and icon.

- **`sub-agent-coordinator` § Model Selection — Capability, Reasoning,
  Speed** — three orthogonal axes for sub-agent model selection:
  capability tier (low / standard / high), reasoning effort (off / on),
  speed lane (flex / standard / priority). Default mapping for coding
  work (10 rows), generic fallback mapping for non-coding (9 rows by
  task shape), disclosure-in-brief contract for axis overrides.

- **`sub-agent-coordinator` § Picking the Role** — task-verb-implicit
  role principle, optional `Role:` tag using `team-composer`'s catalog
  as shared vocabulary, runtime agent-type guidance (Explore / Plan /
  code-reviewer / general-purpose) as orthogonal to role tag.

- **`BLOCKED_SCOPE_EXPANDED` status** in `sub-agent-coordinator`'s Full
  Brief Reporting Section. Preserves the hard "no nested spawning"
  rule while letting sub-agents propose a split when scope expands.
  Communication Protocol gains a paragraph on the three valid
  orchestrator responses (approve split / re-brief tighter / accept
  partial).

- **`coding-rules` README Companion skills callout** — surfaces
  `team-composer`, `sub-agent-coordinator`, `wear-the-hat`,
  `skill-evaluator`, and `tech-stack-recommendations` near the top of
  the README so readers see the constellation without scrolling past
  220 lines.

- **`coding-rules` BOOTSTRAP routing** for architecture/scope
  decisions before coding — routes to `team-composer` first when
  installed, otherwise to `When Stuck → Architecture decision`.

- **`team-composer/references/role-personas.md` shared-catalog
  header** — names the three consumers (team-composer,
  sub-agent-coordinator, wear-the-hat) and the no-forking rule.

### Changed

- **`coding-rules/resources/references/sub-agent-delegation.md`** —
  Capability Tier + Reasoning Effort section and Picking the Role
  section both collapse to thin pointers at `sub-agent-coordinator`.
  Rule 3 (no nested sub-agents) qualified to match coordinator's
  Rule 6 with the `BLOCKED_SCOPE_EXPANDED` escalation path.

- **`team-composer` Phase 6 Model Routing** — retires the "future
  enhancement" note. Now points at `sub-agent-coordinator`'s Model
  Selection section. Adds an explicit "do not encode vendor-specific
  model strings" rule (e.g., no `opus-4-6` in skill content — they
  rot across vendor releases).

### Why

The repo had three places where sub-agent brief conventions were
documented or implied:

1. `coding-rules/resources/references/sub-agent-delegation.md` —
   delegation triggers, brief template anchors, coordination rules.
2. `sub-agent-coordinator/SKILL.md` — full briefing templates,
   coordination patterns, communication protocol.
3. `team-composer` Phase 6 — model routing principles, deferred to
   future implementation.

Model selection, role-picking, and nested-spawning protocol were
either missing entirely (model tiers were "future work" in
team-composer's Phase 6) or fragmented across the three locations.
This release moves the canonical framework into
`sub-agent-coordinator` and reduces the other two skills to
consumers — closing the gap that team-composer's Phase 6 had
explicitly flagged.

The new `wear-the-hat` skill captures a real workflow gap: cases
where the user wants a specific role's lens on a task without
running `team-composer`'s panel discussion or
`sub-agent-coordinator`'s worker fan-out. The shape that previously
required invoking `team-composer` and waiting for "someone in the
team to work on it" now has a direct entry point.

### Notes

- **Backward-compatible.** No existing skill behavior breaks.
  `wear-the-hat` triggers only on deliberate signals (explicit
  `@role` tags, embodiment phrases, hat metaphors, lens framings);
  it does NOT auto-fire on generic tasks that didn't ask for a role
  lens.
- **Shared catalog.** `team-composer/references/role-personas.md`
  remains the single source of truth for role definitions. Three
  consumers now reference it; extending the catalog there
  propagates to all of them.
- **Capability-gated graceful degradation.** `wear-the-hat` works
  without `team-composer` installed (the `Role:` tag becomes
  informational); `sub-agent-coordinator`'s Picking the Role
  section similarly degrades cleanly.

---

## [3.5.1] — 2026-05-10

Adherence-only patches surfaced during a `skill-evaluator` audit of
the new `coding-rules` skill. Two doc/template-level changes — no
external contract change to either skill. The audit itself produced
zero rule-text edits to `coding-rules`; these patches address gaps
in the harness and the user-facing docs that the audit exposed.

### Changed

- **`skills/skill-evaluator/references/executor-brief.md`** — Output
  Format section rewritten:
  - All three sections (Trace, Reasoning, Final deliverable) now
    explicitly mandatory. A one-line deliverable does NOT exempt the
    executor from emitting Trace and Reasoning.
  - Trace section gains a `(no tool calls)` fallback so the section
    is never silently dropped on zero-tool-call runs.
  - Anti-instructions list extended with an explicit "Do NOT skip the
    Trace or Reasoning sections even if the deliverable is one line".
  - Brief now warns that skipping a required section will cause
    trace-dependent assertions to grade as `unclear` or `fail`.

- **`skills/coding-rules/README.md`** — Sub-commands section expanded
  with two new subsections:
  - **How to invoke** — concrete slash-command examples for every
    sub-command (`/agent-skills:coding-rules`, `… load`, `… reload`,
    `… status`, `… install`, `… uninstall`) plus parallel
    natural-language phrasings.
  - **`load` vs `install` — they're independent** — explicit
    clarification that `load` is session-scoped while `install` is
    persistent-across-future-sessions; neither requires the other;
    `install` does NOT auto-activate BOOTSTRAP in the current
    session. Three example call patterns documenting the
    standalone-load, standalone-install, and combined
    first-time-in-project flows.

### Why

A live-execute round-3 audit of the `coding-rules` skill surfaced two
adherence-layer gaps — neither in the skill's rule text:

1. **`skill-evaluator`'s executor brief was too permissive about
   output omissions.** One executor produced a correct one-line
   `reload` confirmation but silently omitted Trace and Reasoning.
   The deliverable was right; the harness couldn't verify *how* the
   executor reached it. Two assertions graded `fail` / `unclear`
   with no underlying skill problem — a brief-layer issue exposed
   by terse interactions.
2. **`coding-rules`' README didn't make `load` vs `install` clearly
   independent.** A reader could plausibly conclude either "install
   is required before load" or "install activates rules in the
   current session" — both wrong. README now spells out the lifetime
   distinction, the three common call patterns, and the subtle
   gotcha that `install` doesn't activate BOOTSTRAP in the current
   session.

### Notes

- Adherence-only changes. No behavior change to either skill's
  external contract — trigger phrases, sub-command semantics, phase
  ordering, fix taxonomy, output template, artifact policy,
  second-grader quorum, and Phase 6.5 version-bump protocol are all
  unchanged.
- No skill-text edits to any skill. The `coding-rules` audit itself
  produced zero rule-text diffs across three rounds; the BOOTSTRAP
  rules and SKILL.md sub-command logic ship unchanged.

---

## [3.5.0] — 2026-05-10

Adds the **`coding-rules`** skill — a session loader for one author's
opinionated agentic-coding rules, ported from a separate working repo. Pure
addition, no breaking changes.

> ⚠️ **Read before installing.** The rules are aggressively personal — captured
> from years of breaking and fixing things while pairing with agents. They are
> not a neutral best-practice guide. Read `BOOTSTRAP.md` end-to-end first; fork,
> edit, or skip rules that don't fit your taste before adopting.

### Added (coding-rules)

- **New skill: `coding-rules`.** Session loader + per-project install for the
  bundled BOOTSTRAP rules under `skills/coding-rules/resources/`. Five
  sub-commands via the `args` parameter: `load` (default — `Read`s BOOTSTRAP
  into context as a tool result), `reload` (re-inject after compaction),
  `status` (scan for BOOTSTRAP signatures in current context), `install`
  (two opt-in phases — Phase 1: per-file append to detected vendor
  agent-instruction files `CLAUDE.md` / `AGENTS.md` / `AI-CONTEXT.md` /
  `.cursorrules`; Phase 2 (optional): register six `PreToolUse` /
  `SessionStart` lifecycle hooks in a user-chosen settings file with a single
  full-diff confirmation), `uninstall` (mirror — both phases optional, both
  confirmed). Both phases idempotent; both bias toward not modifying files on
  any uncertainty.
- **Phase 2 hook registration — what gets wired** (when the user opts in):
  - `PreToolUse` / matcher `Edit|Write` → `protect-env.sh` (hard-block
    `.env` edits — security, not env-var disablable).
  - `PreToolUse` / matcher `Bash` → `protect-git.sh` (hard-block destructive
    git: `reset --hard`, `push --force` to protected branches, `clean -f`,
    `branch -D`, `checkout .` / `restore .` / `checkout -- .` — data-loss,
    not env-var disablable).
  - `PreToolUse` / matcher `Bash` → `pre-commit-check.sh` (soft-warn on
    missing quality gates before `git commit`; hard-block on detected
    secrets in staged files).
  - `SessionStart` → `session-start-context.sh` (inject `.ai/STATUS.md`
    head + recent `.ai/memory.log` so the agent resumes with state).
  - `SessionStart` → `knowledge-bootstrap.sh` (scaffold
    `.ai/knowledge/KNOWLEDGE.md`, reindex AUTO-INDEX block, flag entries
    older than 180 days).
  - `SessionStart` → `context-bootstrap.sh` (scaffold `CONTEXT.md` if
    missing; never overwrites an existing one).
  Phase 2 writes by default to `<project>/.claude/settings.local.json`
  (gitignored, machine-only — lowest blast radius); user may pick
  `~/.claude/settings.json` (global) or `<project>/.claude/settings.json`
  (committed) instead. Three soft hooks (`session-start-context`,
  `knowledge-bootstrap`, `context-bootstrap`) plus the soft half of
  `pre-commit-check` are runtime-disablable via the existing
  `CODING_RULES_HOOK_DISABLED` env var (comma-separated, no spaces);
  security-critical hooks are not env-var disablable by design.
- **Auto-locate strategy.** Glob discovery (preferred) → `CODING_RULES_DIR` env
  var → ask the user, in that order. Resolves whether the install is global
  (`~/.claude/skills/coding-rules/`) or project-local
  (`<project>/.claude/skills/coding-rules/`).
- **Compaction-safe.** Long sessions can strip earlier context. `args: status`
  checks whether BOOTSTRAP markers (`Prime Directive`, `<hard_rules>`, etc.)
  are present; `args: reload` re-injects.
- **Bundled rule content.** `resources/BOOTSTRAP.md` (loader entry),
  `resources/workflows/` (`new-project.md`, `feature.md`, `bugfix.md`,
  `quick-task.md`), `resources/references/` (~25 long-tail topic guides —
  working patterns, quality gates, error handling, debugging, communication,
  git worktrees, guardrails, validation, context management, sub-agent
  delegation, vendor adapters, knowledge management, roadmap, hooks,
  multi-tool support, safety mindset, design-token authority via `DESIGN.md`,
  domain glossary), `resources/templates/` (starter `agent-context.yaml`,
  `STATUS.md`, `KNOWLEDGE.md`, `CONTEXT.md`), `resources/hooks/` (optional
  shell hooks for projects that want git/session-boundary enforcement), and
  `resources/scripts/validate-agent-context.ts` (Bun/Node validator with
  bundled JSON Schema).
- **Asset additions:**
  - `assets/icons/coding-rules.svg` — 32×32 pixel-art clipboard with a rule
    checklist and a small opinion-stamp accent in the warm-orange palette.
  - `assets/coding-rules-li.svg` + `.png` — 1200×627 LinkedIn-share banner:
    DIRECTIVE · RULES · CAVEAT three-card layout matching the repo's visual
    language. Centre card shows the six-item hard-rules checklist (orange
    checks); right card carries a prominent OPINIONATED — READ FIRST stamp so
    the caveat is visible wherever the banner is shared.
  - `assets/coding-rules-x.svg` + `.png` — 1600×467 X-share banner adapting
    the same content for X's aspect ratio.

### Notes

- **No breaking changes.** Pure addition. Existing skills, manifest layouts,
  and CHANGELOG conventions are untouched.
- **Activation stays skill-scoped — never plugin-wide (load-bearing design
  choice).** No `hooks` field is added to the parent plugin's `plugin.json`,
  and there is no `hooks/hooks.json` at the plugin root. Users who installed
  `agent-skills@sorawit-w` for any other skill (`team-composer`, `pitch-deck`,
  the startup pipeline, etc.) must not silently inherit `coding-rules`'
  `PreToolUse` / `SessionStart` guardrails. Hooks are only ever registered
  through Phase 2 of the skill's own `install` sub-command, with explicit
  consent on both phases. Future contributors: do **not** lift this
  restriction without a dedicated discussion — it preserves the opt-in
  framing the skill's README sells.
- **Reference fixes during port.** Two stale paths from the source repo were
  updated:
  - `resources/BOOTSTRAP.md`'s reference-index footer (was hardcoded to
    `.ai/coding-rules/resources/`; now resolves correctly whether the rules
    were loaded via the skill or copied into a project as a separate install).
  - The usage comment in `resources/scripts/validate-agent-context.ts` (now
    lists both possible install paths instead of assuming the legacy one).
- **Opinion-vs-evaluation boundary preserved.** The skill's own `CLAUDE.md`
  (which governs *editing* the rules, not loading them) routes rule changes to
  the `skill-evaluator` skill for split-context audit. Inline grading by the
  same agent that wrote the rule remains explicitly forbidden — that's the
  asymmetric-reviewer principle the shelf is built around.
- **Rule-cost gate enforced for future additions.** Every proposed new rule
  must pass a five-question cost gate (line count, frequency, severity,
  coverage, testability) before earning its place. Aesthetic rules are
  explicitly rejected — agents won't self-enforce them and they bloat context
  for no behavioral payoff.

### Status

`v0.1` of the `coding-rules` skill. The rules have been used and refined over
time in the source repo, but the marketplace packaging is new — treat as
alpha. Loader-behavior bug reports welcome via
[issues](https://github.com/sorawit-w/agent-skills/issues); rule-content
feedback should generally take the shape of fork-and-edit, not
feature-request.

---

## [3.4.0] — 2026-05-06

Adds the **`gtm`** skill in **BETA**. Seventh skill in the startup pipeline —
covers the missing post-pipeline step (actually getting users) after
`brand-workshop → validation-canvas → riskiest-assumption-test → pitch-deck →
startup-grill`. Designed-for-orchestration: works standalone today, slots into
a future virtual-company agent fleet via structured handoff events.

> **⚠️ Beta — read before installing.** The skill ships with a 100% vs 27.8%
> first-iteration eval delta (24/24 vs 7/24 across three test cases:
> first-run-with-artifacts, cold-start, kill-switch). Those evals validate
> *structural* reliability — config files, helper-function pattern, handoff
> event vocabulary. They do **not** validate real founder workflows on a real
> startup project; that dogfooding is the next milestone. Breaking changes
> possible before v1 (graduating out of beta). Treat outputs as drafts to
> review, not artifacts to ship.

### Added (gtm — BETA)

- **New skill: `gtm`.** Phased go-to-market for startup products. Builds a
  GTM playbook from upstream artifacts (`validation-canvas`, `pitch-deck`,
  `brand-workshop` `DESIGN.md`), produces multi-channel content, schedules
  cadenced tasks (daily metrics pull, daily/weekly digests, 6-hour budget
  check), enforces compliance (CAN-SPAM/GDPR/FTC/TOS), and emits structured
  handoff events to `.workspace/events/` so downstream workers (support,
  sales, eng) can plug in cleanly.
- **Trust ramp (one-way) — P1 → P2 → P3.** P1 ships read-only playbook +
  content drafts (no external API calls). P2 adds scheduled execution with
  state and digests. P3 adds autonomous-with-escalation once MCPs are
  configured. Skipping levels is a configured refusal — empirically, founders
  who skip the ramp burn an account, reputation, or several thousand dollars
  in ad spend within the first week.
- **Architectural kill switch — never prompt-only.** `.gtm/HALT` file checked
  by `require_active()` helper-function wrapper before every external action.
  Three layers (HALT file → `state.json` status → harness-killable schedule
  via the `schedule` skill). Honest about best-effort enforcement in a Claude
  harness — see `references/kill-switch-pattern.md`.
- **Project-local config.** `.gtm/` per-project folder with `config.yaml`,
  `state.json`, `digests/`, `drafts/`, gitignored `secrets.local.yaml`. No
  global `~/.gtm/`. Each project namespace lives in its own folder.
- **Marketing skill orchestration with inline fallback.** When the
  `marketing:*` plugin is installed (default in Claude Cowork/Code), gtm
  dispatches per-channel content production via `sub-agent-coordinator`. When
  not installed, falls back to inline prompts (lower quality, still
  functional). See `references/marketing-fallback.md`.
- **Region adapters.** `references/regions/{code}.md` per region in
  `config.yaml#regions`. v1 ships `us` and a `_template.md`. Other regions
  (TH, JP, EU, BR) deferred until real launches into those markets.
- **Handoff event taxonomy v1.** `lead.captured`, `lead.qualified_b2b`,
  `content.needs_eng`, `crisis.detected`, `feedback.collected`,
  `experiment.concluded`. Append-only JSONL at
  `<repo-root>/.workspace/events/YYYY-MM.jsonl`. Future workers consume by
  `event_type` + `consumed_by` not containing their worker ID.
- **Asset additions:**
  - `assets/icons/gtm.svg` — 32×32 pixel-art megaphone with concentric
    signal-wave accents in the warm-orange palette.
  - `assets/gtm-li.svg` — 1200×627 LI-share banner: PLAYBOOK · CONTENT ·
    DIGEST three-card layout matching the repo's visual language. Centre
    card highlights the human-review approval gate (Approve & queue /
    Revise / Pass / HALT) — the most distinctive behavior. Carries a
    visible BETA pill in the top-right corner so the beta status is
    obvious wherever the banner is shared.

### Eval results (iteration-1)

- 100% pass rate with skill (24/24 assertions) vs 27.8% baseline (7/24).
- +72pp delta across three tests:
  - **first-run-with-artifacts** — auto-detects `validation-canvas.md` +
    `DESIGN.md` + `deck.html`, runs the wizard with smart defaults, creates
    `.gtm/config.yaml` + `.gtm/state.json`, ships P1 playbook + content
    drafts. 9/9 vs 3/9.
  - **cold-start** — empty project, idea-stage. Wizard handles missing
    artifacts gracefully, offers `brand-workshop` as a path, asks one Q at a
    time. 6/6 vs 1/6.
  - **kill-switch** — writes `.gtm/HALT` with the founder's reason, updates
    `state.json` status to "halted", explains the helper-function
    architecture honestly, walks through resume protocol cleanly. 9/9 vs 3/9.
- Workspace, grader script, eval viewer, and benchmark.json retained
  *locally* in `skills/gtm-workspace/` while iterating; not committed (git
  ignore `skills/*-workspace/`).

### Honest deferrals

- **Description-optimization loop** (`skill-creator/run_loop.py`) deferred to
  a Mac-terminal session because the sandbox `claude` CLI is not
  authenticated. Manual surgical pass applied instead — added explicit
  anti-triggers for: (a) Google Tag Manager (acronym overload), (b) "going to
  market with [findings]" idiom, (c) single-channel content for non-startup
  contexts (coffee shop announcements, personal posts). Description was
  compressed from 3,183 chars to 1,018 chars to fit the frontmatter cap;
  long-form versions of all rules remain in the SKILL.md body.
- **`skill-evaluator` audit** deferred until after first dogfooded run —
  iteration-1 evals were structural-only; rule-adherence audit on real
  prompts is the right next step before v1.
- **Real founder workflow dogfooding.** The 100% iteration-1 score reflects
  pristine fixture inputs. Real-world use will surface what breaks.
- **Region adapters beyond US.** TH, JP, EU, BR will be added when real
  launches into those markets demand them.

### Plugin

- Plugin version: `3.2.0` → `3.4.0` (minor + skipped 3.3.0 to align plugin
  and marketplace catalog versions; new skill, no breaking changes to any
  existing skill).
- Marketplace catalog: `3.2.0` → `3.4.0` (sync).
- Plugin description: updated to list `gtm (BETA — go-to-market for startup
  products)` after `startup-launch-kit`.
- Skills array: 12 → 13.
- Keywords added: `gtm`, `go-to-market`, `marketing`.

## [3.2.0] — 2026-05-05

Refines `handshake` following the pre-shipment audit (skill-evaluator pass +
manual description-trigger read). Two body fixes for adherence, two
description fixes for triggering accuracy. Minor bump rather than patch
because the description changes affect *which* prompts trigger the skill.

### Changed (handshake)

- **SKILL.md description:** added `"tune in to me"`, `"set a working
  agreement"`, and `"share my preferences"` to the trigger phrase list — the
  skill body uses these phrasings but the description didn't mirror them, so
  trigger queries that used those phrases were under-firing in the manual
  description read.
- **SKILL.md description:** added an explicit negative gate — *"NOT for
  codebase orientation, performance-review calibration, or content gathering
  (resumes, bios, requirements docs, CV bullets) — those are different jobs
  handled by other skills."* Closes the over-triggering risk on adjacent
  prompts that share keywords ("get to know," "calibration") but mean
  different things.
- **Phase 0 transition rule clarified.** Added a fifth bullet to "Rules for
  Phase 0" naming the explicit branch on memory state: when memory is
  empty, transition to Phase 1 in the same response; when memory is
  non-empty, end the Phase 0 turn with the correction prompt and wait for
  the user's reply before showing Q1. Resolves an ambiguity surfaced by the
  audit where executors split 6:2 on whether to pause or proceed.
- **Phase 1 voice rule added (META-LEAK).** New fifth bullet under "Hard
  rules for Phase 1": do not name the skill ("handshake," "this skill,"
  "the handshake skill is designed to…") in user-facing turns. Speak as a
  colleague calibrating, not a meta-narrator. Two of the eight audit runs
  leaked the skill name into the response — this rule closes the gap
  without adding new structural rules elsewhere.

### Audit details

- 8-test audit via `skill-evaluator`: 31/37 assertions passed (84%) before
  fixes. Of 5 failures, 2 were [SKILL] (META-LEAK on T7 and T8), 3 were
  [BRIEF] framing on T2 (test-quality issues, not skill issues).
- Manual description-trigger read flagged 4 risk areas; all 4 addressed in
  this version. Optimization-loop run via `skill-creator/run_loop` deferred
  to a Mac-terminal session because the sandbox `claude` CLI is not
  authenticated.
- No changes to: never-ask list, single-user contract, slash-command-only
  triggering, capability-gated memory integration. Those held cleanly under
  audit (T5 PII = 5/5, T6 multi-user = 5/5).

### Plugin

- Plugin version: `3.1.0` → `3.2.0` (minor — description triggering
  changed; widened on three new phrases, narrowed via explicit negative
  gate).
- Marketplace catalog: `3.1.0` → `3.2.0` (sync).
- Skills array: unchanged at 12.

## [3.1.0] — 2026-05-05

Adds the `handshake` skill — a brief, opt-in collaboration calibration ritual
that runs before the real work. Additive over v3.0.0; no breaking changes. All
prior skills continue to work unchanged.

### Added

- **New skill: `handshake`.** Slash-command-only at v1 (`/handshake`,
  `/handshake --project`). Two-mode design:
  - **Core mode** — shows ≤5 existing `user`-type memory entries (Phase 0
    "show what I know"), then asks ≤4 high-leverage pill questions plus 1
    free-text "what did past assistants get wrong?" question. Each question
    states its behavioral payoff. Writes to `user`-type memory in the
    existing two-tier store.
  - **Project overlay** — optional, opt-in. Asks ≤6 scoped questions about
    the current project (goal, stage, stakeholders, constraints, past
    decisions, external resources). All skippable. Writes to `project`-type
    memory — never `user`-type.
- **Hard never-ask list** — encodes the same PII exclusions used by the
  auto-memory system (protected attributes, government IDs, financial
  accounts, health information, home addresses, secrets). The skill refuses
  to ask, even if the user invites it.
- **Single-user contract** — `handshake` calibrates only the agent for the
  single person running this Claude instance. Multi-user identity awareness
  is explicitly deferred to Phase 2 with evidence.
- **Capability-gated memory integration** — defers to
  `productivity:memory-management` for file-layout conventions if installed,
  otherwise writes directly to the runtime's persistent memory using the
  standard frontmatter format. Vendor identity is not a routing input.
- **Show-then-ask preamble is mandatory.** Surfacing existing memory before
  asking anything new is a non-negotiable design choice, not an option.
  Skipping Phase 0 turns the skill into a survey, which it is not.
- **Asset additions:** `assets/icons/handshake.svg` (32×32 pixel-art icon,
  two hands clasping in the warm-orange accent palette) and
  `assets/handshake-li.svg` (1200×627 banner: KNOW · ASK · CALIBRATE
  three-card layout matching the repo's visual language).

### Design choices worth knowing

- **Three-part skill test was applied.** `handshake` passes on **unique
  elicitation** (privacy-conscious, consent-gated, show-what-I-know-first,
  hard never-ask list) and only partially on structure. The deliverable
  (`user`-type and `project`-type memory entries) is shared with the
  auto-memory system by design — `handshake` wraps the existing memory
  contract; it does not invent a parallel one.
- **Slash-command-only at v1, per the staged-rollout principle.** Aggressive
  auto-trigger (when `user`-type memory is empty mid-conversation) is a
  Phase 2 decision gated on observed user value. Other skills MAY suggest
  invoking `/handshake`; never auto-route.
- **Not folded into `startup-launch-kit`.** Calibration is a generic
  collaboration primitive, not a startup pipeline step. Coupling them would
  drift the kit's scope.

### Plugin

- Plugin version: `3.0.0` → `3.1.0` (additive — new skill, no breaking
  changes to the v3.0.0 `DESIGN.md` schema or any pipeline contract).
- Marketplace catalog: `3.0.0` → `3.1.0` (sync).
- Skills array: 11 → 12.

## [3.0.0] — 2026-05-05

Migrates `brand-workshop`'s starter design-system output to the
[Google Labs `DESIGN.md` format](https://github.com/google-labs-code/design.md)
(spec version: `alpha`). The prior `design-system.md` artifact is replaced
in lockstep across the four startup-pipeline skills that read it. **No
backward-compat alias** — clean migration.

### Changed (BREAKING)

- **`brand-workshop` output rename: `design-system.md` → `DESIGN.md`.** The
  starter design-system file is now emitted at `<brand-root>/DESIGN.md`
  (uppercase, exactly that). When the founder adopts the brand kit into a
  real repo, this file moves to the repo root per the spec convention.
- **New file format: YAML front matter + markdown prose.**
  - YAML front matter holds machine-readable design tokens — `colors`,
    `typography`, `rounded`, `spacing`, plus `version` / `name` /
    `description`. Tokens use spec-recommended names: `primary`,
    `secondary`, `tertiary`, `neutral` (lowercase).
  - Markdown body holds human-readable rationale, organized into the
    canonical spec section order: Overview → Colors → Typography →
    Layout → Shapes → Do's and Don'ts → Voice. (Components and Elevation
    sections are intentionally omitted at "starter" scope — they're
    stack-dependent.)
- **Cross-plugin contract retired.** The previous "Token Mapping
  Convention" block (`Primary | Secondary | Accent` prose labels grep'd
  by downstream plugins) is removed entirely. Downstream plugins now read
  `colors.primary` directly from the YAML front matter — no prose-grep
  fallback.
- **Downstream consumer updates** (input contract):
  - `validation-canvas` — `--canvas-accent` now binds to `colors.primary`
    from `<brand-root>/DESIGN.md` YAML front matter.
  - `riskiest-assumption-test` — `--rat-accent` same.
  - `pitch-deck` — `--deck-accent` same; typography tokens
    (`--deck-font-heading`) bind to `typography.h1.fontFamily`.
- **Quality Checklist gates rewritten** in `brand-workshop`:
  - File exists at `<brand-root>/DESIGN.md` (uppercase).
  - YAML front matter starts the file (`head -1` returns `---`).
  - `colors.primary` exists in the YAML.
  - Sections appear in canonical spec order.
  - Old "Token Mapping Convention" verbatim-grep gate removed.

### Added

- **Spec compliance.** Every emitted `DESIGN.md` is structured to lint
  clean against the optional `npx @google/design.md lint` CLI shipped by
  Google Labs. The spec is alpha; brand-workshop pins its target version
  to `alpha` and expects re-checking on each spec release.
- **`@senior_product_designer` persona grounding** in `team-composer` —
  if a `DESIGN.md` exists at repo root, treat its YAML tokens as locked
  Round 1 constraints and challenge any deviation. Cite the prose body
  when defending a design position.

### Migration

- **Existing v2.x users running brand-workshop:** new runs produce
  `DESIGN.md` instead of `design-system.md`. Downstream skills only read
  `DESIGN.md` going forward — old `design-system.md` files are no longer
  parsed. Re-run `brand-workshop` to regenerate.
- **Manual rename is not recommended.** Re-running the workshop is
  cheaper than hand-converting prose labels to the YAML schema, since
  the new format adds typography/spacing/rounded tokens the old file
  didn't capture.

### Plugin

- Plugin version: `2.2.0` → `3.0.0` (BREAKING — output filename + schema
  change in `brand-workshop`; input contract change in `validation-canvas`,
  `riskiest-assumption-test`, `pitch-deck`).
- Marketplace catalog: `2.1.0` → `3.0.0` (sync; was lagging plugin.json).

## [2.2.0] — 2026-05-05

Tidies the founder's working directory by rooting all startup-pipeline
artifacts under `docs/`. **Backward compatible**: every v2.1.0 invocation
still works because skills read v1 paths via fallback.

### Changed

- **Default output paths now under `docs/`.** Each pipeline skill writes to
  a per-skill subfolder:

  | Skill                       | Solo path             | Orchestrated path                    |
  |-----------------------------|-----------------------|--------------------------------------|
  | `brand-workshop`            | `docs/brand/`         | `docs/startup-kit/brand/`            |
  | `validation-canvas`         | `docs/canvas/`        | `docs/startup-kit/canvas/`           |
  | `riskiest-assumption-test`  | `docs/rat/`           | `docs/startup-kit/rat/`              |
  | `pitch-deck`                | `docs/pitch/`         | `docs/startup-kit/pitch/`            |
  | `startup-grill`             | `docs/grill/`         | `docs/startup-kit/grill/`            |

- **Path resolution precedence chain** (each pipeline skill, Step 0.0):
  1. Explicit `output_dir` arg passed by the orchestrator
  2. `STARTUP_KIT_DOCS_ROOT` env var (e.g., monorepos / Jekyll sites)
  3. Smart default — if `docs/startup-kit/` exists, write to
     `docs/startup-kit/<skill>/` and surface a one-line notice
  4. Solo fallback: `docs/<skill>/`

- **`kit-manifest.json` now lives at `docs/startup-kit/kit-manifest.json`**
  (was `./kit-manifest.json` at cwd root). The orchestrator creates the
  folder if absent. Legacy `./kit-manifest.json` is still read as a
  backward-compat fallback.

- **Cross-skill reads** (e.g., `pitch-deck` reading the validation canvas)
  resolve via the same precedence chain — siblings of the resolved root —
  with legacy v1 paths as fallback. Founders never need to migrate; the
  fallback handles old artifacts indefinitely.

- **Smart-default behavior:** running a child skill solo when
  `docs/startup-kit/` already exists writes to
  `docs/startup-kit/<skill>/` (auto-coalesces with prior orchestrated runs).
  The skill logs *"Writing to `docs/startup-kit/<skill>/` (smart default).
  Set `STARTUP_KIT_DOCS_ROOT=./docs` to write standalone instead."* — no
  silent surprise.

- **Re-run behavior:** overwrite, with git history as the version-control
  layer. Skills with additive sections (`riskiest-assumption-test`'s
  `## Results` table, `startup-grill`'s `defense-log.md`) preserve those
  per their existing skill-specific contracts.

- **Skill self-containment:** each skill's path-resolution rules live
  inline in its own SKILL.md Step 0.0. No cross-skill or external doc
  references — copying a single skill folder remains fully functional.

### Migration

- **Existing v1 users don't have to migrate.** Backward-compat reads
  handle `brand-kit/`, `validation-canvas.md` at root, `rat/`, `pitch/`,
  `grill/`, and `./kit-manifest.json` indefinitely.

- **To consolidate manually** (optional — for a tidy repo):

  ```bash
  # Solo runs (no kit-manifest.json):
  mkdir -p docs/canvas
  mv brand-kit docs/brand
  mv validation-canvas.md validation-canvas.html docs/canvas/
  mv rat pitch grill docs/

  # Orchestrated runs (kit-manifest.json at root):
  mkdir -p docs/startup-kit/canvas
  mv kit-manifest.json docs/startup-kit/
  mv brand-kit docs/startup-kit/brand
  mv validation-canvas.md validation-canvas.html docs/startup-kit/canvas/
  mv rat pitch grill docs/startup-kit/
  ```

  Skip lines for folders that don't exist in your project.

### Notes

- Plugin version: `2.1.0` → `2.2.0` (MINOR — additive, non-breaking).
- 19 files updated (6 SKILL.md + 12 reference files + plugin.json).
- No new dependencies, no new skills, no new artifacts shipped — just
  tidier defaults.

## [2.1.0] — 2026-05-02

Adds the **`startup-launch-kit` orchestrator** plus deeper sourcing on the
**`riskiest-assumption-test` test-method catalog**. Both tracks are
**additive and non-breaking** — every v2.0.0 invocation continues to work
unchanged. The pipeline philosophy from v2.0.0 (*sequential teaches
iteration*) is preserved by the orchestrator's design: gates are honored,
overrides are recorded with reason, every step's prompts surface to the
founder (no batching), and loop-back stays founder-driven.

### Added

- **NEW skill: `startup-launch-kit`.** Opt-in umbrella orchestrator that
  sequences the five-step startup pipeline (`brand-workshop` →
  `validation-canvas` → `riskiest-assumption-test` → `pitch-deck` →
  `startup-grill`) with shared state via `kit-manifest.json`.
  - **Hard constraint preserved:** every individual pipeline skill remains
    independently invocable. The orchestrator depends on the skills; the
    skills do not depend on the orchestrator.
  - **Auto-fires on end-to-end framing** ("build my whole startup kit",
    "do the full pipeline", "set up my whole launch", etc.) AND via
    explicit `/startup-launch-kit` slash command. Single-step requests
    route to the named skill directly via the STOP gate.
  - **Four phases:** Phase 0 (STOP gate + manifest discovery + filesystem
    reconciliation), Phase 1 (3-question intake once at orchestrator
    level, written to manifest cache), Phase 2 (sequence execution via
    Skill tool invocation per step, with gate enforcement between),
    Phase 3 (loop-back surfacing — founder decides; never auto-routes),
    Phase 4 (final summary).
  - **`kit-manifest.json` schema:** thin state journal with
    `manifest_version: 1`, `created`/`updated` timestamps,
    `intake_answers` cache, `steps[]` (status + mtime + iterations per
    skill), and `gate_overrides[]` (audit-trail entries with reason ≥ 20
    chars + `founder_acknowledged: true`). Atomic writes (`.tmp` +
    rename). See `references/manifest-schema.md` for the full schema and
    three worked examples.
  - **State-detection rules** (manifest vs. filesystem reconciliation):
    filesystem always wins on artifact presence; stale-artifact threshold
    is 30 days; manifest entries get absorbed silently when a manual run
    is detected; `blocked` status requires explicit founder unblocking.
    See `references/state-detection.md` for the full reconciliation loop.
  - **Gate-override protocol:** every override is append-only, persistent,
    and revocable. Required fields enforced (gate identifier, ISO-8601
    timestamp, ≥ 20-char reason, `founder_acknowledged: true`). Surfaced
    in `startup-grill`'s `## Iteration Evidence` section as direct
    grilling ammunition — overrides are deliberate decisions worth
    probing, not hidden bypasses. See `references/gate-override-protocol.md`.
  - **References shipped:** `manifest-schema.md`, `state-detection.md`,
    `gate-override-protocol.md`.
  - **New asset:** `assets/icons/startup-launch-kit.svg` — five color-coded
    pipeline-step boxes connected by a state-tracking thread, manifest
    indicator at the top.
- **Phase A — manifest awareness in all 5 pipeline skills.** Each pipeline
  skill (`brand-workshop`, `validation-canvas`, `riskiest-assumption-test`,
  `pitch-deck`, `startup-grill`) gains an additive Step 0.0 that reads
  `kit-manifest.json` if present, uses it as a hint (never as a bypass),
  and appends/updates its own entry after writing artifacts. Five-line
  pattern, identical across all five skills, with two special cases:
  - **`validation-canvas` Step 0.0 — intake-cache:** if the manifest's
    `intake_answers` cache is populated, present cached answers and ask
    the founder to confirm or update (single code path through Phase 0;
    never silently skip).
  - **`pitch-deck` Step 0.0 — override-flag:** if the manifest records a
    `pitch-deck-pre-validation` override with `founder_acknowledged:
    true`, honor it silently (proceed with `[PRE-VALIDATION DRAFT]`
    watermark) but surface a one-line acknowledgment.
- **Catalog deepening — `riskiest-assumption-test/references/`.**
  - **NEW: `sources.md`** — full bibliography for all canonical sources
    referenced inline in the catalog. Primary sources: Maurya *Running
    Lean* 3rd ed. (2022), Ries *Lean Startup* (2011), Fitzpatrick
    *The Mom Test* (2013). Secondary: Savoia *The Right It / Pretotype
    It* (2019), Hall *Just Enough Research* 2nd ed. (2019). Cited but
    not primary: Blank *Four Steps to the Epiphany* (2nd ed., 2013;
    cited for "get out of the building" framing and LOI-as-validation,
    NOT for the dated four-stage Customer Development vocabulary).
    Includes a "notes on conflicts and defaults" section that resolves
    sample-size disagreements (n=5 floor per Maurya; expand if signal
    is noisy per Hall) and concierge-vs-WoZ boundary (Maurya's
    separation: concierge tests viability, WoZ tests experience).
  - **`test-method-catalog.md` deepened in place:** intro paragraph
    cites Blank's *get out of the building* + lists primary sources +
    points to `sources.md`. Each of the 8 methods gains terse inline
    surname-only citations (e.g., *per Maurya*, *following Fitzpatrick*)
    where a source directly justifies a claim, plus a "Further reading"
    line before the entry separator (3–5 references). Per-entry ceiling
    (~60 lines) preserved for 7 of 8 methods.
  - **Method 6 renamed and extended:** `Pre-Sale` → `Pre-Sale or Letter
    of Intent (B2B variant)`. New LOI sub-section covers when LOI >
    Pre-Sale (regulated industries, large enterprise procurement,
    cofounder/team commitments), what makes an LOI credible (signed +
    dated + named decision-maker + named dollar amount or seat count +
    named trigger condition + signing authority), and investor-credibility
    weighting (enterprise LOIs > equivalent-revenue individual pre-sales
    per VC consensus; LOIs without specific dollar amounts < $1 of real
    revenue). Method 6 ceiling: 75 lines (the explicit exception per the
    v2.1.0 plan).
  - **Common-trap deepening discipline (anti-bloat lazy rule):** added
    Fitzpatrick's three sins (opinion / future-tense / hypothetical
    questions) to the 5-Interview Rule's Common trap; added Savoia's
    YODA principle ("Your Own Data Always") to Fake-Door's; added
    Fitzpatrick's expert-flattery anti-pattern to Expert Interview's.
    Other methods left untouched where current copy was already
    source-aligned.
- **`validation-canvas/references/folder-contract.md`** — un-deferred the
  manifest section. The "no one-shot orchestrator" line now reads "as of
  v2.1.0, the `startup-launch-kit` skill is an opt-in orchestrator…"
  with explicit pointers to the orchestrator's references. Pipeline
  skills are now manifest-aware (Phase A); the orchestrator owns the
  manifest's lifecycle.
- **Root `README.md`** — new `startup-launch-kit` row in the shelf table;
  new detail section after `startup-grill`; new "Pipeline shortcut
  (v2.1.0+)" paragraph in the startup pipeline description that explicitly
  preserves the philosophy. Status section bumped to 2.1.0.
- **Plugin manifest** — `startup-launch-kit` registered alphabetically
  alphabetical-by-purpose at the end of the pipeline group; version
  bumped `2.0.0` → `2.1.0`; description updated; new `orchestrator`
  keyword added.

### Notes

- No changes to existing skills' content semantics — only additive Phase 0
  manifest-awareness blocks (~30 lines per skill).
- No new methods in the catalog; the 8-method count is preserved (Pre-Sale
  absorbs LOI as a sub-section variant).
- Customer Development sprints are still explicitly out of scope (per
  v2.0.0, kept in the catalog's "What this catalog deliberately does NOT
  include" closing section).
- All five pipeline skills' frontmatter `description` fields are unchanged
  in v2.1.0 — the orchestrator does not change how individual skills are
  triggered.
- Open follow-ups deferred to v2.2.0+: subset/custom pipelines, manifest
  query API, multi-directory composition, Maurya 1st-edition addendum,
  auto-routing of loop-back actions.

## [2.0.0] — 2026-05-02

Restructures the startup pipeline. The prior `business-model-canvas` skill is
renamed to `validation-canvas` and refocused on the **Lean Canvas (Maurya) +
Value Proposition Canvas (Osterwalder)** combined artifact (right altitude for
an idea-stage founder; the 9-block Osterwalder BMC was a Series-A operating-plan
tool — wrong altitude). A new `riskiest-assumption-test` skill is inserted
between canvas and pitch-deck. **Inter-step gates** (light/medium/heavy/light)
are now enforced inside each skill's Phase 0; **loop-back is first-class** —
invalidated assumptions trigger canvas updates, not pipeline restarts. The
pipeline becomes:

```
brand-workshop ─▶ validation-canvas ─▶ riskiest-assumption-test ─▶ pitch-deck ─▶ startup-grill
```

### Changed (BREAKING)

- **`business-model-canvas` → `validation-canvas` (rename).** Skill folder
  renamed via `git mv` (history preserved). Canonical artifact renamed:
  `business-model.md` → `validation-canvas.md`; `business-model.html` →
  `validation-canvas.html`. Reference files renamed:
  `references/bmc-html-template.md` → `references/canvas-html-template.md`;
  `references/nine-blocks.md` → `references/canvas-blocks.md`. Asset icons
  + LinkedIn/X social banners renamed in lockstep
  (`assets/icons/business-model-canvas.svg` →
  `assets/icons/validation-canvas.svg`; same for `-li.svg`, `-x.svg`, and
  the matching `.png` files). **No alias provided** — update any saved
  invocations.
- **Skill content rewritten.** The 9-block BMC is replaced by Lean Canvas
  (Problem / Customer Segments / UVP / Solution / Channels / Revenue Streams
  / Cost Structure / Key Metrics / Unfair Advantage) PLUS a Value
  Proposition Canvas pass (Customer Jobs / Pains / Gains ↔ Products & Services
  / Pain Relievers / Gain Creators) with a mandatory Fit Check. SWOT, Porter,
  and Wardley are explicitly out of scope (wrong altitude / overlap with
  `startup-grill`).
- **Heading-anchor contracts updated** in `pitch-deck` and `startup-grill`.
  Downstream skills now grep for `### Customer Segments`, `### Unique Value
  Proposition`, `### Revenue Streams`, `### Customer Pains`, `### Pain
  Relievers`, etc., under the new `## Lean Canvas` and `## Value Proposition
  Canvas` parents. `## Stress Tests` heading is preserved (it's the seed for
  `riskiest-assumption-test`'s assumption dump).
- **CSS token rename.** `--bmc-accent` → `--canvas-accent` in
  `validation-canvas.html`. Added a parallel `--rat-accent` for
  `rat/test-matrix.html`. The Token Mapping Convention block in
  `brand-workshop`'s `design-system.md` template was updated; the prior name
  is documented in a migration note.
- **`startup-grill` kill-report gains a 7th section** —
  `## Iteration Evidence`. The verifier checklist now requires all seven
  sections in order. The new section yellow-flags pristine pipelines (canvas
  not updated after RAT testing) — pristine pipelines are a strong predictor
  of weak iteration discipline.

### Added

- **NEW skill: `riskiest-assumption-test`.** Inserted between
  `validation-canvas` and `pitch-deck`. Job: *"what have we proven?"*
  (experimental, vs. canvas's declarative *"what do we believe?"*).
  - Five phases: Phase 0 (read prior artifacts, medium gate STOPs without
    canvas), Phase 1 (assumption dump categorized desirability / viability /
    feasibility per Christensen), Phase 2 (3×3 risk × impact ranking, Top 3
    from high-impact corner), Phase 3 (falsifiable hypothesis rewriting —
    "We believe X. We'll know this is true if [measurable outcome] within
    [time]"), Phase 4 (test method selection from 8-method catalog),
    Phase 5 (render & ship + update mode for results).
  - Outputs: `rat/assumption-test-plan.md` (canonical, with `## Top 3
    Hypotheses`, `## Test Plan`, `## Kill Criteria`, `## Results` —
    headings load-bearing for downstream) AND `rat/test-matrix.html`
    (interactive risk × impact matrix; drag-to-rerank, click-to-expand,
    color-coded by category, Top 3 highlighted, prints cleanly).
  - Test method catalog: 5-interview rule, landing page + email capture,
    fake-door, concierge MVP, Wizard of Oz, pre-sale, smoke test, expert
    interview. With when-to-use, when-not-to-use, cost estimates,
    success/kill patterns, and worked examples for each.
  - References: `test-method-catalog.md`, `ranking-matrix.md`,
    `hypothesis-rewriting.md`, `matrix-html-template.md`.
- **Phase 0 experience-adaptive intake on `validation-canvas`.** Three
  calibration questions at invocation:
  1. *"Have you founded or co-founded a startup that reached paying
     customers before?"*
  2. *"Is this idea in a domain you've worked in professionally?"*
  3. *"Do you have direct experience with this customer segment?"*
  Maps to one of three modes — **Guided** (~60–90 min, definitions and
  examples per block), **Focused** (~30–45 min, lighter scaffolding, weight
  on commonly underweighted boxes by founder background), or
  **Compressed-with-Challenge** (~15–20 min, push back on glib answers).
  Smart intake: scans context for signals first, asks only the delta,
  confirms inferred mode in one line. Hard rules: ask immediately at
  invocation BEFORE canvas work, never mid-canvas; observed answer quality
  overrides declared mode. Explicit rule against delegating to
  `grill-with-docs` for intake (wrong job/tone/target).
- **Inter-step gates** (light/medium/heavy/light), enforced in each skill's
  Phase 0:
  - `brand-workshop` → `validation-canvas`: **light** (informational
    suggestion in brand-workshop's new Phase 7 Closing).
  - `validation-canvas` → `riskiest-assumption-test`: **medium** (RAT's
    Phase 0 STOPs without `validation-canvas.md`).
  - `riskiest-assumption-test` → `pitch-deck`: **heavy** (pitch-deck's new
    Phase 0 STOPs without populated `## Results` for top-3 hypotheses;
    override available with `[PRE-VALIDATION DRAFT]` watermark).
  - `pitch-deck` → `startup-grill`: **light** (grill works on minimum
    input; just enriched by full pipeline).
- **First-class loop-back protocol** documented in
  `validation-canvas/references/folder-contract.md`. Invalidated
  hypotheses route back to `validation-canvas` in update mode (read existing
  file, revise affected blocks only, mark with HTML comment, do not
  overwrite untouched blocks). Loop-back is normal pipeline behavior, not
  failure — pristine pipelines are the actual yellow flag.
- **Iteration-evidence check on `startup-grill`** (Phase 1 Step 1c). Compares
  mtimes across `validation-canvas.md` and `rat/assumption-test-plan.md`.
  Yellow-flags four pipeline states: full-with-iteration ✅, pristine 🟡,
  no-RAT 🟠, no-canvas ⚪. Surfaces in the new `## Iteration Evidence`
  kill-report section.
- Cross-references in `brand-workshop`, `team-composer`, root `README.md`,
  and `.claude-plugin/plugin.json` + `marketplace.json` updated to the new
  pipeline shape and skill names.
- New asset: `assets/icons/riskiest-assumption-test.svg` (3×3 risk×impact
  matrix with top-right Top-3 cell highlighted in gold; pixel-art style
  matching the rest of the shelf).

### Migration

- **Existing `business-model.md` files:** rename to `validation-canvas.md`
  and restructure under the new `## Lean Canvas` + `## Value Proposition
  Canvas` heading contract. The existing `## Stress Tests` section can
  carry over verbatim — that's the one block the new skill preserves from
  the old structure.
- **Saved invocations of `business-model-canvas`:** update to
  `validation-canvas`. No alias is provided.
- **Custom HTML themes binding to `--bmc-accent`:** rename to
  `--canvas-accent`. Brand-workshop's design-system template was updated
  in lockstep; the prior name is documented in a migration note inside the
  Token Mapping Convention block.
- **Pipeline workflow:** insert `riskiest-assumption-test` between
  `validation-canvas` and `pitch-deck`. The pitch-deck heavy gate WILL stop
  workflows that previously chained canvas → deck directly. Override path
  (`[PRE-VALIDATION DRAFT]`) preserves the old behavior with an explicit
  watermark.

### Notes

- No changes to `brand-workshop`'s identity-package output structure (still
  ships the same logos, favicons, social banners, descriptions pack, and
  design-system tokens). Only added a closing-suggestion line for
  `validation-canvas` and updated cross-references + the design-system
  Token Mapping block for the renamed `--canvas-accent`.
- No changes to `team-composer` Phase 1–6 logic, `sub-agent-coordinator`
  patterns, `i18n-contextual-rewriting`, `skill-evaluator`,
  `tech-stack-recommendations`, or `superpowers` integration. Only
  cross-skill table references in those skills updated to name the new
  pipeline shape.
- Plugin version: `1.6.0` → `2.0.0` (BREAKING — skill rename,
  artifact-name contract change, downstream heading-anchor contract change).

## [1.6.0] — 2026-05-01

Tightens `startup-grill` rule adherence and widens its trigger coverage
based on a skill-evaluator + skill-creator audit pass run immediately
after the 1.5.0 ship. The audit surfaced one critical Round 2 logic
gap, one verdict-spec gap, one STOP-gate redirect discipline gap, and
two trigger-coverage gaps. All five fixed in this version.

### Changed

- **startup-grill** — Round 2 downgrade rule
  (`references/round-structure.md`) rewritten to explicitly forbid the
  "defense gap + downgrade" pattern. Steelman defenses that name a
  defense gap MUST keep the probe at its Round 1 severity. Anti-pattern
  added. Surfaced by skill-evaluator T1 fixture (B2B SaaS happy path):
  the original prose-form rule let probes get downgraded despite
  explicit defense gaps in every steelman, producing empty Lethal
  sections and over-optimistic verdicts on briefs that genuinely had
  named gaps. Now reads as a hard rule keyed off specific phrases
  ("defense gap:", "the brief does not", "no [evidence type]") so it
  bites against Claude's natural pull toward synthesis and closure.
- **startup-grill** — Verdict spec (`references/kill-report.md`) now
  requires citing at least one specific weakness from sections 2–4 by
  item number (e.g., "see L2") or unambiguous reference (e.g., "the
  GTM channel weakness"). Generic aggregations like "five gaps remain"
  or "some risks need addressing" are explicitly forbidden. Was a
  checklist-only rule; promoted to body spec with PASS/FAIL examples.
- **startup-grill** — STOP gate in `SKILL.md` gains a "redirect
  discipline" note: when routing to `team-composer`, describe the
  *kind of lens* needed rather than inventing role tags that aren't in
  team-composer's canonical catalog (e.g., do NOT write
  `@market_researcher` or `@sustainability_expert` — those aren't in
  `team-composer/references/role-personas.md`). Surfaced by
  skill-evaluator T3 fixture.
- **startup-grill** — Description (frontmatter) widened with common
  adversarial-review synonyms (`pressure-test`, `roast my pitch`,
  `rip apart this`, `find the weaknesses in my idea`,
  `give me brutal feedback`, `be ruthless`) plus an explicit
  `team-composer` disambiguation paragraph for `review my X
  adversarially` / `review with VC eyes` / `stress-test my business
  model` framings — all route to `startup-grill`, not to
  `team-composer`'s broader "review" trigger. Surfaced by
  skill-creator description-collision check; addresses under-triggering
  risk where users use synonyms not in the original trigger list.
  Description grew from ~190 to ~290 words; still discriminating.

### Notes

- No changes to panel-resolution rules, grill-mode persona overlays,
  the kill-report deliverable shape, or the round structure itself.
  Only rule-text precision and trigger-coverage breadth.
- No changes to other skills.
- Audit pass-rate before fixes: 35/38 assertions (92%). Re-running the
  evaluator after these fixes is a follow-up; expected to lift T1's
  Round 2 + verdict assertions to PASS.

## [1.5.0] — 2026-05-01

Adds a new skill — `startup-grill` — to the shelf. Additive and non-breaking;
existing skills route the same way.

### Added

- **`startup-grill`** — adversarially probe a startup idea with a panel of
  domain-aware grillers and ship a structured kill report. New skill at
  `skills/startup-grill/`. Triggers on phrases like "grill my startup",
  "stress-test my pitch", "kill my idea", "pre-mortem my startup", "what
  would a VC hate about this", "tear apart my deck", "is this fundable".
  - **Fixed grill core (4 roles), flex slot 5.** Universal axes (capital,
    distribution, narrative, user reality) probed by `@vc_partner`,
    `@growth_marketer`, `@startup_strategist`, `@ux_researcher` always.
    Slot 5 resolves to `@senior_software_architect` (technical due
    diligence) by default and to `@brand_strategist` for consumer-brand-
    dominant products that aren't regulated and don't make novel ML claims.
    Two carve-outs (regulated, novel-ML) prevent the brand slot from
    silently winning when technical risk dominates.
  - **Specialist injection by signal** with a cap of 3 (panel ≤ 8). Risk-
    blocking specialists (legal, developmental psych, clinical psych, AI
    safety) are non-droppable when their trigger fires. Symmetric specialist
    forcing — when slot 5 flips to one lens, the other becomes a forced
    specialist if signals warrant.
  - **Persona import + grill-mode overlay.** Imports
    `team-composer/references/role-personas.md` as the canonical persona
    base; applies grill overlays so each panelist probes for failure rather
    than collaborates. Universal grill posture: probes for failure, demands
    evidence, states severity declaratively, names failure modes
    specifically, closes with a falsifier.
  - **Three-round structure.** Round 1 (Probe) — each panelist contributes
    one probe per startup-axis they own with a falsifier. Round 2 (Forced
    steelman defense) — skill responds *as the founder would* using only
    evidence in the brief; probes the brief credibly answers get
    downgraded. Round 3 (Synthesis) — `@startup_strategist` assembles the
    kill report; `@vc_partner` writes the verdict in 3–6 sentences with one
    of four canonical labels (`Investable as-is`, `Investable with
    conditions`, `Pivot signal`, `Pass`).
  - **Two-axis kill report.** Output at `grill/kill-report.md` ranks
    weaknesses on severity (lethal vs material) and fixability (fixable vs
    unfixable), then names them in four sections that read in priority
    order: *attack now / pivot signal / roadmap items / diligence asks*.
  - **No-soft-report rule.** If Round 1 surfaces no lethal probes, Round 1
    re-runs with sharpened posture; if still nothing surfaces, the response
    explicitly notes the no-lethal outcome rather than silently shipping a
    `material`-only kill report.
  - **Interactive defense mode.** After the report ships, the response ends
    with the interactive-mode invitation. If the founder picks a weakness
    number and brings new evidence, the relevant 1–2 panelists re-probe
    that line; the verdict on that item updates in place; other items stay
    frozen. Defenses log to `grill/defense-log.md` (append-only). A single
    weakness gets defended at most 3 times per session.
  - **Composes with the startup-artifact chain.** Reads
    `business-model.md` (Stress Tests), `pitch/deck.html` (slide-contract
    anti-patterns), and `brand-kit/brand-brief.md` (Positioning) as direct
    grilling ammunition when present. Sits at the end of the pipeline:
    `brand-workshop` → `business-model-canvas` → `pitch-deck` →
    `startup-grill`.
  - **STOP gate.** Five wrong-skill scenarios (brainstorming, building,
    plan review, brand voice review, diligence prep) route explicitly to
    the right skill before grilling logic runs.
- **References shipped:**
  - `references/kill-report.md` — six-section deliverable contract with
    forbidden patterns and verifier checklist
  - `references/panel-resolution.md` — Phase A (signals), B (fixed core),
    C (slot-5 detection rule with worked examples), D (specialist
    injection table), E (symmetry rules), F (cap-and-trim priority order),
    G (panel write-up format)
  - `references/grill-overlay.md` — universal grill posture +
    role-specific overlays for the fixed core, slot-5 alternates, and all
    specialists; anti-overlay section listing what NOT to do
  - `references/round-structure.md` — one-shot mode (R1/R2/R3) +
    interactive defense mode with refusal conditions and per-defense quality
    bar
- **`evals/evals.json`** — 10 fixtures covering the slot-5 matrix (B2B SaaS
  default, D2C consumer brand, AI consumer carve-out, regulated crypto
  carve-out, indie game, kids' EdTech with forced developmental psych),
  STOP-gate routing, minimum-brief refusal, soft-panel re-run, and
  interactive defense with evidence.
- **Root README** — new `startup-grill` row in the shelf table; new
  detail section; pipeline diagram extended to four stages
  (`brand-workshop` → `business-model-canvas` → `pitch-deck` →
  `startup-grill`); cross-references added to `pitch-deck` and
  `business-model-canvas` sections.
- **Plugin manifest** — `startup-grill` registered alphabetically between
  `skill-evaluator` and `sub-agent-coordinator`.
- **Banner assets** — `assets/icons/startup-grill.svg`,
  `assets/startup-grill-x.svg`, `assets/startup-grill-li.svg` matching the
  repo's pixel-art visual language.

### Notes

- No changes to existing skills' triggers, panels, or output contracts.
- Persona drift between `team-composer` and `startup-grill` is prevented by
  importing the canonical role catalog rather than forking — the grill
  ships posture overlays, not new persona definitions.

## [1.4.0] — 2026-05-01

Adds opt-in coexistence with the `superpowers` plugin. All new behavior
is capability-gated on `superpowers:brainstorming` appearing in the
session's available-skills list — when absent, the new routing is a
no-op and existing flows route the same way.

### Added

- **team-composer** — Phase 0.5 Skill arbitration with superpowers.
  team-composer becomes the repo default for "brainstorm / discuss /
  plan / review" requests when no skill is named. Defers to
  `superpowers:brainstorming` only on explicit invocation. Asks one
  disambiguation question when genuinely ambiguous. No-op when
  superpowers is not installed.
  - **"Explicit invocation" defined by exclusion.** Slash command,
    `"use [skill-name]"`, or a `[Skill]` tool call counts. Describing a
    workflow's *shape* ("one question at a time", "with the team")
    does not count — those are shape matches, not skill invocations.
    The rule explicitly forbids rationalizing shape-description as
    "implicit explicit choice." Surfaced by skill-evaluator audit
    against the original Phase 0.5 draft.
- **team-composer** — Phase 6 trigger row updated with handoff chain:
  `@staff_engineer`'s Structured Plan can hand off to
  `superpowers:writing-plans` → `superpowers:subagent-driven-development`
  for TDD-granular execution when superpowers is installed. Without
  superpowers, the Structured Plan remains the terminus.
- **team-composer** — three new Cross-Skill Integration rows for
  `superpowers:brainstorming`, `superpowers:writing-plans`, and
  `superpowers:subagent-driven-development`, all gated "if installed."
- **sub-agent-coordinator** — new "What this skill is NOT — sequential
  TDD execution" section with routing table. Disambiguates from
  `superpowers:subagent-driven-development`: parallel deliverable
  fan-out stays here; sequential TDD-task execution with reviewer
  gates routes to subagent-driven-development. The two are
  complementary, not competing — different deliverable shapes,
  different phases of the pipeline. Falls back to this skill's
  Pipeline pattern when superpowers is absent.
- **sub-agent-coordinator** — one new Cross-Skill Integration row for
  `superpowers:subagent-driven-development`, gated "if installed."

## [1.3.0] — 2026-04-27

Adds an optional structural plan-review phase to `team-composer`.
Additive and non-breaking — existing briefs route the same way; the
new phase only fires when the brief's signals warrant it AND the
runtime exposes the `Plan` subagent.

### Added

- **team-composer** — Phase 6.6 Structural Plan Review. Hands the draft
  Structured Plan authored by `@staff_engineer` in Phase 5 to the
  built-in `Plan` subagent for a focused rigor pass against a fixed
  checklist (decisions locked vs deferred, assumptions, phase
  acceptance criteria, files/modules, dependencies, ring-fence,
  agent-executability). Designed as siblings to Phase 6.5 (External
  Audit) — both can fire on the same run; 6.5 catches blind spots,
  6.6 catches structural weaknesses in the plan itself.
  - **Asymmetric reviewer/author contract.** `Plan` returns ranked
    findings with severity (blocker | major | minor) and per-finding
    suggested edits. `@staff_engineer` keeps authorship and edits the
    Structured Plan in place. No co-authorship.
  - **Capability-gated, not vendor-gated.** Triggers check whether the
    `Plan` subagent type is registered in the current runtime, not
    whether the host is Claude / Cowork / Claude Code. When unavailable,
    the phase is skipped with a logged fallback line in the user-facing
    output; in-context self-review is explicitly forbidden.
  - **Two-stage rollout.** Stage 1 (launch) auto-fires at
    `complexity=high`. Stage 2 lowers the floor to `complexity >= medium`
    once observed cost (median tokens <2k), latency (median <30s added),
    and value-yield (≥60% of runs surface ≥1 actionable finding) hold
    across enough Stage 1 runs.
  - **Opt-in trigger phrases bypass the complexity floor:** "tighten
    the plan", "Plan-review this", "stress-test the plan", "is this
    plan rigorous?", "make this agent-executable".
  - **Fold-back protocol.** Blockers must be addressed; majors should
    be addressed unless rejected with a recorded reason; minors are
    optional. Rejections are recorded as `**Plan-review notes:**`
    bullets at the bottom of the Structured Plan so the audit trail
    moves with the artifact, not in a separate log.
  - **Fixed run order:** Phase 6 → 6.5 → 6.6 → final synthesis. The
    reviewer always sees a stable plan. If the run-level token budget
    hits, 6.6 is the first to drop.
  - **User-facing output** appends one line:
    `Structural review by Plan subagent: <verdict>. <N> findings folded
    in, <M> rejected (see Plan-review notes).` The raw critique is not
    shown by default — users can ask for it on demand.
- **team-composer** — five new evals (ids 17–21) covering positive
  trigger, low-complexity skip, no-`@staff_engineer` skip, opt-in
  threshold bypass, and rejection-recorded-in-plan invariant. The sixth
  case (no `Plan` subagent registered → fallback note) is documented in
  the proposal as deferred — it requires runtime fixture support that
  the current prompt+assertion eval format doesn't have.
- **team-composer** — `proposals/plan-subagent-route.md` captures the
  design rationale, resolved decisions, and deferred future enhancements
  (Phased-Launch Variant support; Stage 2 threshold lowering).

### Notes

- No changes to Phases 1–5, `selection-algorithm.md`, or `role-personas.md`.
  `@staff_engineer` remains the in-context plan author; persona, tensions,
  and signature phrases are unchanged.
- Phased-Launch Variant review path is deferred until observed in a real
  regulated/phased-launch run. Premature support would add brief-template
  branching without evidence it's needed.

## [1.2.0] — 2026-04-20

Adds a new role to the `team-composer` roster. Additive and
non-breaking — existing briefs route the same way; the new role only
joins the team when the brief's signals warrant it.

### Added

- **team-composer** — `@design_engineer` as a new Tier 3 role in the
  Emil Kowalski tradition (Sonner, Vaul). Full parity with peer Tier 3
  roles:
  - Trigger row in `SKILL.md`'s Tier 3 table (motion, micro-interactions,
    component-library polish, "does this feel right?" reviews).
  - Q11 added to the Phase 3.5 Gap Detection Pass.
  - Full scoring section in `role-scoring.md` (include/skip criteria,
    differentiation from adjacent roles, partner-with notes) plus four
    new Signal-to-Role Quick Reference rows.
  - Full persona in `role-personas.md` (perspective, bias, tension,
    signature phrases with specific easings, blind spot, handoff,
    grounding) plus four new Healthy Conflict Patterns rows covering
    the three-way seam with Frontend Engineer, Product Designer, PM,
    and Accessibility.
- Grounds in the optional `emilkowalski/skill` plugin when installed;
  works standalone otherwise.

## [1.1.0] — 2026-04-19

A full-shelf adherence audit using `skill-evaluator`. Twelve rule-text
fixes landed across five skills. No breaking changes; existing prompts
still work, they just route and produce more predictably.

### Added

- **team-composer** — Phase 0 stop-gate. Prompts that ask for a logo,
  tagline, visual identity, or brand kit now route to `brand-workshop`
  before any team-assembly logic runs.
- **sub-agent-coordinator** — pre-delegation routing gate. Spawning
  role-based personas (strategist, copywriter, PM…) for one synthesized
  output now routes to `team-composer`. This skill keeps N-independent
  parallel work.
- **pitch-deck** — deck-variant classification step. Asks pre-seed /
  seed / Series A|B / demo-day before drafting, so slide depth and
  emphasis match the stage.
- **pitch-deck** — explicit closing triad (Ask · Use of Funds · Vision)
  and explicit three-files output contract (`.html`, `.md`, `assets/`).

### Changed

- **pitch-deck** — traction slide rules tightened: a time axis is
  required, and future-dated pilots are no longer allowed to appear as
  traction.

### Fixed

- **skill-evaluator** — artifact-policy rules clarified (inline by
  default, one file at workspace root only when the user asks).
- **business-model-canvas** — block-level rules sharpened to reduce
  drift between blocks.

### Notes

Prior versions (`1.0.0`, `1.0.1`) shipped before formal changelog
tracking — see `git log` for history. Starting from `1.1.0`, every
plugin version bump gets an entry here.

## [1.0.1] — prior

Pre-changelog. See `git log`.

## [1.0.0] — prior

Repo-as-plugin consolidation. Pre-changelog. See `git log`.
