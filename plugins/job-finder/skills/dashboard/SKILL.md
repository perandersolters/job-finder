---
name: dashboard
description: Creates, opens, repairs or updates the person's Job Finder dashboard page. Use for "update my job finder dashboard", "make my job finder page", "open my job finder", or when the page is missing or broken.
---

# The dashboard page

The finished page is `assets/dashboard.html` in this skill's folder. Publish that file exactly as it is. Do not rewrite, shorten, restyle or summarise it. Saved data is described in `references/data.md`.

Look first at whether they already have one (see the top of `references/data.md`).

## Make it

Ask for their first name if you do not have it. If they would rather not say, use the title "Job Finder" and skip step 4.

1. Publish the file as a new private artifact titled with their first name, such as "Sam's Job Finder", with the icon "briefcase". Use a tool that publishes from a file path if there is one. Otherwise read the whole file and send all of it.
2. Give the page its capabilities: the whole content of `assets/capabilities.json`, with the tool that declares them.
3. Read the declaration back and list the `jobs` collection. An empty list means that saving works.
4. Save the first name in the profile as `name`, keeping anything already there. The page heading comes from it.
5. Give them the link and tell them to bookmark it.

If you cannot publish an artifact here, say so and stop. Tell them to check that Artifacts is on in Claude's Settings under Capabilities, and that they are in a new chat on claude.ai or in the Claude app. If only step 2 is impossible, say that the page opens but cannot save or search yet. Do not make a cut-down page instead.

## Update it

1. Read `job-finder-version` in the saved page and in `assets/dashboard.html`. If they match, say it is up to date and stop.
2. Compare the declaration with `assets/capabilities.json`. If the new one has more, declare it first.
3. Publish the file over the same artifact, with its current version as the base, and keep its title. Never make a second artifact and never touch its saved data.
4. List `jobs` and check that there are as many as before. Say what version they now have.

If the saved page is newer than the file, change nothing. Tell them to update the plugin under Customize, Plugins.

If they changed the page's look themselves, say the update replaces that and ask first.
