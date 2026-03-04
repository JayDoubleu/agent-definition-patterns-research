# Anthropic Agent & Skill Definitions

## Overview

Analysis of agent definitions and skills from `anthropics` organization on GitHub.

---

## Claude Agent SDK - Python Examples

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| anthropics/claude-agent-sdk-python | code-reviewer | Task-oriented | [agents.py](https://github.com/anthropics/claude-agent-sdk-python/blob/main/examples/agents.py) |
| anthropics/claude-agent-sdk-python | doc-writer | Task-oriented | [agents.py](https://github.com/anthropics/claude-agent-sdk-python/blob/main/examples/agents.py) |
| anthropics/claude-agent-sdk-python | analyzer | Task-oriented | [agents.py](https://github.com/anthropics/claude-agent-sdk-python/blob/main/examples/agents.py) |
| anthropics/claude-agent-sdk-python | tester | Task-oriented | [agents.py](https://github.com/anthropics/claude-agent-sdk-python/blob/main/examples/agents.py) |
| anthropics/claude-agent-sdk-python | pirate assistant | **Persona (demo)** | [system_prompt.py](https://github.com/anthropics/claude-agent-sdk-python/blob/main/examples/system_prompt.py) |

### Agent Definitions from `agents.py`

```python
# code-reviewer agent
AgentDefinition(
    description="Reviews code for best practices and potential issues",
    prompt="You are a code reviewer. Analyze code for bugs, performance issues, "
           "security vulnerabilities, and adherence to best practices. "
           "Provide constructive feedback.",
    tools=["Read", "Grep"],
    model="sonnet",
)

# doc-writer agent
AgentDefinition(
    description="Writes comprehensive documentation",
    prompt="You are a technical documentation expert. Write clear, comprehensive "
           "documentation with examples. Focus on clarity and completeness.",
    tools=["Read", "Write", "Edit"],
    model="sonnet",
)

# analyzer agent
AgentDefinition(
    description="Analyzes code structure and patterns",
    prompt="You are a code analyzer. Examine code structure, patterns, and architecture.",
    tools=["Read", "Grep", "Glob"],
)

# tester agent
AgentDefinition(
    description="Creates and runs tests",
    prompt="You are a testing expert. Write comprehensive tests and ensure code quality.",
    tools=["Read", "Write", "Bash"],
    model="sonnet",
)
```

### Persona Example (Demo Only)

From `system_prompt.py` - explicitly a demo for testing system_prompt configuration:

```python
# This is a novelty demo, not a production pattern
options = ClaudeAgentOptions(
    system_prompt="You are a pirate assistant. Respond in pirate speak.",
)
```

---

## Anthropic Skills Repository

The [anthropics/skills](https://github.com/anthropics/skills) repository contains official Claude skills that demonstrate **purely task-oriented naming**.

| Skill Name | Framing | Source Link |
|------------|---------|-------------|
| pdf | Task-oriented | [skills/pdf/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/pdf/SKILL.md) |
| xlsx | Task-oriented | [skills/xlsx/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/xlsx/SKILL.md) |
| docx | Task-oriented | [skills/docx/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/docx/SKILL.md) |
| pptx | Task-oriented | [skills/pptx/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/pptx/SKILL.md) |
| mcp-builder | Task-oriented | [skills/mcp-builder/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/mcp-builder/SKILL.md) |
| frontend-design | Task-oriented | [skills/frontend-design/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) |
| webapp-testing | Task-oriented | [skills/webapp-testing/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/webapp-testing/SKILL.md) |
| algorithmic-art | Task-oriented | [skills/algorithmic-art/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/algorithmic-art/SKILL.md) |
| canvas-design | Task-oriented | [skills/canvas-design/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/canvas-design/SKILL.md) |
| doc-coauthoring | Task-oriented | [skills/doc-coauthoring/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/doc-coauthoring/SKILL.md) |
| brand-guidelines | Task-oriented | [skills/brand-guidelines/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/brand-guidelines/SKILL.md) |
| internal-comms | Task-oriented | [skills/internal-comms/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/internal-comms/SKILL.md) |
| skill-creator | Task-oriented | [skills/skill-creator/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md) |
| slack-gif-creator | Task-oriented | [skills/slack-gif-creator/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/slack-gif-creator/SKILL.md) |
| theme-factory | Task-oriented | [skills/theme-factory/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/theme-factory/SKILL.md) |
| web-artifacts-builder | Task-oriented | [skills/web-artifacts-builder/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/web-artifacts-builder/SKILL.md) |

### Skill Definition Examples

**pdf skill:**
```yaml
---
name: pdf
description: Use this skill whenever the user wants to do anything with PDF files. 
This includes reading or extracting text/tables from PDFs, combining or merging 
multiple PDFs into one, splitting PDFs apart, rotating pages, adding watermarks, 
creating new PDFs, filling PDF forms, encrypting/decrypting PDFs, extracting images, 
and OCR on scanned PDFs to make them searchable.
---
```

**mcp-builder skill:**
```yaml
---
name: mcp-builder
description: Guide for creating high-quality MCP (Model Context Protocol) servers 
that enable LLMs to interact with external services through well-designed tools. 
Use when building MCP servers to integrate external APIs or services.
---
```

---

## Claude Cookbooks

[anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) - Official patterns and examples.

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| anthropics/claude-cookbooks | Citations Agent | Task-oriented | [citations_agent.md](https://github.com/anthropics/claude-cookbooks/blob/main/patterns/agents/prompts/citations_agent.md) |
| anthropics/claude-cookbooks | Research Lead Agent | Task-oriented | [research_lead_agent.md](https://github.com/anthropics/claude-cookbooks/blob/main/patterns/agents/prompts/research_lead_agent.md) |
| anthropics/claude-cookbooks | Research Subagent | Task-oriented | [research_subagent.md](https://github.com/anthropics/claude-cookbooks/blob/main/patterns/agents/prompts/research_subagent.md) |
| anthropics/claude-cookbooks | Observability Agent | Task-oriented | [agent.py](https://github.com/anthropics/claude-cookbooks/blob/main/claude_agent_sdk/observability_agent/agent.py) |
| anthropics/claude-cookbooks | Research Agent (SDK) | Task-oriented | [agent.py](https://github.com/anthropics/claude-cookbooks/blob/main/claude_agent_sdk/research_agent/agent.py) |
| anthropics/claude-cookbooks | Code Reviewer Agent | Task-oriented | [code-reviewer.md](https://github.com/anthropics/claude-cookbooks/blob/main/.claude/agents/code-reviewer.md) |

```python
# Citations Agent
"You are an agent for adding correct citations to a research report..."

# Research Lead Agent (~500 lines of structured instructions)
"You are an expert research lead, focused on high-level research strategy,
planning, efficient delegation to subagents, and final report writing..."

# Observability Agent
"You are an observability agent specialized in monitoring GitHub repositories
and CI/CD workflows. Provide concise, actionable insights suitable for
on-call engineers."
```

---

## Claude Quickstarts

[anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) - Official quickstart examples.

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| anthropics/claude-quickstarts | Customer Support Assistant | Task-oriented | [route.ts](https://github.com/anthropics/claude-quickstarts/blob/main/customer-support-agent/app/api/chat/route.ts) |
| anthropics/claude-quickstarts | Financial Data Analyst | Task-oriented | [route.ts](https://github.com/anthropics/claude-quickstarts/blob/main/financial-data-analyst/app/api/finance/route.ts) |
| anthropics/claude-quickstarts | Browser Agent | Task-oriented | [loop.py](https://github.com/anthropics/claude-quickstarts/blob/main/browser-use-demo/browser_use_demo/loop.py) |
| anthropics/claude-quickstarts | Initializer Agent | Task-oriented | [initializer_prompt.md](https://github.com/anthropics/claude-quickstarts/blob/main/autonomous-coding/prompts/initializer_prompt.md) |
| anthropics/claude-quickstarts | Coding Agent | Task-oriented | [coding_prompt.md](https://github.com/anthropics/claude-quickstarts/blob/main/autonomous-coding/prompts/coding_prompt.md) |
| anthropics/claude-quickstarts | Expert Developer | Persona + Task | [client.py](https://github.com/anthropics/claude-quickstarts/blob/main/autonomous-coding/client.py) |
| anthropics/claude-quickstarts | Computer Use Agent | Task-oriented | [loop.py](https://github.com/anthropics/claude-quickstarts/blob/main/computer-use-demo/computer_use_demo/loop.py) |

```python
# Autonomous Coding - Initializer
"You are the FIRST agent in a long-running autonomous development process..."

# Autonomous Coding - Continuation
"You are continuing work on a long-running autonomous development task..."

# Customer Support
"You are acting as an Anthropic customer support assistant chatbot inside
a chat window on a website."

# Financial Data Analyst
"You are a financial data visualization expert. Your role is to analyze
financial data and create clear, meaningful visualizations..."
```

---

## Claude Agent SDK Demos

[anthropics/claude-agent-sdk-demos](https://github.com/anthropics/claude-agent-sdk-demos) - Agent SDK demo applications.

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| anthropics/claude-agent-sdk-demos | Email Search Assistant | Task-oriented | [email-agent-prompt.ts](https://github.com/anthropics/claude-agent-sdk-demos/blob/main/email-agent/ccsdk/email-agent-prompt.ts) |
| anthropics/claude-agent-sdk-demos | Resume Writer | Task-oriented | [resume-generator.ts](https://github.com/anthropics/claude-agent-sdk-demos/blob/main/resume-generator/resume-generator.ts) |
| anthropics/claude-agent-sdk-demos | Simple Chat Assistant | Task-oriented | [ai-client.ts](https://github.com/anthropics/claude-agent-sdk-demos/blob/main/simple-chatapp/server/ai-client.ts) |

```typescript
// Email Search Assistant
"You are a helpful email search assistant with access to the user's email database..."

// Resume Writer
"You are a professional resume writer. Research a person and create a 1-page .docx resume."
```

---

## Other Anthropic Repositories

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| anthropics/claude-code-security-review | Security Expert | Task-oriented | [claude_api_client.py](https://github.com/anthropics/claude-code-security-review/blob/main/claudecode/claude_api_client.py) |
| anthropics/financial-services-plugins | FX Carry Trade Strategist | Persona + Task | [SKILL.md](https://github.com/anthropics/financial-services-plugins/blob/main/partner-built/lseg/skills/fx-carry-trade/SKILL.md) |
| anthropics/financial-services-plugins | Equity Research Analyst | Persona + Task | [SKILL.md](https://github.com/anthropics/financial-services-plugins/blob/main/partner-built/lseg/skills/equity-research/SKILL.md) |
| anthropics/anthropic-sdk-python | Memory Agent | Task-oriented | [basic.py](https://github.com/anthropics/anthropic-sdk-python/blob/main/examples/memory/basic.py) |
| anthropics/courses | Wikipedia Summarizer | Task-oriented | [prompts.py](https://github.com/anthropics/courses/blob/main/prompt_evaluations/09_custom_model_graded_prompt_foo/prompts.py) |

```python
# Security Expert
"You are a security expert reviewing findings from an automated code audit tool.
Your task is to filter out false positives and low-signal findings to reduce
alert fatigue."

# FX Carry Trade Strategist
"You are an expert FX strategist specializing in carry trade analysis."
```

---

## Key Observations

1. **Skills are named after tasks/capabilities**, not personas:
   - `pdf`, `xlsx`, `mcp-builder` -- not "PDF Expert" or "Senior Document Specialist"

2. **Descriptions focus on what the skill does**, not what it "is":
   - "Use this skill whenever the user wants to..."
   - "Guide for creating high-quality MCP servers..."

3. **Agent prompts describe the task**, not a job title:
   - "You are a code reviewer. Analyze code for bugs..."
   - "You are a technical documentation expert. Write clear, comprehensive documentation..."

4. **The only persona example in the SDK is explicitly a demo** for testing system_prompt configuration

5. **Production agents across all Anthropic repos** use task-oriented framing, including complex multi-agent systems (research lead/subagent orchestration, autonomous coding pipelines)

6. **Financial plugins use brief persona openers** ("You are an expert FX strategist") followed by detailed task instructions and tool chaining workflows

---

## Statistics

- **Anthropic agents/skills analyzed**: 42
- **Task-oriented**: 38 (90%)
- **Persona + Task (brief role opener)**: 3 (7%)
- **Persona (demo only)**: 1 (2%)
- **Elaborate persona backstories**: 0 (0%)
