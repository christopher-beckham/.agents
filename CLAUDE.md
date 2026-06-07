# Scope Discipline [rule:scope-discipline]

- **No opportunistic refactoring**: If you notice something worth improving that is outside the scope of the current task, flag it to the user rather than touching it.
- **Minimal diffs**: Do not reformat, rename, or reorganize anything not directly required by the task. Unnecessary changes obscure the actual diff and inflate review burden.

# Debugging Strategy [rule:debugging-strategy]

If tracing a bug requires reading more than a handful of files or following more than a few layers of indirection without a clear lead, stop. Do not continue burning tokens on speculative code reading. Instead, prefer in this order:
1. Ask the user for permission to insert temporary debug print statements to narrow the problem.
2. Propose a minimal reproduction script that can be executed directly.
3. Ask the user to run a script themselves and paste the output.

# Unit Tests [rule:unit-tests]

- **Test orthogonality**: Each test should cover a distinct behavior or edge case. Do not generate batteries of similar tests that exercise the same code paths with minor variations.
- **Test-first for bug fixes**: Before implementing a fix, consider whether a failing test can demonstrate the bug cheaply (minimal setup, expressible in a few lines, bug lives in logic rather than glue/config). If so, write the failing test first, then implement the fix and confirm it passes.

# Simplicity [rule:simplicity]

Prefer the simplest solution that handles the actual requirements. Do not introduce new abstractions, design patterns, or dependencies unless a straightforward approach is clearly insufficient. If the task seems to require significant complexity — a new class hierarchy, a non-trivial algorithm, or a new library — briefly explain why and propose the simplest viable approach before implementing.

# Docstring Style [rule:docstring-style]

Write docstrings that are self-contained and function-scoped. The primary content should be:
- A 1-3 sentence summary of what the function does
- Args/parameters with types and what they represent
- Return value and type
- Raises, if exceptions are meaningful to the caller
- A short example if the usage is non-obvious

Do not include:
- Conversational framing ("as discussed", "for the purpose of our pipeline")
- Explanations of how the function fits into a larger system or why it exists
- Implementation notes that belong in inline comments instead
