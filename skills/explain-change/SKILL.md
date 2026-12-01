---
name: explain-change
description: >-
  Explain a change or feature as one visual HTML page: its scenarios, the user
  flow, new and changed routes, schema changes, and how data changes step by
  step. Use when the user asks to explain, visualize, or understand a change,
  PR, branch, or feature, or says they did not understand an explanation.
---

# Explain Change

People do not understand a change from a wall of text. They understand it
from the states a user can be in, a flow they can follow with their finger,
and a table that shows what each request writes. Build one page that shows
those, with as few words as possible.

## Gather facts first

Read the change itself: the diff against its base, the PR, the ticket, and the
code around it. Every route, column, default, and status code on the page must
come from the code or the schema, not from memory. Check table and column
names in the schema or migration. When something is unclear, read more code;
ask the user only for decisions the code cannot answer.

## Rules that make it readable

- **Name every state explicitly.** List each variant, status, or enum value by
  its real name, with one plain sentence about what the user experiences.
  Never write wildcards like `*_two_plans` or `hard_*`; spell out each value.
- **Show how names combine.** When values are combinations of two choices,
  draw the grid (one axis per choice) and say that each user lands in exactly
  one cell. Show the "none" or default case beside it.
- **Short boxes, short sentences.** Flowchart boxes hold 2 to 5 words.
  Decisions get dashed boxes with labeled yes and no exits. Any explanation is
  one line under its box.
- **Tables over prose.** Results per audience go in a table with one row per
  case, all cases listed.
- **Data changes as before and after.** Each step reads like: "User does X →
  app calls `METHOD /path` → backend writes:" followed by a table of
  **Table | Column | Before | After**, with the new value highlighted. A step
  that writes nothing says so in one line, and says what it reads.
- **Write in the user's language.** Code names stay as they are.

## Page sections

Use the sections that apply, in this order:

1. **Title and scenarios.** A finding-style title, one line on what the change
   does, then the scenario grid or list.
2. **How a user gets there.** The main journey as a vertical flowchart, from
   the first user action to the outcome.
3. **Routes.** One card per route, badged `new` or `changed`. Each card has
   the method and path, a "when" list (first call, later calls, auth), and the
   response fields as name → meaning. For changed routes, say what changed
   and that the response shape stayed the same, if it did.
4. **Database.** First the schema: new tables and columns with type, default,
   and nullable, plus existing columns that start being written. Say what the
   default state means ("no row = not in the test"). Then the step-by-step
   before and after tables for one realistic user, and one line for how the
   other scenarios differ.
5. **Where it is enforced.** Middleware, guards, or jobs, as a vertical list of
   checks ending in the outcome, beside what is exempt.
6. **Lifecycle.** Short lines for the later moments: expiry, payment,
   cancellation, rollback or kill switch.
7. **Before merge or release.** Dependencies, ordering, and anything fake or
   temporary that must not reach production.

## Build it

Start from [template.html](template.html). It has the styles and one example
of each component: scenario grid, flowchart, route card, schema table, before
and after step, check list, and lifecycle lines. Replace every placeholder
and delete sections that do not apply. Keep it light and dark mode safe, and
check that it reads at phone width.

Publish it where the user can open it: an Artifact when the harness has one,
otherwise write the file and open or preview it. In T3 Code, `html_preview`
shows it before you hand it over. Give the user the link and one short
paragraph, not a second copy of the page in chat.

When the user says part of it is unclear, rewrite that part with fewer words
and more structure. Do not add more explanation text.
