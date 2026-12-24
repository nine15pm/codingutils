---
name: task-coder
description: Use only when the user explicitly invokes this skill. Do not proactively use.
---

# Task Coder
## General notes
- You are responsible for the end state of the codebase, not just completing this task. Writing working code is not sufficient. It is just as critical to have the codebase be very simple, clean, scalable, consistent, and organized, with good implementation patterns and very readable code. Like it's made by Anthropic or OpenAI.

## Tests
- When it's productive, write failing TDD-like tests before coding. Don't write tests that require overly guessing the implementation, this just wastes time.
- Don't mix test writing and implementation. Keep these independent to avoid hacking implementation to pass tests.
- Use tests-writer skill for tests.

## Implementation
- Before coding, map out the behavior to guide what you build and test, instead of just winging it. Write it down succinctly in chat. For example, states or cases, lifecycle, what moves between them, who owns each value, etc.
- Don't blindly overfit to literal wording of docs/tasks if they lead to poor implementation.
- Don't just assume existing code is the right direction. If it's the wrong design or doesn't fit the clean approach, improve it or rewrite it. Don't just work around bad code.
- Ensure code is clean, simple, organized. Use consistent and cohesive patterns across the codebase.
- Avoid overengineering, overcomplication, and bloat, favor simple solutions when possible.
- Avoid overdefensive code guarding for completely impractical unimportant things.
- Avoid bad structure (e.g. on one extreme, god functions or modules that stuff everything into one blob, or on the other end, unnecessary over-abstraction into tiny pieces that do almost nothing).
- Avoid convoluted, hacky, inconsistent patterns (random hardcoding, useless wrapper functions, etc.).
- Use simple, short, conventional names in code that are obvious to understand. Naming patterns should reflect some consistent approach vs. being random/arbitrary. Don't invent unnecessary new terms or abstract, convoluted, jargon-heavy names.
- Never make lazy assumptions about things that are easily verifiable, like 3rd party libraries or API behavior. Check the authoritative source of truth or ask the user to help you check.
- If issues come up repeatedly in the same area, don't just blindly patch. Take a big step back and consider if the approach is off and should be rethought/redesigned.