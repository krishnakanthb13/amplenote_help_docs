# Different Ways to Let a Cloud Agent Work Ahead of You

> [← Help Index](../00-index.md) · Category: [Use Cases](./index.md) · [Source ↗](https://www.amplenote.com/help/use_cases_for_plugins_connectors_working_for_you)

When getting the LLM Cloud Agents to do work on your behalf, it's handy to have them start by looking at the plan you constructed via Plan Builder (don't have a plan? [Read about Plan Builder](https://www.amplenote.com/help/dashboard_plan_builder_schedule_quarter_wizard) or Start Plan Now).

Where the prompts below refer to an outdated quarter or year, update the prompt accordingly. For reference, these are the names of the notes that are used by Plan Builder to catalog your "existing tasks per project" and "best ideas per project."

## 1. Get a head start on the top of your Proposed Tasks queue

Your Proposed Tasks are already ranked, so the agent can see what's coming next. Ask it to start on the ones that will reach the top in the next few days:

> Using 'Project Tasks Q4 2026 Work,' find the Proposed Tasks most likely to reach my agenda this week. For each, do the prep: research the open questions, draft any emails, outline any doc. Put it all in a new note called 'Head start: week of [Todo: Fill in start of week date e.g., Dec 7, 2027],' with a link back to each task.

By the time a task reaches your agenda, you aren't starting from a blank page.

![A Head Start note prepared ahead of tasks reaching the agenda](https://images.amplenote.com/fbdb6f56-eeb2-11f1-835b-7373f8153699/f6973ba6-8a54-4f1f-8fb5-138066595fdb.png)

What did it dig up in the actual Head Start note? See for yourself: [it's a day-by-day rundown with relevant notes & ideas to get me started on the right foot](https://public.amplenote.com/oGkM2NQgrbj2KHawBfG9JLPU).

## 2. Self-identify tasks to cherry pick

This idea works great as one of the Dot/Duet queries, because ideally you can run it once daily:

> Have @amplenote check for a note labeled "Top 10 notes to cherry-pick for [Current Month] [Year]". If it doesn't exist, evaluate my notes that have changed in the past quarter, and pick which 10 notes have the most completed tasks, while 1) still having multiple open tasks 2) not being a past event or non-project based (e.g., Xmas list in Jan, grocery list) 3) the note creator matches the current user (i.e., notes.created_by_account_uuid matches the X-Account-UUID header)? From that analysis, create the "Top 10 notes to cherry-pick" with a list of links to notes that have been most active this quarter.

Once you've opened the "Top 10" note:

1. Remove any sub-list-items for tasks that are linked which have been completed
2. Evaluate each non-complete task in the note, and keep a record of { [task UUID] => "Explanation of how you could help" }.
3. Update the "Top 10" note so the base bullet (with the note link) ends in the date you last processed this note's tasks.
4. Create sub-bullets under the note, where each list item links to a task you believe you could help to advance. After the task link, provide a detailed description up to one paragraph, using Rich Footnotes to link to applicable notes or sites for "next steps." You might volunteer to do research in the account, write an email draft, or using any of the skills that you possess.

Finally, provide the user with a list of links they can click to trigger you to begin work on a task. When they click a "Work on task" link, you should create a new, archived note to log all of the steps you are taking on behalf of the task. The note should be tagged "plugins/task-progress", and named after the task UUID that is being undertaken (e.g., "Progress on [Task UUID]"). If the task calls for research, then you should create a second note that presents all the research findings in a maximally human-friendly layout. Give the user a link to your polished research, and a link to view the task from its original note.

[Here is an example response from the query](https://public.amplenote.com/wBQDhvkYUnpFV9eMhuojgtmi).

## 3. Scrape off your barnacle tasks

Every long-time Amplenote user has them: tasks with a Task Score of 4+ that were created more than six months ago and have stayed stuck ever since. Give the agent a quota:

> Find my tasks with a Task Score of 4 or higher that were created more than 6 months ago. Try to resolve 20% of them: do the research, draft the message, or make the decision memo. For any that look obsolete, tell me why so I can delete them.

The agent can read every note you've written and every task you've finished. Add an always-on assistant like Dot or Duet, and your old tasks can get set up for completion before you even have time to start on them.

## 4. Ask for a Project pulse check

> Compare 'Project Builder Q4 2026 Work Progress' with the expectations in 'Q4 2026 Work Plan.' Which three Projects are furthest behind? For each one, choose the two highest-leverage tasks or ideas from 'Project Tasks Q4 2026 Work' and explain why.

That's an honest mid-quarter check-in that takes about 30 seconds of your time, a partial response from submitting this on a real notebook:

![A project-by-project breakdown for what's happening this quarter](https://images.amplenote.com/ca710458-eeb2-11f1-911d-8d280227972c/d57fbb25-9a81-4934-9b4f-79e6d87391b4.png)

Curious about the entire response? [This is the sort of detail you can receive](https://public.amplenote.com/4hwTcUh5USzYDgkSouae4LZh).

## 5. Draft next quarter's plan from this quarter's record

What quarter is coming next? The agent can read what you planned, what you finished, and which ideas never got started:

> Read 'Q4 2026 Work Plan,' 'Project Builder Q4 2026 Work Progress' and 'Completed Tasks by Project Q4 2026 Work.' Summarize what each Project accomplished, list the ideas that never started, and propose 3–5 goals for Q1 2027 that I could bring into Plan Builder.

## 6. Prep for a meeting using years of notes

This is the same idea as our "themes over a month" question, pointed at a person instead of a time period:

> I'm meeting with [name] tomorrow. Find every note that mentions them since 2024, summarize what we've discussed and agreed to, list any open tasks involving them, and suggest three questions I should ask.

This one works especially well from your phone in the hallway, five minutes before the meeting.
