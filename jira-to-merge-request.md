---
layout: default
title: "From Jira issue to merge request: what I learned running coding agents on a real backlog"
description: "A pipeline that took Jira issues to review-ready merge requests with Claude, and why its control flow moved from prompts into a script."
---

# From Jira issue to merge request: what I learned running coding agents on a real backlog

*Karolis Lesevičius · about a 4-minute read*

## The problem

At CF Benchmarks (part of Kraken) I owned the public website, the CMS and the internal admin platform, among other things, end to end. The backlog for the products I owned had grown to about 200 Jira issues, and most of them were small fixes.

Small fixes were not small in practice. Each one needed a ticket write-up, planning, the change itself, a merge request, review, and then a deployment with its own change ticket and coordination.

Review was a sanity check, not a safety net. Nobody else knew these codebases as well as I did. One engineer had done frontend a few years earlier and could follow React; a Java developer checked the logic and the domain content. Both worked on other teams. I called them my "frontend buddies" and gave them T-shirts. Making sure a change actually worked was on me, and in over four years there was no major outage.

## The solution: a pipeline from issue to merge request

```mermaid
flowchart LR
  A[Jira issues] --> B[Readiness pass<br/>script + model]
  B -- unclear --> S[Question for me]
  B -- ready --> C[Prioritise<br/>sprint + weight]
  C --> D[Orchestrator<br/>top 4 issues]
  D --> E1[Implementer agent<br/>own git worktree]
  D --> E2[Implementer agent<br/>own git worktree]
  E1 --> P([Plan checkpoint])
  E2 --> P
  P --> T[Tests first,<br/>then code]
  T --> R([Code checkpoint])
  R --> M[Merge request<br/>+ screenshots, recordings]
  M --> F[Feedback step]
```

1. **Intake.** A few custom skills drive the Jira CLI. The pipeline pulls issues filtered by author, team and project.
2. **Readiness pass.** One pass by a script and the model over each issue. The model gets codebase context and some business metrics, and decides whether the issue is worth doing and clear enough given the code. If it is, it adds the related file paths and an opt-in marker, so that any developer could pick the issue up. If not, the issue becomes a clarification question for me.
3. **Prioritisation.** Current sprint first, then the issue's weight and other criteria.
4. **Orchestrator.** A custom command takes the top four issues and starts one implementer agent per issue.
5. **Implementer agents.** Each has its own instruction file and works in its own git worktree, so agents never share a working copy. It writes a plan and stops for my review. Then it writes tests first, then the implementation, and stops again for my review of tests and code.
6. **Merge request.** On approval it pushes, opens the merge request with a description, and attaches generated screenshots and recordings. Pinging reviewers and deployment stayed manual.

## Trust came later

At first I checked every plan and every solution. I didn't trust the pipeline, and that was right: the checks kept finding problems I had to fix in the pipeline itself. Over time I learned that some kinds of issue were straightforward enough to go through without my involvement. Trust was earned per kind of issue, not granted up front.

## From agent to workflow

Anthropic's [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) draws the line I ended up learning the hard way. Workflows are "systems where LLMs and tools are orchestrated through predefined code paths". Agents are systems where LLMs "dynamically direct their own processes and tool usage".

My first version was an agent. The whole process lived in prompts, and the model was trusted to follow each step in order. Usually it did, sometimes it didn't. The worst case: an agent skipped the worktree step and worked on another agent's branch. It hit conflicts, "fixed" them itself, committed and pushed. I untangled the branches by hand. Capital letters and exclamation marks in the prompt didn't make it reliable.

The second version is a workflow: a fixed script in bash and Python owns the sequence and calls the model only at the judgment points (is this issue ready, what is the plan, what is the code). Claude Code is still the harness that runs each step; the script is the workflow around it. After that change the worktree problem did not come back.

The other recurring failure was hollow tests: tests that pass but check nothing useful. Test-quality rules in the instructions fixed most of it; with newer models it became much rarer.

If a step must always happen, don't ask a model to remember it. Put it in code.

## What happened

About 50 issues went through the pipeline in about three weeks. That was alongside my main work: I was building larger features at the same time and reviewing everything the agents produced. Turnaround on suitable issues went from days to hours, and for the first time the backlog started shrinking.

Then the bottleneck moved. Implementation was no longer the slow part. Review and deployment were. I didn't push everything the agents produced, because it all had to be checked first. Making one stage faster just showed me where the next limit was.

## The feedback step

Every finished task ends with a short retro: what went wrong, what went right, which rule should change. At first this was the last instruction in the prompt; later it became a fixed step in the script. It formalised what I already did by hand: when I rejected a plan, I updated the rules.

## What's missing

I ran it by hand from my laptop, as the only user, for a few months until my role ended. I did not measure cost, time per issue or merge rate. What I would add:

- **Evals** on past issues with known good outcomes, so I can change prompts or switch models and know whether results got better.
- **Model routing:** a small model for the readiness pass, the strongest one for planning. Needs evals first.
- **Cost per issue**, tracked per step.
- **Tracing and metrics:** every model call, its input, output and duration, per issue.
- **Automated review pings and deployment prep.**
