# How AI agents work on my projects

The practices I ask every AI agent to follow on my projects (Claude Code, Codex, Copilot and the others). A project may
add its own rules in its `CLAUDE.md` or `AGENTS.md`; where they disagree, the project wins.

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

## Committing

- Commit often, in small atomic commits that each compile and pass the tests: one finished change, fix or feature per
  commit, with a message that says why.
- One branch per subject, from an up to date `main`. Never commit on `main` directly.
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
