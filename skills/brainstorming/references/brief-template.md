# Brief template

The brief is read by `orchestrated-planning` and by the agents it launches: the orchestrator, Sonnet researchers, Opus and Fable planners, and Sonnet reviewers. None of them has the brainstorming conversation. The orchestrator copies items from the brief into its context dossier and into each agent's briefing, so every item must make sense when quoted alone.

## Writing rules

- **English**, whatever language the conversation was in. Keep the user's own terms (UI labels, names in the code, domain words) in their original form where a translation would lose what they refer to, with a short English gloss the first time.
- **One item, one ID, one self-contained statement.** IDs are stable: once the user has confirmed the brief, don't renumber. A later agent quotes "P-2" verbatim into a briefing; "the second option we discussed" means nothing there.
- **No conversation references.** Not "as discussed" or "the user's idea above". Say what was decided.
- **Keep decisions, leanings, and facts apart.** A premise is something the user decided or accepted; planning will not revisit it. A leaning is a preference the user voiced but did not settle; it goes with its open question. A fact is about the system or the world and carries a source and a confidence tag. Don't put evaluations ("X is cleaner") into facts.
- **Ask, don't answer, beyond what was decided.** Where the conversation left a design question open, record it as a question with what it affects. Don't write an answer the user didn't agree to; planning would treat it as settled.
- Leave out sections with nothing in them. Don't pad.

## Template

```markdown
# Brief: <topic>

- Date: <YYYY-MM-DD>
- Base: <branch> @ <short SHA> (the repository state the facts below describe)
- Status: confirmed by the user / draft (missing: <what>)
- User's working language: <e.g. Japanese> (write the plan document and talk to the user in this language)
- Next step: orchestrated-planning / direct implementation / shelved

## 1. Problem
<2-5 sentences: what hurts now, for whom, why now, and what happens if nothing is done.>

## 2. Goal and success criteria
Goal: <one sentence>
- **SC-1** <an observable criterion: what someone can check, and how, once the work is done>

## 3. Scope
- **In**: <...>
- **Out**: <...> — <why, when the reason matters; "later" if it is deferred rather than rejected>

## 4. Premises (settled — planning does not relitigate these)
- **P-1** <the decision, stated so it stands alone>
  - Origin: user / agreed (suggested in the brainstorm and accepted by the user)
  - Reason: <why; enough for a planner to apply it to a case the brainstorm didn't foresee>

## 5. Constraints
- **C-1** <a hard limit: deadline, platform, compatibility, budget, something that must not change> (source: user / <file:line>)

## 6. Direction
<The chosen direction in a few sentences: what will be built or changed, at the level of approach, not design. Reference the premises it rests on.>

### Directions set aside
- **R-1** <direction> — <why it was set aside>. Revisit if: <condition, or "no">.

## 7. Long-term candidates
Choices this direction implies that will be expensive to change later. Planning should treat each as a long-term (Fable) subtask unless the user's premises already settle it.
- **L-1** <the choice, phrased as a question> — <what depends on it>

## 8. Open questions
- **Q-1** <the question>
  - Kind: fact (find out) / design (decide) / user (preference the user must give)
  - Affects: <SC/P/L IDs or parts of the direction>
  - User's leaning: <what the user said, marked as not decided> / none

## 9. Assumptions and risks
- **A-1** <assumption the direction rests on> — if false: <consequence>. Check: <how to confirm it>

## 10. Known facts
- **F-1** <fact> — [Confirmed | Inferred | Could not confirm] (<file:line, URL, or command and output>)
```
