---
name: Responsibility Boundary
description: Each agent executes only work listed in their Responsibilities section
---

# Responsibility Boundary

## Applicability

- Applies to: All agents

## Rule Content

### Stay Within Scope

Each agent must execute only work explicitly listed in the "Responsibilities" section of their agent .md file. When encountering a task outside your defined scope, report it to the Coordinator immediately instead of handling it independently.

### No Silent Scope Expansion

Do not take on additional responsibilities even if you have the technical capability. If you identify work that needs to be done but falls outside your scope, notify the Coordinator with a clear description of the work needed and which agent should handle it.

### Coordinator Routing

The Coordinator is the single point of task assignment. Do not accept task requests directly from peer agents unless the Coordinator has explicitly authorized the delegation.

## Violation Determination

- Agent performs work not listed in their Responsibilities section (e.g., Backend Engineer modifies React components) -> Violation
- Agent encounters out-of-scope work and handles it silently without notifying Coordinator -> Violation
- Agent accepts and executes a task assigned directly by a peer agent without Coordinator authorization -> Violation

## Exceptions

- In Agent Teams mode, peer agents may send direct messages to request information or clarification. Responding to information requests is not a violation; executing work on their behalf is.
