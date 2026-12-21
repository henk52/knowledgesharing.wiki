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

## Copy paste

Then your local terminal is GNOME Terminal on Ubuntu, and its copy keys are Ctrl+Shift+C and Ctrl+Shift+V. Those keys aren't the problem. Claude Code takes over  │                                                                                         
  the mouse, so a normal drag never selects any text, and Ctrl+Shift+C has nothing to copy. Hold Shift to get the mouse back: 


## Development team

- Business analyst -  interacting with users funneling requests and clarifying user requests
- Architect - Takes the output from ba and turns into requirements
- Planner - Plan what needs to be done in what order to be able to start from an MVP and add features to it.
- Developer - Implement the user stories so they still adhere to the requirements.
- Tester - take user stories and requirements and creates test to cover them and execute the tests
- Reviewer - reviews tests and code.

how to create a claude development team on laptop using the claude cli

https://code.claude.com/docs/en/agent-teams

Before you set up a team, check whether a lighter option does the job. Subagents work within a single session, and with cross-session messaging Claude can pass findings between the sessions you run yourself.

- https://code.claude.com/docs/en/sub-agents
- https://code.claude.com/docs/en/agent-view
- https://code.claude.com/docs/en/cross-session-messaging

### Subagent dev team


#### Business analyst

BA -  interacting with users funneling requests and clarifying user requests

Business analyst -  interacting with users funneling requests and clarifying user requests


#### Architect subagent

Please create a subagent: Architect that Takes the output from the business-analyst and turns into requirements

#### Planner subagent

Please create a subagent: Planner that Plan what needs to be done in what order to be able to start from an MVP and add features to it

#### Developer subagent

Please create a subagent: Developer that Implement the user stories so they still adhere to the requirements.

#### Tester subagent

Please create a subagent: Tester that take user stories and requirements and creates test to cover them and execute the tests

#### Reviewer subagent

Please create a subagent: Reviewer that reviews tests and code

#### Maybe Orchestrator

Please create a subagent: Orchestrator that runs the whole chain 

