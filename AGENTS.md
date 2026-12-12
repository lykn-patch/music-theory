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
