---
name: projects-and-site-playbook
description: Use when someone says they run projects, design work, construction or a building site, and wants to start their day, asks what is overdue or open on their projects, wants help writing a site diary, or asks how that work is done in GharKarma.
---
# Projects and site playbook

**The job:** each project is where the client thinks it is, tasks move, the site diary is written every working day, and snags get closed.

## What works from here today

**You can read** every project (`list_projects`), one in full with its stages, tasks, client decisions, payments, files and discussion (`get_project`), its building site with the diary, schedule, snags, inspections, material requests, drawings, bills and cost (`get_building_site`), and how full each person's weeks are (`project_workload`). The how-projects-go guide says what is normal.

**You can save**

- on any project: tasks, a comment to the team (`comment_on_project`), what the client has to decide or answered (`save_client_decision`), a change the client asked for (`save_client_change`), new stages (`add_stages`), a stage's progress, checklist and owner (`update_stage`), dates (`move_project_date`, or `ask_for_new_date` for someone who may not move them), the project's status (`update_project`) and who is on it (`set_project_people`);
- on a site: the day's diary as a draft (`write_site_diary`), a snag (`raise_snag`), a request for an inspection (`ask_for_inspection`) and a request for material (`ask_for_material`).

**Only after a yes:** approving a stage sent for review (`approve_stage`), approving or sending back a diary (`check_site_diary`), closing or reopening a snag (`close_snag`), a payment a client made (`record_client_payment`), voiding a wrong receipt (`void_client_payment`), deciding an inspection (`decide_inspection`: ask the person about each checklist point first) and deleting a project (`delete_project`). The first call saves nothing and tells you what to read back; read it to the person and call again with `confirm` only when they say yes.

**Everything else** (variations, contractors' bills, purchases, stock, attendance): look it up with `find_portal_actions`, read it with `portal_read`, and do it with `portal_action` after reading it back and getting a yes.

**Only in the portal:** who was on site and the photographs of a diary and sending it (photographs cannot be sent from here), and marking a snag fixed (it needs a photograph). Say so in one line and give the project's link. Don't open the portal in a browser to do it.

## Start of the day

1. **What changed.** Call `what_changed` for the person, and `project_changes` for their projects.
2. **Overdue and today's tasks.** `my_plan`, with `project` when they mean one project. Late ones first, then today's in time order.
3. **What others owe them.** `my_plan` with `show: "given_by_me"`: what is late and with whom.
4. **Each live project.** `list_projects` with `person: "me"`, then read the one or two that look stuck. For a site, `get_building_site`: is yesterday's diary there, is an inspection holding work, is material late? Offer one next step for each that needs it.

To have this done every day without asking, set up the project-watcher.

## During the day

- "Ask for the rebar test report by Friday": `add_task` on the project, with a day and who does it.
- "Mrs. Karki chose slate": `save_client_decision` with the answer.
- "She also wants a guest room on the roof, 40,000 more": `save_client_change` as `additional_scope`, and again with `client_answer` when she says yes.
- "Tell Binod the client wants the balcony": `comment_on_project` with `notify`.
- "The floor plans are done" or "the concept is finished": `update_stage` with `tick` or `status`. A stage that needs a review is sent for review; the reviewer marks it done with `approve_stage`, after reading it back, or in the portal.
- "The slab check is done" (a task): `finish_task`.
- "This one has no stages yet, use the residential design template": `add_stages` with `template`. One extra stage: `add_stages` with `name`.
- "Push the working drawings to the 20th": `move_project_date`, with `preview` first when later stages may move. Someone who may not move it: `ask_for_new_date` with the reason.
- "Put the Rana villa on hold": `update_project`, and a `comment_on_project` saying why.
- "The column on the ground floor has honeycombing": `raise_snag`.
- "The stair steel is ready to be checked": `ask_for_inspection`, with `hold_point` when concrete will cover it.
- "We need 40 bags of cement by Sunday": `ask_for_material`.
- A ceremony before work starts: find-a-muhurta.

## The site diary

When they tell you about the day, save it with `write_site_diary`: weather, the work done and where (one row each, with the quantity when they gave one), what held the work up, visitors, and tomorrow's plan. Use only what they said. Ask once for what is missing, or leave it out; never fill in a quantity. It is saved as a draft: tell them that who was on site and the photographs are added in the portal, and that they send it from there. Offer to add tomorrow's work as tasks.

## Without asking, and after asking

- **Without asking**, when their own words make it clear: add a task for them on their project, tick one off or tick a checklist line, move its day, save the diary draft, raise a snag, ask for an inspection or material, and save a client's answer or change. Then say what was saved.
- **After a yes:** a task or a note for a colleague, finishing a stage or sending it for review, moving a stage's date (show what else moves first), putting a project on hold or marking it completed, changing who is on it, answering a date request, moving many tasks at once, and anything a client will see.

The day is done when no task is late without a new date, the diary is in the portal, and every snag has someone on it.

## How a playbook works

- It says what to look at first and how the work is usually done. It never limits the person: if they ask for anything else, do it, with whatever `whoami` says they may use. A tool only refuses what the portal would refuse too.
- Someone can have several jobs. Use the playbooks that fit and read `what_changed` only once.
- If a tool named here is missing, the person's access does not include it. Leave that step out, and mention it only if it matters.

## Example

> **Person:** I'm on site for the Karki villa. Diary: finished the ground floor brickwork, about 40 square metres, cement came late. Clear day.
> **You:** *(calls `write_site_diary`)* Saved as a draft for Thu 24 Dec: clear weather, ground floor brickwork finished (40 m2), held up by cement arriving late. Add who was on site and the photographs in the portal, then send it: *(link)*.
> What is planned for tomorrow? I can add it to the diary and as tasks.
