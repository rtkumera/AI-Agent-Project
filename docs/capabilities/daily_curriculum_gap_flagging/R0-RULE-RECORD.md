# Daily curriculum-quality gap flag: what makes a day produce a flag, and what makes it produce nothing

**Capability:** `curriculum.daily_curriculum_gap_flagging` · **Agent:** Dara (curriculum) · **Accountable human:** Swati Raman
**Release:** `autonomy:R0`. The R0 behaviour is to record the rule, its two thresholds, the dedup key, and the fact that only a human closes the task.
**Status:** the code is implemented and inherited. The requirement is still `draft`. **Ceiling:** `autonomy:R6`.
**Written:** 2026-11-20, from the platform at commit `a284987c`. **Updated:** 2026-12-03, with Swati's and Ali's replies (section 8). The record was rechecked against the latest platform commit, `33fe450d`. The behaviour is unchanged, and the lines that moved are listed in section 9. **Updated:** 2026-12-07, with Swati's statement of the rule. The R0 criterion is met (section 10).

Code paths below are relative to `ColaberryEnterprise_AI_LeadershipAccelerator/backend/src/`. Paths that start with `docs/` are relative to `ColaberryEnterprise_AI_LeadershipAccelerator/`. Line numbers in sections 1–7 are for `a284987c`. This record describes what the code does. Where the story or the charter says something different, section 6 lists the difference, and section 8 says what was decided.

---

## 1. The rule in one paragraph

Every morning at 06:10 Chicago time, the platform computes two school-wide numbers: how many curriculum blueprints exist, and their average quality score.
- **If there are no blueprints at all**, it flags "Compose the first curriculum blueprint".
- **Otherwise, if the average quality is above 0 and below 65**, it flags "Improve low-quality curriculum".
- **In any other case**, it writes nothing.

It never writes more than one flag, and it doesn't write one if a flag with the same key is already open. A flag is a task in Swati's workforce queue. Dara only ever creates the task; a human moves or closes it.

## 2. The rule, exactly

Source: `services/ops/directors.ts:52-53`.

| Check, in order | Threshold | Flag written | Dedup key (`source_rec_key`) | Severity |
|---|---|---|---|---|
| 1. Blueprint count | `= 0` | "Compose the first curriculum blueprint" | `curriculum.first` | medium |
| 2. Average quality (only when check 1 didn't fire) | `> 0` **and** `< 65` | "Improve low-quality curriculum" | `curriculum.improve` | medium |
| Neither | | **nothing**, with reason `no_signal_today` | | |

**The two thresholds are 0 blueprints and an average quality below 65.** The rule is deterministic and makes no LLM call. According to Swati, the commit history suggests the rule was first written in July as a hint on the AI Operations Center dashboard, and later reused for Dara's daily task. That would explain why the flag's wording refers to the Composer.

### How the two numbers are computed

Source: `services/ops/schoolSignals.ts:86, :105`, with helpers at `:34-35`.

- **Blueprint count:** every row in `curriculum_blueprints`, with no filter. Drafts and published blueprints count alike, across every programme and cohort.
- **Average quality:** the mean of `quality_score` over all those rows, **rounded to one decimal before it is compared**.
- `quality_score` is an `INTEGER`, `NOT NULL`, with a default of `0` (`models/CurriculumBlueprint.ts:133`). A blueprint that has never been scored therefore counts as 0.

### Days that produce nothing

| Day | Why nothing is written |
|---|---|
| At least one blueprint, and average 65.0 or higher | The rule doesn't fire. |
| Average 64.95 to 64.99 | Rounds to 65.0 before the comparison, so it doesn't fire. |
| At least one blueprint, but the average is **exactly 0** (every blueprint scores 0, or none has been scored) | The `> 0` guard stops the flag. **This is the worst state, and it is silent.** Swati has classed it as a defect, and a fix is agreed (section 8). |
| The same flag is already open | The duplicate check skips the write: `already_flagged` (§4). |
| Dara is switched off or paused, or the curriculum director's own row is, or the kill switch or safe mode is on | A gate stops the run before the rule is applied (§3). |

## 3. The path from timer to task

Each step must pass before the next one runs.

| # | Step | What stops it | Location |
|---|---|---|---|
| 1 | The timer fires at `10 6 * * *`, Chicago time, registered under the name `Dara` | The governance schedule row for `Dara` is disabled, so the task is never scheduled | `services/aiOpsScheduler.ts:367, :559`; enabled check at `:749-756` |
| 2 | Outer wrapper `instrumentCronJob('Dara')` | **Dara's own row** has `enabled = false` or `status = 'paused'`, so the run is skipped with a warning log | `services/cronInstrumentation.ts:46-52` |
| 3 | Gather the signals and apply the rule; take only the top recommendation | No recommendation, so the run ends with `no_signal_today` and writes nothing | `services/workforce/directorActions.ts:42-45` |
| 4 | Inner gate on the **`WorkforceCurriculumDirector`** row | The row is missing, disabled or paused, or the kill switch or safe mode is on | `services/workforce/workforceAgentRuntime.ts:66-73` |
| 5 | Duplicate check | An open task with the same key exists, so the run ends with `already_flagged` | `services/workforce/workforceAgentRuntime.ts:155-158` |
| 6 | Permission allow-list | The table isn't `workforce_tasks`, or the operation isn't `flag_curriculum` | `services/agentPermissionService.ts:91`; checked at `workforceAgentRuntime.ts:160-166` |
| 7 | **Write one task** | | `services/workforce/directorActions.ts:55-63` |
| 8 | Log it, emit an event, and mirror a ticket | A failed ticket mirror is logged and swallowed, and the task still stands | `services/workforce/workforceAgentRuntime.ts:170-195` |

**The task that gets written:**
- `employee_slug: 'curriculum'`
- `status: 'assigned'`
- `priority: 'medium'`
- `approver: 'chief_of_staff'`
- `source_rec_key`: one of the two keys above
- `description`: the rule's "why", followed by its evidence. For example: "Average blueprint quality is below the bar… (avg quality 58.3)".

## 4. The duplicate check

Source: `services/workforce/directorActions.ts:22-27`.

- **Key:** `source_rec_key`. Only two values exist: `curriculum.first` and `curriculum.improve`.
- **What counts as open:** status `assigned`, `planning`, `working` or `needs_approval`.
- **Effect:** at most one open flag of each kind. A re-run on the same day, or on any later day while the task is still open, writes nothing.
- **After a human closes it:** if the condition still holds the next morning, a **new** task is written. Closing a task without fixing the curriculum brings it back the next day.
- **Status is free text in the database** (`models/WorkforceTask.ts:26`, `STRING(20)`, no fixed list). Any status other than the four open ones, including a typo, counts as closed, and the flag comes back the next day.
- **The admin save path already checks the status.** I found this on 2026-12-03 at `33fe450d`. The update function rejects any status outside a fixed list of eight: `assigned`, `planning`, `working`, `needs_approval`, `completed`, `deferred`, `cancelled`, `escalated` (`services/workforce/workforceService.ts:189-191`). So a typo sent through that path is refused. A typo can still close a task only through a direct database write, or through code that writes the field without going through this function. Fix (c) in section 8 closes that remaining gap.

## 5. Only a human closes the task

- Dara writes exactly one status, `'assigned'` (`directorActions.ts:59`).
- **How a person changes a task's status.** I checked this on 2026-12-03 at `33fe450d`, after Swati asked. The only code that changes a workforce task's status is the admin route `PUT /api/admin/workforce/tasks/:id` (`routes/admin/workforceRoutes.ts:20`). It is admin-only, and it calls `updateTask`, which applies the fixed list above (`services/workforce/workforceService.ts:190-194`).
- **No screen calls that route.** I found no page in the admin frontend that sends it. The Workforce page (`frontend/src/pages/admin/workforce/WorkforceOSPage.tsx`) shows how many tasks are completed but has no control to move or close one.
- **So "only a human closes the task" holds, but there is no screen to do it with.** Closing a task today means calling the admin route directly. Swati can't sign this point off until someone names the screen people should use, or confirms that the route is the intended way (section 8, open item 2).
- No field records when a task was acted on. That's why the charter marks "tasks Swati acts on within a stated window" as **UNMEASURED** (`docs/architecture/ai-workforce-management/employees/curriculum/ROLE_CHARTER_v1.md:40`).

## 6. Where the code and the written record disagree

Swati confirmed on 2026-12-03 that every row below still holds in the latest code. The decisions are in section 8.

| # | What is written | What the code does | Evidence |
|---|---|---|---|
| 1 | Story: "Dara's `AiAgent.enabled` false makes the write a no-op … (`isDaraEnabled`)" | It's true that switching Dara off stops it, but **through the outer cron wrapper**, not `isDaraEnabled`, which this path never calls. There is also a **second switch**: the inner gate checks the legacy `WorkforceCurriculumDirector` row. Both must be on for a task to be written. | `cronInstrumentation.ts:46-52`; `directorActions.ts:71`; `workforceAgentRuntime.ts:66-69` |
| 2 | Scheduler comment: "directorActions.ts passes agentName: 'Dara' to the inner write gate" | It passes `'WorkforceCurriculumDirector'`. The coverage contract says this behaviour "keeps its own row and kill switch", so the code follows the contract and **the comment is out of date**. | `aiOpsScheduler.ts:124-125` (now `:131-132`), compared with `directorActions.ts:71`; `COVERAGE_CONTRACT.md:11` |
| 3 | Story: "quality_score is an unconstrained STRING-backed score" | It is an `INTEGER`, `NOT NULL`, default `0`. The other half of that exception does hold: `program_id` and `cohort_id` are plain nullable UUIDs with no foreign key. | `models/CurriculumBlueprint.ts:104-105, :133` |
| 4 | Story: "one **specific** … gap per day". Charter: "when **a course area** has zero blueprints or average … below 65" | The rule uses **one school-wide average**. The task never names a week, blueprint or programme; its only evidence is the average itself. | `directors.ts:53`; `schoolSignals.ts:105`; `ROLE_CHARTER_v1.md:25` |
| 5 | Neither document mentions it | Unscored blueprints count as 0, which pulls the average down. That can raise a flag when the scored blueprints are fine, and it hides the worst case (an average of exactly 0 → no flag). | `CurriculumBlueprint.ts:133`; `schoolSignals.ts:105`; `directors.ts:53` |
| 6 | Story: run and error counts pool on one row | Confirmed. All three of Dara's morning timers (06:10, 06:15, 06:30) record against the single `Dara` row, so a silent failure of this one can't be told apart from the other two succeeding. | `docs/architecture/ai-workforce-management/SUPERVISOR_HEALTH_AUDIT_2026-10-06.md:181-205` |
| 7 | Added at Swati's request | Task status is free text in the database, so a typo counts as closed and the flag returns the next day. The admin save path already refuses unknown statuses (§4). | `models/WorkforceTask.ts:26`; `workforceService.ts:189-191` (at `33fe450d`) |

## 7. What would answer the acceptance criterion

> Swati can state, unprompted, what makes a day produce a flag and what makes it produce nothing.

This has to come from Swati, not from this document. A complete answer covers:
- the two triggers (0 blueprints; an average above 0 and below 65)
- the silent cases (65 and over, an average of exactly 0, an already-open flag, a switch off)
- that the average is school-wide and counts unscored blueprints as 0
- that only a human closes the task, and that a closed task comes back the next day if nothing changed

**Met on 2026-12-07.** Swati stated the rule in her own words, unprompted, by email. Her statement covers all four points above, and section 10 sets it beside the code.

## 8. Decisions from Swati's and Ali's replies (2026-12-03)

Swati reviewed section 6 and passed the items that need a platform change or an ownership decision to Ali. Ali replied the same day, before their meeting.

### What happens to each row of section 6

| # | Decision | Who | Status |
|---|---|---|---|
| 1 · Two on-switches | **Keep the code as it is.** Update the story so it names both Dara's row and the `WorkforceCurriculumDirector` row. | Swati | Story change to make |
| 2 · Out-of-date comment | Correct the comment in `aiOpsScheduler.ts` (now line 132). Item (d). | Agreed by Ali | Ali is filing it as work |
| 3 · `quality_score` wording | Correct the story to say `INTEGER`, not null, default 0. | Swati | Story change to make |
| 4 · School-wide, not "one specific gap" | **Accepted for R0**, because R0 records the rule as it runs today. Naming the weak week or programme in the flag is **logged as a requirement for a later rung**. Item (b). | Swati; agreed by Ali | Requirement logged below |
| 5 · Silent worst case | **A defect, and Swati's most important item.** Fix (a): the average uses only *scored* blueprints, and a **separate flag** is raised when blueprints exist but none is scored. | Swati; agreed by Ali | Ali is filing it as work. Open item 1 below |
| 6 · Pooled run counts | Track runs and errors separately for each of Dara's three morning timers. **Later, not urgent**; it doesn't block R0 and sits behind the R0 work. Item (g). | Swati; agreed by Ali | Deferred |
| 7 · Free-text status | Fix (c): **limit status to a fixed list** at the source, so a typo can't close a task by mistake. | Swati; agreed by Ali | Ali is filing it as work |

### Requirements logged for a later rung

- **Name the weak week, blueprint or programme in the flag**, not only the school-wide average (from row 4, item b).
- **Separate run and error tracking for each morning timer** (from row 6, item g).

### Open items

1. **Who owns the new "nothing scored" flag?** Fix (a) makes a case visible that is invisible today, and on the day it first fires someone has to act on it. Ali says this is Swati's to settle, together with the rule. *Swati to name an owner.*
2. **Which screen does a person use to close a task?** No admin screen calls the status route (§5). *Swati and Ali to confirm the intended way before "only a human closes the task" is signed off.*
3. **Story changes for rows 1 and 3.** `docs/stories/curriculum.CAP.daily_curriculum_gap_flagging.md` is synced from the platform by the build-plan bot, so an edit made in this repo would be overwritten. *The wording needs changing at the source, in the platform's capability record.*

### Context from Ali on Dara's tools (item e)

Dara's agent row (`tools_granted`) is the record, and it holds six tools:
- `flag_curriculum_content_gaps`
- `flag_certification_readiness`
- `scan_curriculum_integrity`
- `monitor_curriculum_video_health`
- `respond_to_curriculum_dm`
- `escalate_to_human`

The platform has two tool surfaces:
- `tools_granted` is the older one. It is live and read at runtime.
- The newer Agent Factory grant ledger is empty. Four tool requests were filed through it, and none was granted.

Anyone who checks only the newer surface concludes that Dara has no tools. That is how the STORY-000 brief came to say so. **The agent row is the record.**

## 9. Recheck against the latest platform code (2026-12-03)

The behaviour is unchanged at `33fe450d`, which is 4,183 commits after `a284987c`. Lines that moved:

| What | At `a284987c` | At `33fe450d` |
|---|---|---|
| Timer registration for the 06:10 run | `aiOpsScheduler.ts:367` | `aiOpsScheduler.ts:391` |
| Out-of-date "passes 'Dara'" comment | `aiOpsScheduler.ts:124-125` | `aiOpsScheduler.ts:131-132` |
| Outer on/off check | inline in `cronInstrumentation.ts:46-52` | moved into a shared helper, `services/agents/agentControlGate.ts:38-44`, called from `cronInstrumentation.ts`; same rule (off or paused → skip and log) |

Unchanged lines:
- the rule, `directors.ts:52-53`
- the director name, `directorActions.ts:71`
- the open statuses, `directorActions.ts:22`
- the score type, `CurriculumBlueprint.ts:133`
- the average, `schoolSignals.ts:105`
- the free-text status, `WorkforceTask.ts:26`
- the allow-list, `agentPermissionService.ts:91`
- the inner gate, `workforceAgentRuntime.ts:69`

## 10. Swati states the rule (2026-12-07): the R0 criterion is met

Swati replied by email on 2026-12-07, unprompted. She stated the rule in her own words, then confirmed that Ruth's four-point summary is right and asked for the criterion to be ticked. `.colaberry/progress.json` now has it `passed: true`.

### Her statement, set beside the code

| §7 point | What Swati said | Matches the code? |
|---|---|---|
| The two triggers | No blueprints at all, or a school-wide average above 0 and below 65 | Yes, `directors.ts:52-53` |
| The silent cases | An average of 65 or more (exactly 65 is silent), an average of exactly 0, the same flag already open, or the switch off. A good average can hide one weak week: nine blueprints at 90 and one at 20 average 83, so nothing is raised. | Yes, §2 and §3. Her arithmetic is right (830 ÷ 10 = 83). |
| How the average works | It's school-wide, and unscored blueprints count as 0, so three at 90 and two unscored average 54 and raise a flag | Yes, `schoolSignals.ts:105`, `CurriculumBlueprint.ts:133`. 270 ÷ 5 = 54. |
| Who closes it | Dara only creates the task, and a person closes it. If it's closed without a fix, the flag returns the next day. | Yes, §4 and §5 |

**How a blueprint is scored.** Swati described something this record didn't yet cover, which shows she wasn't reciting it. I checked it against the platform at `a284987c` (`services/composer/validationEngine.ts:74-108`), and it's right:
- There are 10 checks: dependencies (lesson order), completion or capstone, competency coverage, architect domains, evidence (at least two pieces of student work), GitHub work, portfolio, difficulty mix, workload, and no over-repeated activities.
- `quality = max(0, round(passed ÷ 10 × 100 − hard fails × 8))`.
- Two details she didn't mention. A check that ends at **warn** neither adds nor subtracts. Only four checks can **hard-fail**: dependencies, completion, evidence and competency coverage (below 50%). The other six can only pass or warn.
- Because of the floor at 0, a blueprint that was scored can still score 0, so "every one scored 0" is a real case, as she said.
- The score is written when the Composer assesses a blueprint (`services/composer/blueprintService.ts:124, :207, :228`).

**One correction, about a typo closing a task.** Swati said a typo counts as "closed". In the database that's true, because the field is free text. But the only route that changes status refuses unknown values (§4, `workforceService.ts:189-191` at `33fe450d`), so today a typo closes a task only through a direct database write. Fix (c) closes that gap.

### What Swati needs when a flag is raised: for Ali, and a later rung

These don't hold up the R0 tick. Swati asked for them to go on Ali's list.

| # | Swati's request | How it relates to section 8 | Status |
|---|---|---|---|
| 1 | **Name the weak blueprints.** List each blueprint below 65 with its week or programme, its score, and the checks it failed, e.g. "no capstone card", "only one piece of student work" | Extends item (b). The failed checks are already stored per blueprint as `checks[].label` and `detail` (`validationEngine.ts:71-72`). | **New detail**, for Ali |
| 2 | **Flag a single weak week.** Raise a flag for any one blueprint below 65, not only when the average is low | **New.** It changes the rule from one school-wide average to a per-blueprint test, and the dedup key would need to name the blueprint. | **New**, for Ali |
| 3 | **Unscored blueprints.** Leave them out of the average, and raise a separate "not scored yet" flag that lists them | Same as fix (a), plus the list of unscored blueprints in the flag | Agreed; the list is the new part |
| 4 | **Fixed status list**, so a typo can't close a task | Same as fix (c) | Agreed; Ali is filing it |

The open items in section 8 are still open:
1. Who owns the "nothing scored" flag. Swati's request 3 doesn't name an owner.
2. Which screen closes a task.
3. Story changes at the source.
