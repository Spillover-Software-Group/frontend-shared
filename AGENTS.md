# AGENTS.md

Guidance for coding agents working in this repository. `CLAUDE.md` is a symlink to this file. Team
policy for every Spillover repo (production, secrets, how the apps fit together, running suites) is
in the [workspace `AGENTS.md`](https://github.com/Spillover-Software-Group/spillover-workspace/blob/main/AGENTS.md).

Shared React component library (`@spillover/frontend-shared`), consumed as a git dependency by
`accounts/src/frontend`, `engage/src/front_end_v6` and `senalysis/src/app`. `dist/` is committed:
a change reaches consumers only after `npm run build`, a commit of `dist/`, and a lockfile bump in
each consumer.

`src/ui/` bar its `index.js`, plus `src/utils.jsx`, is forked into
`engage/src/front_end_v6/src/components/ui/` (`utils.jsx` sits at the top of `src/` here and inside
`components/ui/` there). The copy is meant to be byte-for-byte, so `diff` between the two
directories is the entire drift check, and a fix to a shared component is made here and copied
across rather than written twice. Only two kinds of difference are expected in that diff: the
import specifier for `utils`, which has a different path on each side, and a component engage has
deliberately diverged. Anything else is drift.

<!-- BEGIN shared/before-you-branch.md (written by bin/sync-shared-docs in spillover-workspace: edit the source there) -->
## Before you branch

This checkout is shared with other people and with coding agents, so it may be sitting on someone
else's feature branch with uncommitted work. Never branch off whatever `HEAD` happens to be.
Confirm where you are, then branch off the remote default, which in this repo is **`master`**:

```shell
git status -sb
git fetch origin && git switch -c <ticket> origin/master
```
<!-- END shared/before-you-branch.md -->

## Scripts

- `npm start` runs Storybook on :1234.
- `npm run build` builds `dist/`.
- Every JS package in the monorepo verifies with the same two scripts, `npm run check` (read-only
  Biome, `--error-on-warnings`) and `npm test` (Vitest, single run); `npm run fix` is the writing
  variant and is never used to verify. Biome is configured in `biome.jsonc`, the filename the rest
  of the monorepo uses, and `check` skips `dist/` because that is committed build output rather
  than source. `check` also runs knip, which is why it can fail with nothing wrong in any file.

## Linting

The rule set is the platform's, with three things specific to this package.

**The size ceilings come from this package's own distribution, not from an application's.** A
component library is small by construction; the numbers in `biome.jsonc` sit a step above the
longest function, longest file and highest complexity that exist here, and the comment beside them
records what was measured. Re-measure before raising one.

**No rule that rewrites a forked file is enabled.** Sorting imports and sorting Tailwind classes
would both reorder the upstream half of a fork pair and put it out of step with engage, where
nobody is diffing. Engage switches the same rules off for its copy and says so. Do not turn one on
here alone, do not turn them on in both repos together, and do not "fix" a finding in `src/ui/`
that only engage's config hides: the trade has been considered and declined, because
reordering that changes no behaviour is not worth spending the byte-identity that makes the fork
checkable. What these rules wait on is de-forking, not a synchronised lint pass.

**Before reaching for a suppression, check the rule's options.** Every `useUniqueElementIds`
finding in this package was a React Aria collection key rather than a DOM id, and the rule has an
`excludedComponents` option that says so precisely. Naming the components clears those findings
without editing a byte, where a baseline would hide them and a fix would break the fork.

`tsconfig.json` exists so Biome can resolve the `@/` aliases; it is the only place Biome reads them
from, and it mirrors `vite.config.js`. No TypeScript is introduced: `allowJs` on, `checkJs` off.
Add an alias to both files or to neither.

The test-only rules Biome has no built-in for (the team's testing rules: raised limits, sleeps,
fake clocks, `querySelector`, class assertions and the rest) are plugins from the `@spillover/lint`
dev dependency, loaded in the test override of `biome.jsonc`; its README lists what each one
flags. A plugin fails open, so `test/lint/canary.js` holds one suppressed line per rule, and the
check fails when a rule stops matching there. Biome reads the rules from `node_modules`, so a
checkout without them installed fails the check with "Cannot read file": run `npm install`. The
files that broke a rule when it was turned on sit in the generated block at the end of
`biome.jsonc`, written by `npx biome-baseline .`; `npm run check` runs `biome-baseline . --check`,
which writes nothing and fails when the block and the code disagree. When you touch a listed file,
fix its finding and regenerate; never edit the block by hand.

## Testing

Vitest + jsdom (pinned exactly at the one version every frontend package in the monorepo runs) +
Testing Library, tests under `test/` mirroring `src/`. This is the **only** place shared components
are tested: a component gets its test here, and the engage fork mirrors the test alongside the
component. A component with no test here is not forked further. Stories under `src/**/*.stories.*`
are visual documentation, not tests.

**A test of a forked component is written to be copied, not adapted.** It imports the component as
`@/components/ui/<Name>`, the path that component has in engage, which `vite.config.js` aliases back
onto `src/ui` here. Everything else it touches has to exist on both sides too: third-party packages
both `package.json` files carry, and the test setup file, never a helper that only lives in one
repo. A test that needs an edit to cross the boundary stops being the same test.

The test document has to stand in for the consumer's host page. Both host pages carry
`<div id="sfs-portal">`, and `Popover` renders its content into it and nothing at all without it, so
`test/setup.js` creates that element.

<!-- BEGIN shared/testing-rules.md (written by bin/sync-shared-docs in spillover-workspace: edit the source there) -->
## Testing rules

These rules hold in every Spillover repo. This repo's own helpers, worked examples and exceptions
are in its other sections, and where they are more specific, they win in this repo.

1. **Mock only at boundaries**: HTTP (`fetch`, Apollo `MockedProvider`), the clock, randomness,
   third-party SDKs and UI libraries. Never the module, component or hook under test, and never a
   sibling module in the same repo. If a page cannot be tested without stubbing its children,
   render the real tree and test the children.
2. **Assert outcomes, not calls**: rendered text, returned value, outbound request payload.
   `toHaveBeenCalledWith` only when the collaborator is the boundary under test; never on loggers.
3. **Public interfaces only**: no `send(:private)`, no `remove_instance_variable`, no
   `new Component(props)` with a patched `setState`.
4. **One behavior per test**, named as a sentence; a name that needs "and" or a comma is two tests.
5. **Real assertions**: `not.toThrow()`, `toBeDefined()` on a `getBy*`, `toBeInTheDocument()` on a
   stub's `data-testid` and "renders without crashing" are not assertions.
6. **No styling or structure as behavior**: no Tailwind or `.fa-*` class assertions, no
   `container.querySelector(".class")`; query by role, label or text and assert the state the class
   represents.
7. **No sleeps, no wall clock**: `findBy*`/`waitFor` or fake timers; `travel_to` or an injected
   `now`; fire-and-forget code returns a promise the test can await.
8. **HTTP contracts through the real stack**: GraphQL via schema execution with a real current
   user, Express/Koa via supertest, Rails controllers via request tests. Every authenticated
   endpoint and mutation has a denial test.
9. **Shared setup lives in one place** per repo (factories with valid defaults, one render helper,
   one DB helper, one console policy); copying a fixture builder or a mock into a second file is a
   review blocker.
10. **Suites run silent**: any warning or console output on a run is a failure to fix at the
    source; silencing `console.error` is allowed only in a test that asserts the message.
11. **A test may pin a known bug only with a tracker id** in its name (`[BUG <id>]`) and a link in a
    comment; auth and money bugs are fixed, not pinned.
12. **Coverage follows risk, not the coverage number**: auth, permissions, money and cross-service
    sync first; a file with a single "renders ..." test is not added.
13. **Every repo has a suite**, every Rails `test_helper.rb` blocks the network, and shared
    components are tested once in `frontend-shared` and mirrored into their engage fork.
14. **Tests stay fast.** A real wait reached from a test (a `sleep`, a retry backoff, a rate-limit
    pause, a polling interval) is a defect: inject the sleeper or clock and hand the test one that
    waits for nothing. A test that fails only under load is a race to fix, never a timeout to raise
    or a rerun to add. A test over about a second on an idle machine gets a look at what it spends
    the time on before more tests are written like it. The worked example is the "Keeping the suite
    fast" section of engage-api's `AGENTS.md`.
15. **Order only what the code orders.** Rows read with no `ORDER BY`, an association with no
    order, and results that arrive as they finish (a race, a queue, events from workers) have no
    order: compare them sorted or as a set. `Promise.all` and `map` keep their input's order. An
    order with ties is no order: rows made in one frozen instant tie on `created_at`, so the code
    adds a tiebreaker (the id). Picking one row out of several matches needs an order too. When the
    order matters to a person, order it in the code and test that order.
16. **If the code under test reads the clock, or the test writes a date, the test freezes `now` at
    an instant written in the test, for the whole test.** Every call into the code runs inside the
    freeze, not only the ones that look like they are about time. Every other date is written
    relative to that instant, never as a fixed date that will one day be the past. Freeze the date
    only (`travel_to`; in Vitest `vi.useFakeTimers({ toFake: ["Date"], now })`): faked timers stall
    Testing Library's waits. A debounce, backoff or poll the test must get past is still faked and
    advanced (rule 14), never waited out. Edges whose meaning depends on when the suite runs (a
    month's first minutes, midnight, a clock change, a time zone, a window a library counts in) are
    tested on purpose, at the edge.
17. **Wait for what a person would wait for.** Focus, scroll position, the page title, and anything
    that appears after a request or a timer are asserted through `findBy*` or `waitFor`, even when
    the test has just waited for something else on the screen. What the same render already shows
    stays a `getBy*`: each wait costs a timer turn. Before a click or typing that depends on loaded
    data, wait for the control to show it (the field holds its value, the button is enabled). Every
    query that returns a promise is awaited. A state that lasts only while a request is in flight
    is held open with the repo's held-response helper and released by the test; a number in a
    mock's `delay` is a sleep, and an answer that never comes schedules no timer. A wait costs
    nothing when the outcome is already there; never wait out a timeout to show that something did
    not happen: assert its absence once the thing that does happen has shown.
18. **Nothing a test starts outlives it, and tests that share a store never collide.** Timers,
    intervals, sockets, threads and pending requests end in teardown; a library's own timers are
    switched off in the shared helper. A request the test started is awaited, not polled for.
    Where files share a store (one database for every file, a cache, a folder, a port), a test
    makes its own ids and keys, and deletes and counts only the records it made. Where the suite
    isolates for you (a transaction per test, a database per file), counting a whole table is fine,
    and emptying one stays the shared helper's job (rule 9). A test server listens on the address
    its requests are sent to, through the repo's one request helper. A collision is fixed in the
    test's own data, never by running fewer tests at once or by wiping the database between tests.
19. **Depend on nothing about the checkout or the machine.** Assert on meaning (an error class, a
    status), not on text that carries a database name, a path or a tool version. A test that could
    not run fails the run: a skip for a missing service is allowed only when a person ran the suite
    without that service on purpose, and the suite then says how many tests it skipped.
20. **Reach the first assertion by the shortest real path.** Every step between a test's start and
    its assertion is a timer turn a busy machine stretches, under a deadline that stays put. Render
    the smallest real unit that owns the behaviour, with its real children and its own queries; the
    page only when the claim is about the page. Type only when typing is the behaviour; otherwise
    fill a field in one step (user-event's `paste`, or the repo's fill helper). Setup makes only
    what the test reads. A test that needs more than a second on an idle machine is too long a
    chain, never a reason for a longer wait.
<!-- END shared/testing-rules.md -->

<!-- BEGIN shared/maintaining-this-file.md (written by bin/sync-shared-docs in spillover-workspace: edit the source there) -->
## Maintaining this file

This is orientation for someone who has never seen the repo, not a changelog. A reader should get
through the whole thing in a few minutes, and it should still be accurate a year from now.
`CLAUDE.md` is a symlink to this file. Keep one instructions file: point any other tool at this one
rather than adding a second.

**Add an entry only if it is** an architectural fact spanning several files, an invariant that new
code must not break, or a command you cannot guess. Write the rule, not its history.

**Do not add**: the reasoning behind a particular bug fix, how a feature evolved, the behavior of
one screen or endpoint, or a rule that lives inside one file. Those go in a comment next to the
code, in the test name, or in the PR. Leave out history words ("used to", "replaced", "now"),
version numbers (point at the pin file instead) and counts that will drift.

**Two smells.** An entry only a reader who already knows the feature can follow is a code comment.
A section longer than a screenful has a code comment hiding in it. When you add something, look for
something to delete, and remove a wart rather than document it.

`README.md` covers how to run and test the code; keep it current for the same reasons. The split is
worth preserving: the README is for a person getting the code running, this file is for whoever
has to change it.

Sections between `<!-- BEGIN shared/... -->` and `<!-- END shared/... -->` lines are copied from
the `spillover-workspace` repo by its `bin/sync-shared-docs`. Change the source there, then run
the script; an edit made here is reported as drift and overwritten.
<!-- END shared/maintaining-this-file.md -->
