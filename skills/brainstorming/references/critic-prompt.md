# Devil's-advocate prompt (Step 3)

For a fresh Sonnet reviewer (`subagent_type: "ecoskills:reviewer"`, or `"general-purpose"` if that type isn't available): `model: "sonnet"`. Fill in the `<...>` parts. Pass only the draft brief, not the conversation or your own view of it.

```markdown
# Request: Challenge a draft brief before it goes to planning

The brief below records a direction a user has chosen while brainstorming. It will be handed to a planning process that treats its decisions as settled. Find the weaknesses now, while changing direction is still cheap.
Don't edit any files except your findings file. You may read the repository at <repo path> and run read-only commands to check the brief's claims about it.

## Input
- Draft brief: <path>

## What to look for
1. Assumptions the direction depends on that are unstated, unverified, or contradicted by the repository.
2. The most likely ways this direction fails or disappoints, given the stated goal.
3. A materially simpler or cheaper direction that would meet the same success criteria, if one exists.
4. Gaps a planner would hit: success criteria that can't be observed, scope boundaries that are unclear, decisions that conflict with each other.

## Output format
Write your findings to <scratchpad>/brief-critique.md and return them as your final message.
At most seven points, strongest first. For each: the point, why it matters for the goal, evidence (file:line or command output) or "unverified", and a question the user could answer to settle it.
```
