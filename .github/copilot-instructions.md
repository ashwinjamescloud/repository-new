# Copilot Instructions

## Milestone Naming Convention

All milestone titles **must** follow this exact format:

`MS{n} {CONTEXT}: {Description}`

Where:

- `MS` — Literal prefix; **always uppercase**.
- `{n}` — Milestone sequence number; **positive integer** (`1`, `2`, `3`, ...).
- `{CONTEXT}` — Sprint, phase, or team identifier. For development milestones, use the `DEV#` format.
- `{Description}` — Short, human-readable label describing the milestone.

### Required Rules

1. Every milestone title must start with `MS`.
2. `MS` must always be uppercase.
3. The sequence number must immediately follow `MS`, with **no spaces or other characters** between them.
4. The sequence number must be a **positive integer** greater than `0`.
5. The context must follow the sequence number, separated by a single space.
6. The context should identify the relevant sprint, phase, or team.
7. Development team contexts must use the `DEV#` format, such as `DEV1`, `DEV2`, or `DEV3`.
8. The context must be followed by a colon and a single space: `: `.
9. The description must be short and human-readable.
10. Do not use leading or trailing whitespace in milestone titles.
11. Do not use alternative prefixes such as `MS-`, `ms`, `Milestone`, or `MILESTONE`.
12. When creating, renaming, or suggesting milestones, validate the title against these rules before returning it.

### Valid Examples

- `MS1 DEV1: Initial Setup`
- `MS2 DEV3: RMS Application`
- `MS3 DEV3: ORDS`

### Invalid Examples

- `ms2 DEV3: RMS Application` — prefix is not uppercase.
- `MS-2 DEV3: RMS Application` — hyphen between `MS` and the sequence number.
- `MS0 DEV3: RMS Application` — sequence number must be positive.
- `MS DEV3: RMS Application` — missing sequence number.
- `MS2DEV3: RMS Application` — missing space before context.
- `MS2 DEV3 RMS Application` — missing `: ` separator.
- `Milestone2 DEV3: RMS Application` — incorrect prefix.
- `MS-2 DEV3: RMS Application` — incorrect sequence-number format.

### Validation Pattern

A milestone title should conform to the following pattern:

`^MS[1-9][0-9]* [A-Za-z0-9_-]+: .+$`

This ensures:

- `MS` is uppercase.
- The sequence number is a positive integer.
- There is exactly one space after the sequence number.
- A context is present.
- The context is followed by `: `.
- A human-readable description is present.
