---
name: skill-creator
description: Guide for creating custom skills in proyectIA-vibe-coding. Use when you need to create a new data, ETL, visual, or modeling skill to extend agent capabilities with specialized analytical knowledge.
license: MIT
---

# Skill Creator - proyectIA-vibe-coding Edition

This skill provides guidance for creating custom data-focused skills.

## Purpose

To create specialized skills that extend agent capabilities with domain-specific data knowledge and reusable data workflows.

## When to Use

- Creating new domain-specific data skills (e.g. databases, orquestrations, models).
- Building reusable preprocessing or validation tools.
- Extending agent functionality with new data practices.

## How to Create a Skill

### Step 1: Initialize
```bash
python scripts/init_skill.py my-data-skill --path ./my-data-skill
```

This creates:
```
my-data-skill/
├── SKILL.md           # Edit this with your skill
├── scripts/           # Add executable code (Python, SQL)
├── references/        # Add documentation (Schemas, APIs)
└── assets/           # Add resources
```

### Step 2: Edit SKILL.md

Follow this template:

```yaml
---
name: my-data-skill
description: What this skill does and when to use it (3-5 sentences)
license: MIT
---

# My Data Skill Title

## Purpose
Describe what the skill does in 1-2 paragraphs.

## When to Use
Explain when the agent should activate this skill.

## How to Use

### Step 1: First action
Instructions for step one.

### Step 2: Second action
Instructions for step two.

## Examples
- Example usage 1
- Example usage 2
```

### Step 3: Add Content

**For scripts/** (executable data processing or checks):
```bash
scripts/
├── helper.py          # Data transformations
├── query.sql          # DB operations
└── validator.py       # Quality guards
```

**For references/** (documentation):
```bash
references/
├── api_docs.md        # API specifications
├── schemas.md         # Table schemas
└── best_practices.md  # Data guidelines
```

### Step 4: Validate
```bash
python scripts/quick_validate.py ./my-data-skill
```

Check:
- ✅ SKILL.md has valid YAML frontmatter
- ✅ Required fields: name, description
- ✅ Correct file structure
- ✅ Naming conventions followed

## Best Practices

### ✅ DO
- **Write data validations**: Verify shape, columns, and nulls.
- **Keep SKILL.md <5k words**: Move large docs to references/
- **Name scripts descriptively**: `clean_dates.py`, not `util.py`
- **Include --help in scripts**: For user guidance
- **Document everything**: Clear examples and schemas

### ❌ DON'T
- Use vague names: "tool", "helper", "util"
- Write in second person: "You should do X"
- Include thousands of lines of code in SKILL.md
- Forget error handling or logging in scripts

## Naming Conventions

```
Skills:      kebab-case (data-feature-extraction)
Scripts:     snake_case.py (clean_dates.py)
References:  descriptive.md (schema_definition.md)
Files:       kebab-case or snake_case
```
