# Architecture and repository guide

The project separates game-state changes, reporting and validation. SQL carries out the scenario's updates and database queries; Python runs the scripts and checks their effects. This is a component overview of the complete implementation, not the full schema or assessment solution.

![Component overview](../assets/component-overview.png)

Solid arrows show the main execution and reporting flow. Dashed arrows show the state and outputs inspected by verification. Local execution and the historical GitHub Actions runs use the same verification suite.

## Component responsibilities

| Component | Responsibility |
|---|---|
| Scenario inputs | Define a complete starting state and the fixed sequence of turns to replay. |
| SQL layer | Create and populate the relational model, apply turn effects and insert audit snapshots. |
| Replay runner | Start from an empty database, enable foreign keys and execute scripts in a defined order. Each turn's updates and audit insertion form one transaction. |
| SQLite database | Store the current state and enforce the declared relational constraints. |
| Audit trail | Retain the acting player's location and balance at their turn's end. |
| Leaderboard | Present current player state, ordered holdings and derived net worth. |
| Verification | Compare actual state and output against independently derived expectations, and exercise integrity and reporting edge cases. |

## Design considerations

**Structural integrity and gameplay correctness need separate checks.** A foreign key can point to a valid but incorrect existing owner. The project therefore checks expected balance and ownership changes as well as database constraints.

**Identity and presentation order have different meanings.** Internal identifiers are not a guarantee of board order. Reporting is checked under changed scan order to establish that the displayed holdings follow the intended business order.

**Audit time matters.** A turn-end snapshot can differ from a round-end balance when another player acts later. Verification checks both at their appropriate points rather than treating a later balance change as a missing audit update.

## Public repository structure

| Path | Contents |
|---|---|
| `README.md` | Project overview, capabilities, technical work and verification summary |
| `assets/component-overview.png` | Component-level structure diagram |
| `assets/validation-summary.png` | Report rendered from actual captured verification output |
| `docs/architecture.md` | Component responsibilities and design considerations |
| `docs/validation.md` | Verification method, environment details and evidence limitations |
| `docs/validation-results.json` | Machine-readable summary of the captured results |

The implementation's SQL, runner, tests, detailed ERD, input data and expected scenario answers are held locally outside the public repository. The diagram and public file list do not imply that those files can be downloaded here.
