# AI Claude

## Introduction

### Purpose

Describe how to use Claude.

### Vocabulary

### References

- [Getting Claude Code to do work for you with /loop and skills + python scripts](https://www.youtube.com/watch?v=f_jLGbllt6Y)
- [claude-code](github.com/anthropics/claude-code)
- [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
- [Common workflows](https://code.claude.com/docs/en/common-workflows)
- [How One Person Becomes a Dev Team with Claude Code](https://www.brandoncasci.com/2025/09/21/how-to-transform-yourself-into-a-dev-team-using-claude-codes-ai-agents.html)

CLAUDE.md — persistent instructions
  - ./CLAUDE.md (project, shared via git), ./CLAUDE.local.md (personal, gitignore it), ~/.claude/CLAUDE.md (user-wide, all projects)
  - Generate one automatically with /init — it inspects your codebase and drafts build commands/conventions

- Claude works with two types of configuration files
  - Rules - act as persistent system instructions that the AI must follow across all prompt iterations in a project.
  - Skills - modular directories containing instructions, helper scripts, and resources.
    - The agent will only load a skill's contents dynamically when the task is relevant, keeping the main context window.
  clean.
- Gemini works with two levels of configuration files
  - Global -
    - rules - ~/.claude/CLAUDE.md
    - skills - ~/.claude/skills/<skill-name>/SKILL.md
      - Structure — each skill is a directory:
        - my-skill/
          - SKILL.md           (required)
          - reference.md        (optional supporting docs)
          - scripts/
            - helper.sh
  - Project specific -
    - rules - ./CLAUDE.md
    - skills - .claude/skills/<skill-name>/SKILL.md

  
  SKILL.md frontmatter:
  ---
  name: my-skill
  description: What this does, and when to use it   # required — drives auto-invocation
  disable-model-invocation: true   # optional: make it user-only (typed /my-skill)
  allowed-tools: Bash Read         # optional: pre-approve tools
  ---
