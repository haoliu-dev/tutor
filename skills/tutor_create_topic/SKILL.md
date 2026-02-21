---
name: tutor_create_topic
description: Create a math learning topic with defined knowledge points and mastery criteria.
---

# Skill: tutor_create_topic

## Overview

Create a math learning topic with defined knowledge points and mastery criteria.

## When to Use

User wants to create a new math topic for learning/evaluation.

## Path Convention

All file paths (e.g., `topics/{topic}/scope.md`) are relative to the project root directory. When using glob or read tools, use absolute paths or ensure the working directory is set correctly.

## Workflow

1. Ask user for topic name and optional description
2. Search/research the topic to understand its scope
3. Check if topic already exists by running `ls topics/`
4. Ask student level (single-select):
   - K-6 (Elementary)
   - 7-8 (Middle School)
   - 9-10 (High School Early)
   - 11-12 (High School Late)
   - College
5. Present common sections/scopes for this topic (multi-select) with option for free input
6. If more than 15 knowledge points would be needed, suggest narrowing the scope with specific subtopics
7. Create `topics/{topic}/scope.md` with 5-15 knowledge points

## Knowledge Point Format

Each knowledge point must include:

- Name (brief, clear)
- Description (2-3 sentences)
- A criteria (90%+ correctness)
- B criteria (70-89% correctness)
- C criteria (50-69% correctness)
- D criteria (<50% correctness)

## Output

Create file: `topics/{topic}/scope.md`

Example:

```markdown
# Topic: Quadratic Equations

# Student Level: 9-10

## Knowledge Points

### 1. Identifying Quadratic Equations

**Description:** Recognizing equations in the form ax² + bx + c = 0
**A (90%+):** Can identify all forms including those requiring rearrangement
**B (70-89%):** Can identify standard form quadratic equations
**C (50-69%):** Can identify when shown standard form
**D (<50%):** Cannot reliably identify quadratic equations
```

## Constraints

- Always present questions with single/multi-select options AND free input option
- If topic is too broad, suggest narrowing with specific suggestions
- Knowledge points should comprehensively cover the scope but stay within 5-15
