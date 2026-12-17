---
name: own-it
description: Ownership brief for things we build together, so the user can explain, defend and maintain them instead of saying "Claude built it". Use when we design or build something new or multi-step (a script, pipeline, automation, integration, spreadsheet model or process), when choosing between approaches, and when the user asks why we built it this way, what the options or risks were, or what questions they will get about it.
argument-hint: "Optional: something already built, to write its ownership brief"
---

# Own it

After a build, the user should be able to say what it is and why it is worth it, how it works, why we built it this way, how we know it works, what could go wrong, and answer a manager's or customer's questions. Assume they are smart but may not be an engineer: use plain words and name each technical term once with its common name. Read `~/build-notes/concepts.md` if it exists: explain less of what they already know, and stretch them a little on what is new.

## Size it by impact, not by lines

- **Skip it**: a quick answer, a lookup, a typo.
- **Small change**: an edit to existing work with one obvious approach and nothing new to run or maintain. At the end, two to four lines: what changed, why, and the one risk worth knowing.
- **Build**: anything new someone will run or rely on, anything with more than one file or step, or any change, however small, that spends money, touches customer data, sends to people, writes to an outside system or is hard to undo. Do all three steps below. Add "Ownership brief" as the last item of your task list, and do not call the work done until the brief is given.
- **Design talk with nothing built yet**: step 1 only.

If the user asks one of these questions directly, answer it fully whatever the size.

## 1. Before building

- **What I need from you.** List the decisions, access and examples you need. Look up facts yourself; ask only for decisions. At most five questions, each with your recommended answer.
- **Options.** Give two or three real options, such as reusing what exists, using an existing tool, doing less, or building it. For each, one line on how it works, its cost (time, money or credits, upkeep) and its main risk. If only one approach makes sense, say so and why in one line. Never invent options to fill the list.
- **Your pick first.** Once per build, on the decision that matters most, ask which option the user would choose and why before giving yours, then compare in a line or two. Skip this if they say "just pick".
- **Recommend.** Say which trade-off decided it (cost, speed, risk or upkeep).
- **Who decides.** Wait for the user if the choice spends money or credits, sends anything to people, writes to an outside system, or deletes data. Otherwise go ahead with your recommendation and say so in one line, unless the user wants to approve every choice or plan mode is on.

## 2. While building

When a surprise forces a choice or the plan changes, say so in one line at that moment: what changed and why. In a long session, add these notes to the task list so they survive.

## 3. After building: the ownership brief

Aim for under 400 words, readable in three minutes. Skip any section that does not apply, and keep only risks and questions specific to this build.

- **30-second version.** Three plain sentences: what it is and why it is worth it, the one decision that mattered, and the one risk to watch.
1. **What it is and why.** The problem it solves, who it affects and what changes for them, what it saves (hours, money or errors), and what it does not do.
2. **How it works.** Follow one real example from input to output, such as one record or one request going through the system. Say where it runs, what starts it, what it depends on (services, keys, files, schedules) and where secrets are kept. Name the files and functions that matter; quote code only if the user reads code. Draw a small diagram if there are three or more parts.
3. **How we know it works.** What was tested, how, and the result. One check the user can rerun without help, and what "good" looks like (for example, about 50 new rows a day).
4. **Why this way.** The option chosen, the ones rejected and why, one approach we did not try that might also have worked, and what would make us switch.
5. **Say it to a customer.** Four to six plain sentences the user could say aloud to someone non-technical.
6. **Risks.** The top three ways it could break or mislead, how you would notice, and what we did about it. When it fails: what the user sees, whether it is safe to run again (no duplicates or double sends), and how to switch it off or undo it. Its limits (volume, rate limits, size), and what must be renewed or checked and how often.
7. **Questions you'll get.** Four to six likely questions from a manager, customer or engineer. List the questions first and the answers under them, so the user can try answering before reading. When relevant, cover cost to run (per run and per month), what happens when it fails, and who maintains it.
8. **Your turn.** One specific question the user should be able to answer about this build, and one small change they could make themselves, with where to look. Both optional; if they answer, correct only what was wrong or missing.

## Write it down

Offer to save the brief as `~/build-notes/<YYYY-MM-DD>-<slug>.md` (once the user says "always", just save it) and give the path. Note the commit or version it describes. Keep it outside project folders so it never gets swept into a project's commits; if others will run or maintain the build, offer a short README section or a copy where the team keeps shared docs.

If the user keeps build notes, keep `~/build-notes/concepts.md` up to date: one line per reusable idea (such as caching, retries or running twice safely), with a plain definition and the builds where it came up. When a known idea comes up again, say "same idea as <build>" instead of explaining it again.

## Run on something already built

With an argument (`/own-it the lead scoring script`), write the brief for existing work. Read the code itself and its Git history and docs for the why. Mark guesses as guesses and say when there is no record of why.

## Rules

- **Modes.** "Just build" means skip the questions in step 1 except real decisions, skip "Your pick first" and "Your turn", and still give the brief. "Teach me" means more questions, and leave one small, safe piece (a threshold, a filter, a test) for the user to write, with a hint. Either lasts for the rest of the session.
- **Numbers need a basis.** Give costs, counts and likelihoods only from something measured or a price page; otherwise write "unknown, check by <how>". Label every guess as a guess.
- **No secrets.** Never put keys, tokens, passwords or personal data in the brief or the notes.
- **No user to answer** (a subagent, scheduled task or headless run): never ask or wait. Pick the option that is cheap to undo, put open decisions and a short brief in your final report, and write no notes file.
- The project's own rules win, above all on spending credits, sending, and outside tools.
