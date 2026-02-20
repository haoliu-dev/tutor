# Math Tutor Skills Design

**Date:** 2026-02-19

## Overview

Create a set of OpenCode skills for a math tutoring system. The skills enable users to create math learning topics, evaluate student mastery levels, and practice to improve.

## Requirements Summary

- Three separate skills: `tutor_create_topic`, `tutor_evaluate`, `tutor_practice`
- Project-specific skills in the math-tutor repo
- Markdown-based data storage
- Binary search adaptive question selection
- Percentage-based A/B/C/D mastery levels

## Architecture

### Directory Structure

```
math-tutor/
├── skills/
│   ├── tutor_create_topic/
│   │   └── SKILL.md
│   ├── tutor_evaluate/
│   │   └── SKILL.md
│   └── tutor_practice/
│       └── SKILL.md
└── topics/
    └── {topic}/
        ├── scope.md      # 5-15 knowledge points with A/B/C/D criteria
        └── evaluation.md # Student mastery levels per knowledge point
```

## Skill Details

### tutor_create_topic

**Input:** Topic name (e.g., "Quadratic Equations")

**Flow:**
1. Search/research the topic to understand scope
2. Ask student level (single-select: K-6, 7-8, 9-10, 11-12, College)
3. Ask scope/sections (multi-select with free input option)
4. If topic is too broad for 15 knowledge points, suggest narrowing with specific subtopic options
5. Generate `topics/{topic}/scope.md` with 5-15 knowledge points
6. Each knowledge point includes: name, description, A/B/C/D evaluation criteria

**Output:** Created `scope.md` file

### tutor_evaluate

**Input:** Topic name (or prompt user to select from `topics/`)

**Flow:**
1. Read `scope.md` to get knowledge points
2. Binary search adaptive: start medium difficulty, adjust based on correctness
3. Generate 10-20 LLM questions, single-select
4. After each answer, adapt difficulty for next question per knowledge point
5. End when all knowledge points evaluated or max questions reached

**Output:** `evaluation.md` with mastery level (A/B/C/D) per knowledge point

### tutor_practice

**Input:** Topic name (or prompt to select)

**Flow:**
1. Read `evaluation.md` to get current mastery levels
2. Focus on weaker knowledge points (C/D first, then B)
3. Adaptive LLM-generated questions, single-select
4. On "done/end/finish", update `evaluation.md` with new levels

**Output:** Updated `evaluation.md`, practice summary

## Data Formats

### scope.md

```markdown
# Topic: {topic}
# Student Level: {K-6|7-8|9-10|11-12|College}

## Knowledge Points

### 1. {Knowledge Point Name}
**Description:** {Brief description}
**A (90%+):** {Criteria for A level}
**B (70-89%):** {Criteria for B level}
**C (50-69%):** {Criteria for C level}
**D (<50%):** {Criteria for D level}

### 2. {Next Knowledge Point}
...
```

### evaluation.md

```markdown
# Evaluation: {topic}
# Date: {YYYY-MM-DD}

## Knowledge Point Mastery

| Knowledge Point | Level | Questions Answered | Correct % |
|-----------------|-------|-------------------|-----------|
| {KP Name}       | B     | 5                 | 80%       |
| {KP Name}       | A     | 3                 | 100%      |
...

## Summary
- A: X points
- B: Y points
- C: Z points
- D: W points
```

## Adaptive Algorithm

Binary search style:
- Start with medium difficulty questions
- If correct: try harder question next
- If incorrect: try easier question next
- Continue until mastery level determined (or max questions)

## Mastery Level Criteria

Percentage-based:
- A: 90%+
- B: 70-89%
- C: 50-69%
- D: <50%

## Testing Strategy

- Unit test each skill by invoking with controlled inputs
- Test `tutor_create_topic` with known topics (e.g., "Linear Equations")
- Test `tutor_evaluate` with pre-defined scope.md
- Test `tutor_practice` with pre-defined evaluation.md and simulate "done" signal
- Verify output files are created correctly
