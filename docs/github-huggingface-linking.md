# GitHub/Hugging Face Linking

## Purpose

This document defines how GitHub scaffold repositories may link to future Hugging Face Spaces.

## Linking Rules

| Link type | Rule |
| --- | --- |
| Planned Space | Link to the GitHub README scaffold only. |
| Scaffolded Space | Link to GitHub companion docs and state not released. |
| Released Space | Link to Hugging Face only after human review and public artifact creation. |
| Model dependency | Link only to reviewed public model cards. |
| Dataset dependency | Link only to reviewed public dataset cards. |
| Report dependency | Link only to reviewed public reports or synthetic examples clearly marked synthetic. |

## Hugging Face Role

Hugging Face is a release surface. It is not the canonical sealed model-development home, private dataset-development home, or private review workspace.

## Public-Safe Link Text

Use `planned companion scaffold`, `future release surface`, or `not released` until a reviewed public Space exists.
