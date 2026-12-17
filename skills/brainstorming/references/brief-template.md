# Brief template

Fill in what the conversation settled. Leave out sections that don't apply; don't pad. Mark each item's origin where it isn't obvious: **user** (the user decided), **agreed** (suggested and accepted), or a source for facts.

```markdown
# <Topic>: brief

- Date: <YYYY-MM-DD>
- Status: agreed with the user / draft (<what is missing>)
- Next step: <orchestrated-planning / direct implementation / shelved>

## Motivation
<What hurts now, why now, what happens if nothing is done.>

## Goal and success criteria
<What is different afterward. Observable criteria, one per line.>

## Direction
<The chosen direction in a few sentences, and why the user chose it.>

## Scope
- In: <...>
- Out: <... and why, when the reason matters>

## Decisions
| ID | Decision | Origin | Reason |
|---|---|---|---|
| B1 | <...> | user / agreed | <...> |

## Constraints
<Deadlines, platforms, things that must not change, budget. With source where it is a fact about the system.>

## Directions considered and set aside
- <Direction>: <one line on why it was set aside, so planning doesn't revive it without cause>

## Risks and assumptions
- <Assumption the direction rests on, and what would show it is wrong>

## Hard-to-reverse choices
<Choices the direction implies that will be expensive to change later. Planning should treat these as long-term decisions.>

## Open questions for planning
- <Question> — <why it matters; any lean the user expressed>

## Known facts
- <Fact> (<file:line, URL, or command>)
```
