# Public/Private Boundary Map

## Purpose

This graph shows public-safe Space scaffolding boundaries.

## Mermaid Diagram

```mermaid
flowchart TB
  subgraph public["Public"]
    standards["Demo standards"]:::public
    banners["Safety banners"]:::public
    planned["Planned README scaffolds"]:::public
    synthetic["Synthetic examples"]:::public
  end

  subgraph private["Private"]
    operations["Private Foundation operations"]:::private
    telemetry["Private telemetry"]:::private
    reviews["Private review records"]:::private
  end

  subgraph sealed["Sealed"]
    weights["Model weights"]:::sealed
    data["Dataset files"]:::sealed
    ip["Sealed YOSO-YAi LLC IP"]:::sealed
    neurona["Security-sensitive NEURONA details"]:::sealed
  end

  operations -. blocked .-> public
  telemetry -. blocked .-> public
  reviews -. blocked .-> public
  weights -. blocked .-> public
  data -. blocked .-> public
  ip -. blocked .-> public
  neurona -. blocked .-> public

  classDef public fill:#edf7ed,stroke:#3a7d3a,color:#1f3d1f;
  classDef private fill:#fff7ed,stroke:#c2410c,color:#431407;
  classDef sealed fill:#fff1f2,stroke:#be123c,stroke-width:2px,color:#5f0715;
```

## Interpretation Notes

- Public material is limited to scaffold documentation and synthetic examples.
- Private and sealed material cannot be converted into public demo content by paraphrase.

## Boundary Notes

- Donor data, student data, school private data, volunteer data, customer data, private operations, model weights, dataset files, private training corpora, sealed IP, and NEURONA-sensitive operations are forbidden.

## Follow-Up Actions

- Re-check boundaries before any app code is introduced.
- Keep planned Space README files status-labeled.
