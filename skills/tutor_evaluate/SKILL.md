---
name: tutor_evaluate
description: Evaluate student mastery level on each knowledge point in a topic using adaptive questioning.
---

# Skill: tutor_evaluate

## Overview

Evaluate student mastery level on each knowledge point in a topic using adaptive questioning.

## When to Use

User wants to assess their current understanding of a math topic.

## Path Convention

All file paths (e.g., `topics/{topic}/scope.md`) are relative to the project root directory. When using glob or read tools, use absolute paths or ensure the working directory is set correctly.

## Workflow

1. If topic not specified, list available topics using `ls topics/` to see existing topics
2. Read `topics/{topic}/scope.md` to get knowledge points
3. For each knowledge point:
   - Start with medium difficulty question
   - Use binary search adaptive algorithm:
     - If correct → try harder question next
     - If incorrect → try easier question next
   - Continue until mastery level determined or 5 questions per point
4. Generate LLM questions as single-select with 4 options
5. After all points evaluated (or 10-20 total questions), create evaluation results

## Binary Search Algorithm

```
difficulty = medium (start)
for each knowledge point:
    questions_answered = 0
    while not evaluated and questions_answered < 5:
        question = generate_question(kp, difficulty)
        present_single_select(question)
        if correct:
            if difficulty == hard:
                level = A
                break
            difficulty = difficulty + 1
        else:
            if difficulty == easy:
                level = D
                break
            difficulty = difficulty - 1
        questions_answered++
```

## Output

Create file: `topics/{topic}/evaluation.md`

Example:

```markdown
# Evaluation: Quadratic Equations

# Date: 2026-02-19

## Knowledge Point Mastery

| Knowledge Point                 | Level | Questions | Correct % |
| ------------------------------- | ----- | --------- | --------- |
| Identifying Quadratic Equations | B     | 4         | 75%       |
| Solving by Factoring            | C     | 5         | 60%       |
| Quadratic Formula               | A     | 3         | 100%      |

## Summary

- A: 1 points
- B: 1 points
- C: 1 points
- D: 0 points
```

## Constraints

- Questions must be single-select only
- Maximum 20 questions total
- Adaptive after each answer
- Must evaluate ALL knowledge points if possible
- ALWAYS include the full problem statement text in the question prompt - do not just say "your answer" or "solve this"
- When presenting options with the question tool, use ONLY labels (A, B, C, D) and option answer text itself with no descriptions, explanations, or hint text - the options should be presented as plain answer choices
