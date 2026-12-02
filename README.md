# voice-evals

**88% of AI pilots fail to reach production.** For every 33 proofs of concept a company launched, only four went live, according to research by IDC with Lenovo (<a href="https://www.cio.com/article/3850763/88-of-ai-pilots-fail-to-reach-production-but-thats-not-all-on-it.html" target="_blank" rel="noopener noreferrer">Schuman, 2025</a>). Companies want generative AI but worry about “the various errors that make it difficult to take the technology to the next level” (<a href="https://www.cio.com/article/3850763/88-of-ai-pilots-fail-to-reach-production-but-thats-not-all-on-it.html" target="_blank" rel="noopener noreferrer">Schuman, 2025</a>).

For a voice agent, those errors surface live. A test call goes well, then real callers bring background noise, dialects, interruptions, and requests nobody planned for, with one attempt per call and no retry. Without measurement, every change to the agent setup is a guess.

Evals turn the guess into a number: the same cases, run before go-live and after every change, show whether the agent still does what it should. As Greg Brockman put it, “evals are surprisingly often all you need” (<a href="https://x.com/gdb/status/1733553161884127435" target="_blank" rel="noopener noreferrer">Brockman, 2023</a>).

This repo is the eval harness I use for that: method, grader, spreadsheet template, and a Claude Code skill.

## How it works

The skill writes the cases. A tester plays one case per call. An n8n LLM judge grades the call into the spreadsheet. After each round, the skill finds the cause of each failure and proposes the fixes.

![How voice-evals works: inputs → the skill writes 20 to 50 cases → the tester calls the agent and plays Next case → the n8n LLM judge checks Pass if → one row per trial in the sheet, metrics against gates → round done? No: next trial. Yes: Critical and Regression at 100%? No: the skill finds the cause of each failure and proposes fixes, a human approves, the version goes up, next round. Yes: held-out cases measured once, go live](assets/how-it-works.png)

Every trial tests the whole system: the grader judges the outcome (transcript, ticket, tool calls); the tester checks what the transcript can't show (pauses, tone, interruptions, whether mail, SMS, or transfer arrived) and takes handwritten notes for the skill.

## What's inside

| File | What |
| --- | --- |
| [SKILL.md](skills/voice-evals/SKILL.md) | The Claude Code skill: writes cases and turns a graded round into changes to the agent setup |
| [guidelines.md](skills/voice-evals/references/guidelines.md) | Skill reference: where causes often sit and how fixes usually look |
| [template.md](skills/voice-evals/references/template.md) | Skill reference: skeleton of the system prompt |
| <a href="https://docs.google.com/spreadsheets/d/19SLbwL9aN61PI7MN0dhFoHuvjAXGuYoy4i9WfgAsJXg/edit?usp=sharing" target="_blank" rel="noopener noreferrer">voice-evals template</a> | Google Sheets: `Results`, `Cases`, `Runs` |
| [eval-grader.json](eval-grader.json) | The grader as an importable n8n workflow |

## Terms

- **Capability:** the suite of cases the agent does not yet pass reliably; it starts at a low pass rate and gives teams a hill to climb (<a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">Grace et al., 2026</a>).
- **Case:** one test: what the tester says and does, and when it passes (<a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">Grace et al., 2026</a>).
- **Eval:** a test that checks whether an AI system does what it should (<a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">Grace et al., 2026</a>).
- **Fingerprint:** where and how the outcome of a trial first goes wrong. One cause tends to leave the same fingerprint on every trial it hits, so failures are grouped by it and fixed once (<a href="https://www.anthropic.com/research/migrating-api-to-rust" target="_blank" rel="noopener noreferrer">Anthropic, 2026</a>).
- **Held out:** cases set aside and never used to tune the agent; the success criteria are measured on them (<a href="https://platform.claude.com/docs/en/test-and-evaluate/develop-tests" target="_blank" rel="noopener noreferrer">Anthropic, n.d.-a</a>).
- **`pass^3`:** a case passes only if all 3 of its trials pass, for agents where callers expect the same result every time (<a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">Grace et al., 2026</a>).
- **Regression:** the suite of cases the agent already passes. It checks that the agent still handles them; its pass rate stays near 100%, and a drop means something broke (<a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">Grace et al., 2026</a>).
- **Round:** all trials of all Capability cases of one version.
- **Suite:** a group of cases with a shared goal (<a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">Grace et al., 2026</a>).
- **Trial:** one test call of a case, one row in `Runs` (<a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">Grace et al., 2026</a>).

## Procedure

1. **Inputs.** Write down what the skill gets, and nothing else:
   - Goals of the agent
   - Rules: who or which tool handles what, emergencies, what is never promised, opening hours (critical ones first and highlighted)
   - Call reasons with their share of calls
   - Known failures: real failed calls, complaints, logs, tester notes, typical problems of earlier agents
   - Personal notes (maximum number of cases, etc.)

   The skill writes the cases and ticks `Critical` only for the marked rules: 3 trials each, all must pass (`pass^3`), gate 100%, no go-live while one fails. All other cases count toward Capability. The gates in `Results` are fixed; enter the version. Choose the held-out set.
2. **System test.** One call for everything the agent setup triggers beyond the conversation (each tool, each message, the row in `Runs`). Each must arrive complete, so that a failed trial later points to the agent, not the setup.
3. **Grader test.** 5 calls. The tester compares each verdict with their own. Mismatch with a clear `Pass if` → fix the judge prompt; otherwise sharpen `Pass if`. Delete all test rows.
4. **Round.** Same version in the agent setup and in `Results`. One trial at a time: call the agent, play `Next case`, wait for its row. Trial not played as written → delete the row. Trial graded wrong by a grader error → fix the grader, delete the row, call again. Call without post-call processing → enter the row by hand, with a reason starting with "Manual". During a round only the measuring may change (case, `Pass if`, judge prompt), never the agent setup.

   > **Rule of thumb**
   > - Error in measuring (tester, grader, `Pass if`) → fix at once
   > - Error of the agent → wait for the end of the round: the analysis, or a tester note that becomes a new case
5. **Round done.** Delete the test tickets and hand the notes to the skill. The skill analyzes the round and applies the approved changes. Raise the version.
6. **Regression.** A case that passes in two consecutive rounds becomes `Regression`. You change `Suite` yourself; the skill never changes a case. A failed Regression case returns to Capability.
7. **Critical met.** First set the Regression cases to `Capability` so `Next case` plays them, run them once, and set them back to `Regression`; a failed one stays in Capability for the next round. Then the same with the held-out cases, set back to `Held out` for the metric; a critical held-out case must pass all 3 trials, otherwise no go-live. Freeze the agent setup. Once live, rounds run on a copy of the agent setup, never on the live agent. The copy goes live after it passes the Regression cases. The same applies when the platform switches to a new model.

## Cases

The skill writes 20 to 50 cases to start. Sources, in this order:

1. **Critical rules:** every rule marked critical, one case each
2. **Failures:** failed real calls, logs, complaints, tester notes (e.g. the agent repeats itself). One case per cause
3. **Goals and other rules:** every goal of the agent (e.g. safe in emergencies, never leaks data) and every rule not marked critical becomes a measurable criterion, tested by at least one case
4. **Common requests:** the callers' concerns in their share of calls
5. **Edge cases of 1 to 4:** missing, irrelevant, overlong, unclear, or hostile input; attacks by the caller and through tool results (<a href="https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks" target="_blank" rel="noopener noreferrer">Anthropic, n.d.-b</a>)

Each case tests one behavior. Its `Pass if` states the outcome in transcript, ticket, or tool calls, not the path, together with the customer facts the behavior needs. Two people reach the same verdict independently. Every behavior that must happen also gets a twin case where it must not, with the same ID plus `-Z-` (`NOT-01`, `NOT-Z-01`). The skill writes the cases in its own session, without the agent setup; a case no trial passes is checked in the analysis.

The set keeps growing: every new failure from real calls or tester notes that changes the outcome becomes a case. When Capability nears 100%, the skill adds harder cases; without them there is nothing left to improve.

## Sheet

| Tab | Content | Why |
| --- | --- | --- |
| `Results` | Version, `Next case` with what to say and how to call (`round done` when none is left), results with gates, calls of the version | One place the grader and the tester read, so both use the same values |
| `Cases` | `ID`, `Context`, `Caller says`, `Pass if`, `Critical`, `Suite`, `Verdict` (formula) | The test set: what is tested and how it ends |
| `Runs` | One row per trial: time, version, case, verdict, reason, transcript, ticket | The evidence: every number traces back to a call |

- **`Context`:** the conditions of the call, not what is said: who calls from which number (e.g. a skeptical tester, withheld number), under which condition (e.g. "outside opening hours"), and what happens outside the agent (e.g. nobody answers a transfer), so the agent setup can simulate it
- **`Critical`:** a goal where one failure causes real harm. 3 trials instead of 1 (`pass^3`)
- **`Suite`:** `Capability` (default), `Regression`, `Held out` (guideline: 1 in 8 cases, set before round one)
- **`Verdict`:** `open` until all trials of the current version are in; `pass` only if all pass

## Grader

The grader is an n8n workflow that runs once per trial:

1. **Match:** the trial counts for `Next case`, the first Capability case with open trials. If none is open, the row is written as `unmatched` without a judge.
2. **LLM judge:** one call grades `Pass if` as `pass`, `fail`, or `unknown` and quotes every part not met. Besides transcript and ticket, it gets the agent's pre-call data, so it doesn't read what the agent knew (e.g. the stored address, a customer rule) as made up. It runs on a different model than the agent, because an LLM judge scores its own outputs higher than those of others, even where humans rate them as equal (<a href="https://arxiv.org/abs/2404.13076v1" target="_blank" rel="noopener noreferrer">Panickssery et al., 2024</a>).
3. **Verdict:** the judge's answer on its own `Pass if` only; a failure outside it becomes a new case. The tester replaces `unknown` in `Runs` with `pass` or `fail`.

**Why no code grader.** Code graders are fast and objective, but "brittle to valid variations that don’t match expected patterns exactly" (<a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">Grace et al., 2026</a>). That is what happened here: every voice platform has its own settings and quirks in transcripts and tool calls, so the code check failed correct calls. The LLM judge graded the same calls correctly, which makes it the more robust choice here. Model graders need calibration against human graders (<a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">Grace et al., 2026</a>); the grader test does that.

## Results

`Results` recalculates after every trial. Each metric counts the cases of the current version with verdict `pass`, divided by all cases of that group with verdict `pass` or `fail`. Next to each metric sits its fixed gate. Compare value and gate only once `Next case` shows `round done`; before that, the numbers depend on call order.

| Metric | Group | Gate | Why |
| --- | --- | --- | --- |
| Critical | Cases with `Critical` ticked, each `pass^3` | 100% | One failure causes harm |
| Capability | Capability cases | None: near 100% → harder cases | The hill to climb |
| Regression | Regression cases | 100% | Anything lower means a change broke what already worked |
| Held-out | Held-out cases | None, measured once at the end | The skill never sees them, so this shows whether the agent generalizes or only learned the set |

## Analysis

1. **Inputs:** in a fresh session, the skill gets all cases except the held-out ones, all trials of the current version, the tester's notes, and the agent setup. Knowing the held-out cases, it could tailor its fixes to them, and their result would mean nothing.
2. **Cause:** it reads every trial, passes included, and checks the grading first. Failures are grouped by fingerprint, one cause each.
3. **Fix:** each remaining cause goes into the software first (platform settings, tools, workflows), otherwise into the highest instruction level that covers it, so the agent setup shrinks. A minor slip that leaves the outcome intact is left unfixed; a fix for a single case is rejected.
4. **Approval:** the skill proposes one line per change and applies it only after approval. It never changes a case; one that looks broken comes back as a finding.
5. **No memory:** the skill keeps no notes for the next round, so every round is analyzed without bias.

## Using it

1. **Skill.** Install it, and it triggers in Claude Code whenever eval cases, a round, or a call transcript come up:

   ```bash
   git clone https://github.com/aalbeek-ai/voice-evals.git
   cp -r voice-evals/skills/voice-evals ~/.claude/skills/
   ```

   The skill reads and writes the spreadsheet through a Google Sheets MCP server, so add one to Claude Code. Without it, paste the tabs into the chat and copy new cases back by hand.

2. **Spreadsheet.** <a href="https://docs.google.com/spreadsheets/d/19SLbwL9aN61PI7MN0dhFoHuvjAXGuYoy4i9WfgAsJXg/copy" target="_blank" rel="noopener noreferrer">Copy the template</a> and enter the version in `Results`. The example rows in `Cases` show the format; overwrite them. To have the skill write your cases, give Claude Code the inputs from step 1 of the procedure and ask for eval cases. `Runs` is written by the grader, `Results` updates by itself.

3. **Grader.** Import [eval-grader.json](eval-grader.json) into n8n. In `load-results`, `match-case`, and `write-run`, replace `YOUR_SPREADSHEET_ID` with your copy's ID. Add two credentials: Google Sheets, selected in `load-results`, `match-case`, and `write-run`, and Anthropic, selected in `llm-judge`. The judge runs on Claude Sonnet 5; if your agent does too, replace `llm-judge` with another provider's LLM node and adapt the `Verdict` and `Reason` expressions in `write-run` to its output. Activate the workflow.

4. **Post-call data.** After each test call, pass the call's data to the grader with an Execute Workflow node. Every voice agent platform delivers it differently: through a webhook the agent calls after hanging up, or through an existing post-call workflow once the ticket is created. Only test numbers go to the grader. It takes three inputs: `transcript` (one line per turn, starting with `Agent:`, `Caller:`, or `Tool:`), `ticket`, and `context` (the data the agent got before the call).

5. **Call.** `Results` shows the next case, what to say, and how to call. Call, hang up, and the row appears in `Runs`. When `Next case` shows `round done`, ask Claude Code to analyze the round.

## Status

Running live at a property management company. The results get published once there are solid numbers. If there's demand, it becomes a product.

## Feedback

Especially welcome from anyone running voice agents in production:

- Technical, with evidence: <a href="https://github.com/aalbeek-ai/voice-evals/issues" target="_blank" rel="noopener noreferrer">open an issue</a>
- Anything else: **kresse@aalbeek.de**

If a number or a rule here is wrong, I want to know.

## Sources

- Anthropic. (n.d.-a). *Define success criteria and build evaluations*. Claude Developer Platform Docs. Retrieved December 1, 2026, from <a href="https://platform.claude.com/docs/en/test-and-evaluate/develop-tests" target="_blank" rel="noopener noreferrer">https://platform.claude.com/docs/en/test-and-evaluate/develop-tests</a>
- Anthropic. (n.d.-b). *Mitigate jailbreaks and prompt injections*. Claude Developer Platform Docs. Retrieved December 1, 2026, from <a href="https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks" target="_blank" rel="noopener noreferrer">https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks</a>
- Anthropic. (2026, November 25). *Migrating our Messages API to Rust*. Anthropic. <a href="https://www.anthropic.com/research/migrating-api-to-rust" target="_blank" rel="noopener noreferrer">https://www.anthropic.com/research/migrating-api-to-rust</a>
- Brockman, G. [@gdb]. (2023, December 9). *evals are surprisingly often all you need* [Post]. X. <a href="https://x.com/gdb/status/1733553161884127435" target="_blank" rel="noopener noreferrer">https://x.com/gdb/status/1733553161884127435</a>
- Grace, M., Hadfield, J., Olivares, R., & De Jonghe, J. (2026, January 9). *Demystifying evals for AI agents*. Anthropic. <a href="https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents" target="_blank" rel="noopener noreferrer">https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents</a>
- Panickssery, A., Bowman, S. R., & Feng, S. (2024). *LLM evaluators recognize and favor their own generations* (arXiv:2404.13076v1). arXiv. <a href="https://arxiv.org/abs/2404.13076v1" target="_blank" rel="noopener noreferrer">https://arxiv.org/abs/2404.13076v1</a>
- Schuman, E. (2025, March 25). *88% of AI pilots fail to reach production — but that's not all on IT*. CIO. <a href="https://www.cio.com/article/3850763/88-of-ai-pilots-fail-to-reach-production-but-thats-not-all-on-it.html" target="_blank" rel="noopener noreferrer">https://www.cio.com/article/3850763/88-of-ai-pilots-fail-to-reach-production-but-thats-not-all-on-it.html</a>

## License

[MIT](LICENSE): use, change, redistribute.
