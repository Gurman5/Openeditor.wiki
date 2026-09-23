# OpenEditor Wiki

OpenEditor is a manuscript preparation tool for researchers and journal members. It checks uploaded Word documents, identifies formatting and reference issues, and prepares a reviewed manuscript for download.

This wiki brings the product definition, user experience, implementation background, and open decisions together in one place.

## Start Here

- [Requirements (PRD)](OpenEditor-Requirements-Document) — What OpenEditor must do, who it serves, and how it will be accepted
- [User Flow](OpenEditor-User-Flow) — How a member moves from access to upload, processing, results, and download
- [Developer Overview](Overview) — How the inherited CopyBot processing engine works
- [API Decisions](<API-Decisions-(sign‐off)>) — Decisions requiring client or technical sign-off

## Product & UX

| Page | Use it for |
|---|---|
| [Requirements (PRD)](OpenEditor-Requirements-Document) | Product scope, users, functional requirements, upload rules, edge cases, and acceptance criteria |
| [User Flow](OpenEditor-User-Flow) | End-to-end member journey, processing states, errors, cancellation, timeout, and download behavior |
| [Initial Ideation](Initial-Ideation) | Early UX concepts and comparisons between the step-by-step and dashboard approaches |
| [MVP Review & Usability Requirements](OpenEditor-MVP-Review-&-Usability-Requirements) | MVP review, usability scenarios, proposed support features, and acceptance criteria |
| [Copy Deck](OpenEditor-Copy-Deck) | User-facing labels, messages, buttons, and error copy |
| [Copy Sheet & Accessibility](Z‐08-Copy-Sheet-and-Accessibility) | Accessibility guidance and accessible copy recommendations |

## Technical Reference

| Page | Use it for |
|---|---|
| [Developer Overview](Overview) | CopyBot architecture, processing pipeline, services, deployment, and reusability assessment |
| [CopyBot Report](CopyBot-Report) | Current CopyBot capabilities and the work required for OpenEditor |
| [API Decisions](<API-Decisions-(sign‐off)>) | API and product decisions that still need sign-off |
| [IA Diagram](Z‐01-IA-Diagram) | Proposed information architecture for the OpenEditor frontend |

## Research & Decisions

| Page | Use it for |
|---|---|
| [MemberPress Redirect Research](MemberPress-Redirect-After-Payment-Research) | Research into access and redirect behavior after payment or registration |
| [Upload Error Copy](Z‐02-Upload-Error-Copy) | Proposed upload error messages and recovery actions |
| [API Decisions](<API-Decisions-(sign‐off)>) | Open technical and product decisions, including upload limits |

## Suggested Reading Paths

### New contributor

1. [Requirements (PRD)](OpenEditor-Requirements-Document)
2. [User Flow](OpenEditor-User-Flow)
3. [MVP Review & Usability Requirements](OpenEditor-MVP-Review-&-Usability-Requirements)
4. [Copy Deck](OpenEditor-Copy-Deck)

### Developer

1. [Developer Overview](Overview)
2. [CopyBot Report](CopyBot-Report)
3. [API Decisions](<API-Decisions-(sign‐off)>)
4. [IA Diagram](Z‐01-IA-Diagram)

### Product and design

1. [Initial Ideation](Initial-Ideation)
2. [User Flow](OpenEditor-User-Flow)
3. [Copy Deck](OpenEditor-Copy-Deck)
4. [Copy Sheet & Accessibility](Z‐08-Copy-Sheet-and-Accessibility)

## Open Items

- Confirm the final upload limits: the UI copy currently says 20 MB / 15,000 words, while the backend copy references 16 MB / 10,000 words.
- Complete sign-off on the items in [API Decisions](<API-Decisions-(sign‐off)>).

---
