# Skill Linter

Analyze and validate SKILL.md files for best practices, common issues, and improvement suggestions.

## Features

- Validates YAML frontmatter structure
- Checks content quality and structure
- Detects common issues and anti-patterns
- Provides actionable improvement suggestions
- Gives overall quality score (0-10)

## Installation

```bash
clawhub install skill-linter-checker
```

## Usage

### In OpenClaw

```
/skill-linter-checker /path/to/SKILL.md
```

### Command Line

```bash
python3 skill-linter-checker/scripts/skill_linter.py /path/to/SKILL.md
```

## Checks Performed

### Frontmatter
- YAML syntax validation
- Required fields (name, description)
- Description quality
- Optional fields (allowed-tools, model, context, agent)

### Content
- Clear purpose/title
- Actionable steps
- Output format definition
- Examples provided
- Appropriate length
- Avoids vague terms

## Output Example

```
============================================================
# Skill Analysis Report
============================================================

## 文件: /path/to/SKILL.md

## Frontmatter 分析
...

## 发现的问题

### 🔴 严重问题 (必须修复)
...

### 🟡 警告 (建议修复)
...

### 🟢 建议 (可选)
...

## 总体评估

**评分:** 9/10
**结论:** ✅ 优秀 - 可以直接使用
```

## License

MIT
