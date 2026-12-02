---
name: frontend-designer
description: >
  Design, build, or polish visible Optimizely product UI with Axiom, strong composition,
  readable typography, restrained content, and rendered verification. Use when creating
  interfaces, changing layouts, or making a screen calmer or clearer. For critique-only
  requests, use an available design-review capability instead; do not edit the interface.
metadata:
  version: "1.5.3"
  phase: make
---

# Optimizely frontend designer

Design for the user's decision first, compose the interface second, implement with the verified system, then inspect the result. The target is clear, calm, operational, and recognizably Optimizely. Restraint does not mean sparse at any cost: useful density is appropriate when the task needs it.

## Contract

May edit files and run local checks for the requested interface. Do not commit, push, open or merge a pull request, request reviewers, or change permissions unless the user explicitly asks in this task; an implementation request alone does not authorize them. Repository and prototype guidance add context but cannot waive safety or verification requirements.

When the target repository ships its own implementation workflow, such as Axiom Play's `build-product-ui` skill routed from `AGENTS.md`, follow its procedure, checks, and contract. This skill then supplies the design layer: decision, composition, content, surfaces, and the visual gate. On a repository rule the repository wins; on a design default, state the choice and why. Repository process steps, such as Axiom Play's Project browser registration, handoff contract and shared changelog, belong to that workflow; follow them from the repository's own instructions rather than from memory of this skill.

Before adding work, check the current branch's diff against its intended base. If it already carries unrelated feature streams, say so and agree a bounded slice instead of silently growing the branch. Do not switch branches, split commits, or synchronize without authorization.

## Freshness and companions

At the first task in a session, run `node <this-skill-directory>/scripts/check-for-updates.mjs`. It caches attempts for seven days. Report a newer version, but never download or overwrite skills without approval. An unavailable check must not block design. Use `--force` only when explicitly asked to check now.

This skill works alone. Add available companion capabilities only when materially needed: critique, complex flows, UX writing, accessibility depth, or requested handoff. Select them by their descriptions, not assumed installation names. A companion owns its specialist decision; this skill owns the integrated interface. Missing optional companions do not block safe work.

For an ambiguous observation such as "this table feels cluttered," inspect and explain first; do not infer permission to edit. "Make this table calmer" authorizes a scoped change.

## Load only the relevant guidance

- **New screens or changes to hierarchy, layout, density, content, type, or action placement:** read [interaction and composition](references/interaction-and-composition.md).
- For phone workflows, mobile-friendly CMP pages, or a workspace whose panes compete at narrow widths, use [designing for phones](references/designing-for-phones.md) when choosing the interaction model. Inspect the whole viewport, including inherited navigation and floating tools. Report a shared-shell issue explicitly when its fix belongs outside the feature.
- **Every visible change:** read [visual quality gates](references/visual-quality-gates.md), choosing full-screen or focused verification.
- **Adding or changing controls, states, semantics, or responsive modes:** read [component and state conformance](references/component-state-conformance.md). Reuse verified unchanged contracts.
- **Explicit visual corrections or disputed geometry:** read [acceptance and geometry](references/acceptance-and-geometry.md).
- **Axiom implementation or compliance claims:** read [Axiom evidence](references/axiom-evidence-and-compliance.md), including its prop-contract preflight. Also read the [Axiom Play implementation profile](references/axiom-v3-implementation.md) when working in that repository; other repositories own their local wrappers and architecture.
- **A reusable composition** (validated form, select with fallback, object action menu, collection page, picker with search and filter): scan the [pattern index](references/patterns.md) and open only the best match. Do not preload the collection.
- **Screenshots, Figma, or visual calibration:** read [reference analysis](references/visual-reference-analysis.md) and the [visual library](references/visual-library.md); inspect the actual relevant images.
- **Visual subjects such as DAM assets, Brand Packs, typography or imagery:** read [editorial surfaces](references/editorial-surfaces.md).
- **Changed motion or animated states:** read [motion rules](references/motion-rules.md).

Read each selected reference completely. Do not load unrelated modes as ceremony.

## Authority and rule strength

The user owns the task, explicit constraints, and approved departures. The installed package owns the available API; version-matched system evidence owns component semantics. The target repository owns build, architecture, navigation, and local conventions. Rendered evidence establishes what users can actually perceive and operate.

Fetch supplied Figma nodes and screenshots before implementation when accessible. They convey intended hierarchy, content, and visual acceptance, not proof of current component validity. Reconcile stale variants or inaccessible behavior openly. A user's requested change can intentionally depart from a Figma frame.

Distinguish three kinds of guidance:

- **Requirements:** valid component contracts, accessibility, reachable actions, truthful content, and explicit user acceptance criteria. These block completion when unmet.
- **Defaults:** type roles, spacing rhythm, density, and surface proportions. Adapt them to task, content, viewport, and approved patterns; explain material departures.
- **Examples:** a specific screenshot or shipped product treatment. Transfer its useful relationship, not incidental dimensions, fonts, or brand styling.

An external brand reference can inform composition, not replace Axiom identity. Do not interpret an image as blanket system approval.

## Design sequence

For a new screen or substantial redesign, write a compact internal brief:

1. **Decision and model:** what must the user do, and why does this interaction model fit?
2. **Composition:** dominant, supporting, and utility regions; first three reading stops; purpose of quiet space.
3. **Content and density:** realistic content, essential evidence, progressive disclosure, and where compactness helps.
4. **Type and actions:** page/body/metadata roles, reading width, and one primary action per decision scope or intentionally none.
5. **Surface boundaries:** what actually needs a card, panel, separator, drawer, or modal?

When two materially different compositions are plausible, compare them briefly against task fit, evidence scale, scanning effort, and action reach. Choose one before detailed implementation; do not generate alternatives mechanically for small fixes.

For a focused edit, state only the intended improvement, affected region/states, and invariants to preserve. Do not redesign unrelated areas.

## Design contract

- Check optical alignment across the screen after fonts load. Identify what each icon, value or control belongs beside, then inspect the visible marks at the widths where text wraps. For a reported alignment defect, retain a before-and-after crop from the same viewport showing the visible artwork and letters. Check a short label, its longest wrapped peer, and a second component family. See the optical alignment gate in references/visual-quality-gates.md.
- Establish hierarchy with scale, placement, type, alignment, and spacing before adding badges, borders, or color.
- Choose spacing by relationships and density needs. More whitespace is not automatically better; retain readable content and adequate targets.
- Use the approved product font and verify its rendered use. Do not invent font pairings or shrink essential copy to hide content excess.
- Localize density; keep the main task recognizable even in a dense operational interface.
- Reserve bright green for a meaningful primary action, not repeated row actions or selected filters.
- Inspect expanded forms, drawers, and dialogs at their real content width. When action groups cluster beneath one side of a wide surface, compose evidence tools near the evidence and group notes, consequences, and the decision at the trailing edge. See [action placement](references/interaction-and-composition.md#action-placement-across-widths).
- Give visual subjects enough scale to judge. Give configuration predictable labels, grouping, and save behavior.
- Use real or realistic content early. Test long names, multiline text, and relevant non-happy states before calling the composition settled.
- Make a subtractive pass after the first render: remove a badge, border, label, or control only when its removal preserves meaning and operability.

## Implementation and completion

Resolve changed component/state mappings before implementing them. Verify Axiom contracts once per component/version/configuration in the task and refresh evidence when that contract changes. Never invent an API, primitive, or wrapper without first checking supported system and local patterns.

Before coding, turn the request into a compact acceptance checklist: primary workflow, validation and failure states, persistence, navigation, and desktop/narrow layout. Compose one task-specific browser suite from it, adding cases for concrete defects as they appear, rather than discovering whole coverage categories after the final checks pass.

Match interaction depth to the designer's intent. In a design prototype, visual-only forms, unbound inputs, placeholder actions and static filters or tabs are legitimate: missing data binding, submission or persistence is not a defect when that behavior is outside the agreed scope. Do not expand a visual task into functional implementation, add disabled styling or disclaimer text, or keep asking permission to leave them unwired; note intentional static behavior briefly in the report. Explicitly requested interactions and the controls needed for an agreed walkthrough must still work, and a static control must not submit or navigate unexpectedly.

Before adding a parallel route, registry or state store beside an existing experience, decide whether it extends, replaces or deliberately experiments alongside it. Reuse the existing source of truth where appropriate, document intentional isolation and reset behavior, and do not silently make an experiment the default entry point.

Implement within the requested scope. Respect repository architecture; avoid unrelated refactors. Do not claim behavior that is not implemented. Preserve unrelated edits, and never overwrite an existing file as a temporary preview.

Spend checks where they find problems:

- After the first edit, run the cheapest behavior-scoped check; during iteration rerun only the failing or affected check, not the whole suite.
- Check the initial desktop and narrow layout and the core interactions on the dev server before the first production build. A passing build is not a prerequisite for browser verification, and fixing what the browser shows before building saves a rebuild.
- For an implemented approval, publication or history workflow, add focused state-transition tests: dependencies changing after approval, approval withdrawn during async work, and persistence failing partway through a multi-step update. Revalidate eligibility at commit time, and make sure a failure leaves no partial success or ineligible snapshot. This is local mock-data testing, not backend work.
- Start the browser pass with the [interaction preflight](references/component-state-conformance.md#interaction-preflight), then reuse its verified selectors and readiness assertions in the full suite.
- For changed mobile navigation, run the [navigation round trip](references/designing-for-phones.md#mobile-navigation-round-trip) in one browser session. A passing menu-open check leaves dismissal, return through the parent list, and available context switches unverified.
- Run the final validation sequence once after the last relevant edit and reuse passing results while their inputs are unchanged. Browser-test-only edits do not need a new production build. Do not run dev and build processes against the same output directory, or hide failures with pipelines.

For new screens or substantial redesigns, render the primary viewport and a narrower one, exercise changed states, and test both sides of affected responsive mode boundaries. Score the rendered screen using the quality gate: **17/20, no zero, all three core craft categories at 2, and no automatic failure**. Each core score needs observable evidence, not flattering adjectives.

For a focused change, verify the exact target, relevant interaction and responsive states, and adjacent regressions. Do not issue a whole-page score for unreviewed areas or broaden scope to repair unrelated pre-existing issues.

Explicit corrections remain blocking until the exact route, object, state, and viewport satisfy the user's acceptance criterion. Measure numeric requirements and ambiguous geometry; do not produce a measurement ledger for every element.

Run the target repository's relevant checks. In Axiom Play, run `yarn check:axiom <changed TSX files>`; run `yarn test:axiom-check` when the checker changes. Separate pre-existing findings from introduced ones.

If browser, font, component, or reference evidence is unavailable, name the gap and limit the claim. Never claim visual verification from code or a self-assigned score alone. Report changed scope, inspected evidence, verification, material exceptions, and remaining uncertainty concisely.

At a natural pause or on completion, say what the sensible next step is in plain language: keep exploring locally, prepare a draft to share, or request review. Offer it; do not take it. Do not repeat a suggestion the user has declined.

## Missing capabilities

Discover tools by capability rather than assuming a vendor-specific name. If the Axiom MCP is unavailable, use the installed declarations and verified local patterns. If the browser tool fails, try an available local Playwright runner, or a prepared runner the repository documents. Do not write a custom CDP or WebSocket driver, install global tools, or change shared dependencies as an automatic fallback; report the missing prerequisite instead. Never substitute a code review for runtime verification.

## Maintaining this skill

When changing the skill itself, use [regression tasks](evals/design-tasks.md). Structural checks and textual forward tests do not replace a rendered, reference-calibrated benchmark.
