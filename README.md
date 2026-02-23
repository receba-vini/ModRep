# ModRep

A Stacks smart contract for tracking content moderation effectiveness with bias metrics and community-validated appeal rate monitoring. ModRep enables transparent, on-chain accountability for moderation systems by recording decisions, measuring bias across demographic or categorical segments, and allowing community participants to validate or contest moderation outcomes through an appeal process.

---

## Features

- Record and store moderation decisions on-chain with associated metadata
- Track moderation bias metrics across configurable categories and segments
- Submit, track, and resolve content moderation appeals
- Community-based appeal validation with weighted participation
- Read-only queries for moderation stats, bias scores, and appeal outcomes
- Immutable audit trail of all moderation actions and resolutions

---

## Contract Functions

### Public Functions

#### `submit-moderation-decision`
| Parameter | Type | Description |
|---|---|---|
| `content-id` | `uint` | Unique identifier for the moderated content |
| `decision` | `(string-ascii 20)` | Moderation outcome (e.g., "removed", "approved", "flagged") |
| `category` | `(string-ascii 50)` | Content category used for bias tracking |
| `moderator` | `principal` | Address of the moderator submitting the decision |

Records a new moderation decision on-chain. Increments the decision counter and stores the decision metadata for bias analysis.

---

#### `submit-appeal`
| Parameter | Type | Description |
|---|---|---|
| `content-id` | `uint` | Identifier of the content being appealed |
| `decision-id` | `uint` | Identifier of the original moderation decision |
| `reason` | `(string-ascii 200)` | Stated reason for the appeal |

Allows a user to submit an appeal against an existing moderation decision. Creates a new appeal record with a pending status awaiting community validation.

---

#### `validate-appeal`
| Parameter | Type | Description |
|---|---|---|
| `appeal-id` | `uint` | Identifier of the appeal to validate |
| `support` | `bool` | Whether the validator supports or opposes the appeal |

Enables a community participant to cast a validation vote on an open appeal. Each principal may only validate a given appeal once.

---

#### `resolve-appeal`
| Parameter | Type | Description |
|---|---|---|
| `appeal-id` | `uint` | Identifier of the appeal to resolve |

Resolves an appeal once the validation threshold is met. Updates the appeal status to either "upheld" or "rejected" based on community votes and adjusts bias metrics accordingly.

---

#### `update-bias-metric`
| Parameter | Type | Description |
|---|---|---|
| `category` | `(string-ascii 50)` | Category for which the bias metric is being updated |
| `segment` | `(string-ascii 50)` | Demographic or contextual segment being measured |
| `metric-value` | `int` | Bias score value to record |

Records a bias measurement for a specific category and segment pairing. Used to build a longitudinal bias profile for each moderation category.

---

#### `register-moderator`
| Parameter | Type | Description |
|---|---|---|
| `moderator` | `principal` | Address of the moderator to register |
| `metadata` | `(string-ascii 100)` | Optional metadata tag for the moderator record |

Registers a new moderator principal in the contract. Only callable by the contract owner.

---

### Read-Only Functions

#### `get-moderation-decision`
| Parameter | Type | Description |
|---|---|---|
| `decision-id` | `uint` | Identifier of the decision to retrieve |

Returns the full record for a specific moderation decision including content ID, outcome, category, moderator, and block timestamp.

---

#### `get-appeal`
| Parameter | Type | Description |
|---|---|---|
| `appeal-id` | `uint` | Identifier of the appeal to retrieve |

Returns the full appeal record including decision ID, reason, validation counts, and current resolution status.

---

#### `get-bias-metric`
| Parameter | Type | Description |
|---|---|---|
| `category` | `(string-ascii 50)` | Category to query |
| `segment` | `(string-ascii 50)` | Segment to query |

Returns the current bias metric value for the specified category and segment pairing.

---

#### `get-appeal-rate`
| Parameter | Type | Description |
|---|---|---|
| `category` | `(string-ascii 50)` | Content category to calculate appeal rate for |

Returns the computed appeal rate for a given content category as a ratio of appealed decisions to total decisions.

---

#### `get-moderator-stats`
| Parameter | Type | Description |
|---|---|---|
| `moderator` | `principal` | Address of the moderator to query |

Returns aggregate statistics for a moderator including total decisions, appeal count against their decisions, and upheld appeal count.

---

#### `get-total-decisions`

Takes no parameters. Returns the total number of moderation decisions recorded on-chain.

---

#### `get-total-appeals`

Takes no parameters. Returns the total number of appeals submitted across all content categories.

---

#### `is-registered-moderator`
| Parameter | Type | Description |
|---|---|---|
| `moderator` | `principal` | Address to check |

Returns a boolean indicating whether the given principal is a registered moderator.

---

## Installation

### Prerequisites

- [Node.js](https://nodejs.org) v18 or higher
- [Clarinet](https://github.com/hirosystems/clarinet) v2 or higher

### Install Clarinet

**macOS via Homebrew:**