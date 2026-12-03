# Validation record

The complete implementation was rerun on **3 December 2026** in two local Python environments. The result image and JSON summary were generated from the captured standard-library test output. The raw output and the implementation remain private.

![Actual verification result summary](../assets/validation-summary.png)

## Local results

| Environment | Python | SQLite | Result |
|---|---|---|---|
| Local 1 | 3.9.6 | 3.43.2 | Six checks passed |
| Local 2 | 3.12.16 | 3.53.1 | Six checks passed |

The same six test cases ran in each environment. This represents six distinct checks across two environments, not twelve distinct test cases or a full-coverage claim.

## What was verified

| Check | Evidence examined |
|---|---|
| Scenario, audit and leaderboard checks | All turns' expected balances, positions and ownership; audit contents; complete round-end leaderboard output; integrity and final state. |
| Building-order regression | Building lists remain in business order after changes to identifiers, scan order and indexing; changing the board-order field changes presentation accordingly. |
| Reporting edge cases | Players without buildings remain visible, location text is normalized and equal balances have a defined tie-breaker. |
| Constraints and transaction rollback | Invalid references and duplicate token ownership are rejected; a failed operation does not leave its earlier balance change committed. |
| Original-source preservation | Preserved original SQL matches the recorded file hashes. |
| Replay output reconciliation | A fresh replay matches the recorded example output. |

The scenario also produces four leaderboard entries and four audit records per round, across three rounds. Expected scenario values are derived independently of the executed SQL and are not included in this public report.

## Historical CI evidence

Archived GitHub Actions logs recorded the following successful runs before the original implementation repository was replaced with this documentation-only public repository:

| Python | SQLite | Result |
|---|---|---|
| 3.9.25 | 3.37.2 | Six checks passed |
| 3.12.16 | 3.37.2 | Six checks passed |

The logs were reviewed locally. This public repository does not include an executable workflow, raw CI logs or a live passing-CI badge. The component diagram describes the complete implementation and its historical verification process.

## How to read the evidence

The [JSON summary](validation-results.json) records environment versions, check names, statuses and the scope of the evidence. The image is a readable rendering of those results; it is not a screenshot of GitHub Actions, a terminal or an IDE.

Because the source and fixtures are private, visitors cannot independently reproduce the implementation from this public repository alone. A technical walkthrough or permitted implementation review can be discussed on request.

These checks cover the fixed replay and selected edge cases. They do not establish a general game engine, every possible rule interaction, production usage or performance improvements.
