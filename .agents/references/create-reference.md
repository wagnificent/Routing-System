# Layer 3: Create Reference

## Purpose

Create a new Layer 3 reference file at `.agent/references/<name>.md`.

## Constraints

- Collect all required fields before writing: name, purpose, constraints, guidelines.
- Keep each section brief — prefer bullet points over prose.
- Include a Template section only if the task produces a structured artifact.

## Template

```markdown
# Layer 3: [Name]

## Purpose
[1-2 sentences: what task this covers and when to use it]

## Constraints
- [Hard rule]

## Guidelines
- [Soft rule / best practice]

## Template *(omit if not applicable)*
[Exact structure the agent should follow when producing output]

## Proceed to Task
Present a plan for user approval before proceeding.
```

---

## Proceed to Task

Present a plan for user approval before writing the file.
