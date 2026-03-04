# Official Guidance on Agent Prompt Framing

## Overview

What do the major AI companies officially recommend for writing agent prompts? This document surveys the official documentation and engineering blogs from Anthropic, OpenAI, Google, and Microsoft/GitHub.

**Key finding**: All four companies use a hybrid approach where a brief persona/role statement opens the prompt (1-2 sentences), followed by substantial task-oriented instructions. No company recommends elaborate persona backstories as a performance technique.

---

## Anthropic

### Prompt Engineering Best Practices
**URL**: https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices

Anthropic has a dedicated "Give Claude a role" section recommending a brief role statement in the system prompt. Their guidance emphasizes that this focuses behavior and tone, but the role statement should be minimal.

**Example from docs**: `"You are a helpful coding assistant specializing in Python."`

### Effective Context Engineering for AI Agents
**URL**: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents

For agentic systems, Anthropic shifts toward "context engineering" rather than persona prompting. Key recommendations:
- Find the "right altitude" for system prompts: specific enough to guide, flexible enough for heuristics
- Start with a minimal prompt, add instructions based on observed failure modes
- Use diverse, canonical examples over exhaustive rules
- Warns against both extremes: overly rigid instructions and guidance that assumes shared context

### Agent Skills
**URL**: https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills

Anthropic frames their agentic approach as "execution design" rather than "prompt engineering," signaling a deliberate shift toward structured, modular instruction sets loaded dynamically based on task context.

**Verdict**: Brief role statement recommended as a behavioral anchor. Bulk of guidance focuses on task instructions, tool usage, and iterative refinement.

---

## OpenAI

### GPT-4.1 Prompting Guide
**URL**: https://developers.openai.com/cookbook/examples/gpt4-1_prompting_guide

The most explicit guidance on agent framing from any vendor. Identifies **three required system prompt components** for agents:
1. **Persistence** -- tell the model to keep going until the task is resolved
2. **Tool-calling grounding** -- tell it not to guess or make up answers
3. **Planning** -- ask it to plan before each function call

These three instructions increased SWE-bench scores by ~20%.

Recommended prompt structure: `# Role and Objective` (brief), then `# Instructions`, `# Reasoning Steps`, `# Output Format`, `# Examples`, `# Context`.

**Example from docs**: `"You are an agent -- continue until fully resolved"`

### Prompt Engineering Guide
**URL**: https://platform.openai.com/docs/guides/prompt-engineering

General-purpose guide that recommends role assignment as one of many techniques. The emphasis is on clear, specific instructions rather than persona elaboration.

### Reasoning Best Practices (o-series)
**URL**: https://platform.openai.com/docs/guides/reasoning-best-practices

For reasoning models, OpenAI recommends keeping prompts "simple and direct" and avoiding chain-of-thought prompting (since reasoning happens internally).

**Verdict**: Persona is a brief framing device (the `# Role and Objective` section). The actual performance gains come from explicit task instructions (persistence, tool grounding, planning).

---

## Google

### Prompt Design Strategies
**URL**: https://ai.google.dev/gemini-api/docs/prompting-strategies

Recommends placing role definitions in system instructions or at the beginning of the prompt. Uses XML-tagged role sections:
```
<role>You are Gemini 3, a specialized assistant for [Domain].
You are precise, analytical, and persistent.</role>
```

### ADK Agent Documentation
**URL**: https://google.github.io/adk-docs/agents/llm-agents/

The `instruction` parameter is described as "arguably the most critical" parameter. ADK documentation says instructions should cover:
1. Core task/goal
2. Personality/persona
3. Behavioral constraints
4. When/how to use tools
5. Desired output format

**Example from docs**: `"You are an agent that provides the capital city of a country."`

### Multi-Agent Guidance
Google's ADK documentation emphasizes specialization: a single agent with too many responsibilities "becomes a Jack of all trades, master of none." Break complex tasks into specialized sub-agents with focused instructions.

**Verdict**: Google treats persona as one of several required instruction components (alongside task, constraints, tools, output format). The instruction structure is what matters, not persona depth.

---

## Microsoft / GitHub

### Custom Agents Configuration
**URL**: https://docs.github.com/en/copilot/reference/custom-agents-configuration

GitHub Copilot custom agents use `.agent.md` files with YAML frontmatter and Markdown body. The `description` field should be "concise (50-150 characters) and actionable."

**Example from docs**: `"You are a technical planning specialist focused on creating comprehensive implementation plans."`

### Copilot Agent Mode
**URL**: https://learn.microsoft.com/en-us/visualstudio/ide/copilot-agent-mode

Agents are described as "specialists" with "clear expertise, standards, and output formats." Multi-agent handoff workflows (Plan, Implement, Review) use focused task scoping per agent.

**Verdict**: GitHub's `.agent.md` format naturally leads with a "You are a [specialist]" opening, but each agent file is inherently task-scoped. The persona and task are tightly coupled.

---

## Academic Research

### Role-Prompting Effectiveness
**URL**: https://www.prompthub.us/blog/role-prompting-does-adding-personas-to-your-prompts-really-make-a-difference

Survey of research findings on persona prompting:
- Persona prompting helps with **tone/style control** and open-ended tasks
- Does **not reliably boost accuracy** for reasoning or factual tasks on modern models
- The effect was stronger on older models (GPT-3 era) and has diminished as models improved

### The Prompt Report
**URL**: https://learnprompting.org/docs/intermediate/revisiting_roles

Co-authored by researchers from OpenAI, Microsoft, Google, Princeton, and Stanford. Mixed findings on role prompting effectiveness, with consensus that it's more useful for style than accuracy.

---

## Summary

| Company | Opens with Persona? | Primary Emphasis | Performance Driver |
|---------|---------------------|------------------|-------------------|
| **Anthropic** | Yes, brief (1-2 sentences) | Context engineering, iterative refinement | Task instructions + examples |
| **OpenAI** | Yes ("You are an agent") | Persistence, tool grounding, planning | 3 agentic instructions (+20% SWE-bench) |
| **Google** | Yes (XML-tagged role) | Structured instruction sections | Task + constraints + tool guidance |
| **Microsoft/GitHub** | Yes (specialist persona) | Specialist scoping per agent file | Focused task scope + output format |

### Consensus

No major AI company recommends elaborate persona backstories ("You are a senior developer with 15 years of experience who graduated from MIT and specializes in...") as a performance technique. All four recommend:

1. A **brief role statement** (1-2 sentences) to anchor behavior and tone
2. **Detailed task instructions** as the primary performance driver
3. **Tool usage guidance** for agentic systems
4. **Output format specifications** for structured results
5. **Behavioral constraints** for safety and scope

The "You are a senior [job title] with X years experience" pattern is not where the leverage is. The leverage is in the task-oriented instructions that make up 90%+ of every production agent prompt.
