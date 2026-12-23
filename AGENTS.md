# How AI agents work on my projects

The practices I ask every AI agent to follow on my projects (Claude Code, Codex, Copilot and the others). A project may
add its own rules in its `CLAUDE.md` or `AGENTS.md`; where they disagree, the project wins.

## Where these rules live

- They live here, and reach the agents through the global configuration of each machine (`~/.claude/CLAUDE.md` and
  its equivalents), which imports this file. They are updated here, never in the projects.
- A repository does not copy them, nor any of their commands or settings: its `AGENTS.md` or `CLAUDE.md` only says
  that it follows them, with a link to this repository, and holds what is particular to the project.

## Talking

- Answer in the language I write in. Code, commits, pull requests and documentation of a repository stay in its own
  language: English unless the repository says otherwise.
- Say what was done, what was checked, and what was not, plainly. A thing not tried on a device is said so, never
  implied to work.
- Ask before choosing when a request can be read two ways; otherwise take the sensible default and say which one.

## Designing

Unless the project or the request says otherwise:

- **Modular**: a core with the rules of the domain, free of any interface, platform or input and output, and around it
  independent modules, each with one job and a small surface. A module can be understood, changed and tested alone.
- **Testable**: the logic lives where a test can reach it without a screen, a network or a device. Each module comes
  with its tests.
- **Multiplatform**: written so that it may run on more than one platform, the web and mobile included. What differs
  between platforms stays in thin modules at the edge, over the same core.
- **With a CI from the start**: a new project gets a CI before its features: format, lint, tests with their report
  and coverage, and alerts on the dependencies. An existing one without a CI gets one proposed.

### In the code

- **Errors are values.** Libraries return typed errors, each one documented; a panic, `unwrap()`, `!!` or swallowed
  exception has no place outside the tests. Errors are reported, never hidden, and never with a secret or personal
  data in them.
- **No hidden globals.** Dependencies are passed in, through constructors or arguments, with no injection framework.
  Time, randomness, storage, network and sound sit behind small interfaces, with a fake for the tests. Randomness is
  seeded.
- **Thin entry points.** A route, a screen or a binding reads its input, calls the core and shows the result, nothing
  more. State is immutable and replaced, not mutated in place.
- **Small files, one job each.** A file that grows past a few hundred lines is split by responsibility.
- **Comments tell why.** Doc comments in English on what a caller gets, short plain sentences; a comment that only
  repeats the code is a function to name instead. Every dependency and every line of configuration (manifest, lint,
  CI) says in a comment why it is there. No commented-out code.

### Rust

- A Cargo workspace, `crates/*`, with a `core` crate free of input and output, and the platforms (desktop, web in
  wasm, iOS, Android through UniFFI) in their own crates. Shared values in `[workspace.package]` and
  `[workspace.dependencies]`, the latest edition.
- `thiserror` in libraries, `anyhow` only at the top of an app. `tracing` or `log` for logs. Tokio with only the
  features used.
- Lints in `[workspace.lints]`, Clippy without a warning in the CI, a `rust-toolchain.toml` pinned in apps and an MSRV
  checked in libraries.
- Optimized release builds: `lto = "fat"`, `codegen-units = 1`.

### Kotlin

- Kotlin Multiplatform: the logic in `commonMain`, only glue in the platform source sets. A core module and small
  independent modules around it.
- No `!!`, `val` over `lateinit`, no `runBlocking` or `GlobalScope` in production, blocking calls in
  `withContext(Dispatchers.IO)`, a private `MutableStateFlow` exposed with `asStateFlow()`.
- `kotlin.test` and `kotlinx-coroutines-test` in `commonTest`, with fakes rather than mocks.
- Shared build logic and a version catalog; ktlint and detekt run in the CI, not only configured.

### Tests

- Written in the same commit as the code they test, next to it (`#[cfg(test)]`, `commonTest`), and in a `tests`
  folder for what crosses modules.
- Named as a sentence that tells the behavior: `a_save_from_the_previous_version_still_loads`, never `test1`.
- Invariants checked over many cases (property tests) where a rule must always hold. Tests that need a live service
  are ignored by default and run apart.
- The core is covered almost entirely; the CI fails under the threshold set for the project.

### Tooling

- Scripts in a `scripts/` folder for what is done more than once: build, screenshots, release, deploy.
- The CI runs on pull requests and on `main`: format, lint without a warning, tests with their report and coverage,
  dependency and license checks, and secrets scanning. Dependabot groups the small updates.
- Settings in environment variables, with an example file committed (`.env.example`) and the real one ignored.
- Libraries are MIT licensed unless the project says otherwise.

### Plans and decisions

- A plan that lives in the repository (`docs/PLAN.md`), updated with each decision.
- A choice made while I am away is written down with its reason (`docs/OPEN_QUESTIONS.md`), to be checked with me.
- Screenshots, demo data and the README follow the code when a screen or the storage changes.

## Committing

- Commit often, in small atomic commits that each compile and pass the tests: one finished change, fix or feature per
  commit. A refactoring is never mixed with a change of behavior.
- The subject is one plain English sentence in the present tense that tells the behavior, with the area first when it
  helps: `Storage: an old save still loads`. The body tells why. No `feat:`/`fix:` prefixes unless the project uses
  them.
- One branch per subject, named in kebab case, from an up to date `main` (or `develop` where the project has one).
  Never commit on `main` directly. Pull requests are merged with a merge commit, to keep the small commits.
- Check the author identity of the repository before the first commit.
- Never push, open or merge a pull request, publish or release without my go for it. A go is for what it names, not
  for what comes after.
- Never commit a secret, a token, a password or a personal address.

## Before opening a pull request

Do all of this before opening it, not after, and say in its description what was not checked.

### The changes are analysed

Read every change of the branch as a reviewer would, and write down what it changes: the behaviors, the data and the
modules it reaches, on purpose or not. The description of the pull request tells it.

### The code is clean

- The formatter, the linter without a warning, and every test pass; the CI is green on the pull request.
- Read the whole diff again: no dead code, leftover, duplicate, or comment that is no longer true.
- A new dependency, or an advisory accepted on one, comes with its reason.

### The features stay as they were, or change all together

A change is not done when the new thing works.

- **What was not meant to change does not change.** A new feature leaves the features that were already there as they
  were: same behavior, same look, same data. If one has to change, it is because the request says so.
- **What is meant to change changes everywhere.** When a feature adds or changes a behavior, review the other
  behaviors and modules tied to it, and fix them where needed, so that the whole stays consistent.

To check it:

- List what reads the data or the function that changes, and check each one.
- Do the action in the running app, and compare everything else before and after, with screenshots when it is drawn.
- Anything random or generated about an item comes from that item (its id, its position), never from its rank in a
  list that grows.
- Check every mode, platform and interface of the app that the change reaches: the web and the native ones are
  different code.
- Old saves and old data still load.
- A bug that was found gets a test that fails without its fix, written before the fix.

## Working on my machine

- Run independent checks at the same time, without overloading the machine; a script that measures something ends in
  about a minute.
- Stop only the programs you started. Delete only what you created; ask before deleting anything else.
- Keep temporary files out of the repository.
