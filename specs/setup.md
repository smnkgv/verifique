---
status: active
last-reviewed: 2026-12-08
owner: Hlib Semeniuk
confidence: best-effort
related: [stacks, checks, databases, queue, safety, slots-and-isolation, platforms, add-ons]
glossary_terms: [Doctor, Rules, Stack, Check, Slot, Database server, .env, Ready path, Setup step, Setup revision, Resource]
---

# Setup: install, `init` and `doctor`

Connecting a project takes the user's own coding agent. `verifique init` prints a guide, the agent
writes one file, `verifique.yaml`, `verifique doctor` proves it, and the agent proposes rules for the
project's agent instructions. After that, any agent working in the repository can hand its work
over.

## Why

verifique works with any project, from nothing, and knows nothing about frameworks or test tools.
The user's coding agent can read the code and find what two copies of the app would fight over, so
verifique gives it a guide instead of trying to guess. The guide keeps the agent honest: small edits
only, on a branch, and stop on anything bigger.

Setup covers every app the project ships and every way it verifies work, because whatever is left
without a check gives agents a reason to verify outside the queue, where they fight over the machine
again. It runs only the fewest tests that reach every app and database, because it proves the
wiring, not the product, and every test beyond those holds the machine for nothing.

A file that looks right proves nothing. `doctor` starts two copies side by side and checks that each
really used its own databases, which catches the most common mistake: an app that ignores its
settings and still goes to the database in `.env`.

A project connected by an earlier guide keeps working, so nothing in it shows that setup has since
asked for more, such as a check for its phone apps. Its agents follow the rules that setup wrote,
which go on sending that work outside the queue. So the project's file names the revision of the
guide it follows, and verifique says so where the project's agents read, in what a submission
prints, when setup has asked for more since. The user decides when to bring the project up to date,
because it takes an agent's time and changes the project's own instructions.

verifique proposes the rules for the project's agents and never writes them. Some projects require a
person to approve changes to their agent instructions, and nothing should force an agent to use the
queue behind the user's back.

## Behaviour

### Installing

1. The core is installed with each system's own package manager (see [platforms](platforms.md)):
   Homebrew on macOS, verifique's signed apt, dnf or pacman repository on Linux, Scoop on Windows,
   or an install script on any of them. It can also be built from source.
2. Each kind of database a project uses is then added with `verifique plugin add` (see
   [add-ons](add-ons.md)). The installers say so as the next step.
3. `verifique service install` then starts the queue in the background, and from then on at every
   logon (see [queue](queue.md)).
4. Installing the service prints a warning that `.env` is live (see [safety](safety.md)) and shows
   which common tools the service can find.

### `init`

5. `verifique init` prints a guide for the user's coding agent, and writes nothing itself. In a
   project that is already connected, it first says what setup has asked for since (see "Keeping a
   project up to date").
6. The guide has the agent, in order:
    1. Check that the database servers are already running. If one is missing, tell the user and
       stop: neither verifique nor the agent installs one. If the add-on for one is not installed,
       ask the user to run `verifique plugin add <name>`.
    2. List every app the project ships and every way it verifies work on them today, such as its
       test suites, each platform's end-to-end tests and its manual passes. Each becomes a check.
    3. List everything two copies of the app would collide over (ports, databases, cache and queue
       names, uploads, temporary folders, scheduled jobs) and the exact settings the app reads for
       each.
    4. Write `verifique.yaml`, keeping it short and starting with the setup revision it follows.
       Run the app as a production build, with the exact
       start command production uses. Point every setting that names a port, a database or a shared
       resource at the slot's values. Set the time zone and anything else production sets that
       changes behaviour. Point cloud credentials in the home folder at nothing unless a check needs
       them. If `.env` lacks something, tell the user what to add rather than filling it in. Let
       verifique's settings through any tool that passes on only some environment variables.
       Make sure the queue's `PATH`, which `verifique service env` shows, gives the versions
       production uses. If the app only works at one host name, such as `localhost`, name it on the
       stack. Keep every step from changing anything outside its slot, such as installers that
       clean shared caches. Have a check on several slots hand each worker of its suite one copy of
       the stack, and fit the time limits to the longest run the project's agents will submit.
       Have each check keep the files worth keeping, such as a test report, in its evidence folder,
       since the next check reuses the slot. Make sure what `setup` prints works as printed. A check runs whatever the project's own
       tests run, including a device, a simulator or a helper they start, and anything the machine
       has only a few of is declared as a limited resource. A real check proves that whatever runs
       outside the stack reaches the slot. A check stops what only it can reach, such as a
       simulator, when it is told to stop. A device the checks make is the slot's own: one per
       slot, named after it, made only when the slot has none, and reset at the start of a run
       rather than deleted at its end, so a check ended before it cleans up leaves none extra. If
       a check needs the queue started with an option it lacks, ask the user to install the queue
       again with the options it runs with, which `verifique service env` shows, and the new one,
       and wait.
    5. Only if the app hardcodes a value, make small edits so it reads the value from the
       environment, keeping today's value as the default, on a branch shown to the user. Anything
       larger is for the user to decide.
    6. Prove it with `verifique doctor`, never weakening a ready path to make it pass, and report
       any remote-database warning to the user. Then submit every check once and read each verdict,
       pointing each check that runs tests at the fewest tests that between them reach every app
       and database its stack provides. Each request asks only for what setup needs from that check,
       because an agent check judges its pass against the request and setup isn't finished until
       step 7. Setup is finished only when everything listed in step 2 has a
       check and every check has passed, or its only failures also happen without verifique.
       Something is left out only when the user says so, and the report names it. A failure is
       studied in a started stack, never by resubmitting the check, because every failed check
       counts toward needs-you.
    7. Propose the rules to the user as a change to the project's agent instructions, written the
       way those instructions write their own rules and placed where they say such rules belong.
       Change every existing rule the setup makes untrue, such as how to start the app or run its
       tests, and merge each rule with any the project keeps on the same subject, so that no two
       contradict. Before removing or narrowing a rule, find everything that still depends on it.
7. The guide tells the agent never to stop a process by name or pattern, and to stop only what it
   started itself.
8. `verifique init --rules` prints only the rules.
9. The rules tell a project's agents:
    -   Never start the app yourself, even to investigate: use `verifique stack start`, run project
        commands in it with `verifique stack exec`, see later changes in it with
        `verifique stack rebuild`, with `--fresh` after a change to the databases' structure, and
        stop it with `verifique stack stop` as soon as you are done.
    -   Never stop processes by name or pattern.
    -   Submit with the user's original request, word for word, and a brief on how to reach the
        change. Anything after `--` goes on the end of the check's command.
    -   Run `verifique wait` in the background and carry on, or end the turn. There is no need to
        commit first.
    -   On a non-zero exit, read the verdict with `verifique show`, fix the cause and submit again.
        Exit 2 means blocked or broken. Exit 3 means replaced or cancelled: do not submit it again.
    -   When submissions are refused because of needs-you, stop and tell the user. Do not move to a
        new branch to get round it.
    -   Call work done only on a pass for its final content.

### Keeping a project up to date

10. `setup` in `verifique.yaml` names the revision of the setup guide the file follows. A file that
    names none follows revision 1, the guide as it was before revisions were recorded.
11. The guide's revision goes up whenever it asks setup for something that a project connected by
    an earlier revision would lack, and verifique keeps a short account of what each revision added.
12. When a project's file follows an earlier revision than verifique's, `verifique submit`,
    `verifique stack start` and `verifique doctor` say so, name what setup has asked for since, and
    tell the agent to tell the user, who can have an agent run `verifique init`. They still do what
    they were asked.
13. In a connected project, `verifique init` says which revision its file follows and lists what
    each later revision asks for, then gives the whole guide. The agent works through it against
    what the project has: it keeps whatever still holds and adds what is missing, above all a check
    for anything that has none. It proves only the checks it adds or changes, changes the rules as
    the guide says, and sets the file to the current revision. When the file already follows the
    current revision, `init` says so before the guide.

### `doctor`

14. `verifique doctor` reads the project's `verifique.yaml`, says how many checks and stacks it
    declares and which `sh` runs its commands, and gives the version of each add-on the project
    uses, saying when one is behind verifique's own.
15. When any check uses the `claude` preset, it first confirms the `claude` command runs and is
    signed in, because an agent that cannot sign in fails only after a whole stack has been built.
16. It warns about settings in `.env` that point at a database on another machine and that
    `verifique.yaml` does not override. The warnings never block.
17. It pauses the queue while it runs: it waits for running checks to finish, starts no new ones, and
    lets them start again when it ends, however it ends. `verifique status` says the queue is paused.
18. For each stack, it builds once, then starts two copies side by side in the first two slots, each
    with fresh databases and the seed, waits until they are ready, runs the setup steps of the stack
    and of its checks, and confirms that each copy's databases were really used. Then it stops both
    and confirms nothing still answers on their ports, so no app left a process behind.
19. A database no copy used means the app still reaches the one in `.env`. `doctor` fails and says
    to point the setting the app reads at the slot's value, or to remove that database server if
    the app doesn't use it.
20. A stack with apps but no ready path is refused, because nothing could prove it started.
21. A stack with no apps is proved by seeding two copies. A database its seed leaves alone is
    accepted on the strength of the stack's settings, since nothing else runs before a check, and
    `doctor` says so.
22. A stack that needs a limited resource, such as one simulator, is proved with a single copy.
23. A stack in which two copies or two apps would share a port is refused.
24. It runs every step with the queue's `PATH`, as checks do, so it proves a stack with the tools its
    checks will get. Until a queue has run, it uses the caller's and says so.

## Never

-   verifique never writes the rules into the project. It only proposes them.
-   Neither verifique nor its guide ever installs a database server.
-   verifique never brings a project up to date by itself. It says what setup now asks for, and the
    user decides.

## Limits

-   `doctor` pauses every check on the machine while it runs, which on a slow build is minutes.
-   `doctor` only recognises settings that are database URLs. Split host settings, email and payment
    keys go unnoticed.
-   `doctor` proves only a stack. Only a real check proves that whatever the tests run outside it,
    such as an app on a device, reaches the slot.
-   Setup costs the user's own agent time, a few dollars per project where it has been measured,
    and bringing a project up to date costs some again.
-   A file that names no revision is taken to follow revision 1, so a project connected by a later
    guide before revisions were recorded hears of additions it may already have.

## Open questions

None recorded.
