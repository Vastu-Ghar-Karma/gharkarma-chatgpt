---
name: how-projects-go
description: Use when judging whether a GharKarma design or construction project is on track, stuck, forgotten or finished, when someone asks why a project is late or what should have happened by now, or whenever another guide (project-watcher, projects-and-site-playbook, check-on-the-team) needs to read a project's story rather than its dates.
---
# How projects go at GharKarma

This is background for reading a project. It changes nothing by itself. Stages come from templates that admins write, so go by the names the tools return.

## How a project is made up

A project starts when an opportunity is won. It is **design** (drawings) or **construction** (a building site). It has an owner who answers for it, sometimes a coordinator, a team, and stages in order. A stage has an owner, dates and a checklist; some must be approved by a second person before they count as done ("submitted" means waiting for that). Tasks, client decisions, changes and payments hang on the project.

Much of a design project is still talked about on the opportunity it came from. `get_project` brings both together: read `opportunity.latest_comments` as well as `team_comments` before you call a project quiet.

## A design project

| Part (usual name) | What healthy looks like | A sign something is off |
| --- | --- | --- |
| Site study, brief | A visit logged, plot measurements and the client's wishes written down | Drawing has begun and nobody wrote down what the client wants |
| Concept, plans | A version shown to the client, their answer written down, then the next | Third or fourth round of changes and no extra fee recorded; two weeks since the client saw it and no answer |
| 3D, elevation | Materials and style chosen by the client | Waiting on a choice nobody recorded as a client decision |
| Working drawings: architectural, structural, electrical and plumbing | Each on a checklist line with a name and a day; structure waits for the soil report | Architecture moves on while structure has not started; one line's date moved again and again |
| Municipal drawings, permit | Applied, with the day; then quiet is normal | Drawings ready and nobody applied |
| Handover | Prints and files given, stage closed, last payment asked for | Work handed over in the comments, stage still open |

## A building site

Read `get_building_site` across its parts, never one alone:

- **Diary.** One for every working day (Saturday is off). `days_without_diary` for two or three days running means we don't know what is happening. Read `problems` and `tomorrow`: did yesterday's plan happen today? The same problem three days in a row is a stopped site.
- **People on site.** A sudden drop, or no workers with no reason, is a contractor in trouble or gone to another job.
- **Schedule.** `days_late` compares the forecast with the handover date in the contract. `percent_done` well under `planned_percent` early on is the warning worth giving, while it can still be made up. A late work that is `critical` moves the handover; one that is not may be harmless.
- **Inspections.** A `hold_point` must be approved before work goes on: steel before concrete, above all. A diary that says concrete was cast, with that inspection still waiting or refused, is the most serious thing you can find. Say it first.
- **Material tests.** A failed cube test under a slab that has work on top needs an engineer today. Cube results come at 7 and 28 days, so "none yet" before that is normal.
- **Snags.** A few open ones are normal. Old ones, or the same place twice, are not. Fixed is not closed: somebody still has to look.
- **Material requests.** Compare `needed_on` with the works about to start. Cement that is late for next week's slab is a slab that is late.
- **Municipal stages.** Work can't pass the plinth without its approval. Applied and waiting is normal for some weeks; `not_applied` while the work is nearly there is not.
- **Variations.** Extra work done before the client said yes is work we may not be paid for.

Rain in the monsoon (June to September), and the days around Dashain and Tihar, slow every site. Expect it, and check that the schedule did.

## How long quiet is normal

These are rules of thumb, not rules in the system. Count from `last_activity`, and say "it looks like" when you lean on them.

- **An active design project:** something every few days. A week with nothing is worth a look; two weeks means it has stopped, whatever its stage says.
- **An active site:** something every working day.
- **A stage sent for review:** two working days, then the reviewer is the one to ask.
- **A date request:** the same.
- **A question to the client:** until its `needed_by`. A reminder a couple of days before is kinder than one after. With no reminder and the day past, it is ours to move.
- **At the municipality:** weeks. Ask once a fortnight.
- **On hold:** as long as the reason lasts.
- **Not started:** a project made and left with no stages, owner or dates for two weeks was forgotten at the handover from sales. The client believes we have begun.

## Who has to move next

Decide this first for every project; it matters more than how many days have passed.

- **We do**, when: the client answered and nothing followed; a drawing, a date or a visit was promised; a review or date request waits; a task is blocked by something we can solve.
- **The client does**, when: a decision or payment is theirs and they have been asked clearly, with a day.
- **Someone outside does**: municipality, lab, engineer, contractor, supplier. Then ours is to ask them, and to tell the client.
- **Nobody knows**, when the record does not say. Then the next step is to ask the project's owner, and to write the answer down.

## Reading the record honestly

- Dates that all fall on one day, or that were set once and never touched, are a template, not a plan. Don't build an alarm on them.
- A stage can be late in the record and finished in life. Look for "handed over", "sent", "approved" in the comments before calling it late.
- `days_past_end` on an active project means the end date is wrong or the project is. Ask for a new honest date.
- `missing` on a project that is a few days old is normal.
- `date_moves` with a reason and a request is good work: somebody saw it coming. The same date moved often with no reason is the opposite.
- `payments.milestones` with a `due_when_stage_done` fall due only when that stage is closed. A stage left open costs money.
- `payments_overdue` with `nobody_chasing`: the project's owner often does not know. Tell them before more work goes out.
- `client_changes` marked additional scope and still proposed: agree the fee before the drawing, not after.
- Amounts and what the team says among itself never go into anything meant for the client.

## When a project is finished

Every stage closed, papers handed over, last payment in: it should be marked completed. On a building, handover starts the defects period, so open snags still matter. A long list of projects that ended in life but not in the record hides the ones that need help: suggest closing them, a few at a time.
