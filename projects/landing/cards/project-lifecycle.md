# Project Lifecycle ⚗️

## Problem

Agents treat every project as if it were in production. They write migrations for a database that holds only test
data, keep old function signatures that nobody calls, and add backups before there is anything to lose. The reverse is
worse: an agent wipes a database in a project that got real users last week.

The code does not say which case applies. The user knows, so write it down.

## Solution

A project is in one of three stages. `CLAUDE.md` holds a short section for the current stage only, copied from this
card. Every session then knows the rules, and nobody reads this card again until the stage changes.

| | Planning | Building | Running |
|---|---|---|---|
| Question | What do we make, and why? | Does it work? | Does it keep working? |
| Typical version | none | 0.x | 1.0 and later |
| Data | none | disposable | real, never lost |
| Schema change | not relevant | recreate the database, or convert it once by hand | one migration per deployment |
| Breaking change | free | free, fix all callers in the same change | needs the user's yes and a new version |
| Backups | no | no | yes, with a tested restore |
| Tests | no | core logic | core logic, each fixed bug, each migration |
| Deploy | no | any way that works | repeatable, with a way back |

**Users and data decide, not the version number.** If people depend on the project, or somebody would miss the data, it is
Running, also at version 0.3. If different parts are in different stages, put a stage section in the `CLAUDE.md` of each part.

## Schema changes while Building

A migration is for databases that you cannot reach or recreate. While Building there are none, so a migration is code,
a version number and tests for an upgrade that never happens. Do this instead:

1. Change the schema where it is defined, so that a new database is correct from the start.
2. Recreate the development database. If its data is worth keeping, copy the database first, and then convert it once: an
   `ALTER TABLE` by hand or a throwaway script.
3. Check the result, and delete the script. Do not commit it, and do not give it a version number.

If the project already has migrations, add no new ones. Fold them into one current schema only when the user agrees and
no database still needs them.

## Schema changes while Running: one migration per deployment

The live database only goes from one deployed schema to the next. It never sees the steps that you tried in between, so
do not ship them.

1. While you develop, change the local database freely, as in Building.
2. Before you deploy, consolidate: write one migration from the schema that is live now to the new one. Remove the steps
   in between.
3. Test that migration on a copy of the live database, or on a database with the deployed schema. The result must have
   the same schema as a new database.
4. Recreate your local database. It already has the changes, so the new migration would fail on it. To keep its data, set
   its schema version by hand instead.
5. After it is deployed, never edit it. The next change is a new migration.

If several installations run different versions, each released version counts as deployed. Keep one migration for each
step between releases.

## Rules in every stage

- No secrets in git.
- Work is committed, so that code can always be recovered.
- Before you delete data, say what you delete. If you are not sure that it is disposable, ask.
- "Disposable" covers only this project's own development data. It never covers other databases, files or accounts.

## Set or change the stage

Only the user decides the stage. An agent can propose a change, but never makes it on its own.

1. If the stage is new or unclear, ask the user. Propose one, with the reason.
2. When the project moves to Running, do the checklist below first.
3. Copy the block for the new stage into `CLAUDE.md`. Replace the whole old `## Project stage` section, so that there is
   only ever one. If the project keeps its shared instructions in `AGENTS.md`, put the section there.
4. Fill in the `<…>` parts. Remove lines that cannot apply, such as database lines in a project without stored data.
   Add project-specific lines if the user wants them.
5. Copy the text itself. Do not import this card with `@`: that loads all of it in every session.

### Block: Planning

```markdown
## Project stage: Planning (since <YYYY-MM-DD>)

- Focus: decide what to build. Settle the goal, the non-goals, the biggest risks and the smallest useful first version.
- Write decisions and open questions down. Ask instead of guessing.
- Code is only for answering a question. Treat it as throwaway, and do not build the product on it.
- Not now: production code, CI, deployment, backups, migrations.
- Only the user changes the stage. Propose Building when the first version is agreed.
- Read `cards/project-lifecycle.md` only to change the stage.
```

### Block: Building

```markdown
## Project stage: Building, before 1.0 (since <YYYY-MM-DD>)

- Focus: get the core working from end to end, and learn from it. Prefer simple code that is easy to change.
- Development data is disposable. Change the schema where it is defined and recreate the database. Say what you wipe
  before you do it.
- Write no migrations and use no schema version numbers for this, also if another card asks for them. To keep some data,
  copy the database, convert it once with a throwaway command or script, and do not commit the script.
- Keep this data anyway: <what to keep, or "nothing">
- Break APIs, formats and config freely. Update all callers in the same change. Keep no compatibility code.
- Test the core logic. Keep one command that sets up and starts the project from nothing.
- Not now: backups, monitoring, scaling, zero-downtime deploys.
- Only the user changes the stage. Propose Running before real users or data that cannot be recreated arrive.
- Read `cards/project-lifecycle.md` only to change the stage.
```

### Block: Running

```markdown
## Project stage: Running (since <YYYY-MM-DD>)

- Focus: keep it working for its users. Prefer small changes that can be undone.
- Data is real. Never wipe, reset or recreate the live database. Ask before any command that deletes or rewrites data.
- Change the local database freely while you develop. Before a deployment, consolidate all schema changes since the last
  one into one migration. Test it on a copy, and make a backup before it runs live. Never edit a deployed migration.
- Backups: <where, how often, how to restore>
- Breaking changes to APIs, formats or config need the user's yes and a new version.
- Deploy: <command>. Go back: <command>
- Each fixed bug gets a test.
- Accepted gaps: <checklist items that the user postponed, or "none">
- Only the user changes the stage. Read `cards/project-lifecycle.md` only to change the stage.
```

## Checklist: from Building to Running

This is where the postponed work comes due. Go through it with the user. The user can postpone an item: write it under
"Accepted gaps" in the block.

- [ ] **Schema baseline.** The current schema becomes migration 1, and a migration runner is in place. Then either wipe
      the database one last time and let the runner create it, or keep the data and record it as version 1 by hand.
      Without that record, the runner tries to create tables that exist.
- [ ] **Backups** run automatically, are stored on another machine, and one restore has been tested.
- [ ] **Test data and shortcuts are gone:** seed users, debug switches, default passwords, reset commands that can reach
      the live database.
- [ ] **Live and development are separate:** different databases and different credentials.
- [ ] **Security basics:** secrets come from outside the repo, access is checked, inputs from outside are validated.
- [ ] **Deploy and go back** are one documented command each, and both have been tried.
- [ ] **Failures are visible:** logs that you can find, and a notice when the service is down.
- [ ] **Version 1.0** is tagged, if the project uses versions. From here a breaking change is a new major version.

A small tool without stored data or a server needs only a few of these. Skip what cannot apply.

If the program runs on the users' own devices (desktop, phone, firmware), the live data is there, and you cannot back it
up or repair it. Then read "backups" as "an upgrade never loses the user's data", tested from each released version. Read
"go back" as "a fixed release can be sent out quickly". Change those lines in the block to match.

## Going back

A project can go from Running to Building only when no real data or users are left, or when they stay on a separate
installation that the new work cannot reach. A large rewrite of a running project is Building in its own branch or
directory, with its own database. The old one stays Running.

## With other cards

- **Standing Defaults** asks for a migration path from the first table. In Building, the stage section wins: schema
  changes are done once, by hand, and the migration path waits for the checklist. In Running, its rule "never edit a
  migration that has already run anywhere" counts from the deployment: a migration that ran only on a development database
  can still be consolidated. The rule about Python virtual environments applies in every stage.
- **API Contracts** has version rules for sides that are released separately. They start when a version is released to
  somebody outside the project. One definition per format is useful from the start.
- **Shared Project Plan** says what is being worked on now. The stage says how careful to be. Keep the stage in
  `CLAUDE.md` only, so that the two cannot disagree.

## When to apply

Apply this to a project that stores data or will have users, most of all a new one. Skip it for a one-off script.

The pattern is new and has not been tried across a full project yet. Treat it as experimental.
