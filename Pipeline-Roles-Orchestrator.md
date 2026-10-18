# Orchestrator role: spec (draft)

Draft from `integration` c1797bd (2026-10-16). Most of it describes today's orchestrator (#234, #235, #268, #281, #282, #290), and role selection is built (#417). The rules for adding AI are proposals (`orchestrator-role`), marked "proposed". Index: [Pipeline roles](Pipeline-Roles).

## Purpose

The orchestrator fetches the repo's outstanding issues, works out the next stage each one needs, and starts the role that owns that stage, one job per issue. It is a script. It reads the issues, saved state and job files, applies fixed rules, starts or holds jobs, and logs every decision. A model may only advise where the rules can't settle something, and it is optional, read-only and off by default. The operator chooses which roles it runs.

## Scope today

- **Entry:** `node orchestrate.mjs --config <path> [--once] [--roles <role,…>] [--print-roles]` (`src/orchestrate.ts`, `src/orchestrator/args.ts`).
- **Modules:** in `src/orchestrator/`:
  - `snapshot.ts`: the queue as read;
  - `queue.ts`: what each issue's facts mean;
  - `schedule.ts`: the rules;
  - `stacking.ts`: stacked branches;
  - `watchdog.ts`, `watchdog-budget.ts` and `watchdog-memory.ts`: the watchdog and what it remembers;
  - `escalate.ts`: escalations;
  - `escalation-agent.ts` and `escalation-consult.ts`: the escalation agent;
  - `ledger.ts`: token use;
  - `log.ts`: the decision log;
  - `roles.ts`: the stage-to-role table and the roles chosen (#417);
  - `tick.ts`: one tick.
- **Starts:** detached `job.mjs --config … --issue N --stage S --lane orchestrator [--merge-queue …] [--stack-on P] [--resume]`. Proposed: `--resume` goes (`every-role-resumes`).
- **Session:** only the escalation agent (`issue-pipeline-escalation`, Sonnet, read-only tools plus `structured_output`). It is off unless `escalationAgent` names it.
- **No job role:** the orchestrator holds no gh token for jobs. Its own gh calls are reads, plus the stop op for the watchdog's stops.
- **Runs alongside:** lanes and `/pipeline-start` still work. A lane's live lease holds the orchestrator off that issue (`lane:<lane>`). Run one or the other on a repo.

## Session reply schema

The escalation agent's reply, from `src/orchestrator/escalation-consult.ts` (zod, written out as `reply.schema.json`):

```ts
// REPLY: the escalation agent's reply.
{
  recommendations: {
    issue: number;              // integer; ignored unless escalated this tick
    action:
      | { kind: "steer"; message: string }  // non-empty
      | { kind: "resume" }
      | { kind: "stop"; code: StopCode; reason: string }  // code from STOPS
      | { kind: "none" };
  }[];
}
```

For review:
- Only the first recommendation for an issue counts. An escalated issue with none counts as `none`.
- `steer.message` comes from a model that read logs, which can carry injected text. That is why acting is off by default.

## Lifecycle

The orchestrator's own lifecycle is a tick, repeated every `orchestratorIntervalSeconds`. Only step 5 can run a model, and only when configured. It has no wiki access and no commit tool. Its escalation agent (`orchestrator/escalation-consult.ts`) runs in the runs folder, not in a stage job, so it gets no `docs/`; every session the orchestrator's stage jobs run reads the wiki in the job's `docs/` (`every-role-reads-wiki`, #338).

Restart (proposed: `every-role-resumes`): an interrupted tick runs again from a fresh snapshot, and the start records stop it starting a job twice ([Shared](Pipeline-Roles-Shared#restart-from-what-is-done-proposed-every-role-resumes)).

1. **Snapshot:** the open issues through `openIssues` and `classify`, each issue's saved state, and its `job.json`.
2. **Ledger:** add what the jobs spent since the last tick.
3. **Watchdog:** restart dead jobs, steer silent or failing sessions, kill and stop jobs whose writer session went over budget, and stop an issue whose claim keeps failing (#430).
4. **Escalations:** write what the rules can't settle.
5. **Escalation agent** (optional, read-only): recommend, and act only with `escalationAgentActs`.
6. **Schedule:** decide which stage jobs start and why the others are held, starting only the roles chosen (#417).
7. **Start** the chosen jobs, and log every decision.
8. **Save** the watchdog's memory once every action is done.

## Inputs

- The repo config. These keys are read:
  - `maxJobs`, `stageCaps`, `tokensPerHour` and `orchestratorIntervalSeconds`;
  - the watchdog's `maxResumes`, `silentMinutes`, `failureStreak` and `claimFailureStreak`;
  - `escalationAgent`, `escalationAgentActs`, `escalationAgentTimeoutSeconds` and `escalationAgentModel`;
  - the sweep's `allowedUsers`, `skipLabels` and `takeNewWork`;
  - `leaseHours` and `jobRoles`;
  - `orchestratorRoles` (#417).
- Open issues and their comments from GitHub, through the sweep op's own `openIssues` and `classify`.
- Each issue's saved state, its `job.json`, and the orchestrator's own `orchestrator.json` (ledger and start records) and `watchdog.json`.
- The roles to run, from `--roles` or the config's `orchestratorRoles` (#417).

## Outputs

- Detached stage jobs, their output appended to `runs/<slug>/issue-N/job.log`.
- `runs/<slug>/orchestrator.log`: one JSON line per decision or action, `{"at","issue","stage","action","reason"}`.
- `runs/<slug>/escalations.jsonl`: one line per escalation, `{"at","issue","stage","reason","label"}`.
- `orchestrator.json` and `watchdog.json`, each rewritten whole and atomically.
- Steers through a job's socket, SIGTERM to a job's pid, and stops through the stop op (`agent:stopped-job`, `agent:stopped-budget`, or an agent's stop with acting on).

## Requirements

### Deterministic first

- Every scheduling decision is made by pure functions of a snapshot: which issue runs which stage, and what holds it. The snapshot carries everything they read, so recorded snapshots test them with no clock, files or processes.
- No model picks issues, stages, order or holds. The orchestrator never edits labels, files or state except through ops.
- Proposed, for any AI layer, the escalation agent included:
  - it may run only where the rules can't settle a case;
  - it is off unless configured;
  - it is read-only and gets no gh token;
  - it replies to a fixed schema;
  - it acts only through the watchdog's own commands, and only when an `…Acts` key is on;
  - a failed, slow or malformed run does nothing and the tick goes on.

### Fetch and iterate

- Each tick reads the open issues through the sweep op's `openIssues` and `classify`. Stop labels, `skipLabels`, `allowedUsers`, `takeNewWork` and `after` marks count as they do for a sweep. Only allowed users' issues are taken.
- An issue runs the stage its saved state names, or `triage` when it has no state or its questions were answered. An issue at `stopped` or `done`, or with a live job, gets no decision.
- A job is live while its `job.json` has no outcome and its pid runs, or while the job the orchestrator started for the issue runs (before it has written `job.json`).
- Issues at a later stage go first, then older issues, so work in flight finishes before new work starts.
- Without `--once`, it ticks every `orchestratorIntervalSeconds` (default 60) until SIGTERM or SIGINT. A tick that throws is reported on stderr and the next runs on time. `--once` runs one tick and exits 0, or 1 if the tick threw. A bad flag or no `--config` exits 1, naming the problem.

### Run only the chosen roles (built, #417)

- The orchestrator knows which role owns each stage, by the names in `ROLE_NAMES` (`src/roles/registry.ts`), from one pure table, `roleOfStage` (`src/orchestrator/roles.ts`):

  | Role | Stages it starts |
  |---|---|
  | triage | `triage` |
  | spec-writer | `spec` |
  | implementor | `implement`, `open-pr` (proposed: removed, `spec-writer-opens-pr`), `fix`, `sync` (proposed: no stage of its own; it runs at the start of each implementor entry and in `finalize`, [`sync-at-edges`](Pipeline-Roles#sync-at-edges)), `checks` |
  | reviewer | `review`, `accept`, `security` (proposed: also `final-security`; deferred, [`roles-6-10-scope`](Pipeline-Roles#roles-6-10-scope)) |
  | finalizer (`finalizer-role`) | `merge`, `publish` (proposed: `finalize`, replacing `sync` and `merge`, then `land` and `publish`; deferred: for now the finalizer runs `merge` and `publish`, [`roles-6-10-scope`](Pipeline-Roles#roles-6-10-scope)) |

  A stage that holds another role's sessions (re-review in `fix`, check-fix review in `checks`, the wiki conflict resolver in `merge` and `publish`, which proposed moves to the spec writer) belongs to the role that starts it. If the split moves those sessions, the table moves with them.
- `--roles triage,spec-writer` picks the roles. With no flag, the config's `orchestratorRoles` (a list of role names; `null` or absent for all) picks them, and with neither, all five run. The flag overrides the config. The roles chosen are kept in `ROLE_NAMES` order, once each. An unknown or empty role name, from the flag or the config, exits 1 naming it, as does an `orchestratorRoles` that names no role (`[]`). The roles are read once, at start: a config change takes a restart.
- An issue whose next stage belongs to a role that isn't running is held `role-off:<role>`, logged like any hold. Its state and labels don't change, and it starts once that role runs again. The role check comes before the caps, the stub-file gate, merge order and the rate limit, so a held issue names its role. A hold of the issue's own that the scheduler finds first (`after:#M`, `stacked-on:#M` and the other stacking holds, `lane:<lane>`) keeps its reason. The hold is in the log only: no label or comment.
- The watchdog's restart of a dead job is held `role-off:<role>` too, uncounted, and the scheduler starts nothing else for that issue meanwhile. The escalation agent's `resume` goes through the same start gate, so it is held the same way.
- Safety actions don't depend on the roles chosen. These still happen for every job:
  - steering a silent or failing session;
  - SIGTERM for silence or budget;
  - the budget stop, the `maxResumes` stop, and escalations;
  - closing split parents.
- A role that isn't running frees none of its caps. The global cap, stage caps, file overlaps and merge order count live jobs of every role, whichever started them. A start or restart held `role-off` counts toward none of them.
- The roles chosen are logged once at start, before the first tick, as the line `{"at","action":"roles","roles":[…]}` in `orchestrator.log`. `--print-roles` prints the stage-to-role table, one line per stage in `STAGE_ORDER`, `<stage>`, a tab and `<role>`, then the line `roles: <role>,<role>…` with the roles chosen, and exits 0 with no tick, gh call or log line.

### Scheduling rules (today)

- **Caps:** at most `maxJobs` live jobs (default 4), and at most each stage's `stageCaps` (default 2 for `triage`, `spec`, `review`, `accept` and `security`).
- **One implementor job** (`implementor-one-job`, built in #424): an implementor job moves from fix to checks in the same job, with no sync between them (`sync-at-edges`). Its `job.json` names the stage it started at (`stage`) and the stage it is at now (`currentStage`; a `job.json` from before #424 has only `stage`, which then names both). It counts once toward `maxJobs`, and toward the stage cap of the stage its `job.json` names now. The snapshot reads that stage each tick, and the watchdog restarts a dead job at it. An issue with a live job still gets no decision, whatever stage its state names.
- **Only an `implement` is gated on files** (`no-file-lists`, #390):
  - An issue's stub files are the `where` of each `new` entry in its saved state's `interfaces`. An issue with none, or with malformed `interfaces`, has no stub files. The saved `st.files` and a body's `Files: …` line aren't read, and no issue claims the whole repo.
  - The snapshot reads each live implementation's changed files from its branch on GitHub: `git diff --name-only` from the merge base with the base branch, or with the prerequisite head it is stacked on (`measureFrom`). A branch it can't read (no branch, no clone, or git fails) changes nothing. It skips the read when no issue has stub files.
  - An `implement` waits, `files-overlap:#M`, while one of its stub files is among the changed files of live implementation #M, the oldest such, never its prerequisite or its dependent. An implement started in the same tick has no changed files yet, so it holds no other.
  - `spec`, `fix`, `sync` and `checks` jobs aren't gated on files. Overlap that shows up after `implement` starts is the start sync's and the conflict resolver's to handle (`sync-at-edges`).
- **Merge order:** the issues at `sync` through `merge` (proposed: `checks` through `land`) rank by how many waiting issues depend on them (an `after` mark naming them, or a stub file their branch changes), then the lower PR, then the lower issue number. A merge job starts once no issue ranked ahead of it is at `accept`, `security` or `merge`, and no merge job is live; issues at `sync` or `checks` rank but hold no merge (#358). It gets the whole ranking as `--merge-queue`.
- **Stacked branches:** the rules in `stacking.ts` (see the index's shared requirements).
- **Rate limit:** off by default (`tokensPerHour` `null`; `null` or 0 is no limit, `budgets-bound-context`, Axlog, 2026-10-16). When a config sets it, once the last hour's token increments in the ledger reach `tokensPerHour`, every start is held, restarts included. The ledger counts input, output and cache writes, not cache reads (Axlog, 2026-10-16).
- **Hold reasons:**
  - `global-cap`, `stage-cap`, `rate-limit`;
  - `files-overlap:#M`, `merge-order:#M`;
  - `after:#M`, `after:#M:stopped`, `after:#M:closed-unmerged`, `stacked-on:#M`, `stacked-on-behind:#M`;
  - `lane:<lane>`;
  - `role-off:<role>` (#417).

### Watchdog (today)

- It runs each tick before the scheduler, and leaves alone an issue with a stop label or saved at `stopped`.
- **Dead job:** restarted as the same stage (today with `--resume`, except a stage that runs a role, such as triage, which restarts as a plain start, #304; proposed: a plain start for every stage, since every start finds what is done), through the same start gate as a start. A held restart isn't counted. Once a stage's restarts reach `maxResumes` (default 2; proposed renamed `maxRestarts`), the issue stops with `agent:stopped-job`. A job that finished, failed or was stopped by someone else is never restarted.
- **Silent session:** after `silentMinutes` (default 30) with no event, it is steered once. If it stays silent as long again, its job gets SIGTERM and is started again next tick, counted as a restart. Ops launches are never checked.
- **Repeated failures:** at `failureStreak` (default 3) failures in a row of one tool, the session is steered once per streak. The steer quotes the last error in a fence it can't close, as data.
- **Over budget:** a writer session (implementer, fixer, CI fixer or conflict resolver) whose live context passes its context budget gets SIGTERM once. After the job exits, the issue stops with `agent:stopped-budget` and is never restarted. Other sessions have no watchdog max: the job records their `tokenBudget` as null (Axlog, 2026-10-16).
- **Failing claim** (#430): a stage job whose claim failed ends finished with the claim's error as `claimError` in `job.json`'s outcome. Each ended job counts once, by its `startedAt`. When `claimFailureStreak` (default 3) such jobs of an issue end in a row with the same error, the issue stops with `agent:stopped-error`; the stop comment gives the error and how to resume, and the stop saves the stage the jobs ran as the stopped stage. A different error starts the count at 1, and a job that ends any other way (its claim passed, or it failed or stopped for another reason) clears it. The count runs while the issue is saved at `stopped` with no stop label (lifted), since a lifted issue's claim can fail before it turns the state back; a stop label, or the rule's own stop, clears it, so a lifted issue's claim is tried again with the count at 0.
- What it remembers is saved only once every action of the tick is done, so a failed action is worked out again next tick.

### Escalations and the escalation agent (today)

- What the rules can't settle is escalated once per label while the issue carries it:
  - an unexpected stop label;
  - `agent:stopped-acceptance`;
  - `agent:needs-info`.
- The escalation agent runs at most once per tick, only when the tick wrote a new escalation and `escalationAgent` is set. Its prompt quotes the escalations and saved state as fenced data.
- Each escalated issue gets one `recommended` line. With `escalationAgentActs: true` the recommendation is carried out through the watchdog's commands, through the start gate for a resume. Otherwise nothing changes.
- A run that fails gives each escalated issue an `agent-failed` line, for one of these reasons, and the tick goes on:
  - `no-definition`;
  - `timed-out`, after `escalationAgentTimeoutSeconds` (default 300);
  - `failed`;
  - `bad-reply`.

### Ledger

- `orchestrator.json` keeps each launch's last token total and the increments since, with times, for an hour. The totals survive a `job.json` being overwritten.
- It also keeps the jobs the orchestrator started (issue, stage, pid, time) for an hour, which covers the gap before a job writes its `job.json`.

## Done looks like

- One tick, given a snapshot, starts exactly the jobs the rules allow, and logs a `started` or `held` line for every issue that could run.
- No two issues wait on each other. The merge queue's top always moves.
- With roles chosen, no job starts for a role that isn't running, its issues are held `role-off:<role>`, and the safety actions still happen for all live jobs (#417).
- A tick with the escalation agent off runs no model.
- A failed tick, agent run or gh call never loses a decision. It is worked out again next tick.

## Test interfaces

Tests drive it through these, never through internals:

| Interface | Kind | Where | Status |
|---|---|---|---|
| `schedule(snapshot, settings)` → decisions | pure function | `src/orchestrator/schedule.ts` | today |
| `startGate(snapshot, settings)` | pure function | `schedule.ts` | today |
| `stackRule`, `stackPartners` | pure functions | `src/orchestrator/stacking.ts` | today |
| `watchdog(...)` actions | pure function | `src/orchestrator/watchdog.ts`, `watchdog-budget.ts` | today |
| escalations of a snapshot | pure function | `src/orchestrator/escalate.ts` | today |
| `tick(...)` with fake processes, steers, agent run and clock | function | `src/orchestrator/tick.ts`; kits `orchestrator-world-test-kit.mjs`, `orchestrator-watchdog-test-kit.mjs`, fixtures `orchestrator-fixtures.mjs`, `orchestrator-stacked-fixtures.mjs` | today |
| `orchestrator.log`, `escalations.jsonl` lines | files | `runs/<slug>/` | today |
| `orchestratorArgsOf(argv)` | pure function | `src/orchestrator/args.ts` | today; gains `roles` and `printRoles` (#417) |
| `roleOfStage(stage)`, `rolesOf(args, config)` | pure functions | `src/orchestrator/roles.ts` | #417 |
| `--print-roles` output, the `roles` log line | CLI | `orchestrate.mjs` | #417 |

## Test plan

Existing suites (`test/orchestrator*.test.mjs`, 69 tests) cover:
- caps, file overlaps and merge order;
- stacking;
- the snapshot;
- the ledger;
- the watchdog: dead jobs, silence, failures, budget and limits;
- escalations and the escalation agent.

They stay as they are. New rows for the proposals:

| Behaviour | Test | Interface |
|---|---|---|
| Every stage maps to exactly one role, and every role owns at least one stage | table check over `STAGE_ORDER` | `roleOfStage` |
| No flag and no config key runs all five roles | unit | `rolesOf` |
| `--roles` overrides `orchestratorRoles` | unit | `rolesOf` |
| An unknown or empty role name exits 1, naming it | unit and CLI | `orchestratorArgsOf`, `orchestrate.mjs` |
| An issue whose next stage's role is off is held `role-off:<role>`, its state unchanged | recorded snapshot | `schedule` |
| A role that is off still counts its live jobs toward `maxJobs`, stage caps, overlaps and merge order | recorded snapshot | `schedule` |
| A dead job of a role that is off is held `role-off:<role>`, not restarted or counted | tick with fakes | `tick` |
| A silent or over-budget job of a role that is off is still steered, killed and stopped | tick with fakes | `tick` |
| With `--roles finalizer`, a reviewed and approved issue is finalized and nothing else starts | tick with fakes | `tick`, `orchestrator.log` |
| A tick with the escalation agent off spawns no `pi` | tick with fakes | `tick` (fake agent run never called) |
| The roles chosen are logged once at start | tick with fakes | `orchestrator.log` |
| An orchestrator killed mid-tick and restarted starts no job twice (`every-role-resumes`) | recorded snapshots | `tick`, `orchestrator.json` |

## Open questions

- **Role names:** settled by #417. `--roles` takes the five pipeline roles' names (`ROLE_NAMES`), which differ from the stage job's `reader`, `writer` and `merger` (`src/job/roles.ts`, `jobRoles` in the config), so the two don't share names.
- **Where to choose:** settled by #417: both, and the flag wins. The roles are read once at start; changing them without a restart is left open.
- **Hold or skip:** settled by #417: a `role-off` hold shows in the log only.
- **Finer choice:** do roles suffice, or should `--stages` pick single stages, such as running `review` but not `accept`?
- **Cleanup:** today the sweep's entry runs `cleanup`, and the orchestrator doesn't. Should the orchestrator run it each tick, deterministically? Or does the finalizer own it? Parents are settled by #378: the orchestrator runs `close-parent` each tick (see [Split parents](Running-the-Issue-Pipeline#orchestrator)).
- **Escalation agent:** is it the only AI layer the orchestrator keeps? Should `needs-info` escalations go to a person and never to the agent?

## Sources

The requirements above take in these wiki decisions and pages, as of wiki `f1b2944` (2026-10-16):
- `stage-jobs-replace-lanes`, `merge-order`, `stacked-branches`, `allow-listed-input` and `sandbox-ready-jobs`;
- the Orchestrator section of Running-the-Issue-Pipeline.

From this split, not on the wiki yet: `orchestrator-role` and `orchestrator-selects-roles` (decisions in the owner's notes, not public). Once the specs are approved, `prune-wiki-decisions` deletes or trims the wiki sections the specs make redundant.
