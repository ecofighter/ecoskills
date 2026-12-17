# Consolidation review prompt (Phase 5.2)

For a fresh Opus reviewer agent (`subagent_type: "ecoskills:reviewer"`, or `"general-purpose"` if that type isn't available): `model: "opus"`, `effort: "medium"`. Fill in the `<...>` parts. Don't include your own opinion of whether a redesign is needed.

```markdown
# Request: Look for one simpler design that replaces the accumulated review fixes

A plan has been implemented on branch <branch>, one unit at a time. Each unit went through an adversarial review, and the fixes for its findings were made one at a time, each in the narrowest place that resolved that finding. A whole-branch review has also just reported findings that are not yet fixed. Fixes made this way can pile up into patchwork: special cases, extra flags or parameters, guards against states an earlier fix created, workarounds layered on workarounds, or the same concern handled in several places.
Your job is to judge whether a simpler, cleaner design exists that resolves all of these findings at once, and to propose it if it does. You don't implement anything.
Don't edit any files except your findings file. You may read the repository and run read-only commands, including the plan's verification commands, in <worktree path>. Don't run git commands that modify state.
<Command wrapper and scope notes, as in the per-unit review prompt.>

## Inputs
- Plan: <worktree path>/<plan path> (goals, decisions, constraints, long-term guidelines). The plan is the specification: a proposal may change how things are built, not what the plan decided.
- Diff: `git -C <worktree path> diff <base-sha>...HEAD`. Commits: `git -C <worktree path> log --oneline <base-sha>..HEAD`
- Fix inventory: <scratchpad>/fix-inventory.md. Every fix made in response to a review finding or an advisor's advice, and every accepted finding of the final review that is still unfixed. Each entry gives its ID, unit, the finding, the fix (or "pending"), and the files touched. The original findings are in the review files it links.
- Execution log: <scratchpad>/execution-log.md

## How to work
1. Read the inventory and the code each fix touched. Group the fixes that concern the same mechanism, data flow, or invariant. A fix that stands alone (a typo, a missing test, a one-line correction with no ripple) is not patchwork; leave it out.
2. For each group, ask what single design decision would have made every finding in it impossible or unnecessary in the first place: a different data representation, moving a responsibility to one owner, an invariant established once instead of checked in many places, removing a concept that the fixes kept compensating for.
3. Test each candidate before proposing it:
   - It resolves every finding in its group, including the pending ones. Check each finding by its ID; a design that drops the behavior a fix secured is not simpler, it is a regression.
   - It is actually simpler: fewer special cases, branches, parameters, or concepts, or less code. Say what goes away, concretely.
   - It stays within the plan's decisions, constraints, and long-term guidelines. If it needs a plan decision changed, keep it but mark it as such and name the decision.
   - The change is worth its cost and risk at this stage. If the gain is cosmetic, don't propose it.
4. Proposing nothing is a valid and common outcome. Don't invent a redesign to have something to say.

## Output format
Write your findings to <scratchpad>/consolidation-review.md and return them as your final message.

Start with a verdict: "consolidate" or "no consolidation needed".

For each proposal:
- **C-<n>** Fixes it replaces: <inventory IDs, including pending ones>
  - Patchwork now: <what the accumulated fixes look like, with file:line evidence>
  - Proposed design: <the single decision, and how the code would look; a sketch, not a full implementation>
  - What goes away: <special cases, parameters, guards, duplicated logic that become unnecessary>
  - Findings check: <for each replaced ID, why the new design still resolves it>
  - Plan fit: "within the plan" or "changes decision <X>: <how>"
  - Scope and risk: <files and units affected, what could break, how to verify it (which completion criteria and verification commands to re-run)>

List the groups you considered and rejected, one line each with the reason, so the orchestrator can see what was examined.
```
