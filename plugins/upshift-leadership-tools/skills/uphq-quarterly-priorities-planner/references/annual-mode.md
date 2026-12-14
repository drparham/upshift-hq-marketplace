# Annual mode: from 1-Year goals to a quarter-by-quarter roadmap

The output is a **draft roadmap**, not committed priorities. Most teams set priorities one quarter at a time, and that discipline is right: things change. The roadmap is what each quarterly session starts from, so the team can see whether the year still adds up. Say this once in the output.

Use the team's own fiscal year. If their year runs July to June, Q1 is July to September. Label quarters the way their documents do, and if their documents mix calendar and fiscal labels, point it out and ask which one they report on.

## 1. Sort the goals: outcomes vs. work

Some goals are outcomes: revenue, profit, ARR, meals served, members. They're the result of other work, and usually show up on the scorecard. Don't force a sequence of priorities under an outcome goal. Instead:
- Give it to the seat accountable for that number.
- Show which other goals drive it ("depends on goals 2 and 3").
- Add a priority only when there's a specific lever to pull, like a pricing change or a sales hire.

Everything else is a work goal. Break those down in step 2.

## 2. Break each work goal into priorities

For each 1-Year goal, decide whether it fits in one quarter or needs a sequence. A sequence is usually phases: decide, prepare, execute, prove. For example, "Implement new ERP" might be Q1 select the platform, Q2 contract and data cleanup, Q3 go live with finance, Q4 roll out to operations.

Each priority must be completable in about 90 days and pass the tests in `writing-priorities.md`.

If a goal is really ongoing product or engineering delivery that won't break cleanly into 90-day pieces, see the "Tech and product work" section of `writing-priorities.md`.

## 3. Propose an owner from the org chart

Assign each goal to the seat that is accountable for that area in their org chart. All priorities under a goal default to the goal's owner, but a priority can move to another seat when the work clearly sits there (for example, a hiring priority under an operations goal might belong to the person who owns hiring).

Base this on the seat's stated roles, not on who seems most senior. When the right seat is empty, or held by someone who also holds other seats, assign it to the person who holds it today and flag it.

Flag:
- **No clear owner**: no seat's roles cover the goal.
- **Empty seat**: the right seat has no one in it.
- **Doubled-up seat**: one person holds several seats, and the goals land on them from more than one direction.
- **Overloaded person**: more priorities in a quarter than the capacity rule allows.

## 4. Map dependencies

List what must finish before what. Look for:
- Hires that must happen before the work they enable
- Decisions or selections that must come before implementation
- Money: a funding, revenue or profit goal that pays for another goal
- Compliance, certification or contract dates that gate other work
- Shared people: two goals that need the same person at the same time

## 5. Place priorities in quarters

Order by dependency first, then balance by capacity:
- Respect the capacity rule from the interview (default: 3 to 7 company priorities per quarter, 1 to 3 per person).
- Avoid stacking Q4. Work planned for Q4 has no room to slip. If a goal's path depends on a Q4 priority, flag it as **thin**.
- Front-load anything with a long lead time (hiring, contracts, certifications).
- Leave visible slack. If a quarter is at or near capacity, say so, and name which priority you'd drop or move first if the team wants room. The plan should have space for the surprises every year brings.

## 6. Work in the team's own drafts

If the team brought draft priorities, don't set them aside. Map each one to the goal it serves, and show them in a table: the draft, the goal it serves (or "operational," or "none"), and the rewrite. Keep their wording where you can.
- Vague drafts get rewritten to pass the tests in `writing-priorities.md`.
- Drafts that are really a goal get broken into a sequence.
- Drafts that are really a to-do get moved off the list.
- Drafts that trace to no goal: ask whether they're operational. If not, suggest cutting them or moving them to the department level.

If they have more drafts than the capacity rule allows, rank them by impact on the goals and say which ones you'd move to the department level or later.

## 7. Add milestones

Inside each priority for the **first quarter**, lay out milestones by week or by two-week block, ending on the finish line. Later quarters get 2 to 4 checkpoint milestones only, since they'll be re-planned anyway.

## 8. Check the whole year

Before delivering, test the roadmap against the goals:
- Does every goal have a path that finishes by year end? If not, say which goal and why.
- Does any goal have no priority at all in the first half? That's usually a goal the team doesn't really believe in, or doesn't know how to start. Ask which.
- Are there priorities the user mentioned that trace to no goal? Ask whether they're operational. If yes, keep them and mark them **operational**. If no, ask what goal they serve or whether to cut them.
- Can each goal's finish line even happen inside the year? Check external lead times: certifications with observation windows, permits, build-outs, hiring cycles, contract dates, and goals that measure results after a launch ("profitable by month 9" when the launch is in Q3). If not, say so and ask what the team means.
- If they gave a 3-Year Picture: does this year's set of goals move it? Note any 3-Year item with nothing aimed at it this year.

The honest pitch is "every goal has a path, and here's where the path is thin." Never promise every goal will be completed.
