# Space Standard

## Purpose

This standard defines the minimum public-safe requirements for future Foundation-aligned Hugging Face Space documentation.

## Required README Sections

| Section | Requirement |
| --- | --- |
| Status | Must say `Status: Planned / Not released`, `Status: Scaffolded / Not released`, or `Status: Released` only after review. |
| Purpose | Describes demo concept without implying deployment. |
| Data boundary | States that donor, student, school private, volunteer, customer, private telemetry, and private operations data are excluded. |
| Model/dataset boundary | States whether a live model or dataset exists; default is no. |
| Safety banner | Includes visible limitations and no-sensitive-input rules. |
| Review status | Names required human review before release. |
| Links | Links only to public reviewed companion artifacts. |

## Release Rules

- Planned READMEs are allowed.
- Runnable code requires explicit human review.
- Hugging Face release requires a public Space artifact, safety banner, privacy review, and publication approval.
- Public text must not imply a live civic service, school deployment, NEURONA deployment, model, dataset, or report unless reviewed public artifacts exist.
