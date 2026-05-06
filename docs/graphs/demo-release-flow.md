# Demo Release Flow

## Purpose

This graph shows how a planned Space scaffold would move toward release without skipping safety review.

## Mermaid Diagram

```mermaid
flowchart LR
  idea["Demo concept"]:::workflow --> readme["README scaffold"]:::public
  readme --> status["Status: Planned / Not released"]:::public
  status --> data["No-private-data review"]:::private
  data --> deps["Model/dataset dependency review"]:::workflow
  deps --> banner["Safety banner review"]:::public
  banner --> approval["Human publication approval"]:::foundation
  approval --> hf["Hugging Face Space release"]:::release
  data --> blocked["Blocked if forbidden data or sensitive operations appear"]:::sealed

  classDef foundation fill:#eaf7ff,stroke:#027a9d,stroke-width:2px,color:#083344;
  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#fff7ed,stroke:#c2410c,color:#431407;
  classDef sealed fill:#fff1f2,stroke:#be123c,stroke-width:2px,color:#5f0715;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef workflow fill:#f8fafc,stroke:#64748b,color:#1f2937;
```

## Interpretation Notes

- Every planned demo starts as a README scaffold.
- Released status requires review and a public Hugging Face artifact.
- Blocked material cannot be sanitized inside this public repo.

## Boundary Notes

- Donor data, student data, school private data, volunteer data, customer data, private telemetry, exact sensitive infrastructure locations, and security-sensitive NEURONA operational details are forbidden.
- Live model and dataset dependencies require separate reviewed public artifacts.

## Follow-Up Actions

- Add a release checklist before any future runnable app code.
- Revalidate after any planned Space status change.
