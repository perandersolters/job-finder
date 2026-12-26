---
name: daily-search
description: Sets up, changes or stops a scheduled Job Finder search. Use for "set up a daily search for my job finder", "search every morning", or "stop the daily search".
---

# Daily search

Scheduled tasks need a paid Claude plan. If you have no tool to create one, say so. Tell them that Find jobs on the page does the same search whenever they press it.

1. Ask what time and which days. Suggest weekday mornings. Look for an existing Job Finder schedule first and change it rather than add a second.
2. Create the task with this instruction:

   > Use the Job Finder plugin's find-jobs skill to look for new openings and save them to my dashboard. Do not search LinkedIn, apply to anything or send anything. Reply with the number added, the best three with links, and follow-ups due today. If nothing is new, say so in one line.

3. Confirm the time, their time zone and how to stop it. Mention that each run counts toward their Claude usage.

LinkedIn is never part of a scheduled run, because nobody is there to see a warning.
