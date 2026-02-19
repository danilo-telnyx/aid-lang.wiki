# Evolve Blocks

The `evolve` construct is AID's mechanism for **self-improving code**. It attaches to a `reason` block and enables a feedback loop: runtime telemetry feeds back into the next compilation cycle, allowing the Cortex to generate increasingly accurate decision logic over time.

## Syntax and Fields

```aid
evolve <reason_block_name> {
    track: <bool>
    retrain_every: <int>
    min_accuracy: <float>
    storage: "<path>"
    approve: <bool>
}
```

| Field | Required | Default | Description |
|-------|----------|---------|-------------|
| `track` | ✅ Yes | — | Enables runtime logging of inputs, outputs, and correctness signals |
| `retrain_every` | ❌ No | `1000` | Number of invocations before the Cortex re-analyzes and proposes new logic |
| `min_accuracy` | ❌ No | `0.90` | Minimum acceptable accuracy. Below this, the build emits a warning. |
| `storage` | ❌ No | `".cortex/telemetry"` | Path to store telemetry data |
| `approve` | ❌ No | `false` | When `true`, requires explicit developer approval before applying changes |

## Example

```aid
reason classify_ticket(text: string) -> string {
    goal: "Classify a customer support ticket into a category"
    constraints: [
        "Return one of: billing, technical, general, urgent",
        "If uncertain, return 'general'",
        "Tickets mentioning 'outage' or 'down' are always 'urgent'"
    ]
    examples: [
        ("My credit card was charged twice", "billing"),
        ("The server is completely down", "urgent"),
        ("How do I reset my password?", "technical"),
        ("I have a question about your product", "general")
    ]
    fallback: "general"
}

evolve classify_ticket {
    track: true
    retrain_every: 500
    min_accuracy: 0.95
    approve: true
}
```

## The Evolution Lifecycle

```
┌──────────────────────────┐
│     First Build (v1)     │
│  Cortex generates logic  │
│  from goal + constraints │
│  + examples              │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│     Production Run       │
│  Runtime logs:           │
│  (input, output, ✓/✗)   │
│  every invocation        │
└────────────┬─────────────┘
             │  after N calls
             ▼
┌──────────────────────────┐
│     Next Build (v2)      │
│  Cortex reads telemetry  │
│  Identifies patterns     │
│  Proposes new logic      │
│  [approve: true]         │
│  → Developer reviews     │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│  Updated Binary (v2)     │
│  More patterns           │
│  Higher accuracy         │
│  Better edge cases       │
└──────────────────────────┘
```

## Correctness Signals

The Cortex needs to know whether a decision was correct. Three mechanisms:

**1. Explicit feedback (recommended for critical paths):**

```aid
result := classify_ticket(ticket.text)
// Later, when a human reviews:
cortex.feedback(classify_ticket, ticket.text, result, correct: true)
```

**2. Implicit feedback from downstream behavior:**
If a classified ticket is immediately reclassified by a human agent, the Cortex infers the original classification was wrong.

**3. Statistical inference:**
When no explicit feedback is available, the Cortex uses output distribution analysis to detect drift and anomalies.

## Approval Workflow

When `approve: true`, the build pauses after the Cortex proposes changes:

```
$ aid build

✓ Parsing complete
✓ Type checking complete
⚡ Cortex evolution detected for 'classify_ticket'

  PROPOSED CHANGES (v1 → v2):
  ────────────────────────────
  + New pattern: "invoice" → billing (was: general)
    Source: 847 samples, 94.2% correlation

  + New pattern: "can't login" → technical (was: general)
    Source: 231 samples, 89.7% correlation

  ~ Adjusted threshold: "urgent" confidence raised from 0.70 → 0.82
    Source: 12 false positives in 500 samples

  Projected accuracy: 91.3% → 96.8%

  Accept changes? [y/n/diff]:
```

## Rollback

Every evolution version is stored. Roll back with:

```bash
aid rollback classify_ticket           # reverts to previous version
aid rollback classify_ticket --to v1   # reverts to specific version
```

## Evolution History

Auto-documentation includes a full evolution log:

| Version | Date       | Patterns | Samples | Accuracy | Status   |
|---------|------------|----------|---------|----------|----------|
| v1      | 2026-02-18 | 3        | 4       | 87.2%    | archived |
| v2      | 2026-02-20 | 8        | 1,247   | 94.1%    | archived |
| v3      | 2026-02-25 | 12       | 3,891   | 97.3%    | active ✓ |

## Telemetry Endpoint

When `track: true`, AID exposes a `/telemetry` endpoint on the running server that provides:
- Current accuracy metrics per evolved block
- Invocation counts
- Confidence distribution
- Recent misclassifications (if feedback is provided)

This data feeds back into the next build cycle.
