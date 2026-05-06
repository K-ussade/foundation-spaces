# Spaces System Map

## Purpose

This graph shows the public-safe relationship between GitHub scaffold docs, future Hugging Face Space surfaces, safety review, and companion repositories.

## Mermaid Diagram

```mermaid
flowchart LR
  subgraph github["GitHub Scaffold"]
    standards["Space standards"]:::public
    registry["Planned Space registry"]:::public
    templates["README templates"]:::public
    validator["Validation script"]:::workflow
  end

  subgraph review["Human Review"]
    safety["Safety review"]:::workflow
    privacy["Privacy review"]:::private
    publish["Publication approval"]:::foundation
  end

  subgraph hf["Hugging Face Release Surface"]
    planned["Planned / Not released"]:::public
    released["Released Space only after approval"]:::release
  end

  standards --> registry
  templates --> registry
  registry --> validator
  validator --> safety
  safety --> privacy
  privacy --> publish
  publish --> released
  registry --> planned

  classDef foundation fill:#eaf7ff,stroke:#027a9d,stroke-width:2px,color:#083344;
  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#fff7ed,stroke:#c2410c,color:#431407;
  classDef release fill:#f4edff,stroke:#6941c6,color:#2f1b63;
  classDef workflow fill:#f8fafc,stroke:#64748b,color:#1f2937;
```

## Interpretation Notes

- GitHub holds scaffold docs and planned README entries.
- Hugging Face is reserved for future reviewed release surfaces.
- Validation does not approve a live Space.

## Boundary Notes

- Private data, sealed IP, model weights, dataset files, and security-sensitive NEURONA operational details are excluded.
- Planned nodes do not represent live demos.

## Follow-Up Actions

- Add Hugging Face URLs only after release approval.
- Keep planned registry and README scaffolds synchronized.
