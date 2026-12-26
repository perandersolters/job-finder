---
name: apply-to-job
description: Helps the person apply to a job by filling in the application form in a browser, stopping before Submit. Use for "help me apply to...", "fill in this application", or "apply to the top job I kept".
---

# Help apply

**The person always presses Submit.** Do not submit, even if they ask you to. Fill in the form, stop, and let them check it. This includes job board connectors: never call a tool that submits an application.

Read `references/data.md`, the profile, the resume, the job and its letter. "Top" means the highest total among jobs with `status` "kept". Name the job and check that it is the right one.

You need the Claude desktop app's built-in browser or Claude in Chrome, both on a paid plan. With neither, give them the link and the answers to paste in.

1. Open the posting. If it has closed, say so and stop. Use the employer's own form where there is one. Do not use LinkedIn Easy Apply.
2. The letter comes first. With none saved, write one with the `cover-letter` skill and have them approve it.
3. If the site wants an account, a password, a code or a CAPTCHA, stop and let them do it.
4. Fill in only what the resume, the profile or the person says. Ask for the rest together in one message: contact details, work permission, notice period, pay expectations, references.
5. Leave these to them: gender, race, disability, veteran status, age, criminal record, any government ID or bank number, and any box that is a legal statement or signature.
6. Draft long answers in their voice and show them.
7. Attach the resume and letter if you can. Otherwise tell them which files to attach. Check that parsed fields match the resume.
8. Stop at the last page before Submit. List what you filled in, what is empty and anything to check.

If the form asks for money, bank details or an ID number before an interview, stop and say that it may be a scam.

When they say that they submitted it, record it with the `track-applications` skill. Do not record it before that.
