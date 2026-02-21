---
name: tutor_practice
description: Practice mode - adaptively generate questions to improve mastery, focusing on weaker knowledge points.
---

# Skill: tutor_practice

## Overview

Practice mode - adaptively generate questions to improve mastery, focusing on weaker knowledge points.

## When to Use

User wants to practice and improve their understanding of a math topic.

## Path Convention

All file paths (e.g., `topics/{topic}/evaluation.md`) are relative to the project root directory. When using glob or read tools, use absolute paths or ensure the working directory is set correctly.

## Workflow

1. If topic not specified, list available topics using `ls topics/` to see existing topics
2. Read `topics/{topic}/evaluation.md` to get current mastery levels
3. Read `topics/{topic}/scope.md` for knowledge point details
4. Prioritize practice by current level: D first, then C, then B
5. Generate LLM questions as single-select with 4 options
6. After each answer, adapt difficulty (same binary search logic)
7. Listen for "done", "end", "finish" or similar to conclude practice
8. Update `topics/{topic}/evaluation.md` with new mastery levels
9. Provide summary of changes

## Question Priority

```
Priority order:
1. D-level knowledge points (weakest)
2. C-level knowledge points
3. B-level knowledge points
4. A-level knowledge points (maintain)
```

## Adaptive Algorithm

Same as tutor_evaluate:

- Start medium difficulty
- Correct → harder
- Incorrect → easier

## Output

Update file: `topics/{topic}/evaluation.md`

Provide summary:

- Which knowledge points improved
- Which remained static
- Final mastery breakdown

## Constraints

- Indefinite practice until user says "done"/"end"/"finish"
- Single-select questions only
- Focus on weaker points first
- Update evaluation.md on completion
- ALWAYS include the full problem statement text in the question prompt - do not just say "your answer" or "solve this"
- When presenting options with the question tool, use ONLY labels (A, B, C, D) and option answer text itself with no descriptions, explanations, or hint text - the options should be presented as plain answer choices
