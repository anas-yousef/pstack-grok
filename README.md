# pstack-grok

pstack-grok is a setup for Cursor projects that teaches agents how to work. It plans before it builds, tests what it builds, and reviews before it ships.

It is [pstack](https://github.com/cursor/plugins/tree/main/pstack) as upstream ships it, plus vendored skills and playbooks from other projects. Every model role runs on Grok by default. One exception: `ux-critique` always uses two fresh reviewers, one Claude model and one GPT or Codex model. The model profile sets which model fills each role. It does not choose your app's vendors.

The skills, agents, and rules install under `.cursor/`, where Cursor loads them. Init also writes `scripts/sync-pstack`, `scripts/check-pstack`, and a section in `AGENTS.md`.

## Requirements

- A git repository. New or existing both work.
- A shell open at the root of that repository. Init refuses to run in a subdirectory.
- `git`, `node`, and `curl` on your `PATH`. The scripts are ES modules and are tested on Node 24.
- Network access to GitHub, to fetch the catalog.
- A `package.json` that does not set `"type": "commonjs"`. With that setting, init exits 0 but installs no skills, agents, or rules, and `scripts/sync-pstack` and `scripts/check-pstack` exit 0 without doing anything or printing anything. See [Known issue](#known-issue).
- The models your profile names, available in your Cursor account. The default profile uses `grok-4.7`. `grok-opus` also uses `claude-opus-5-5`. `ux-critique` needs a Claude model and a GPT or Codex model.

Init needs no login. It creates no commit, so you review and commit its changes yourself.

## Quick start

From the root of your repository:

```sh
curl -fsSL https://raw.githubusercontent.com/anas-yousef/pstack-grok/main/scripts/init | sh -s --
```

This installs the default `grok` profile from the newest commit on the catalog's default branch. A successful install prints `synced <sha> <profile>`, for example `synced 0b91239c7f2559bb1a9d46fbd58fd11c57fba7a5 grok`. If you see no `synced` line, the install did not finish. Check that your `package.json` does not set `"type": "commonjs"`.

Options go after `--`:

| Flag | What it does |
| --- | --- |
| `--profile <name>` | Picks a model mix: `grok` (default), `grok-opus`, or `design-heavy`. See [Model profiles](#model-profiles). |
| `--commit <40-digit-sha>` | Installs a specific catalog commit instead of the default-branch tip. |
| `--repo <https-url-or-absolute-path>` | Installs from a fork or a local checkout. |

For example:

```sh
curl -fsSL https://raw.githubusercontent.com/anas-yousef/pstack-grok/main/scripts/init | sh -s -- --profile grok-opus
```

Common errors:

- `init: run inside a git repository`: you are not in a git repo. Run `git init` first.
- `init: run from the repository root`: `cd` to the top of the repo.
- `init: unknown profile nope`: the profile name is wrong. Exit code 2.
- An unknown flag prints usage and exits with code 2.

## First use

Open the project in Cursor and run `/poteto-mode` in the chat. That is the entry point for all work.

To check that setup worked:

1. Run `scripts/check-pstack`. It prints `ok` when the installed files match the pin.
2. Open `AGENTS.md`. It has a `## pstack` section.
3. Open `.cursor/pstack-source.json`. It records the catalog repo, commit, and profile.

These checks prove the files are in place. They do not prove Cursor discovers the skills at runtime. Only a logged-in Cursor session can show that. Maintainers can check the shipped skill metadata with a test in the catalog repo, not in yours. See [Skill discovery](#skill-discovery).

Terms you will meet:

- A **playbook** is a step-by-step recipe poteto-mode follows for one kind of work.
- **grill-me** is an interview skill. It asks you questions until the goal is clear.
- The **`copy` and `protect` fields** are optional fields an older pin may carry. Sync keeps them. `protect` rules stop sync and check-pstack from managing the paths they match.

## What init writes to your repo

Init writes these files:

- `.cursor/`, copied from the catalog commit: `skills/`, `agents/`, `rules/`, `references/`, `pstack/`, `cursor-team-kit/`, and `third-party/`.
- `.cursor/rules/pstack-models.mdc`, the model profile you picked.
- `.cursor/pstack-source.json`, the pin: catalog repo, commit, and profile.
- `scripts/sync-pstack` and `scripts/check-pstack`.
- A `## pstack` section at the end of `AGENTS.md`. Init creates `AGENTS.md` if it is missing. It does not add the section twice.

The rules it ships are `no-inline-imports` and `typescript-exhaustive-switch` from cursor-team-kit, plus `pstack-models`, `pstack-prd-first`, `pstack-ux-critique`, `pstack-test-clock`, and `pstack-regression-tests`.

Init leaves these alone:

- Your existing project prose, including the rest of `AGENTS.md`.
- Skills the catalog does not ship, including your product `verify-*` skills.
- `CLAUDE.md`.
- A project's own check scripts with other names, such as `scripts/check-pstack.mjs`, if it has one.

## How you work day to day

`/poteto-mode` is the only entry point. Tell it what you want. It picks the right playbook.

**A new product or feature** follows this path:

1. **prd.** A grill-me interview about the feature. It writes `docs/prd/<feature>.md` and stops after each feature.
2. **spec.** The `spec` skill (which follows `spec-driven-development`) writes `SPEC.md`.
3. **Design**, if the project's rules require a design step.
4. **build-auto.** It writes a plan in `tasks/todo.md`. A fresh implementer does each task as one commit, using `incremental-implementation` and `tdd`. A fresh reviewer checks the work. Then build-auto hands back to poteto-mode for review and ship.

**An empty repo, or a from-scratch rebuild,** follows the Greenfield playbook. For an empty repo it runs prd once per feature, then spec, before any scaffold. A rebuild runs `legacy-critique`, then `merge-reviews`, then prd once per feature, then build-auto.

**Changes to existing behavior, refactors, and bug fixes** go to poteto-mode's own playbooks.

Rules worth knowing:

- Each bug that a user or tester reports gets exactly one GitHub issue. The fix PR closes it with `Fixes #<number>` and includes regression tests.
- A bug fix carries regression tests that fail before the fix and pass after. Reviewers flag a missing one as P1.
- Tests that depend on time use a simulated clock. Test runs have hard timeouts.
- When poteto-mode reviews a PR, a fresh reviewer on the `judgment and prose` role does the review.
- Any browser UI change gets `ux-critique`. It renders the touched screens at desktop and phone widths, in light and dark, in every project locale including RTL. It judges the screenshots and compares them with the prototype when the project keeps one. It writes a report and fixes nothing. Two fresh reviewers judge the screenshots, one on a Claude model and one on a GPT or Codex model, whatever your profile says. If either cannot run, the report records `BLOCKED: independent review`. It adds to end-to-end tests. It does not replace them.

## Model profiles

A profile is a `pstack-models.mdc` with one mix of models and efforts. Its `# profile:` line names it.

`grok-opus` leaves out the `build-auto implementer` and `build-auto reviewer` lines. build-auto names no fallback for a missing line. With `grok-opus`, build-auto has no model line to read for its implementer and reviewer.

| Profile | Source file | Mix |
| --- | --- | --- |
| `grok` | `.cursor/rules/pstack-models.mdc` | The default. Grok (`grok-4.7`) in every role, at `high` by default. `xhigh` for bug-fix, perf-issue, hardest tasks, the why synthesizer, the arena cross-judge pool, the build-auto reviewer, and one seat each on architect runners and interrogate reviewers. `judgment and prose` runs at `high`. |
| `grok-opus` | `profiles/grok-opus.mdc` | Grok writes code and runs workers. Opus (`claude-opus-5-5`) takes judgment and prose, the hardest tasks, the how explainer, the why synthesizer, reflect judgment, and one seat on each panel: arena runners, the arena cross-judge pool, architect runners, and interrogate reviewers. |
| `design-heavy` | `profiles/design-heavy.mdc` | Grok in every role. `xhigh` for judgment and prose, hardest tasks, the why synthesizer, bug-fix, perf-issue, the arena cross-judge pool, both architect runners, both interrogate reviewers, and the build-auto reviewer. Feature, refactoring, and swarm workers run at `high`. |

Pick a profile with `--profile <name>` during init. Init copies it to `.cursor/rules/pstack-models.mdc`. Cursor loads only that file, so the files in `profiles/` stay inactive. The profile file records the exact assignments.

### Change a role's model

Edit one line in `.cursor/rules/pstack-models.mdc`. For example, to run feature work on another model:

```
feature, refactoring: claude-opus-5-5-xhigh
```

- The slug carries the reasoning effort, as in `grok-4.7-high` or `claude-opus-5-5-xhigh`.
- `inherit-parent` or `auto` runs the role on the parent chat's model.
- Delete a line to fall back to the skill default. The two build-auto lines are different: build-auto names no fallback for a missing line.
- The change applies to new chats.

`/setup-pstack` also edits this project file when it exists. Its budget question sets one effort for every role, which replaces the per-role efforts. It rewrites the whole file from its own template, which has no `# profile:` line and no build-auto lines. Like a hand edit, the result counts as drift for `check-pstack`, and the next sync or init re-run overwrites it. To change one role, editing the line by hand is safer.

**Your edit does not survive an update.** `scripts/sync-pstack` and a re-run of init overwrite `.cursor/rules/pstack-models.mdc` with the installed profile's file. Until then, `scripts/check-pstack` lists the file as drifted and exits 1. To keep a custom model, re-apply your edit after each update. If you maintain a fork, add a profile instead (see [Maintainers](#maintainers)).

## Updating

You can update in a few ways.

**Re-run init** to move to a new catalog commit. Pass the same `--profile` you installed with. Without `--profile`, init resets the profile to `grok`. Init replaces catalog files. It keeps files the catalog does not ship and existing `copy` and `protect` fields in the pin.

**Run `scripts/sync-pstack`** to restore the pinned commit and profile from the recorded repo. It prints `synced <sha> <profile>`.

To move to a newer commit while keeping your profile:

```sh
scripts/sync-pstack --commit <40-digit-sha>
```

Sync fetches that commit from the recorded repo and updates the pin. It uses the profile in the pin.

For a local refresh, from a catalog checkout:

```sh
scripts/sync-pstack --from <checkout> --commit <40-digit-sha>
```

The checkout must be clean, with no staged or untracked changes, and at that commit. With `--commit`, sync copies the files and updates the pin.

**Run `scripts/check-pstack`** any time to see whether your files match the pin. It takes no arguments.

- It prints `ok` and exits 0 when the managed files match.
- Otherwise it lists the drifted files and exits 1.
- It writes nothing.
- It compares only files the pinned catalog ships, so your extra files are ignored. It also skips product `verify-*` skills (other than `verify-this`) and paths matched by `protect` rules in the pin.
- It fetches the pinned catalog commit, so it needs network access. It exits 2 if it cannot read the pin or fetch the catalog.

Sync and init never delete files. If a later catalog commit drops a skill, the skill stays in your repo, and `check-pstack` still prints `ok`. Remove a dropped skill by hand.

## Removing it

There is no uninstall script. Remove what init wrote, by hand:

- The catalog files under `.cursor/`: `skills/`, `agents/`, `rules/`, `references/`, `pstack/`, `cursor-team-kit/`, `third-party/`, and `pstack-source.json`. Check first. Your own skills, rules, or agents may live in the same folders.
- `scripts/sync-pstack` and `scripts/check-pstack`.
- The `## pstack` section in `AGENTS.md`. If init created `AGENTS.md` and you never added to it, you can delete the file.

Sync never deletes files, so skills from older catalog commits may still be there. Look at each file before you delete it. `AGENTS.md` and other product files may be shared with other tools or people. Use `git status` and `git diff` to review the result before you commit.

## Known issue

If your repo's `package.json` sets `"type": "commonjs"`, the installed `scripts/sync-pstack` and `scripts/check-pstack` do not run as ES modules. Init still exits 0, but it copies none of the catalog files under `.cursor/`, and later runs of both scripts exit 0 and print nothing, so `check-pstack` never prints `ok`. Repos with no `package.json`, or with `"type": "module"`, are not affected.

To check, run `scripts/check-pstack`. If it prints nothing, look at `package.json`. Until the scripts are fixed, remove the `"type": "commonjs"` line, or set it to `"module"` if your code allows, then run init again.

## What it combines

- **pstack** from `cursor/plugins`. Skills, agents, and the poteto-mode playbooks.
- **cursor-team-kit** from `cursor/plugins`. CI, PR, review, and control skills.
- **superpowers** from `obra/superpowers`. `verification-before-completion`, `systematic-debugging`, `receiving-code-review`.
- **mattpocock/skills**. `domain-modeling`, `writing-for-agents`, `wizard`, `grill-me`, `grilling`.
- **addyosmani/agent-skills**. `spec-driven-development`, `planning-and-task-breakdown`, `incremental-implementation`, `documentation-and-adrs`, `shipping-and-launch`, `doubt-driven-development`, `performance-optimization`, `frontend-ui-engineering`, `browser-testing-with-devtools`.
- **vercel-labs/agent-skills**. `vercel-react-best-practices`, `web-design-guidelines`.
- **vercel-labs/web-interface-guidelines**. Its `command.md` ships inside `web-design-guidelines` as `references/command.md`.
- **supabase/agent-skills**. `supabase`, `supabase-postgres-best-practices`.
- **thermos** from `cursor/plugins`. `thermos`, `thermo-nuclear-review`, and their two review subagents.
- **shadcn-ui/ui**. `shadcn`.
- **Original work.** A Grok `pstack-models.mdc` with per-role efforts, the `pstack-prd-first.mdc` and `pstack-ux-critique.mdc` routing rules, the `pstack-test-clock.mdc` and `pstack-regression-tests.mdc` testing rules, the `profiles/` model mixes, the `principle-follow-official-docs` skill, the `committed-browser-proof` skill, the `local-supabase` skill, the `build-auto` skill, the `spec` skill, the `legacy-critique` skill, the `prd` skill, the `merge-reviews` skill, the `ux-critique` skill, the `understood-goal` skill, the `prod-observability-check` skill, the interrogate trigger list, and eight poteto-mode playbooks: greenfield, DB migration, dependency upgrade, external side effects, security and privacy, observability, deploy and rollback, and incident hotfix.

`NOTICE` lists each source and its license. `sources.json` pins the upstream commits.

## Maintainers

This section is for people who work on the catalog itself.

### Add a model profile

Add one file to `profiles/`. It needs a `# profile:` line and every role line, including the `build-auto implementer` and `build-auto reviewer` lines.

### Check whether upstream moved

From the catalog root, run `node --test scripts/*.test.mjs` for tests and `scripts/check-upstream` to inspect upstream changes.

The command reads `sources.json`. It prints one line per source. The line is the source name, the pinned commit, the default-branch tip, and a status word. The status word is last.

`skip` means the tip equals the pin, or the tip moved and no mapped path changed. `take` means a mapped path changed and each changed path still matches the pin in the work tree. `review` means a mapped path changed and at least one changed path does not match the pin.

The command exits 0 when every line says `skip`. It exits 1 when any line says `take` or `review`. It exits 2 when it cannot read `sources.json` or a remote, and it prints no status line.

To refresh a source, edit its commit in `sources.json`. Copy the mapped paths from that commit into the tree. Reapply the edits listed under [Changes to upstream text](#changes-to-upstream-text). Update `NOTICE`. `check-upstream` does not write the tree.

### Trial behavior changes

Before merging an edit that changes how agents behave, see [SKILL-TRIALS.md](SKILL-TRIALS.md).

### Skill discovery

Cursor's [skills documentation](https://cursor.com/docs/skills#frontmatter-fields) requires a skill's `name` to match its folder, and requires a description. `disable-model-invocation: true` hides a skill from automatic selection, including selection by another skill; only an explicit `/skill-name` runs it. All 107 skills in `.cursor/skills` omit that flag. Manual `/skill-name` invocation still works. No skill-count cap is documented there. `paths` scopes a skill to matching files. The catalog leaves `paths` as upstream set it. Upstream `typescript-best-practices` scopes itself to TypeScript files.

All 107 skills in `.cursor/skills` support automatic discovery, including poteto-mode, principle-*, prd, tdd, build-auto, and swarm. The skill bodies keep their existing routing and approval requirements.

Auto-run is a per-user Cursor setting or the CLI `--yolo` flag. The project file `.cursor/cli.json` supports only allow and deny rules. Cloud agents already auto-run.

Cursor treats nested [`AGENTS.md` files as rules](https://cursor.com/docs/rules#nested-agentsmd-support). Upstream ships the complete Vercel React guide as `vercel-react-best-practices/REFERENCE.md`, linked from its `SKILL.md`, so it is read when needed instead of injected as directory instructions.

Check the installed metadata with `node --test scripts/init.test.mjs`. For a real first-session check, authenticate with [`cursor-agent login`](https://cursor.com/docs/cli/reference/authentication) or supply `CURSOR_API_KEY`. Then run `cursor-agent -p --trust --force --output-format stream-json` in a newly initialized consumer, and ask it to report its initial skill catalog before reading files. File checks establish the shipped metadata. Only a logged-in CLI or Cloud Agent run establishes runtime discovery.

### Changes to upstream text

Upstream files are vendored byte for byte except these:

- Skill frontmatter omits `disable-model-invocation: true` across the catalog so all skills can be discovered automatically.
- `accessibility-checklist.md` (`.cursor/references/` and the `references/shared/` copies in `frontend-ui-engineering` and `shipping-and-launch`). Upstream sends audits to `accessibility-engineering`, which the catalog does not ship. The line names this checklist instead.
- `setup-pstack/SKILL.md`. One added sentence. It reads and writes the project `.cursor/rules/pstack-models.mdc` when that file exists.
- `arena/SKILL.md`, `swarm/SKILL.md`, `interrogate/SKILL.md`, `poteto-help/SKILL.md`. One added sentence each. They read the project `.cursor/rules/pstack-models.mdc` when that file exists.
- `show-me-your-work/SKILL.md`, `poteto-mode/playbooks/orchestrate.md`, `poteto-mode/playbooks/eval.md`. Three places that asked for a reviewer or judge on a different model family now name a line in `pstack-models.mdc`.
- `poteto-mode/playbooks/multi-phase-plan.md`. The `check-plan.mjs` path points at `.cursor/skills/poteto-mode/scripts/`.
- `poteto-mode/SKILL.md`. Additions only: routes for the eight new playbooks, one line sending interrogate-trigger matches to `interrogate`, three more items on the Always-pause list (live charges, first live external sends, destructive production migrations), one Non-negotiables bullet that requires `committed-browser-proof` before claiming a browser or UI product done, and one Non-negotiables bullet that sends a product build needing a real backend database, auth, or row-level security to `local-supabase`. Data deletion was already on it. A Non-negotiables bullet sends a product or a large feature to build-auto. Small fixes go direct to their playbooks. build-auto never runs standalone in autonomous flows. The Playbooks list gains a Build auto entry before Feature. The Greenfield bullet covers empty repos and a from-scratch rebuild of an old repo. For empty repos, the playbook runs prd per feature and spec first, then the scaffold steps and build-auto. A product or a large feature invokes build-auto.
- `spec-driven-development/SKILL.md`, `incremental-implementation/SKILL.md`, and `doubt-driven-development/SKILL.md`. `spec-driven-development` points its implement step at `../incremental-implementation/SKILL.md` and `../tdd/SKILL.md`, and it no longer names `context-engineering`. The incremental verify sentence names pstack tdd at `../tdd/SKILL.md` when the task asked for a failing test. `doubt-driven-development` links `tdd` and `systematic-debugging`.
- Five trees are omitted. They are `make-bot-ui`, `weekly-review`, `workflow-from-chats`, `pr-review-canvas`, and `setup-benny`. A later directory copy must delete them again. `ketchup-video`, `bro`, and `what-did-i-get-done` ship, so Cursor and Claude carry the same skills.
- `ketchup/SKILL.md` and `poteto-help/SKILL.md`. The ketchup voice sentence uses plain words, short sentences, and no jargon. The poteto-help table drops the ketchup-video, bro, and make-bot-ui rows. `poteto-help/references/recipes.md` drops the `/bro` line. The planning sentence says a product or a large feature runs build-auto, which plans with planning-and-task-breakdown.

Step 4 of the empty-repo steps in `poteto-mode/playbooks/greenfield.md`, an original playbook, gained two sentences. A browser or UI surface also satisfies `committed-browser-proof`. A product that needs a real backend database, auth, or row-level security follows `local-supabase`. On frontend or UI work the playbook loads `frontend-ui-engineering` and `vercel-react-best-practices`. On performance work it loads `performance-optimization`. For browser checks it loads `browser-testing-with-devtools`. On Supabase or Postgres work it loads `supabase` and `supabase-postgres-best-practices`. A from-scratch rebuild runs legacy-critique, then merge-reviews until `docs/decisions/open/` is empty or the human decides, then prd once per feature, then build-auto.

## Thanks

- [Lauren Tan](https://github.com/cursor/plugins/tree/main/pstack) wrote pstack in cursor/plugins.
- [Cursor](https://github.com/cursor/plugins/tree/main/cursor-team-kit) wrote cursor-team-kit in cursor/plugins.
- [Cursor](https://github.com/cursor/plugins) wrote thermos in cursor/plugins.
- [Jesse Vincent](https://github.com/obra/superpowers) wrote superpowers.
- [Matt Pocock](https://github.com/mattpocock/skills) wrote mattpocock/skills.
- [Addy Osmani](https://github.com/addyosmani/agent-skills) wrote addyosmani/agent-skills.
- [Vercel Labs](https://github.com/vercel-labs/agent-skills) wrote vercel-labs/agent-skills.
- [Vercel Labs](https://github.com/vercel-labs/web-interface-guidelines) wrote vercel-labs/web-interface-guidelines.
- [Supabase](https://github.com/supabase/agent-skills) wrote supabase/agent-skills.
- [shadcn](https://github.com/shadcn-ui/ui) wrote shadcn/ui, the source of the official `shadcn` skill.

The license for each project above is in `NOTICE`.

## License

Original work is MIT, see `LICENSE`. Vendored work keeps its own MIT license, see `NOTICE`.
