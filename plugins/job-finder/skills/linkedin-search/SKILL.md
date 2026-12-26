---
name: linkedin-search
description: Searches LinkedIn Jobs in the person's own browser and saves matches to their Job Finder dashboard, only when they have switched LinkedIn on. Use for "search LinkedIn for my job finder" or "check LinkedIn for jobs".
---

# Search LinkedIn

Read `references/data.md`, then `state/settings`.

**If `linkedin` is not true, do not open LinkedIn.** Tell them it is switched off, that the switch is on the dashboard's Matches tab, and that LinkedIn does not allow automated searching and could restrict their account. Offer the `find-jobs` skill instead. Asking in chat does not replace the switch, because the switch shows them the risk.

You need a browser you can control: the Claude desktop app's built-in browser, or Claude in Chrome. Both need a paid plan. With neither, say so and stop.

1. Open `https://www.linkedin.com/jobs/`. If it asks for a sign-in, let the person sign in themselves. Never ask for or type a password.
2. Search their two or three main roles with their places, for the past week. Read at normal pace, and open at most 15 postings in a run.
3. Read only job pages. Do not open people's profiles, message, connect, follow, save, react or press Easy Apply.
4. For each good match, prefer the employer's own posting if it links to one.
5. Follow "Adding jobs" in `references/data.md`, with `source` "LinkedIn".

**Stop at once** if LinkedIn shows a warning, a security check, a CAPTCHA, a limit or an unusual-activity notice. Do not solve it, retry, slow down to avoid it or try another way in. Tell the person what it said and suggest that they turn the switch off.

Report as in a normal search: how many were added, the best three, and anything that stopped you.
