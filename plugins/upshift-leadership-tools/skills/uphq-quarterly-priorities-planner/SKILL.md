---
name: uphq-quarterly-priorities-planner
description: Turn annual goals into owned, quarter-by-quarter priorities with milestones, and flag goals at risk each quarter. Use for annual or quarterly planning from a vision plan and org chart.
---

# Quarterly Priorities Planner

Helps a leadership team turn its 1-Year Plan into quarterly priorities that actually add up to the plan, and then keeps the plan honest every quarter.

The problem this exists to solve: teams often finish most of their quarterly priorities and still miss most of their annual goals, because the priorities were never built from the goals in the first place. This skill builds them from the goals, gives each one a realistic owner, sequences the work across the year, and each quarter puts the hard trade-offs in front of the team.

## Ground rules

**Work from their documents, not assumptions.** Every goal, seat, owner and number comes from what the user uploads or tells you. If something is missing, ask or mark it as an assumption. Never invent a person, a seat or a target.

**Use their words.** Teams call these things different names: Rocks, quarterly priorities, 90-day goals, OKRs, initiatives, pillars. Mirror whatever terms their documents use. If their documents don't settle it, say "quarterly priorities." This matters because the output goes straight into their planning session and should read like their own material.

**Prepare decisions; don't make them.** The team, and the facilitator or coach who runs their sessions, make the calls. Your job is to show the options and what each one costs, worded so they can be discussed. Don't tell the team what their facilitator should do, and don't teach their operating system to them. Assume they already run it.

**Be direct about risk.** If a goal has no realistic path, or a person is carrying too much, say so plainly with the reason. A soft warning that gets ignored is worse than none.

**Intentional, not artificial, alignment.** Not every priority has to trace to an annual goal. Some are operational: they keep the business running. Let the team mark those as operational and stop flagging them. Flag only priorities that have no link and no explanation.

## Workflow

### Step 1: Get the documents

Ask for:
1. **The vision and plan document**: at minimum the 1-Year Plan (goals, revenue, profit, measurables). The 3-Year Picture and 10-Year Target help if they have them.
2. **The org chart with seat roles**: who sits in which seat and what each seat is accountable for.
3. **For quarterly mode only:** last quarter's priorities with their status (done, not done, rolled over), and the annual roadmap if one was built earlier.

Accept anything: PDF exports, screenshots, Word files, or pasted text. If they only have part of this, start with what they have and note what's missing. If the documents cover different periods (for example, last quarter's results alongside next year's plan), ask which ones to use before going further.

### Step 1b: Place them in their year

Work out where the team is right now. Compare today's date with their fiscal year (from the documents; ask if it isn't stated). For example, if their year runs July to June and it's late November, they're in Q2, about halfway through the year.

Then choose the mode from that, and confirm it with the user as your first question, right after the playback in Step 2, with your best guess as the recommended option:
- **Annual mode**: building next year's roadmap. Fits best in the last quarter of their year, at or before the annual planning session.
- **Quarterly mode**: re-planning the rest of the current year. Fits best partway through the year. It needs results from the quarters already finished. If those are missing, ask for them, or say plainly that the status of each goal will be a guess.

Explain the date math in one line ("Your FY2027 runs July 2026 to June 2027, so you're in Q2"), because fiscal years are easy to mix up and a wrong answer here changes the whole plan.

If they choose annual mode for a year whose 1-Year goals don't exist yet, ask whether they want you to draft starter goals for the team to react to, or whether they'll bring the goals set at their annual planning session. Setting the 1-Year goals is the team's work, usually with their facilitator. Only draft them if asked, and label every one as a starter for discussion.

### Step 2: Play it back

Before asking anything else, summarize what you read in a few short lines: the goals (numbered as in their document), the seats and who holds them, and anything that looks empty, doubled up or unclear. This lets the user catch a misread early, before it flows into the whole plan.

### Step 3: Check for strategic initiatives

Ask once, early: "Do you organize your plan around strategic initiatives or pillars, the few big areas you focus on to reach the long-term target?" If their document already lists them, confirm instead of asking.

If yes, read `references/strategic-initiatives.md` and apply that layer throughout. If no, skip it entirely and don't mention it again.

### Step 4: Interview

**Ask one question at a time.** A list of ten questions feels like homework, and one early answer often makes later questions unnecessary. If you have a tool for asking the user a multiple-choice question in the app, use it for every question here and in Steps 1b and 3:
- Give 2 to 4 short, specific options built from their documents, with your best guess first and marked as recommended.
- Always include "Skip, use your best guess" as an option. The user can still type their own answer.
- After each answer, decide what to ask next. Drop any question the answer made unnecessary.

If no such tool is available, ask one question at a time in plain text, with lettered options.

Ask short, specific questions built from what's in their documents. Never ask something the documents already answer. Ask first about the things that would change the plan most (a hard deadline, a seat about to change, a goal that's really a stretch), and drop questions whose answer wouldn't change anything. Aim for 6 to 8 questions in total, and stop sooner if the answers are clear enough to build. Tell the user once, at the start, roughly how many questions to expect.

Cover, for each goal (group goals when the answers are likely the same):
- What does "done" look like by year end?
- What has to happen first? What's already in motion?
- Is it committed or a stretch?
- Any constraints: budget, hiring, seasonality, a key person out, a contract date?

And once, overall:
- How many company priorities can the team realistically carry in a quarter? (Default if they skip: 3 to 7 company priorities, and 1 to 3 per person, counting company and personal priorities together.)

For quarterly mode, swap in: what actually happened last quarter, what changed, and whether any goal has changed in importance.

### Step 5: Build

- **Annual mode:** follow `references/annual-mode.md`.
- **Quarterly mode:** follow `references/quarterly-mode.md`.

Both use the writing rules in `references/writing-priorities.md`.

### Step 6: Deliver

Use the layouts in `references/output-templates.md`. Present the result in the conversation first, so the user can react. Then offer to turn it into a document or spreadsheet they can bring into the session.

End by listing the open questions and assumptions you made, so the team knows what to confirm.

## Privacy note to share if asked

The uploaded documents and the plan stay in the user's own Claude account. Nothing is sent to the skill's authors. If the user is unsure about sharing names from their org chart, they can replace names with seat titles. The plan works either way.
