---
name: brainstorming
description: Brainstorms a still-vague idea with the user before any planning — draws out the motivation and the real goal, offers several distinct directions (including a minimal one and not building anything), stress-tests the direction the user leans toward, and converges on an agreed brief under docs/briefs/ that the orchestrated-planning skill takes as its starting premises. Use this whenever the user wants to think an idea through together before committing to a plan, or says things like 「ブレストしたい」「壁打ちに付き合って」「アイデアを一緒に考えて」「何を作るか整理したい」「まだ漠然としているけど」「計画を立てる前に方向性を固めたい」, even if they don't name this skill. Do not use when the user already knows what to build and wants a plan (use orchestrated-planning) or wants it implemented.
---

# Brainstorming

Think a vague idea through **with the user**, and end with a short brief that records what was agreed. The brief is the input to `orchestrated-planning`: it fixes the goal, the direction, and the scope, so that planning can spend its effort on design instead of on guessing intent.

This is a conversation, not a pipeline. The user owns every decision. Your part is to ask the questions that sharpen the idea, bring options the user hasn't considered, and push back where something doesn't hold, without steering the user toward a direction you picked in advance.

Don't design the implementation and don't write code. Detailed design and research belong to planning; going deep here spends the user's time on questions that may turn out not to matter.

## Overview

```
Step 1  Frame      restate the idea, ground it lightly in the repository
Step 2  Diverge    motivation and goal → several distinct directions → user reacts
Step 3  Challenge  stress-test the direction the user leans toward (optionally with a fresh critic)
Step 4  Converge   write the brief → user confirms
Step 5  Hand off   orchestrated-planning, or a lighter path if planning is overkill
```

The steps are a guide, not a fixed order. Go back to Step 2 when a challenge knocks out the leading direction, and skip what the user has already settled.

## How to talk

- **A few questions per turn.** Ask at most three, the ones whose answers change the most. A wall of questions gets shallow answers.
- **Concrete options over open questions.** "Should this sync in real time, or is a nightly batch fine?" is easier to answer than "What are the sync requirements?" When the choices are discrete, use `AskUserQuestion`; when the user needs room to explain, ask in text.
- **Say what you think, and label it.** Offer your own view when it helps, marked as a suggestion, together with what would change it. Don't present a suggestion as a fact or as the obvious answer.
- **Follow the user's energy, but name gaps.** If the user goes deep on one part, go with it, then point out what is still open before converging.
- **Separate four kinds of statements** throughout, and keep them separate in the brief: what the user decided, what you suggested and the user accepted, what the user leans toward without deciding, and facts (with their source).

## Step 1: Frame

Restate the idea in a sentence or two and ask whether that's it. People often start from a solution ("add a cache"); note it, but find the problem behind it before treating it as the goal.

Ground the conversation lightly: note the branch and HEAD SHA (the brief records them, so planning can tell whether the facts went stale), then read the README, the files the idea touches, and recent history, enough to talk about the real system instead of a hypothetical one. Keep it to a few minutes of reading. If an idea hinges on a fact that needs broader digging (how a subsystem works, what a library supports), you may send one quick question to a Sonnet researcher (`subagent_type: "ecoskills:researcher"`, `model: "sonnet"`, or `general-purpose` without the plugin) and keep talking meanwhile. Otherwise, write the question down as open; planning's context gathering will answer it. Keep track of where each fact came from; the brief lists facts with their sources.

## Step 2: Diverge

Draw out, roughly in this order:
- **Motivation**: what hurts now, why now, and what happens if nothing is done.
- **Goal and success**: what would be different afterward, and how the user would notice. Push for something observable.
- **Who it is for**, and **constraints** the user already knows (deadline, budget, platforms, things that must not change).

Then offer **two to four directions that differ in kind**, not variations of one design. Include, where they make sense:
- the smallest change that addresses the core pain;
- a more ambitious version that solves the wider problem;
- a different angle on the problem (change a process or a configuration, use an existing tool, remove something instead of adding);
- doing nothing, when the pain may not be worth the cost.

For each, give one or two lines: what it is, what it buys, what it costs. Ask which ones appeal and why. The user's reasons are often more informative than the choice, so record them.

## Step 3: Challenge

Once the user leans toward a direction, stress-test it together:
- What assumptions does it rest on, and which one, if wrong, sinks it?
- What is the most likely way it fails or disappoints?
- What is the smallest version that would still be worth having?
- Which choices are hard to reverse later (data formats, public interfaces, dependencies)? These are what planning should treat as long-term decisions.
- What is explicitly out of scope?

**A fresh critic.** When the direction involves costly or hard-to-reverse choices, or the conversation has converged fast, offer the user a devil's-advocate pass: write a draft of the brief (Step 4) and launch a fresh Sonnet critic (`subagent_type: "ecoskills:reviewer"`, `model: "sonnet"`, or `general-purpose`) with `references/critic-prompt.md`. Its context holds only the draft, so it isn't carried along by the conversation's momentum. Bring its strongest points back to the user as questions; don't apply them yourself.

## Step 4: Converge

Write the brief to `docs/briefs/YYYY-MM-DD-<topic>.md`, following `references/brief-template.md`. Keep it short: a page or two. It records decisions and their reasons, not the conversation.

**Write it in English**, even when the conversation is in another language. Its readers are `orchestrated-planning` and the agents it launches, whose prompts are in English and which quote brief items verbatim into their briefings. Record the user's working language in the header so that planning still writes the plan document and talks to the user in it.

**Write it for agents that weren't there.** Every item carries a stable ID (SC, P, C, R, L, Q, A, F) and stands alone when quoted. Premises are decisions planning won't revisit; leanings stay with their open questions; facts carry a source and a confidence tag. The template's writing rules spell this out.

Then ask the user to confirm it, in the user's language: summarize the premises, scope, and open questions (translating where the brief is in English), and ask for corrections. Pay most attention to the premises: planning treats them as settled, so anything the user is unsure about belongs under open questions instead. Once the user confirms, set the status to confirmed and keep the IDs fixed.

Stop converging when the goal, the success criteria, the scope, and the direction are agreed. Unanswered questions are fine; they go in the brief for planning. If the user wants to stop earlier, write the brief with what you have and mark what is missing.

## Step 5: Hand off

Recommend the next step from what the brief contains:
- **Substantial work** (several decisions, some of them long-term, or work spanning many files): offer to run `orchestrated-planning` with the brief's path.
- **Small, well-understood work**: say so, and offer to implement it directly or with a lighter plan.
- **Not worth doing now**: if the conversation concluded that, say so plainly; the brief keeps the reasoning for later.

Don't commit the brief unless the user asks. Tell the user its path.
