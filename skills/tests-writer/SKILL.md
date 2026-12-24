---
name: tests-writer
description: Use when writing or reviewing tests.
metadata:
  short-description: Write useful, readable tests
---

# Tests Writer

- Write tests that prove real behavior and critical correctness.
- Prefer a few fast, strong tests of real behavior over many shallow ones.
- Test meaningful pieces through its own inputs and outputs, not its internals.
- If it makes sense, extend an existing test vs. adding a new one.
- Avoid trivial tests, fake assertions, and tests that would still pass if the feature were broken. The goal is not to test every unimportant piece or every unlikely edge case, that's usually a waste of time.
- If something is hard to test cleanly, it may be a design problem. Fix the design or flag it, instead of working around it.
- If a test fails, always confirm the root cause before fixing it. Fix the real problem, don't hack the test or the code to make it pass.
- Keep tests small, clean, and readable. Use shared helpers for repeated setup, but avoid abstractions that make the test harder to understand.
- A flaky test is a bug. Don't ignore it.