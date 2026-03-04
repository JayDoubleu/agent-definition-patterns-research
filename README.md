# Agent Definition Patterns Research

## Summary

Analysis of **200+ agent definitions** across Microsoft, GitHub, Anthropic, OpenAI, and Google organizations reveals a clear industry convergence: **all major AI labs use task-oriented framing** for their agents. The elaborate pattern of "You are a senior [job title] with X years of experience who graduated from [university]" is effectively absent from these codebases.

This research supports [microsoft/apm#156](https://github.com/microsoft/apm/issues/156) -- "Consider task-oriented framing for agent examples instead of persona/job-title patterns".

## Key Findings

| Organization | Repos Searched | Agents Found | Task-Oriented | Persona + Task | Elaborate Backstories |
|--------------|---------------|--------------|---------------|----------------|----------------------|
| Microsoft | 30+ | 54+ | 53 (98%) | 1 (novelty) | 0 |
| GitHub | 10+ | 23 | 22 (96%) | 1 (novelty) | 0 |
| Anthropic | 12 | 42 | 38 (90%) | 3 (brief role) | 0 |
| OpenAI | 10 | 48+ | 41 (85%) | 5 (brief role) | 0 |
| Google | 10+ | 38+ | 24 (63%) | 14 (brief role) | 0 |
| **TOTAL** | **72+** | **205+** | **178 (87%)** | **24 (12%)** | **0 (0%)** |

## What "Persona + Task" Means

Some agents open with a brief role statement like "You are a senior financial analyst" or "You are an expert FX strategist" before diving into detailed task instructions. These are categorized as "Persona + Task" because:

- The role statement is 1-2 sentences (a behavioral anchor, not a backstory)
- The remaining 90%+ of the prompt is task-oriented instructions
- No agent adds fictional credentials, years of experience, educational background, or personality backstories

This is fundamentally different from the pattern this research examines:
```
"You are a Senior Scrum Master with 15+ years of experience in Agile methodologies.
You graduated from MIT with a degree in Computer Science and have worked at top
Fortune 500 companies..."
```

**Zero agents across 200+ definitions use this elaborate backstory pattern.**

## Example Patterns from Each Organization

What the industry actually uses (representative samples from each org):

**Microsoft** -- [PowerToys FixIssue Agent](https://github.com/microsoft/PowerToys/blob/main/.github/agents/FixIssue.agent.md):
```
You are an **IMPLEMENTATION AGENT** specialized in executing implementation plans
to fix GitHub issues.
```

**GitHub** -- [docs Readability-Editor](https://github.com/github/docs/blob/main/.github/agents/readability-editor.md):
```
You are an expert editor for the GitHub Docs content team. Your job is to maximize
the readability of articles, using plain language principles.
```

**Anthropic** -- [Research Lead Agent](https://github.com/anthropics/claude-cookbooks/blob/main/patterns/agents/prompts/research_lead_agent.md):
```
You are an expert research lead, focused on high-level research strategy, planning,
efficient delegation to subagents, and final report writing...
```

**OpenAI** -- [Customer Service Triage Agent](https://github.com/openai/openai-agents-python/blob/main/examples/customer_service/main.py):
```
You are a helpful triaging agent. You can use your tools to delegate questions
to other appropriate agents.
```

**Google** -- [Gemini CLI Browser Agent](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/agents/browser/browserAgentDefinition.ts):
```
You are an expert browser automation agent (Orchestrator). Your goal is to
completely fulfill the user's request.
```

The pattern is consistent: brief role statement, then immediately into task instructions.

## Official Guidance

Every major AI company's official documentation recommends task-oriented instructions as the primary driver of agent performance:

| Company | Official Recommendation | Key Source |
|---------|------------------------|------------|
| **Anthropic** | Brief role anchor + context engineering; start minimal, add based on failure modes | [Prompt Engineering Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices) |
| **OpenAI** | Three agentic instructions (persistence, tool grounding, planning) increased SWE-bench by ~20% | [GPT-4.1 Prompting Guide](https://developers.openai.com/cookbook/examples/gpt4-1_prompting_guide) |
| **Google** | `instruction` is "arguably the most critical" parameter; cover task, constraints, tools, output format | [ADK Agents Docs](https://google.github.io/adk-docs/agents/llm-agents/) |
| **Microsoft/GitHub** | Agents are "specialists" with "clear expertise, standards, and output formats" | [Custom Agents Configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration) |

See [official-guides.md](./official-guides.md) for detailed analysis with quotes and URLs.

## Search Results

| Search Query | Results | Notes |
|--------------|---------|-------|
| `"You are a senior" path:.github/agents org:microsoft` | **0** | |
| `"You are a senior" path:.github/agents org:github` | **0** | |
| `"years of experience" path:.github/agents org:microsoft` | **0** | |
| `"senior developer" path:.github/agents org:microsoft` | **0** | |
| `"You are an expert" path:.github/agents org:microsoft` | **14** | Task-scoped usage (e.g., "expert editor", "expert in KQL"), not elaborate persona backstories |
| `"You are an expert" path:.github/agents org:github` | **1** | github/docs readability-editor |
| `"You are a senior"` in OpenAI SDK examples | **5** | `"senior financial analyst"`, `"senior researcher"`, `"senior customer-support assistant"` -- all without backstories |
| `"You are a senior"` in Google ADK samples | **3** | `"senior data scientist"`, `"senior strategy consultant"`, `"Senior Story Editor"` -- all without backstories |
| `path:.github/agents org:anthropics` | **0** | Anthropic uses `.claude/agents/` pattern instead |
| `path:.github/agents org:openai` | **0** | |

## Files in This Research

- [microsoft-github-agents.md](./microsoft-github-agents.md) -- Microsoft & GitHub org agents (77 agents)
- [anthropic-agents.md](./anthropic-agents.md) -- Anthropic org agents & skills (42 agents)
- [openai-agents.md](./openai-agents.md) -- OpenAI org agents (48+ agents)
- [google-agents.md](./google-agents.md) -- Google & Gemini org agents (38+ agents)
- [official-guides.md](./official-guides.md) -- What each company officially recommends

## Methodology

1. Searched for agent files in `.github/agents/` directories across Microsoft and GitHub orgs
2. Searched for agent definitions in official SDKs and examples (Anthropic, OpenAI, Google)
3. Expanded search to cookbooks, quickstarts, demos, and additional repositories
4. Fetched and analyzed actual prompt content
5. Categorized framing patterns as task-oriented vs persona-based
6. Verified claims against source repositories using `gh` CLI
7. Surveyed official prompting guides and documentation from all four companies
8. Reviewed academic research on role-prompting effectiveness

## Nuance

This research does not argue that brief role statements are harmful. All four companies use "You are a [role]" as an opener. The finding is about what comes next:

- **What works (industry consensus)**: Brief role anchor (1-2 sentences) followed by detailed task instructions, tool guidance, behavioral constraints, and output format specifications
- **What the industry does not use**: Elaborate persona backstories with fictional credentials, years of experience, educational background, or personality descriptions designed to "trick" the model into better performance

Academic research supports this: persona prompting helps with tone/style control but does not reliably improve accuracy on modern models. The effect was stronger on GPT-3-era models and has diminished with newer architectures.

## Conclusion

Across 200+ agent definitions from every major AI lab, the pattern is clear: **task-oriented instructions drive agent performance, not persona depth**. Brief role anchors are common and useful. Elaborate backstories are absent. Official documentation from all four companies confirms that explicit task instructions, tool usage guidance, and behavioral constraints are where the real leverage is.

---

*Research conducted: 2026-03-04*
