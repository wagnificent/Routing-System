# Layer 2: Route Management Tasks

## Purpose

This route covers all tasks related to creating, modifying, and maintaining the AI Agent Routing System itself. This includes Layer 1 (AGENTS.md), Layer 2 (the contents of .agents/routes), and Layer 3 (the contents of .agents/references).

## Route Context

Follow these constraints and guidelines for every task that involves modifying the routing system:

### Constraints
- NEVER modify AGENTS.md or contents of .agents/ without explicit user approval.
- ALWAYS use the provided templates when creating new routes or skills.
- ALWAYS update other files in the routing system that reference the target route when adding, removing, or modifying it.
- ALWAYS present a plan before implementing any changes to the routing system.

### Guidelines
- Keep routing table entries concise. Use clear keywords that any AI model can match unambiguously.
- Route names should be broad categories (areas of expertise), not narrow task descriptions.
- References can be shared across routes. Place shared resources in the root `.agents/references/` directory.
- When in doubt about scope, make the route broader rather than narrower. It's easier to split a route later than to merge two.

## Task Routing

Look for matches between the prompt and the keywords in this table.  
-If you find a match, stop and ask for confirmation.
-If you don't find a match, stop and ask for clarification.

| Task | Keywords | References | Skills |
|---|---|---|---|
| Create reference | create reference, new reference | .agents/references/create-reference.md | — |
| Create route | create route, new route | .agents/references/create-route.md | — |
| Update route | update route, modify route, change route, edit route | .agents/references/update-route.md | — |
| Delete route | delete route, remove route | .agents/references/delete-route.md | — |


## Proceed to Layer 3

Once the user has confirmed the correct interpretation of the task: 
-read the appropriate .md file(s) in .agents/references/ 
-load the appropriate skills from ~/.agents/skills