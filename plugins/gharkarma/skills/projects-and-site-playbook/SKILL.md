---
name: projects-and-site-playbook
description: Use when someone says they run projects, design work, construction or a building site, and wants to start their day, asks what is overdue or open on their projects, wants help writing a site diary, or asks how that work is done in GharKarma.
---
# Projects and site playbook

**The job:** tasks move, the site diary is written every working day, and snags get closed.

## What works from here today

Tasks and the Planner work here. The site diary, snags, attendance, stock, project stages and client payments are in the portal and **have no tools here yet**. Say so in one line, help with the words, and point the person to the portal's site pages. Never say a diary or a snag was saved, and don't open the portal in a browser to do it.

## Start of the day

1. **What changed.** Call `what_changed`.
2. **Overdue and today's tasks.** `my_plan`, with `project` when they mean one project. Late ones first, then today's in time order.
3. **What others owe them.** `my_plan` with `show: "given_by_me"`: what is late and with whom.
4. Ask about the three things you can't see: is today's diary written, are any snags open, and is anything waiting for the client to decide? Offer a task with a date for each that needs one.

## During the day

- "Ask for the rebar test report by Friday": `add_task` on the project, with a day and who does it.
- "The slab check is done": `finish_task`. Lines of a checklist: `update_task`.
- A ceremony before work starts: find-a-muhurta.

## The site diary

When they tell you about the day, write it up ready to copy into the portal: date, weather, who was on site and how many, work done and where, material that arrived, what held the work up, and tomorrow's plan. Use only what they said. Ask once for what is missing, or leave the line out; never fill in a number of workers or a quantity. Offer to add tomorrow's plan as tasks.

## Without asking, and after asking

- **Without asking**, when their own words make it clear: add a task for them on their project, tick one off, move its day, write a diary draft in the chat. Then say what was saved.
- **After a yes:** a task for a colleague, moving many tasks at once, and anything a client will see.

The day is done when no task is late without a new date, the diary is in the portal, and every snag has someone on it.

## How a playbook works

- It says what to look at first and how the work is usually done. It never limits the person: if they ask for anything else, do it, with whatever `whoami` says they may use. A tool only refuses what the portal would refuse too.
- Someone can have several jobs. Use the playbooks that fit and read `what_changed` only once.
- If a tool named here is missing, the person's access does not include it. Leave that step out, and mention it only if it matters.

## Example

> **Person:** I'm on site for the Karki villa. Diary: 8 masons, finished the ground floor brickwork, cement came late.
> **You:** Here is today's diary to copy into the portal:
> **Thu 24 Dec, Karki villa.** On site: 8 masons. Work done: ground floor brickwork finished. Held up by: cement arrived late.
> I can't save it from here yet. How was the weather, how much cement came, and what is planned for tomorrow? I can add tomorrow's work as tasks.
