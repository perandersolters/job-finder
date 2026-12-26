---
name: set-up
description: First-time set-up of the Job Finder, or a redo of the profile. Use for "set up my job finder", "get started with my job search", "change what jobs I'm looking for", or when another Job Finder skill finds no dashboard or an empty profile.
---

# Set up the job finder

Friendly, short, one topic at a time. The person may never have used Claude for this. Read `references/data.md` for where answers are saved.

1. **Name, then page.** First ask what first name the page should show, and wait for the answer. The page is theirs and says so: "Sam's Job Finder". If they have no dashboard, make it with the `dashboard` skill under that name. Save the name in the profile as `name` straight away, before any other question, so the heading is right the first time they open the page. Give the link and call it by that name. If they would rather not give a name, leave it empty and the page says "Job Finder".
2. **Resume.** Ask them to drop their resume and two or three things they have written on the page's My profile tab and press "Read my files", or to attach them here. If attached here, save the text under `files`, fill `facts` from what the resume states and `voice` from the writing samples, and leave out street address, phone, email and birth date. Show both and ask what is wrong.
3. **Questions.** Ask these a few at a time. Skip what the profile already answers, and accept "not sure":
   - What would you like to do next? If unsure, suggest four directions drawn from their background, one of them unexpected.
   - What parts of past jobs did you enjoy? What do you never want to do again?
   - Where, and is remote, hybrid or on site best?
   - The lowest pay you would accept, and what you are aiming for?
   - Anything that rules a job out at once?
   - What kind of employer matters to you? Any you already admire?
4. **What matters most.** The weights start at role fit 30, experience 25, company 20, location and hours 15, pay 10. Ask which one or two matter most, propose numbers, and save what they agree to. The sliders on the page change them at any time.
5. **Job boards.** Ask them to connect Indeed and ZipRecruiter in Claude under Customize, Connectors. Add Dice only for technology jobs. Web search works without any of them.
6. **Finish.** Save the profile, tell them to open the page and press Find jobs, and offer to run the first search here.

Say once that LinkedIn is off, that the switch on the page turns it on, and that it needs Claude Pro and the desktop app. Do not push them to upgrade or to turn it on.
