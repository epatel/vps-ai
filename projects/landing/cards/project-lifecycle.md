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
| Schema change | not relevant | change it and recreate the database | migration |
| Breaking change | free | free, fix all callers in the same change | needs the user's yes and a new version |
| Backups | no | no | yes, with a tested restore |
| Tests | no | core logic | core logic, each fixed bug, each migration |
| Deploy | no | any way that works | repeatable, with a way back |

**The data decides, not the version number.** If somebody would miss the data, the project is Running, also at version
0.3. If different parts are in different stages, put a stage section in the `CLAUDE.md` of each part.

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
- Development data is disposable. Change the schema directly and recreate the database. Write no migrations, also if
  another card asks for them. Say what you wipe before you do it.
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
- Every schema change is a migration. Test it on a copy, and make a backup before it runs live.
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

## Going back

A project can go from Running to Building only when no real data or users are left, or when they stay on a separate
installation that the new work cannot reach. A large rewrite of a running project is Building in its own branch or
directory, with its own database. The old one stays Running.

## With other cards

- **Standing Defaults** asks for a migration path from the first table. In Building, the stage section wins, and the
  migration path waits for the checklist. The rule about Python virtual environments applies in every stage.
- **API Contracts** has version rules for sides that are released separately. They start when a version is released to
  somebody outside the project. One definition per format is useful from the start.
- **Shared Project Plan** says what is being worked on now. The stage says how careful to be. Keep the stage in
  `CLAUDE.md` only, so that the two cannot disagree.

## When to apply

Apply this to a project that stores data or will have users, most of all a new one. Skip it for a one-off script.

The pattern is new and has not been tried across a full project yet. Treat it as experimental.
