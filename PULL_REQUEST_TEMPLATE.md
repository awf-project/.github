<!-- Hi contributor, here are a few quick rules for your PR:
We require a single-commit PR so we don't have to rewrite your git history
or dig through multiple commits if a regression happens. -->

## Related issue

<!-- Our software factory relies on a linked issue for every PR.
If none exists, create one before opening this PR and paste its URL below. -->

Related issue: <!-- issue URL -->

## Summary

<!-- What did you change, why, and which other workflows could be affected? -->

## Benchmark for AI-authored PRs

<!-- If an AI agent authored or substantially implemented this PR, you as the
PR author must test your own changes. Otherwise, replace this section with N/A.

1. Build the binary from a clean checkout of this PR's latest commit.
   Verify that the test session runs that exact binary. An installed release
   or a build from the base branch cannot substitute for the PR build.
2. Start a fresh agent session without the implementation conversation.
   Give the agent the binary path, realistic inputs, and a prompt covering
   the three checks below. Have it exercise the binary directly.
3. Record what actually happened, including failures and blocked checks.
   If the PR head changes, rebuild and rerun before requesting review.
-->

- Tested PR commit SHA:
- Build command:
- Binary path:
- Agent and model:

### Exact prompt

<!-- Replace the example with the prompt you actually ran. -->

```text
Run <absolute path to PR binary> in an isolated test environment.
1. Exercise <changed behavior> with <inputs> and check <issue acceptance criteria>.
2. Repeat <existing workflow that must still work> and check <prior behavior>.
3. Exercise <related workflow that shares the affected component> and check
   <specific output or state that must remain unchanged>.
Report the steps, observed output, and any unexpected side effects for each
scenario. If a check cannot run, explain why. Do not modify the implementation.
```

### Results

<!-- Name the specific workflows tested. Add rows as needed.
Include relevant output or a link to the run, with secrets removed. -->

| Check | Scenario | Expected behavior | Observed behavior | Pass / Fail / Blocked |
| --- | --- | --- | --- | --- |
| PR changes | | | | |
| Regression | | | | |
| Side effects on related workflows | | | | |

Remaining risks or untested scenarios:
