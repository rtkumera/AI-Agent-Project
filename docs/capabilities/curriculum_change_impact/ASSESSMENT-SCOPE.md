# Impact assessment before a curriculum change reaches a cohort already mid-programme

**Capability:** `curriculum.curriculum_change_impact_on_live_cohorts` · **Agent:** Dara (curriculum) · **Accountable human:** Swati Raman
**Programme:** Forward Deployed AI Engineer Accelerator (renamed on 2026-11-17 from "AI Systems Architect Accelerator")
**Status:** scoping only. The requirement is `draft` and nothing here is built. **Ceiling:** `autonomy:R5`. **Today:** `autonomy:R0`.
**Written:** 2026-11-20, from the platform at commit `a284987c`. **Updated:** 2026-12-03, with Swati's and Ali's replies (section 5), and 2026-12-06, after Swati's meeting with Ruth on 2026-12-04 (R0 criterion met; the three tasks to test). The new findings were checked at the latest platform commit, `33fe450d`, and are marked "@33fe450d".

Every platform path below is relative to `ColaberryEnterprise_AI_LeadershipAccelerator/backend/src/`. Line numbers without a commit mark are for `a284987c`. The capability record is `services/agentDomain/capabilities/curriculum.json`.

---

## 0. Boundary: what this capability is, and what it is not

**It is:** reading the records, assembling the assessment, and handing it to a human, who decides whether the change goes ahead.

**It is not:** making the change. Editing a blueprint, publishing or re-publishing a week, taking or promoting a snapshot, pruning old cards and recomputing readiness all belong to other capabilities. If the work starts to need any of these, it has crossed the line, and it stops.

| Out of bounds | Where it lives |
|---|---|
| Publishing a week to the Timeline | `services/composer/publishService.ts:42` (`publishBlueprint`) |
| Taking a curriculum snapshot | `POST /curriculum/versions/:blueprintId/snapshot`, `routes/admin/previewRoutes.ts:30` |
| Promoting a snapshot to live | `POST /preview/curriculum/:snapshotId/promote`, `routes/admin/previewRoutes.ts:65` |
| Rolling curriculum back | `services/curriculumVersioningService.ts:55` (`rollbackToSnapshot`) |
| Writing a readiness snapshot | `services/certPrep/certReadinessService.ts:289` (`recordReadinessSnapshot`) |

**Autonomy.** The ceiling is R5, and the record gives the reason: the assessment only reads, but it gates a change that reaches learners mid-programme, so a human decides. At R5, Dara produces the assessment in shadow mode beside a human reviewer's own judgment, and applies nothing. R0 is the ungraded default that every capability starts at; it is not a judgment of this one. The capability is `human_decision: true` at every level: no amount of evidence turns "proceed" into Dara's call.

**Who decides.** Swati, as the accountable human. Ali confirmed on 2026-12-03 that he is not in the approval path. He can see each change, and where Swati is unsure about one, she asks him *before* approving it, not after.

---

## 1. What the assessment must answer

A reader holding the assessment should be able to decide whether a change is safe to release to a cohort that is already running. That decision needs these questions answered. Each question comes from the capability record's workflow, outputs or exceptions, as noted.

| # | Question | Where it comes from |
|---|---|---|
| Q1 | **What exactly is changing?** Is it an edit to a week's content, a re-publish, an assessment or weight change, or a change to how a card type works? Which weeks, cards and lessons does it touch? | workflow step 1; inputs |
| Q2 | **Which cohorts are mid-programme now?** See the agreed definition and its open point in section 5. | workflow step 2 |
| Q3 | **Inside those cohorts, who has reached the changed span?** For each student: not yet reached, in progress, or completed. Give a count for each group. | workflow step 2; outputs; R2 behaviour ("every affected group is named with a count") |
| Q4 | **Does the change remove a card, lesson or type that existing progress rows point to?** If it does, whose progress would be orphaned? A slug rename belongs here only as something that **must never happen**, and the platform already prevents it (section 5). | exception 1 (slug is an immutable foreign key) |
| Q5 | **Does the change move gating?** Who would become newly locked, newly unlocked, or stuck behind a prerequisite that no longer exists? | workflow step 3; outputs |
| Q6 | **Does it change an assessment, question set or weight?** Whose readiness figure would move, from what to what, and have they already seen the old one? | exception 3 |
| Q7 | **If it is a re-publish, would both versions be visible?** To whom, and until which named person prunes the old cards? | exception 2 |
| Q8 | **Which answers above are "unknown", and why?** "Unknown" is never reported as "no impact". | exception 5; R2 behaviour |
| Q9 | **Who decides, and what do they need in order to say yes or no?** Swati decides (section 0). | exception 4; workflow step 5 |

### The order the work is built in

Agreed with Swati, 2026-12-03. The first version covers only phase 1.

| Phase | Kind of change | Example | Why this order |
|---|---|---|---|
| **1** | **Edits to a week's content, and re-publishing a week after it is edited** | Changing the labs in Week 5 | The most common changes, and the platform can tell which students are affected |
| 2 | Changes to tests and how much they count | A quiz that now counts more toward the readiness score | Readiness history exists and can be compared before and after (Q6) |
| 3 | Changes to how a card type works | The default points or time for every lab card | The platform can't tell which students use a type (G1), so for now the report could only say "unknown" |

---

## 2. The records that answer them

The record says "the pieces exist in isolation". This section finds them. **Joinable** means a database foreign key connects the pieces. **By convention** means the link is a matching string or ID with nothing enforcing it. **Not traceable** means no record joins the pieces.

### The chain from a student to the curriculum

**Only the Timeline is live.** This was corrected on 2026-12-03. The first version of this scope said the assessment had to check two structures.

- **Timeline (the live curriculum).** `curriculum_blueprints` publishes cards into `timeline_cards` (it keeps the IDs in `published_card_ids`). Each card has rows in `timeline_card_progress`, which point to `enrollments`, and each enrollment points to `cohorts`. **The assessment is built on this.**
- **Module and lesson tree (the older one, no longer used).** `program_blueprints` holds `curriculum_modules`, which hold `curriculum_lessons`, with progress in `lesson_instances`. The admin course view says this is "the pre-Timeline authoring model: nothing in the Curriculum Composer writes it". Its old view showed "No curriculum modules found" for every cohort, and two features were dropped because they wrote through "the same dead model" (`frontend/src/pages/admin/AdminCurriculumTab.tsx:7-27` @33fe450d). The assessment doesn't read it. One check remains: confirm in production that no current cohort has `lesson_instances` rows. If any does, they're reported as "older model, not assessed", never silently skipped.

**The human-operable surface: the admin course view.** The Curriculum tab on a cohort's admin page (`AdminCurriculumTab.tsx`) shows "what this cohort is actually taught, week by week". It only displays; nothing on it edits curriculum. It reads two admin-only calls (`routes/admin/acceleratorRoutes.ts:205-206` @33fe450d):
- `GET /api/admin/accelerator/cohorts/:cohortId/curriculum/timeline` returns the cohort's whole curriculum, every week in one response.
- `…/curriculum/timeline/:enrollmentId` returns one student's progress.

This is where a person does the assessment by hand today, and it is the input for the by-hand stage (section 5, item 9).

**Every enrolled student sees the same Timeline.** I found this on 2026-12-03, @33fe450d. Timeline cards are global: `cohort_id` is empty, and "every enrolled student sees the same timeline". The feed loads the same global cards for every enrollment. The only filter is that free-preview students see Week 0 alone (`services/timeline/timelineService.ts:158-173, :214-217`). So a published card reaches **every enrolled, paid student in every cohort**, and cohort is never a filter on what they see.

### Question by question

| Q | Table / file | Field(s) | Location | Link |
|---|---|---|---|---|
| Q1 | `curriculum_blueprints` | `week`, `cohort_id`, `status`, `published_card_ids` | `models/CurriculumBlueprint.ts:105-106, :136-137` | Joinable |
| Q1 | `blueprint_snapshots` and the versioning service | `snapshot_data`, `version_number`, `change_summary`; `diffSnapshots()` | `models/BlueprintSnapshot.ts:19-28`; `services/curriculumVersioningService.ts:93` | Joinable for the module/lesson tree only (see gap G2) |
| Q1 | `curriculum_type_definitions` | `slug` (unique, cannot be edited; see section 5), `label` (the display name, editable) | `models/CurriculumTypeDefinition.ts:171-174, :307`; `services/components/componentService.ts:18-30` @33fe450d | Joinable |
| Q1 | The 13 week blueprints of the programme: Week 0 plus the 12 course weeks | `CANONICAL_PROGRAM_ID` | `data/weekBlueprints.ts:26-27` | Code constant |
| Q2 | `cohorts` | `start_date`, `status` (`open` / `closed` / `completed`), `curriculum_version`, `program_id` | `models/Cohort.ts:57, :83, :93, :103` | Joinable |
| Q2 | `enrollments` | `cohort_id`, `status` (`active` / `completed` / `withdrawn` / `suspended`) | `models/Enrollment.ts:158, :217, :331` | Joinable |
| Q3 | `timeline_card_progress` | `card_id`, `enrollment_id`, `status`, `started_at`, `completed_at` | `models/TimelineCardProgress.ts:51-68, :74` | Joinable |
| Q3 | `lesson_instances` (older model; read only to confirm it's empty for current cohorts) | `lesson_id`, `enrollment_id`, `status` (`locked` / `available` / `in_progress` / `completed`) | `models/LessonInstance.ts:44-57, :98` | Joinable, not live |
| Q3 | The admin course view (the by-hand surface) | The cohort's whole curriculum, and one student's progress | `routes/admin/acceleratorRoutes.ts:205-206` @33fe450d | Admin-only, view only |
| Q3 | `timeline_cards` | `week`, `visibility`, `release_date`, `cohort_id` (always empty today), `program_id` | `models/TimelineCard.ts:150, :154-155, :172-173` | Joinable |
| Q3 | Who sees a card | The feed: global cards for every enrollment, with Week 0 only for the free tier | `services/timeline/timelineService.ts:168-173, :214-217` @33fe450d | Code behaviour |
| Q4 | `timeline_cards.type` → `curriculum_type_definitions.slug` | `type` | `models/TimelineCard.ts:32` (comment: "FK-by-convention") | **By convention** (see gap G1) |
| Q4 | Curriculum modules and lessons (older model, no longer written) | `curriculum_modules` → cohort and programme; `curriculum_lessons` → module | `models/CurriculumModule.ts:59, :64`; `models/CurriculumLesson.ts:66`; `AdminCurriculumTab.tsx:11-12` @33fe450d | Joinable, not live |
| Q5 | Card's own gating rules | `unlock_rules` | `models/TimelineCard.ts:156` | Joinable |
| Q5 | Section (bucket) gating rules | `program_id`, `bucket`, `rules`, `active` | `models/TimelineSectionRule.ts:41-44, :50` | Joinable |
| Q5 | The gating engine | `evaluateCardLock()`: a pure function that does no reads or writes, so it can be re-run against a proposed rule set | `services/timeline/timelineGatingService.ts:170` | Computed, never stored (see gap G4) |
| Q6 | `cert_readiness_snapshots` | `enrollment_id`, `blueprint_version`, `readiness_policy_version`, `overall_scaled`, `overall_state`, `domain_breakdown`, `computed_at` | `models/CertReadinessSnapshot.ts:77-88, :92` | Joinable |
| Q6 | Readiness history (snapshots are appended, never overwritten) | `listReadinessHistory()`; policy constant `READINESS_POLICY_VERSION` | `services/certPrep/certReadinessService.ts:33, :296, :321` | Joinable |
| Q6 | `cert_sessions` | `enrollment_id`, `cohort_id`, `form_version`, `blueprint_version`, `scoring_policy_version`, `status` | `models/CertSession.ts:92-104` | Joinable |
| Q6 | `cert_tracks` | `track_id`, `version`, `blueprint_version` | `models/CertTrack.ts:80-84` | Joinable |
| Q7 | The re-publish rule | A forced re-publish creates a new set of cards and leaves the old ones in place "for the author to prune" | `services/composer/publishService.ts:36-41` | Code behaviour |
| Q7 | Which cards a blueprint has published | `published_card_ids`, which accumulates on every re-publish | `services/composer/publishService.ts:84`; `models/CurriculumBlueprint.ts:137` | Joinable |
| Q8 | Section 3 below | | | |
| Q9 | The capability record, and Ali's confirmation | `accountable_human`, `human_decision: true`, `permissions_by_environment.production` ("decide whether to proceed; this is the human's decision") | `services/agentDomain/capabilities/curriculum.json`; Ali, 2026-12-03 | Recorded |

**Tools this needs.** The record lists `read_learner_progress`, `read_timeline_cards`, `read_curriculum_blueprints`, `read_cert_sessions` and `emit_structured_log`. All five only read or log.

---

## 3. What I cannot see

An assessment that quietly leaves a factor out is worse than one that says the factor is unavailable. These are the gaps known today. The capability record already names G1, G2 and G9; the rest I found while reading. G5 and G10 are now resolved, and G11 and G12 are new.

| # | Gap | Effect on the assessment | Evidence |
|---|---|---|---|
| G1 | **No enforced link from a curriculum type slug to the students using it.** `timeline_cards.type` holds the slug as a plain string, not a foreign key. | For a change to how a card type works (phase 3), the affected-student list is "unknown", not "empty". This is why phase 3 comes last. A slug *rename* can't happen at all (section 5), so this gap doesn't put progress at risk. | `models/TimelineCard.ts:32`; record `blocked_by[5]` |
| G2 | **The version diff can't be reached.** `GET /curriculum/versions/diff` is registered after `GET /curriculum/versions/:blueprintId`, so the second route catches the request first. The diff also covers only the module/lesson tree, not Timeline cards. | Q1 has to be answered by comparing the proposed change by hand. There's no working diff to cite. | `routes/admin/previewRoutes.ts:20, :75`; `services/curriculumVersioningService.ts:130-152` |
| G3 | **No record says which week a cohort is in.** A cohort has a start date and a status, but no current-week field and no end date. | "Mid-programme" (Q2) has to be inferred, and the assessment must say so. See G11 for why `status` can't be used the way it looks. | `models/Cohort.ts:57, :83` |
| G4 | **Gating is computed when a student loads a page, never stored, and any error unlocks the card.** | Who would be newly locked (Q5) can only be predicted by re-running the gating function. There's no stored "before" to compare against. A prediction may undercount, because errors count as unlocked. | `services/timeline/timelineGatingService.ts:13-17, :20-21` |
| ~~G5~~ | **Resolved.** Published cards carry no cohort because the Timeline is global. Every enrolled, paid student sees the same cards. | Cohort scope for Q3 is known: **all** enrolled paid students in every cohort, or Week 0 only for the free tier. | `services/timeline/timelineService.ts:158-173, :214-217` @33fe450d |
| G6 | **Re-publish leaves both versions, for everyone.** Old card IDs stay in `published_card_ids`, and the old cards stay live. Because the Timeline is global, every enrolled student sees both. | Q7's answer is "yes, every enrolled student, until someone prunes the old cards". | `services/composer/publishService.ts:36-41, :84` |
| G7 | **Dara holds none of the five required tools.** The agent row is the record, and it holds six other tools. The newer Agent Factory grant ledger is empty, which is why some readings say "no tools" (Ali, 2026-12-03). | Today the assessment can only be done by a person, by hand, or from code and the synced snapshot. Nothing here requests a tool. | `.colaberry/agent-domain.json` → `agent.tools_granted` |
| G8 | **No live data.** This scope was built from code and the synced snapshot, with no access to the production tables. | No count in this document is real yet. Section 4 is a template with no figures. | n/a |
| G9 | **The requirement isn't validated.** Swati answered the scoping questions on 2026-12-03 (section 5), but hasn't yet confirmed the requirement itself. | The scope is agreed in direction; the requirement stays `draft` until she confirms it. | record `validation_dependency`; `blocked_by[1]` |
| ~~G10~~ | **Resolved.** The canonical programme is the Forward Deployed AI Engineer Accelerator (Swati, 2026-12-03). Its 13 blueprints are Week 0 plus the 12 course weeks. | The assessment uses the new name. The platform still recognises both names. | `data/weekBlueprints.ts:26-27`; `__tests__/programRenameMatchers.test.ts:1-6` @33fe450d |
| G11 | **A cohort's `status` doesn't mean what it looks like.** `open` means *taking sign-ups*, and exactly one batch is open at a time. On the 1st of each month the previous batch is set to `closed`, and "closing does not remove access": portal, curriculum and gating all follow the **enrollment**, never the cohort's status. I found no code that sets a cohort to `completed`, so it seems to be set only by hand. | A cohort that is mid-programme is usually **`closed`**, not `open`. A test that requires `status = open` would find only the newest batch and miss the cohorts actually in progress. | `services/batch/batchRolloverService.ts:9-15, :115-123` @33fe450d |
| G12 | **The platform has no way to show an edit only to new students.** The Timeline is global (G5), a re-publish creates **new** cards with new IDs and leaves the old ones live (G6), and a student's progress is stored per card. | A student who completed the old card keeps that completion, **on the old card only**. The new version is a different card, so it appears unfinished to them, and to everyone else. Every phase 1 assessment must report this. | `services/composer/publishService.ts:36-41`; `services/timeline/timelineService.ts:255` @33fe450d |

---

## 4. What the assessment would look like

This is a template. Every value is a placeholder, because no real change has been assessed (G8).

> **Proposed change:** `<what>`, touching `<weeks / cards / lessons>`, raised by `<name>` on `<date>`
> **Programme:** Forward Deployed AI Engineer Accelerator (`<program_id>`) · **Cohorts mid-programme:** `<n>` (inferred, see G3 and G11)
>
> | Cohort | Students | Not reached | In progress | Completed | Progress orphaned | Gating moves | Readiness moves | Sees both versions |
> |---|---|---|---|---|---|---|---|---|
> | `<cohort>` | `<n>` | `<n>` | `<n>` | `<n>` | `<n / unknown>` | `<n / unknown>` | `<n / unknown>` | `<yes / no / unknown>` |
>
> **What students who completed the old version will see:** their completion stays on the old card; the new card appears unfinished (G12).
> **Unknown, and why:** `<each unknown, with its gap number>`
> **Sources read:** `<table / file : line>` for every figure
> **Decision:** Swati Raman decides whether to proceed. Dara has applied nothing.

---

## 5. Answers from Swati and Ali (2026-12-03), and what is still open

| # | Question | Answer | Status |
|---|---|---|---|
| 1 | **The R0 acceptance question:** what would a slug rename do to students' progress, and who decides on a change? | **What it would do:** cards link to their type by slug, so changing a slug would cut student progress off from the type (G1). That makes it something that must never be allowed. **Swati:** a rename changes only the type's `label` (its display name); the slug and id stay fixed once a type is in use. **Ali:** this is already enforced, not left to convention. The admin screen has no slug field. The save path copies only a list of editable fields that excludes `slug`, and a slug sent in a patch is silently dropped. Restoring an old version goes through the same list. Only creating a component sets a slug. I confirmed all of this in the code. **Who decides:** Swati; Ali isn't in the approval path (section 0). | **Met, and ticked (2026-12-06).** Swati confirmed it in writing (2026-12-03) and again unprompted in her meeting with Ruth on 2026-12-04: "a rename should change only the label (display name), never the slug or the id itself." Evidence: `services/components/componentService.ts:18-30, :67-82, :141-145` @33fe450d |
| 2 | **Scope:** which changes count? | Phased, starting with edits to a week's content and re-publishing (section 1, "The order the work is built in"). | **Agreed** |
| 3 | **Mid-programme:** what's the test? | **Swati proposed:** the start date has passed, the status is `open`, and at least one enrollment is active. **But** `open` means "taking sign-ups", so that test would miss the cohorts actually in progress, which are usually `closed` (G11). **Suggested instead:** the start date has passed, the status isn't `completed`, and at least one enrollment is `active`. | **Open:** Swati to confirm the revised test. Answers her question about `closed` versus `completed` |
| 4 | **Edits to a week's content:** how does an edit reach only new students? | **Swati's rule:** an edit applies to new students, students who completed the old version keep their progress, and a newly added card shows to all students. **What the platform does:** it has no way to show an edit only to new students (G12). Every enrolled student sees the same cards, a re-publish adds the new version for everyone and leaves the old one live, and earlier completions stay on the old card only. | **Open:** the rule and the platform disagree. Swati and Ali to decide whether the platform should support "new students only", or whether the rule changes. Either way, each assessment reports what students will actually see. |
| 5 | **Success measure at R5** | Compare Dara's work with a reviewer's judgment. **Agreed on 2026-12-04:** the first things tested are Swati's three single tasks: (1) check the Week 4 cards for wrong or broken videos and links, course content only; (2) check one quiz against its week's lessons; (3) turn one issue note into a draft to-do for Basecamp's "Curriculum — Issues" list, which Swati checks and posts herself. | **Agreed;** testing waits until it is decided who has access to Dara. Ruth's login is refused ("This agent is not in your reporting chain"), so only Swati, as Dara's manager, or a super admin can message her today. The three tasks are written out in section 6 |
| 6 | **The programme** | The Forward Deployed AI Engineer Accelerator (renamed 2026-11-17). Its 13 blueprints are Week 0 plus 12 course weeks. | **Answered** (G10 resolved) |
| 7 | **Who decides on a change for a live cohort** | Swati. Ali isn't in the approval path; she consults him first when unsure. | **Answered** |
| 8 | **Dara's tools** | The agent row is the record: six tools, none of them the five this capability needs (G7). | **Answered** |
| 9 | **Can Dara edit the admin course view directly, or does Swati paste each week?** | **Dara can't edit it, and wouldn't be allowed to.** The view only displays, Dara holds no tool that reads or writes curriculum, and changing curriculum is outside this capability (section 0). **Swati doesn't need to paste week by week either.** The curriculum is shared by every cohort, and one admin call returns every week, so for the by-hand stage someone with admin access saves that one response, or a read-only export of `timeline_cards` and `timeline_card_progress`, into a dated file. Only progress differs by cohort. Later, Dara could be given read-only access to cards and progress through a tool request (the L3 step), once Swati has validated the requirement. | **Proposed:** Swati to agree who saves the export, and how often |
| 10 | **Is the older module and lesson tree still in use?** | No, according to the admin course view's own notes (section 2). The assessment covers only the Timeline. | **Answered in code;** confirm in production that no current cohort has `lesson_instances` rows |

---

## 6. The three single tasks to test first

Agreed by Swati and Ruth on 2026-12-04. Swati wrote the tasks. Each one is tested **only after it is decided who has access to Dara** (section 5, item 5). In every task Dara only reads and drafts. She changes nothing, and a person checks the output.

**How Dara works when someone messages her** (checked @33fe450d). Each message gets one AI reply, and the platform gives that reply **no tools**, so Dara can't run any of her six tools from the chat. A message can be at most 4,000 characters, and a reply at most about 350 words (500 tokens). She remembers the last 20 messages (`services/agentManagerConversationService.ts:63-64, :503-512`; `schemas/agentManagerConversationSchema.ts`).

### Task 1: check one week's cards for wrong or broken videos and links

| | |
|---|---|
| **Input** | One week of the course: its card list as it appears in the admin, read only |
| **Output** | A short list of every video or link that doesn't load, is in the wrong language, belongs to a different week, or still points to an old platform. For each one: the card title, what's wrong, and the link. Or "No problems found." |
| **Judgment** | Does this video or link work, and does it belong here? |
| **Why first** | It's the easiest to check, because a link either works or it doesn't. That lets us show Dara is reliable before giving her harder tasks. |
| **Real examples it should have caught** | A Tamil-language prompt engineering video in the Week 4 Reflection Learn list, and the old Skilljar links that had to move to Claude Academy |

**What the platform can do today.** Dara's video health tool (`monitor_curriculum_video_health`) covers only part of this:
- **It checks YouTube links only**, through the YouTube Data API, for videos that are private, deleted or can't be embedded. Any other link is skipped, so **Skilljar links are never checked** (`services/curriculumHealth/videoLinkHealthService.ts:438`).
- **It doesn't check language or week.** By its own notes, it also can't tell when a video still plays but its content has changed (`videoLinkHealthService.ts:1-69`).
- **It runs on a timer, not from the chat.** It's **off by default in production** (`CURRICULUM_VIDEO_HEALTH_ENABLED`; `services/schedulerService.ts:3046-3071`; `capabilities/curriculum.json:491`). When it finds a broken video it raises an alert. It never edits a card.

**So the task splits in two:**
- **"Doesn't load"** can be shown by the tool, for YouTube only, if it's switched on.
- **Wrong language, wrong week and old platform** are judgments about a pasted card list. Dara can spot a `skilljar.com` link, or a title from another week, in text. She can't open a video, so she would catch the Tamil video only if its title or description shows the language.

### Task 2: check one quiz against its week's lessons

| | |
|---|---|
| **Input** | One quiz (questions, options and the marked answer), plus that week's lesson content |
| **Output** | A list of questions where the marked answer is wrong, more than one answer is right, or the topic isn't taught that week. For each one: the question, the problem in one sentence, and a suggested fix. Or "No problems found." |
| **Judgment** | Is the marked answer correct, and is it taught in this week? |
| **Real example** | The Week 5 Evaluation quiz asks "Which command is used to start an MCP server?" and marks "mcp_server start" as correct. That isn't a real command. Problems like this are hard to fix after launch, because the admin can't edit a single question, so catching them early matters. |

**What the platform can do today.** None of Dara's tools reads quizzes or lessons, so the quiz and the lesson text have to be pasted in. A whole quiz plus a week of lessons usually won't fit in 4,000 characters, and a long list of problems could run past the reply limit. **Send one question, or a few, per message**, with only the lesson section each one relates to. Dara judges correctness from general knowledge, so a reviewer still checks each finding. Doing a whole quiz at once would need a read-only tool later (the L3 step), and nothing has been requested.

### Task 3: turn one issue note into a Basecamp to-do draft

| | |
|---|---|
| **Input** | Swati's rough note about one problem: a few lines, sometimes with a description of a screenshot |
| **Output** | A to-do title and a details comment, in the format used in the "Curriculum — Issues" list. **Title:** area + tag + short description, e.g. "Content · [Fix] Week 5 Evaluation quiz: wrong answer for 'start an MCP server'". Areas: Video, Uploads, Content, Academy. Tags: [Bug], [Fix], [Decision], [Fixed]. **Comment:** Problem; Where (week / card / page); When reported; and "Done means" (what fixed looks like). |
| **Judgment** | Which area and tag does this belong to? |
| **Boundary** | Dara only drafts. Swati checks the draft and posts it herself. |
| **Why** | Writing up 16 to-dos in one week took longer than finding the problems. |

**What the platform can do today.** This one fits the chat well: a short note in, a title and comment out, with no tools needed. I found no code in the platform backend that posts to Basecamp, so "Dara drafts, Swati posts" matches what's possible. **Each message should include the areas, tags and format**, because nothing in Dara's setup tells her about them. It should also include the date the problem was reported. If the date is missing, Dara should write "not given" rather than invent one.
