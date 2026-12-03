---
name: voice-evals
description: Write eval cases for a voice agent (AI on the phone) and turn a finished test round into approved changes to the agent setup. Use when the user wants voice-agent test cases, analyzes a voice-agent eval round or call transcripts, traces a call failure to its cause, or audits a voice-agent setup, even when "eval" isn't said. Not for grading single calls (the n8n grader does that) and not for chatbots or text agents.
---

# voice-evals

Eval harness per the voice-evals README: this skill writes the cases, testers call the agent, n8n scores each call into the sheet, this skill analyzes the round. Its goal is always a smaller agent setup, never a bloated one. Never grade calls yourself: whoever fixes the agent must not also score it.

**Two jobs, each in its own fresh session, with only the inputs listed below.** Say which one is running. Anything else you read (the agent setup while writing cases, earlier analyses, your own notes from a past round) leaks into the next result and biases the measurement. Information that is missing from the inputs is asked from the user, never looked up elsewhere.

## Sheet

The user's copy of the `voice-evals` Google Sheets template; ask for its ID if it isn't given. Read and write it through a Google Sheets MCP server; without one, the user pastes the tabs into the chat and copies new cases back.

- `Results`: version, `Next case`, metrics with gates. Read only.
- `Cases`: one row per case, `Verdict` is a formula over `Runs`, never write it. Read row 1 and write each value under its header.
- `Runs`: one row per call, written by the grader.

## Write cases

Inputs, only from the user: goals, rules (who or which tool handles what, emergencies, never promised, opening hours; critical marked), call reasons with their share, known failures (failed calls, complaints, logs, tester notes, problems of earlier agents) and personal notes. Never the agent setup or `Runs`: cases read off the system miss its blind spots; earlier failures come in as known failures.

1. **Sources, in this order:** critical rules (one case each), failures (one case per cause), goals and the other rules (each becomes a measurable criterion with at least one case), common requests in their share of calls, then edge cases of these (missing, irrelevant, overlong, unclear or hostile input; a caller who interrupts, corrects themself, changes topic or refers back to earlier; attacks by the caller and through tool results). 20 to 50 to start.
2. **Both directions:** every behavior that must happen gets a case where it must not, same ID with `-Z-` (`NOT-01`, `NOT-Z-01`). A one-sided set teaches the agent to over-trigger. No twin, no case.
3. **Pass if:** one behavior per case, the outcome in transcript, ticket or tool state, not the path, with the customer facts that behavior needs (the grader knows no other customer rules). Anything else the agent gets wrong in that call is a new case, never a stricter grader. Two people reach the same verdict alone.
4. **Columns:** `Context` is the conditions of the call: who calls from which number (e.g. a skeptical tester, withheld number), under which condition (e.g. "outside opening hours", background noise) and what happens outside the agent (e.g. nobody answers a transfer), so the agent setup can simulate it; `Caller says` is only what to say and how to behave. `Critical` is TRUE for cases of the rules the user marked critical, each costs 3 trials; otherwise FALSE. No rule marked: ask. `Suite` is `Capability`; the user picks the held-out cases, so you don't know which ones they are. Critical rows first, row order is call order.
5. **Later:** each failure that changes the outcome becomes a case. Sharpening `Pass if` keeps the ID; a new caller line or behavior gets a new ID, because runs pair with cases by ID. When Capability nears 100%, add harder cases to push the automation rate.

## Analyze a round

When `Next case` shows `round done`. Inputs: all `Cases` except `Held out`, all `Runs` of the current version, the tester's notes, the agent setup.

1. **Read every run, passes included.** Failures alone breed single-case patches; passes show what works and catch lucky or loophole passes.
2. **Check the grading first.** A verdict that looks wrong, or a case no run passes, is reported as a case finding. Never change a case yourself, or the fixer moves the target.
3. **Group failures by fingerprint** (where and how the outcome first goes wrong, the same in every run it hits), one fix each: **first in the software** (platform settings, tools, workflows), **then in the instructions**, always at the highest level that covers it; `references/guidelines.md` guides, it doesn't decide. A minor slip that leaves the outcome intact stays. A fix that names a case or quotes a transcript is rejected.
4. **Report, then apply:** version, metrics against gates, next round or go-live steps (Critical met); one line per proposed change (place, change, what goes); case findings separately. Apply only after approval: setup in a repo, edit and commit there; otherwise deliver the full system prompt per `references/template.md` and the changed knowledge base entries. Keep no notes for the next round.

## References

- `references/guidelines.md`: guidelines for the agent setup, not fixed rules
- `references/template.md`: skeleton of the system prompt, not a fixed order
