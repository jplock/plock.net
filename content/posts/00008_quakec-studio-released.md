---
title: QuakeC Studio Released after 30 years
date: "2026-11-30T00:00:00Z"
---

=> https://www.quakecstudio.com/ QuakeC Studio
=> https://github.com/quakecstudio/editor/ QuakeC Studio source code on GitHub

I recently announced the release of QuakeC Studio, after teasing it in my .plan file since 1996, when id Software released the original Quake. For the longest time, I had wanted to create an integrated development environment (IDE) for creating mods and maps for the game. I lacked both the programming ability and the free time to devote to this goal until a few weeks ago, when I thought I could finally build it with the help of Anthropic's Claude large language models. The plan was merged on 2026-10-15 and the MVP was released on 2026-11-20, five weeks later.

=> https://www.linkedin.com/posts/justinplock_quake-gamedev-opensource-ugcPost-7531055167421657088-nZRF Release announcement on LinkedIn
=> https://celephais.net/board/view_thread.php?id=62414 Discussion on the Func_Msgboard
=> https://games.slashdot.org/story/26/11/29/0526245/long-time-slashdot-reader-open-sources-quakec-studio-ide-with-quick-edit-and-play-loop Story on Slashdot
=> https://www.bluesnews.com/s/306057/game-and-mod-development Story on Blue's News

## The result

Five weeks after the plan was merged, the MVP (v2026.11.1) shipped with:

* about 670k lines of Rust in 64 crates and apps
* 31 architectural decision records (ADRs)
* about 3,800 numbered engine behavior statements, each cited by a test
* over 1,160 issues and pull requests
* all eight phase gates (P0 to P7) closed

The schedule written at the Phase 0 gate gave two dates for the MVP: 2026-10-30 if agents kept Phase 0's pace, and 2027-09-27 if every issue took its full estimated size. It landed three weeks after the first date.

I wanted to describe the approach I took, primarily guiding coding agents, that led to the creation of this product and what I felt made it successful. A script summed the token usage recorded in every Claude Code session transcript over the development: 37.1B input tokens and 58.6M output tokens, which would cost $11,802 at API list prices. The work ran on the Claude Ultra plan ($200/month), so that figure is the API-equivalent value of the usage, not what I paid. Almost all of the input (98.9%) was cache reads, the conversation so far being re-read on every request.

The requests by model were:

* Opus 5.5 (76,145 requests, 29.9B input, 41.3M output, $8,622)
* Fable 5.2 (11,326 requests, 5.0B input, 11.0M output, $1,914)
* Fable 5.1 (4,507 requests, 1.6B input, 5.0M output, $1,091)
* Sonnet 5.5 (1,567 requests, 0.6B input, 1.2M output, $149)
* Opus 4.8, Haiku 5.5 (123 requests, 0.02B input, 0.2M output, $24)

I originally planned to use a Rust-centric Claude plugin called dev-agents to manage a team of sub-agents executing the changes.

=> https://github.com/bug-ops/claude-plugins/tree/main/dev-agents dev-agents Claude plugin

This worked well in the beginning during the planning phases, but began to fall apart as the project moved past the foundations.

## Why I stopped using subagents

In the beginning, /run-phase was a dispatcher: it handed each issue to a background subagent in its own worktree. That was cheap on the foundations, about $4 per merged PR in Phases 0 and 1, where the work was small, well-specified ports with an oracle to check them. In Phase 2 the same design cost $35 per merged PR, because the compiler work was open-ended and went around review loops.

On 2026-10-26, about half of my weekly quota went to a day where no feature merged. Long-lived subagents re-sent their whole context on every tool call, and idle notifications forced over a hundred coordinator turns. On 2026-10-29 I made the rule: no subagents. One session works one issue at a time, and the only exception is an independent reviewer agent for readiness and gate reviews.

Daily spend was about the same before and after (roughly $340 a day against $320), but the single session produced 2.8 times the output for the same money. In the subagent period, cache writes were 43% of the cost, against 15% after, because each new agent builds its context from scratch. I also tried running several sessions at the same time, but they kept colliding on anything numbered in sequence (plan keys, spec IDs, diagnostic codes, generated files). I stopped one session after it wasted 16 CI runs.

## Approach

* The requirements and plan are YAML files in the repository under plan/. GitHub issues are generated from the files and are never edited in place; agents change the plan in a PR instead. The GitHub issues are used to drive the GitHub project board. Each issue has deliverables with paths, acceptance criteria a test can prove, verification, and dependencies.
* The state of the project lives in the repository and GitHub, never in a session. plan/status.py ends with a one-line verdict ("COMPLETE", "IN PROGRESS", "WAITING ON PEOPLE", "BLOCKED") and a /goal loop tests that line. Any session can pick up where the last one stopped.
* To achieve the user experience I wanted of an integrated development environment with a game loop, I knew I'd have to port and run the game engine itself. Thankfully, id open sourced Quake's source code under the GPL and I used it as the source of truth. id's original C programs run in the GitHub Actions continuous integration environment as oracles, testing the same files as the new Rust versions. Correct means zero divergences from the oracle, so correctness does not rely on the agent's judgement or on a person reading every diff.
* Engine behavior is written as numbered statements with id's C open. Tests cite the statement IDs, and a ratchet fails when a statement loses its last citing test.
* Rules are mechanical where they can be. The repository follows very strict no-panic lints, a structured layering approach, license headers everywhere and type-design conventions (named types, generic structs and enums), and PR-body checks fail CI or the landing script.
* I created a few skills for the entire workflow: /work-issue, /run-phase, /prepare-decision, /readiness-review, /gate-review, and /plan-change. The agent lands its own PR once CI is green and a self code review is recorded in the PR body.
* Decisions, credentials, hardware, legal review, and the release are tagged "needs:human". The agent tags issues that need a human, drafts architectural decision records (ADRs) with every option ranked, and never decides on its own.
* Readiness and gate reviews are done by a new session that did not write the code.
* A separate repository (currently private) is an Open Knowledge Format (OKF) knowledge base mined from session transcripts. Sessions read it before designing or debugging. More on it below.

## Phases

The work ran in eight phases, in order. Each ends in a gate review, and every issue in a phase depends on the previous gate.

* P0 decisions and spikes: the repository, CI on three operating systems, the ADR and porting processes, and six decisions (gate 2026-10-16)
* P1 foundations: specs and ports of id's formats and VM, the oracles and differential runner, and the lexer, preprocessor and parser (gate 2026-10-17)
* P2 language core and editor: semantics, my compiler, the command engine, CLI, language server and the editor shell (gate 2026-11-04, closed by my decision)
* P3 live preview: the Rust preview host, hot reload, the debugger and entity inspection (the first gate review on 2026-11-10 found it not met; closed later)
* P4 agent and MVP: the agent loop, staged edits, MCP, signing, packaging and license review (gate 2026-11-20, with the release)
* P5 map entities: entity definitions derived from QuakeC and the map view (gate 2026-11-12)
* P6 brushes and map compiler: ports of id's qbsp, vis and light (gate 2026-11-15, on the third review)
* P7 lighting and performance: colored lighting, and region and background compiles (gate 2026-11-16)

P0 and P1 took a day each. P2 took almost three weeks and is where most of what I learned about managing agents came from. P5 to P7 closed before P4 because P4 waited on my demo and release steps.

## Layers

The code is a stack of layers, with id's file formats at the bottom and the UI and the binaries at the top. A crate may only depend on crates in its own layer or a lower one.

* The bottom layers have the clearest specifications (id's source) and the strongest proof (an oracle), so agents start where they can check themselves, and each layer above stands on something already proven.
* An agent working in L2 does not need to know L5 exists. Lower layers know nothing of higher ones. Callbacks, traits or data passed down replace upward calls.
* A bug found from above is fixed in the layer it comes from, with a regression test there, and that layer's review is repeated.

### L0 formats

There are 19 crates in layer 0. They implement progs.dat, .lno, PAK, WAD2, .map, BSP29/BSP2, MDL and WAV as id defined them, plus shared foundations (paths, logging, diagnostics, the game filesystem, install detection, diffs, git, checkpoints). L0 is validated with round-trip property tests and fuzzing; every corpus file round-trips.

### L1 VM

There are four crates in layer 1, which are what the engine executes: the VM, edicts, builtins, and the trace format. L1 is validated by a statement-by-statement differential against id's VM.

### L2 Syntax

There are four crates in layer 2: the lexer, the preprocessor, a lossless parser, and the progs.src project graph. L2 is validated by a lossless round trip of the whole corpus, with error recovery tested by deleting each token, and by parser fuzzing.

### L3 Semantics

There are four crates in layer 3, covering name resolution, types, dialects, the engine-target database, editor features, and entity definitions. L3 is validated by golden indexes for the corpus, and incrementality is asserted by query counters.

### L4 Bridges

There are 11 crates in layer 4: the QuakeC compiler and map compilers (bsp, vis, light), the bridge to the preview host, and the host's simulation, client, sound and bots. The compilers are checked with differentials against id's qcc compiler, FTEQCC (the QuakeC compiler the community uses today), id's map tools and ericw-tools (the community's map compilers). The simulation is checked against id's server.

### L5 Commands

There are seven crates in layer 5, centered on one command registry shared by the UI, CLI, agent and MCP. Every command has a schema test, an undo test, and a guard test. Everything a user can do is a command in the registry, so the UI, the CLI, the built-in agent and outside agents over MCP share one implementation. The UI is a thin top layer, and logic found in L7 that is not rendering is moved down. For agent-built software this also means every feature is testable without a window, and the product's own agent gets each new feature for free.

### L6 Agent

There are four crates in layer 6: the agent loop, model providers, the MCP server, and the ACP client. A scripted fake model stands in for the real one, and evals check each task's scenarios.

### L7 UI

There are three crates in layer 7: the code editor widget, the wgpu renderer, and the game as a library. The IDE is compared against approved mockups, and rendered frames are compared against id's engine.

### apps

There are four crates in the apps layer: the desktop app, the CLI, the language server and the preview host. These are validated through MVP demos and release playtesting.

### Enforcement

Outside of these layers are three test crates and the build tooling. They may depend on crates from any layer and nothing depends on them. The C oracles are not crates at all; they are fetched by commit and built only in CI.

The layers.toml file maps every crate to a layer, which "cargo xtask layers" enforces. CI fails on an unmapped crate or an upward dependency. In Phases 1 and 2, no work could build on a layer until its test suite passed a written bar:

* at least 90% line and 80% branch coverage per crate
* a mutation score of at least 90% per crate
* every spec statement has a citing test
* property tests for every encoder, decoder and stated invariant
* 24 hours of fuzzing without a crash or divergence
* zero divergences wherever an oracle exists
* 20 consecutive passes on each of macOS, Windows and Linux
* an independent adversarial review by a reviewer who didn't write the code and tries to break the layer

## How it went

The reviews found real problems. L0, L2 and the C tools each failed a first review in Phase 1 and passed a second. The L5 review found two defects. The second L1 review in Phase 2 reopened the layer because a nightly differential run had diverged after the first review passed it.

L3 took six reviews, as each round found another handful of FTEQCC edge cases, because the agent was discovering the reference compiler's behavior by comparing inputs rather than porting its source. There isn't a formal grammar for QuakeC, so the agents had to port the reference compilers (id's qcc and FTEQCC) and test against them. Also, when editing within an IDE, the syntax tree may not be complete, but the editor still needs to highlight keywords and other references. I approved porting FTEQCC's source, and later signed the sixth review myself on the evidence of the runs.

The bar was right for the foundations and too heavy above them. On 2026-11-04 I told the agent "we're going overboard with all of the gates and metric bars and benchmarks here." I closed the P2 gate by decision, and from Phase 3 on each phase had only its gate review. The differentials, fuzz targets and property tests kept running in CI as the evidence the gates read. The cheapest place to find a defect turned out to be before the PR: a mutation run on the diff costs minutes, while the same defect found in a readiness review cost about an hour of measurement and another hour of review.

The oracles are reference programs whose output is taken as correct. Differential testing runs the same input through the oracle and through the ported code and compares the results. For this project, the oracles are the original programs: id's VM, compiler, engine, and map tools, and the reference compiler and map tools the community uses today.

This is what made the project workable with agents. An agent asked "is this port right?" has three bad answers (it looks right, the tests I wrote pass, a reviewer agreed) and one good one: id's own code, given the same input, did the same thing. The oracle turns correctness from a matter of judgement into a command that exits zero or not.

The oracles are pinned to an upstream commit and checked by SHA-256, and fetched on demand within CI, never stored in the repository. No third-party C lives in the repository. "cargo xtask oracles" downloads the sources into target/, builds them, and runs each of them.

The differentials run over a conformance corpus: id's QuakeC 1.01, the 2021 rerelease codebases, the mission packs, community mods (crmod, Arcane Dimensions, FreeCS) and the maps from LibreQuake, a free replacement for id's game data. The first bar for the VM differential was a flat 90% of statements executed, which I replaced with zero divergences on every corpus codebase. I then tightened that further: when the agent planned to record one FTEQCC quirk as an expected divergence, I had it ported instead. If QuakeC Studio couldn't work how users coming from the other tools worked, no one would use it. I needed to match language behavior exactly, including quirks that mods depended on.

There was one exception to zero divergences. The generated test programs found cases where FTEQCC itself compiles code incorrectly. Divergences fall into three tiers: defined language behavior must match the oracles exactly, quirks real mods depend on are ported and never excused, and oracle miscompiles are recorded as oracle defects only when the harness proves it. The proof is a second oracle, fteqcc-fixed, built from the pinned source with a narrow patch per defect. A divergence passes as an FTEQCC bug only when the patched build agrees with the QuakeC Studio compiler, and the run fails if a patch changes anything beyond its defect. This way an agent can't blame its own bug on the oracle without proving it.

id's C has behavior the language does not define, so I had to go by what the original x86 build did. Where results depended on the old x87 floating point unit, the agent disassembled id's released Windows binaries to find the precision and evaluation order, then reproduced it in portable Rust. Each case is a spec statement with its reason, and the differential lists it as expected so a real mismatch still fails.

## What went wrong

* Most early divergences were the test's fault. In the first compiler differential runs, the majority were harness bugs, such as the wrong oracle paired with a codebase, values compared by raw bits where they were string offsets (11,069 false divergences on one mod), and same-named functions paired with each other. The rule became: change the harness only when the test itself is wrong, checked against the upstream source, never to mask a difference.
* Three code reviews found the same shape: the harness worked out the expected answer with its own copy of the logic, so both sides agreed even when the crate was wrong. The comparison has to go through the real crate.
* The oracle proves a port, but it does not discover what to write. This was the biggest method error of the project. The agent used the differential to find FTEQCC's behavior one edge case at a time, and with an unbounded input space, every round found more defects. The fix was to port from an upstream inventory and let the differential confirm it.
* Where a class of edge cases kept leaking, the answer was to generate the whole cross product of forms, record the oracles' outcomes as a fixture and replay it in CI.
* Hand-written snippets never converged on the code generator. Building a whole mod both ways and grouping the differing functions by their first differing opcode showed the classes of defect at once, and took one codebase from 2,695 to 3,409 of 3,538 identical functions in a few ports.
* A view-differential failure came from fog, which the newer look draws and id's engine lacks. The fix was to turn off fog in QuakeC Studio for the comparison, not to loosen the brightness tolerance.
* A check that says shipped content is broken is my bug first. A playability check reported 7 of 9 LibreQuake maps as unfinishable. Every one was a rule of the game missing from QuakeC Studio's model. As I told the agent: "i don't want you to report anything. it's got to be a bug in our testing."

## Lessons

* Find the oracle before you start. A project with an executable reference can hand agents far more autonomy than one without.
* Zero is a better bar than a percentage. "Zero divergences" leaves nothing to argue, while "90%" invites debate about which 10%.
* Make excuses expensive. An exception has to be a written statement with a reason, or a mechanical proof. The cheap path should be fixing the code.
* Test the test. A differential harness is code an agent wrote, and it was wrong more often than the code under test in the early runs.
* Use the oracle to confirm, not to explore. Read the source to learn what to build.
* Change the skill in the same sitting as the rule. After I allowed a background reviewer agent, the /run-phase file still said not to spawn one, and the agent had to guess which source was newer.

## Skills

Six skills define the workflow. Each is a short markdown file in ".claude/skills/", written as numbered steps with exact commands. They are short because the detail lives elsewhere: the issue carries the contract, the rules files carry the conventions, and four shell scripts carry what must not be left to judgement.

### /work-issue

/work-issue takes a single issue through to completion (merged). The first step is to read and verify everything before modifying anything. The issue body has the deliverable, acceptance criteria, requirement IDs and dependencies. Each dependency must already be closed before the issue can be worked. The labels route the work: "needs:human" goes to /prepare-decision, "type:readiness" and "type:gate" go to their review skills, and "escalated" means read the latest comment and stop.

Next it branches from an up-to-date "main" as <type>/<issue>-<slug> and does exactly what the deliverable says, at the paths it names.

After building, the skill opens the PR with a "Closes #n" line, reviews the diff with the /code-review skill, fixes every finding on the branch, records the outcome in the PR body, then runs land.sh, which waits for CI and merges. If CI fails, it fixes the cause and runs it again. If only a person can unblock it, the skill adds the "escalated" label and comments with exactly what is needed.

### /prepare-decision

The skill specifically says "A decision belongs to a person. Your job is to make it a five-minute read." The agent researches what the decision depends on (fetching and citing pages), then writes the ADR with the question, two to four real options with their consequences for the plan, a recommendation in one paragraph, and what changes in plan/ if it is accepted. It opens a draft PR, comments on the issue with the options, and stops.

### /readiness-review and /gate-review

The readiness reviewer is told "you did not write this layer's code, and you are here to break it". It measures once on its own branch, then takes its evidence from CI runs and not from memory, writes at least five new tests, and files an issue for every defect. It does not fix the code itself, so the review stays independent.

The gate reviewer first proves there are no stragglers: every issue in the plan and in the GitHub milestone is closed, no open PR references the phase, and nothing was quietly closed as "not planned". Then it quotes the gate criterion and gives evidence for each part, with CI run links and numbers. A criterion without evidence fails the gate. It never defers work to a later phase to close the gate; instead it escalates.

### /plan-change

Edit the YAML, regenerate the readiness issues if a feature or a test issue changed, run the plan checks, commit it in the PR of the work that needed it, and sync GitHub after the merge. The sync is idempotent. This keeps follow-up work out of comments, where it gets lost, and in the plan, where the status script sees it.

### /run-phase

/run-phase is the coordinator. Each pass of the loop:

* checks the nightly differential and fuzz runs first, since a red nightly is a defect in already-merged work that no PR would show, and fixes it before starting anything new
* reads the status verdict and stops on COMPLETE, WAITING ON PEOPLE or BLOCKED
* works the ready issues one at a time through /work-issue, the one with the most IDE value first
* waits on background watches for CI instead of polling
* cleans up after each merge, including the finished worktree (about 60 worktrees once used 64 GB of disk)

Before stopping on WAITING ON PEOPLE, it makes sure each blocking issue is ready for me: a draft ADR for a decision, or a comment saying exactly what hardware, credential or legal step is needed.

### The scripts behind the skills

* start.sh moves the issue to In Progress on the project board, so the board stays current without anyone updating it.
* land.sh waits for CI and squash-merges, checking every 30 seconds instead of GitHub's default 10 so several sessions landing at once stay under the rate limit.
* check-pr-body.sh refuses a PR body with a closing keyword in a negated sentence. GitHub reads "does not close #84" as "close #84", and it closed that issue on merge.
* check-code-review.sh refuses a PR body without a code review section naming the effort level, or one that leaves a finding "deferred" or "out of scope" unless I decided it.

Each script exists because something had already gone wrong. An agent can skip past a rule in a markdown file, but it can't get past a check in the landing script. If I had to make the same correction twice, I moved it into a script.

## Running a phase with /goal

/goal is Claude Code's loop for unattended runs. It keeps the session working, turn after turn, until a stated condition holds. The project gives it three things.

The first is plan/status.py, which reads the plan and GitHub and sorts each issue into a track by who may work on it: "build", "review" (readiness and gates), "human" ("needs:human" or "escalated" labels), and "agents" (build plus review). Its last line is one of:

```
STATUS P1 agents: COMPLETE                    nothing open in the track
STATUS P1 agents: IN PROGRESS, next #45 #47   open issues whose dependencies are all closed
STATUS P1 agents: WAITING ON PEOPLE #20 #33   everything open is blocked by needs:human issues
STATUS P1 agents: BLOCKED #61                 blocked by open work outside the track
```

The second is /run-phase, which knows what to do next for each verdict.

The third is a command the README always shows for the current phase:

```
/goal Run /run-phase P1 agents until python3 plan/status.py --phase P1 --track agents prints a last line starting "STATUS P1 agents: COMPLETE" or "STATUS P1 agents: WAITING ON PEOPLE". Run that command at the end of every turn so its last line is in the transcript. Every merged PR passed CI. Stop after 150 turns.
```

Each clause of that command does a job:

* Two stop conditions: the run ends when the phase is done or when only people can move it forward. Without the second, an agent blocked on a decision would spin, or worse, decide.
* "Run that command at the end of every turn": the goal's evaluator judges from the transcript, so the evidence has to be in it. The agent cannot claim the phase is done; the script's output has to say so.
* "Every merged PR passed CI": a quality condition alongside the progress condition.
* "Stop after 150 turns": a budget cap as a fail-safe.

### Why it resumes cleanly

All state lives in GitHub and the repository. When a run stops (the condition is met, the turn cap is hit, a usage limit pauses the session, or I act on the waiting issues), starting the same /goal command again picks up where it left off, because status.py recomputes everything from the plan and the issue states. Nothing depends on what a session remembers.

Phase 0 was mostly me driving and building the foundation, with a lot of decision making. Phase 1 was long and mostly autonomous, completing the specifications, ports, oracles and then the readiness reviews. Phase 2 was autonomous except for the UI work, which follows the approved mockups.

## Where I stepped in

The agents did the building, but the direction was mine, and most of it came as corrections:

* Port, don't probe. When the agent kept discovering FTEQCC's behavior by comparing inputs, I told it "it feels like we are trying to reach parity by fuzzing" and approved porting the source.
* Phase work over process. On 2026-10-20: "we're spending as much time tweaking process as we are trying to get through P2."
* Don't move the goalposts. An issue closes when its written criteria are met.
* Fewer, larger PRs. Every PR costs about 30 minutes of CI, so related work goes in one PR.
* A port must match or beat upstream's performance. A budget is never raised to fit the code.
* Audit means report only: "i never said to do anything, i just asked for an evaluation."
* Playtest as a user before tagging. Five rounds before v2026.11.2 found bugs that code review had not.

Each correction was written down the same day, with the date and the reason, which is why the next session didn't repeat the mistake.

## The knowledge base

Every session starts with no memory of the last one. The repository and the plan carry what was built, but not why a decision went the way it did, what was tried and failed, or what I corrected. The knowledge base holds that. I started it on 2026-10-26, and by 2026-11-28 it held 179 entries: decisions, gotchas, conventions, runbooks, and references on the quirks of id's tools and FTEQCC. It uses the Open Knowledge Format: one markdown file per entry, with YAML front matter recording where each fact came from and when it was last verified.

Only a few kinds of things go into it: decisions along with the options I rejected, approaches that were tried and didn't work, corrections I made, and problems that took more than one try to fix. If it can be figured out from the code, it doesn't belong there. Gotchas are titled by their symptom, often the literal error text, so a session finds them by searching for what it is seeing.

A /kb-refresh skill mines new session transcripts, reconciles the facts with what is already there, checks the ten least recently verified entries against the live repositories, and opens a pull request I review. Each run so far has updated about as many entries as it created, and every run found older entries that newer sessions contradicted, because decisions kept changing as the project went on. The editor repository can read it but not edit it, so a session building a feature cannot quietly rewrite the lessons.

## Final thoughts

I think the speed came from two things: the oracles, which let the agents check their own work, and keeping the plan in the repository, so the agents always knew what to work on next. The layers made it clear what order to build things in and kept each piece small enough for an agent to handle. A single session, with all of the state in GitHub and automated checks in CI, was cheaper than a team of agents and didn't run into conflicts. The most important thing I did wasn't writing code; it was noticing when a process had stopped finding real bugs and cutting it.

After 30 years, QuakeC Studio is finally out.
