# Layer 3: Create Route

## Purpose

Create a new Layer 2 route file at `.agents/routes/<name>.md` and wire it into AGENTS.md.

## Constraints

- Collect all required fields before writing: route name, AGENTS.md keywords, constraints, guidelines, and at least one task routing entry.
- After creating the route file, add a row to the routing table in AGENTS.md.

## Guidelines

- Route names should be broad categories, not narrow task descriptions.
- Keywords in AGENTS.md should be unambiguous and unlikely to overlap with other routes.
- Task routing entries can reference existing files in `.agents/references/` — don't create new ones unless needed.

## Template

```markdown
# Layer 2: [Route Name]

## Purpose
[1-2 sentences: what category of tasks this covers]

## Route Context

### Constraints
- [Hard rule]

### Guidelines
- [Soft rule]

## Task Routing

| Task | Keywords | References | Skills |
|---|---|---|---|
| [Task name] | [trigger keywords] | [.agents/references/file.md] | [skill name or —] |

## Proceed to Layer 3
Once the user confirms the task, read the appropriate files in `.agents/references/` and load skills from `~/.agents/skills`.
```

---

## Proceed to Task

Present a plan for user approval before writing any files.
