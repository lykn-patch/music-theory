# Music theory for Lykn

Duncan authorized the canonical collaboration-framework layout on 2026-12-12. Planning lives on orphan branch `planning` in `.worktrees/planning`, under `project01-lykn-library-port/`. Use project-plan.md / arc-plan.md / slice-plan.md and a separate ledger.md at each opened scale. Durable slice evidence defaults to the owning slice's artifacts/. Never merge planning into source.

Main is the integration branch. Source development for 0.1.x belongs on `release/0.1.x` in `.worktrees/release-0.1.x`. Inspect status and worktrees before writes; preserve existing edits. The initial assignment is reading, notes and planning, not port implementation or publication.

Read the installed collaboration-framework and its project-management guides/README.md before planning or closing work. Lykn authority is the sibling lang repository's docs/guides/, reconciled with release/0.6.x and its skills/lykn/SKILL.md, compiler, tests, philosophy and host contract. The book is explanatory context. Guide discrepancies require evidence; do not assume prose is correct. Lykn guide/source fixes belong in that repository's owning release worktree, with its AGENTS.md rules.

The reference library is ../../music-comp/mt-rs, reviewed 0.7.0 source b5fc62a80ecf242abe8596e52b31655f44e3589a; use its docs/skills/library/ router and actual source/tests. Preserve spelled pitch, written register, signed sound, unordered sets, ordered stacks and finite MIDI as distinct contracts. The port covers the full library; CLI scope is undecided.

Use Lykn surface idioms and named exports; preserve input ownership and validate numeric and wire boundaries explicitly. Normal developer operations use Lykn tooling. Deno is a development/test environment, not proof that Bitwig supports its globals or ESM loader. Generic Bitwig integration belongs to sibling bitwig; bitwig-oth supplies product context. Do not claim host compatibility from compilation or mocks.

Implementation contributor assignments and model settings will be recorded before dispatch. No remote push, package publication or release is authorized by the initial planning request. Keep questions and proposed decisions distinct from accepted ones.

Assistant-authored commits include:

Co-authored-by: Codex <noreply@openai.com>
Co-authored-by: Billo AI <ai-engineering@billo.systems>

## Arc01 Autonomous Mode — Operator instruction 2026-12-12

This supersedes the initial reading-only execution limit for **Arc01 core-theory only**. Duncan authorized the whole first arc, including implementation, refinement, local commits, independent verification, composition and required retrospectives. Stop at Arc01 close; no Arc02 execution, Main code integration, push, publication or release follows automatically. CDC is OpenAI gpt-6.1-sol, reasoning high; CC is OpenAI gpt-6-luna, reasoning high. Root handles this run's Git/index operations and toolchain setup; contributors request scoped commits rather than racing indexes.

### Standing instruction for every CDC prompt author

Before writing **any initial or corrective CC prompt**, CDC must read the complete `project01-lykn-library-port/artifacts/porting-notes.md` on planning, its applicable `design.md`, the full owning project/arc/slice plans and ledger, relevant source-map entries, current source/tests and required language guides. The notes live at `.worktrees/planning/project01-lykn-library-port/artifacts/porting-notes.md` relative to the source repository root. Treat the notes as a mandatory detailed starting point, not as a substitute for inspecting the current implementation.

Every prompt must name the notes sections and G/D decisions it uses; carry forward applicable musical contracts, ownership/numeric/wire/ordering/error rules, precise implementation shapes and discriminating expected results; account explicitly for changes or superseded observations; and include complete-reading/intake instructions for CC. Cite stable source revisions. Do not issue a generic acceptance list or ask CC to rediscover design already recorded. Preserve issued prompts and use numbered iteration siblings for corrections. Independent review must verify actual use of the notes and contracts, not merely the existence of links.

The concurrent language-guide merge remains separately owned. Read/pin the current source and guides and preserve their cutoff; do not edit those guides or consume a moving compiler build. Reconcile later notified changes before relying on them. Routine Arc01 engineering choices may be resolved by selected CDC under this authorization, recording rationale and source-backed API adaptations. Unresolved material scope/architecture choices still return to Duncan.
