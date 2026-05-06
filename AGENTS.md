# AGENTS.md

This file governs Codex work inside `foundation-spaces`.

## Repository Role

`foundation-spaces` is a public-safe scaffold repository for future Hugging Face Space documentation and demo planning.

It is not a live app repository, production demo repository, model repository, dataset repository, NEURONA operations repository, or proof of deployment.

## Authority

- The 218 Network Foundation owns Foundation-aligned public demo standards.
- Human Foundation governance, privacy, safety, and publication authority remains upstream.
- Codex may draft standards, README scaffolds, safety banners, synthetic examples, diagrams, and validation checks.
- Codex may not create live Spaces, release demos, claim deployments, or publish private operational material.

## Public Boundary

Allowed:

- planned Space README scaffolds;
- demo safety banners;
- scaffold checklists;
- synthetic examples;
- public-safe Mermaid diagrams;
- links to public repositories with explicit status.

Forbidden:

- runnable app code unless explicitly approved as placeholder-only;
- model weights;
- dataset files;
- donor data;
- student data;
- school private data;
- volunteer data;
- customer data;
- private Foundation operations;
- private telemetry;
- private training corpora;
- private evaluations;
- sealed YOSO-YAi LLC IP;
- secrets, tokens, and API keys;
- exact sensitive infrastructure locations;
- security-sensitive NEURONA operational details.

## Writing Rules

- Every planned Space must say `Status: Planned / Not released`.
- Do not imply that a live model, live dataset, Space, school, NEURONA deployment, public report, or service exists.
- Use safety banners before any future interactive demo work.
- Keep Foundation, YOSO-YAi LLC, YOSOR, and Alexandra portfolio voices separate.
- Update graphs when demo review, release, or boundary behavior changes.

## Validation

Before final response after edits:

1. Run `scripts/validate-foundation-spaces.sh`.
2. Check `git status --short`.
3. State validation result and residual human review needs.
