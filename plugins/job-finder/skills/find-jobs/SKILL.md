---
name: find-jobs
description: Searches job boards, the web and company career pages for new openings, scores them against the person's profile and saves them to their Job Finder dashboard. Use for "find me new jobs", "run a deep job search", "any new openings?", "follow this company", or a pasted job posting to score.
---

# Find jobs

Read `references/data.md`, then the profile, settings and saved jobs. With no dashboard or no roles in the profile, use the `set-up` skill.

## Search

1. **Boards.** Use the Indeed and ZipRecruiter connectors where they are connected, and Dice for technology roles. Try each role with each place, and one or two other titles that employers use for the same work.
2. **Web.** Search for the roles and places on employers' own sites and on boards for the field, such as Idealist for nonprofits, HigherEdJobs for universities or USAJOBS for federal work.
3. **Company pages.** For a deep search, check each employer in `state/companies`. Then suggest up to five new ones that suit the profile, each with a one-line reason, and add only those the person agrees to. Check that a careers page belongs to the right employer, because names repeat: the company's own site must link to it.
   Many careers pages have a public list that is easier to read. If one of these addresses will open, use it:
   - Greenhouse: `https://boards-api.greenhouse.io/v1/boards/<name>/jobs?content=true`
   - Lever: `https://api.lever.co/v0/postings/<name>?mode=json`
   - Ashby: `https://api.ashbyhq.com/posting-api/job-board/<name>?includeCompensation=true`
   If it will not open, search the web for the employer and role instead.

Do not search LinkedIn here. If the LinkedIn switch is on and this is the desktop app, offer the `linkedin-search` skill at the end.

## Check and save

Open each promising posting. Leave out any that has closed, is a results page, asks for money, or does not name its employer. If a posting will not open, save it with `unchecked` true. Then follow "Adding jobs" in `references/data.md`.

A pasted posting goes straight to scoring. If it has no link, leave `url` empty.

## Report

Say how many you added, then the best three: title, employer, why it fits, the main gap, link. Name any source you could not reach. If nothing good turned up, say so and suggest one change to the profile. Never pad the list.
