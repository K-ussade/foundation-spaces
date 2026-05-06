# GitHub To Hugging Face Space Map

## Purpose

This graph shows how GitHub companion documentation may point to Hugging Face only after release review.

## Mermaid Diagram

```mermaid
flowchart LR
  github["GitHub companion README"]:::public --> planned["Planned Space entry"]:::public
  planned --> checklist["Demo release checklist"]:::workflow
  checklist --> review["Safety and privacy review"]:::private
  review --> approval["Human approval"]:::foundation
  approval --> hf["Hugging Face Space URL"]:::release
  hf --> back["Backlink to GitHub companion docs"]:::public
  planned -. until approved .-> nohf["No Hugging Face release claim"]:::sealed

  classDef foundation fill:#eaf7ff,stroke:#027a9d,stroke-width:2px,color:#083344;
  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#fff7ed,stroke:#c2410c,color:#431407;
  classDef sealed fill:#fff1f2,stroke:#be123c,stroke-width:2px,color:#5f0715;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef workflow fill:#f8fafc,stroke:#64748b,color:#1f2937;
```

## Interpretation Notes

- Planned Space entries stay on GitHub until release review passes.
- A released Hugging Face URL must backlink to public companion docs.
- No Hugging Face link should imply private development is happening there.

## Boundary Notes

- Hugging Face is a release surface only.
- Private development artifacts, sealed model work, and private dataset work stay outside public surfaces.

## Follow-Up Actions

- Add URL placeholders only when a release candidate exists.
- Verify backlink text before publishing any Space.
