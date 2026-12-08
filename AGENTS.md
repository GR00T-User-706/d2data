# AGENTS.md

## Atomic Commit Discipline

Create atomic, fine-grained commits. Every commit MUST contain the smallest logically independent, coherent, and defensible unit of change. Determine commit boundaries by logical changes, NOT file count, line count, directory, or development session. Multiple independent changes in one file MUST be separate commits; one logical change spanning multiple files MAY share a commit. Implement, validate, and commit each independent change before proceeding to the next. Use selective staging, including individual hunks when necessary. Never bundle unrelated changes or accumulate massive diffs into convenience commits. Preserve valid intermediate states wherever practical. Optimize for rollback precision, regression isolation, traceability, and effective `git bisect`, NOT minimizing commit count. When changes cannot reasonably be separated, explain why. When in doubt, separate independent changes.
