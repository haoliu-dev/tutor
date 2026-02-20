# Math Tutor Skills Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create three OpenCode skills for math tutoring: tutor_create_topic, tutor_evaluate, tutor_practice

**Architecture:** Three separate skill directories with SKILL.md files, using Markdown-based topic storage and LLM-generated adaptive questions

**Tech Stack:** OpenCode skills format (SKILL.md), Markdown files for data

---

## Task 1: Create tutor_create_topic Skill

**Files:**
- Create: `skills/tutor_create_topic/SKILL.md`

**Step 1: Write the SKILL.md file**

```markdown
# Skill: tutor_create_topic

## Overview

Create a math learning topic with defined knowledge points and mastery criteria.

## When to Use

User wants to create a new math topic for learning/evaluation.

## Workflow

1. Ask user for topic name and optional description
2. Search/research the topic to understand its scope
3. Ask student level (single-select):
   - K-6 (Elementary)
   - 7-8 (Middle School)
   - 9-10 (High School Early)
   - 11-12 (High School Late)
   - College
4. Present common sections/scopes for this topic (multi-select) with option for free input
5. If more than 15 knowledge points would be needed, suggest narrowing the scope with specific subtopics
6. Create `topics/{topic}/scope.md` with 5-15 knowledge points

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
```

**Step 2: Test by reviewing SKILL.md structure**

Verify: Valid OpenCode skill format with When to Use, Workflow, Output sections

**Step 3: Commit**

```bash
git add skills/tutor_create_topic/SKILL.md
git commit -m "feat: add tutor_create_topic skill"
```

---

## Task 2: Create tutor_evaluate Skill

**Files:**
- Create: `skills/tutor_evaluate/SKILL.md`

**Step 1: Write the SKILL.md file**

```markdown
# Skill: tutor_evaluate

## Overview

Evaluate student mastery level on each knowledge point in a topic using adaptive questioning.

## When to Use

User wants to assess their current understanding of a math topic.

## Workflow

1. If topic not specified, ask user to select from available topics in `topics/` directory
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

| Knowledge Point | Level | Questions | Correct % |
|----------------|-------|-----------|-----------|
| Identifying Quadratic Equations | B | 4 | 75% |
| Solving by Factoring | C | 5 | 60% |
| Quadratic Formula | A | 3 | 100% |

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
```

**Step 2: Test by reviewing SKILL.md structure**

Verify: Valid OpenCode skill format with When to Use, Workflow, Output sections

**Step 3: Commit**

```bash
git add skills/tutor_evaluate/SKILL.md
git commit -m "feat: add tutor_evaluate skill"
```

---

## Task 3: Create tutor_practice Skill

**Files:**
- Create: `skills/tutor_practice/SKILL.md`

**Step 1: Write the SKILL.md file**

```markdown
# Skill: tutor_practice

## Overview

Practice mode - adaptively generate questions to improve mastery, focusing on weaker knowledge points.

## When to Use

User wants to practice and improve their understanding of a math topic.

## Workflow

1. If topic not specified, ask user to select from available topics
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
```

**Step 2: Test by reviewing SKILL.md structure**

Verify: Valid OpenCode skill format with When to Use, Workflow, Output sections

**Step 3: Commit**

```bash
git add skills/tutor_practice/SKILL.md
git commit -m "feat: add tutor_practice skill"
```

---

## Task 4: Create topics Directory and Test Topic

**Files:**
- Create: `topics/linear-equations/scope.md`
- Create: `topics/linear-equations/evaluation.md`

**Step 1: Create test topic**

```bash
mkdir -p topics/linear-equations
```

**Step 2: Write sample scope.md**

```markdown
# Topic: Linear Equations
# Student Level: 9-10

## Knowledge Points

### 1. Slope-Intercept Form
**Description:** Understanding y = mx + b and identifying slope and y-intercept
**A (90%+):** Can write, graph, and convert between all forms
**B (70-89%):** Can identify slope and intercept from equation
**C (50-69%):** Can recognize slope-intercept form
**D (<50%):** Cannot identify components of y = mx + b

### 2. Point-Slope Form
**Description:** Using y - y₁ = m(x - x₁) with given point and slope
**A (90%+):** Can derive and use point-slope fluently
**B (70-89%):** Can apply formula with given values
**C (50-69%):** Understands the concept
**D (<50%):** Cannot use point-slope form

### 3. Solving Systems by Substitution
**Description:** Solving two equations by replacing one variable
**A (90%+):** Can solve complex systems efficiently
**B (70-89%):** Can solve basic systems
**C (50-69%):** Understands the method
**D (<50%):** Cannot apply substitution method
```

**Step 3: Write sample evaluation.md**

```markdown
# Evaluation: Linear Equations
# Date: 2026-02-19

## Knowledge Point Mastery

| Knowledge Point | Level | Questions | Correct % |
|----------------|-------|-----------|-----------|
| Slope-Intercept Form | B | 4 | 75% |
| Point-Slope Form | C | 5 | 60% |
| Solving Systems by Substitution | D | 5 | 40% |

## Summary
- A: 0 points
- B: 1 points
- C: 1 points
- D: 1 points
```

**Step 4: Commit**

```bash
git add topics/
git commit -m "feat: add sample linear-equations topic"
```

---

## Task 5: Verify Skills Work

**Step 1: Review all SKILL.md files**

Verify each has:
- Overview section
- When to Use section
- Workflow/Process section
- Output section
- Constraints section

**Step 2: Commit final**

```bash
git commit -m "feat: complete math tutor skillset v1"
```
