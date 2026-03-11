---
name: fm-triage:triage
description: Triage one or more maintenance requests. Paste a request, a batch of requests, or a CSV export. Returns category, priority, routing, cost estimate, and draft work order notes.
---

# Maintenance Triage

Triage maintenance requests using the `maintenance-triage` skill.

## Usage

```
/triage <request text>           # Triage a single request
/triage                          # Triage from clipboard or pasted content
/triage batch                    # Process multiple requests (paste after running)
```

## Instructions

1. Read the `maintenance-triage` skill for the full triage methodology
2. Apply the triage process to each request provided
3. Output results in the format specified by the skill
4. For batch processing, include the summary table at the end
5. If the request is ambiguous, ask one clarifying question before triaging

## Examples

**Single request:**
```
/triage Water dripping from ceiling tile in conference room 3B
```

**Batch (paste multiple):**
```
/triage batch
1. Elevator making grinding noise on floors 2-4
2. Parking garage light out in section C near stairwell
3. Tenant in suite 500 says office smells like gas
4. Paint chipping in main lobby
5. Badge reader at loading dock not responding
```
