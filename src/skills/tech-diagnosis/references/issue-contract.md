# Issue contract

The single shared record every agent reads and writes. The Conductor owns the list; each
agent fills only the slice it owns and never overwrites another agent's fields. This is the
spine of the issue-solver system — agents communicate through this object, never through prose.

```jsonc
Issue {
  // ── identity (Detector tier) ──
  "id": "445",                       // Noibu issue id for errors; synthetic "cwv-<metric>-<page>" for performance
  "source": "error" | "cwv",
  "title": "Plain-English one line",

  // ── scope (Detector tier) ──
  "scope": {
    "page_group": "Checkout",
    "page_url": "https://store.com/checkout",
    "criticality": 5,                // Checkout=5, Cart=4, PDP=3, Collection=2, Home=1, Other=0.5 — internal only
    "device": "mobile" | "desktop" | "all",
    "browser": "Chrome/macOS"        // worst segment, when concentrated
  },

  // ── signal (Detector tier) ──
  "signal": {
    "error_type": "JavaScript TypeError",   // error source only
    "metric": "LCP" | "INP" | "CLS",        // cwv source only
    "occurrences_7d": 412,                   // error source — drives score
    "last_seen": "2026-06-14",               // error source — must be within 48h to survive
    "p75_value": "4.8s",                     // cwv source
    "band": "Poor" | "Needs Improvement",    // cwv source
    "trend": "Active" | "Re-emerging" | "Improving"
  },

  // ── triage (Detector + Ranker) ──
  "classification": "fixable" | "vendor" | "platform",   // Error Scanner / Classifier; cwv defaults to "fixable"
  "vendor_name": "Klaviyo",          // only when classification == "vendor"
  "score": 2060,                     // scanner-computed; Ranker orders by this

  // ── solver tier — filled ONLY on demand (button click), never during scan ──
  "cause": {
    "hypothesis": "…",
    "confidence": "confirmed" | "working-hypothesis",
    "evidence": ["noibu-ai-diagnosis", "github:theme/cart.js:42", "live-inspect"]
  },
  "fix": {
    "kind": "code" | "config" | "vendor" | "platform",
    "file": "theme/snippets/cart.liquid",   // when kind == "code"
    "change": "…",
    "risk": "low" | "medium" | "high",
    "alternative": "…"                       // one-sentence pointer
  },

  // ── lifecycle ──
  "status": "detected" | "ranked" | "diagnosed" | "fixed" | "handed_off"
}
```

## Field ownership

| Agent | Writes | Reads |
|---|---|---|
| **Error Scanner** | `id, source, title, scope, signal, classification, vendor_name, score` → `status: detected` | — |
| **Perf Scanner** | `id, source, title, scope, signal, score` (`classification: fixable`) → `status: detected` | — |
| **Ranker** | orders list, sets `signal.trend` badge, caps 3–5 → `status: ranked` | full `Issue[]` (both sources) |
| **Root-Cause** | `cause` → `status: diagnosed` | one `Issue` |
| **Fix Author** | `fix` → `status: fixed` | `Issue` (esp. `cause`) |
| **Vendor Handoff** | — (emits a copyable block) → `status: handed_off` | one `Issue` where `classification == "vendor"` |

## Invariants

- **No cross-source joins.** Error and CWV issues are produced independently. The Ranker is the
  only step that sees both lists, and it merges by `score` only — never correlates rows. (Preserves
  the skill's "No client-side data joins" rule.)
- **Solver fields stay null during scan.** `cause` and `fix` are populated only when the operator
  clicks a button. Proactive scan never diagnoses.
- **`scope.criticality` is internal.** Used for scoring/ordering; never rendered as a labeled field.
- **`fix` is withheld from the user** until "Show me the fix" is clicked — Fix Author may compute it
  but the Conductor gates its display.
