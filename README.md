# SQLite Board Game Database

A relational database project that models a board game in SQLite, uses SQL to replay a fixed sequence of turns, records an audit trail and presents a player leaderboard.

The project brings together database design, state-changing SQL, reporting queries and reproducible validation. This repository presents the project's purpose, component structure and verified outcomes, with diagrams and a test-results report. The implementation and detailed solution materials are retained privately.

## What the project does

Players move around a board, hold credits and own buildings. Purchases, payments and special events change the game state. The database keeps these relationships consistent and produces a summary of each player's current position, balance and holdings.

The complete implementation includes:

- **Relational data modelling:** seven related tables covering participants, board spaces, ownership, grouping information, special actions and audit records.
- **Data integrity:** primary and foreign keys, unique identifiers and names, required relationships and optional building ownership.
- **SQL scenario replay:** twelve turn scripts representing three rounds for four players, starting from a defined initial state.
- **Audit trail:** a snapshot of the acting player's final position and credit balance at the end of each turn.
- **Leaderboard reporting:** player locations, balances, owned buildings and net worth, with consistent formatting and deterministic ordering.
- **Repeatable execution:** a Python runner that builds a fresh SQLite database and executes the SQL in a documented sequence.
- **Automated verification:** checks for database integrity, expected state changes, reporting output and transaction behaviour, also run through GitHub Actions.

## How the components fit together

![High-level component structure of the SQLite project](assets/component-overview.png)

This diagram describes the complete implementation at component level. It does not expose the full schema or ERD. See the [architecture and repository guide](docs/architecture.md) for responsibilities and the public file structure.

The workflow starts with scenario data and SQL scripts. The scripts update the relational database and append turn snapshots. A database view presents the current leaderboard, while a separate verification process checks the resulting state and reports failures.

SQL performs the game-state changes and reporting calculations. Python handles execution, output and verification rather than replacing the SQL with an application-layer game engine.

## Technical work demonstrated

| Area | Project work |
|---|---|
| Relational design | Model related entities, distinguish required and optional relationships, and represent ownership through keys. |
| SQL implementation | Create and populate tables, update related records, record audit snapshots and build a reporting view with joins and aggregation. |
| Reporting correctness | Keep building lists in board order, retain players without buildings, and distinguish ranking by balance from the separate net-worth calculation. |
| Business-rule validation | Reconcile balances, positions and ownership against an independently derived scenario trace. |
| Audit interpretation | Distinguish a player's turn-end snapshot from their later round-end balance after other players act. |
| Reproducibility | Run a defined script sequence from an empty database, using Python's standard library and the same verification command locally and in CI. |

## Verification results

![Validation summary rendered from actual captured test output](assets/validation-summary.png)

The image is a report generated from captured test output, not a screenshot of a CI interface. See the [validation record](docs/validation.md) and [machine-readable results](docs/validation-results.json) for the environments, checks and evidence scope. Historical CI results refer to the implementation before this repository became a public overview; there is no current public CI workflow.

Validation was completed on **3 December 2026** for the implementation retained privately:

- Six automated checks passed locally on Python 3.9 and Python 3.12 environments.
- GitHub Actions passed on both Python 3.9 and Python 3.12.
- All three rounds produced four leaderboard entries and four audit records per round.
- Foreign key and database integrity checks passed.
- All twelve turns were checked against expected balances, positions, ownership and audit contents.
- Reporting checks covered sorting, property values, players with no buildings and stable building order when database scan order changed.
- Invalid references and duplicate token ownership were rejected; a failed multi-statement operation rolled back its earlier changes.

These results describe the fixed replay and the tested edge cases. They are not claims of complete coverage of every possible game state. Executable tests and historical CI logs are not published in this overview.

## Technology

| Technology | Purpose |
|---|---|
| SQLite and SQL | Relational storage, constraints, state updates, audit inserts and leaderboard queries |
| Python standard library | Replay orchestration, result output and automated verification |
| GitHub Actions | Run the same verification process in a clean CI environment |
| Git | Track implementation changes and preserve the original work separately |

## Scope and limitations

The project implements a defined scenario rather than an interactive game or a general rule engine. Turn effects are expressed in explicit SQL scripts. The audit trail captures turn-end state rather than every individual financial event, and the schema does not enforce every gameplay rule through database constraints.

The public repository contains project documentation, a component diagram and a validation summary. Source code, SQL examples, full schema and ERD, scenario data, expected answers, test implementations and original assessment materials are not included. A technical walkthrough or permitted implementation review can be discussed on request through the channel used to contact me.

## Background and contribution

The project began as a 2025 university database assignment and was subsequently prepared as a portfolio project. My original work included the relational model, SQL schema and data, turn scripts, audit inserts and leaderboard view. The later preparation added reproducible execution, corrections, regression checks, documentation and CI with Codex assistance. These later additions are distinguished from the original submission.
