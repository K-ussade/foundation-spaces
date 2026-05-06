# Contributing

## Purpose

Public contributions should improve planned Space scaffolds, demo safety banners, status language, GitHub-to-Hugging-Face linking, graph readability, and validation coverage.

## Contribution Rules

| Area | Rule |
| --- | --- |
| Planned Spaces | Keep every planned Space labeled `Status: Planned / Not released`. |
| App code | Do not add runnable app code unless explicit review approves placeholder-only scaffolding. |
| Data | Do not submit donor, student, school, volunteer, customer, telemetry, private operations, dataset, or model material. |
| Claims | Do not add fake model, dataset, Space, report, school, NEURONA, deployment, service, grant, client, or impact claims. |
| Entity voice | Preserve Foundation independence from YOSO-YAi LLC and YOSOR. |
| Graphs | Update Mermaid maps when release flow, linking, or boundary behavior changes. |

## Pull Request Checklist

- [ ] The change is public-safe.
- [ ] Every planned Space remains `Status: Planned / Not released`.
- [ ] No private, sealed, donor, student, school, volunteer, customer, telemetry, dataset, model, or secret material is included.
- [ ] No live demo, model, dataset, deployment, school, report, service, or impact claim is introduced.
- [ ] Affected docs, graphs, templates, and validation checks are updated.
- [ ] `scripts/validate-foundation-spaces.sh` passes.

## Security And Privacy

Do not report secrets, private records, sensitive incidents, or security-sensitive operational details in public issues. Use the private security path in `SECURITY.md`.
