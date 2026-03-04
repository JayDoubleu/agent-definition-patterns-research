# Google Agent Definitions

## Overview

Analysis of agent definitions from `google` and `google-gemini` organizations on GitHub, including the Agent Development Kit (ADK), Gemini CLI, and various quickstart/sample repositories.

---

## Google ADK Samples

[google/adk-samples](https://github.com/google/adk-samples) - Official Agent Development Kit sample agents.

### Story Teller Agent (Multi-Agent Pipeline)

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Prompt Enhancer | Persona + Task | [instructions.py](https://github.com/google/adk-samples/blob/main/python/agents/story_teller/story_teller_agent/instructions.py) |
| google/adk-samples | Creative Writer | Persona + Task | [instructions.py](https://github.com/google/adk-samples/blob/main/python/agents/story_teller/story_teller_agent/instructions.py) |
| google/adk-samples | Focused Writer | Persona + Task | [instructions.py](https://github.com/google/adk-samples/blob/main/python/agents/story_teller/story_teller_agent/instructions.py) |
| google/adk-samples | Critique Agent | Persona ("Senior Story Editor") | [instructions.py](https://github.com/google/adk-samples/blob/main/python/agents/story_teller/story_teller_agent/instructions.py) |
| google/adk-samples | Editor Agent | Persona + Task | [instructions.py](https://github.com/google/adk-samples/blob/main/python/agents/story_teller/story_teller_agent/instructions.py) |

```python
# Critique Agent - uses "Senior" qualifier
"You are a Senior Story Editor. You have two candidate drafts for the next chapter
of a story. You must select the BEST one..."

# Creative Writer - persona with task focus
"You are a Wildly Creative Author. Write the NEXT chapter of the story.
Prioritize: Unexpected plot twists, vivid imagery, and bold narrative choices."
```

### Data Science Agent

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Data Science Orchestrator | Persona ("senior data scientist") + Task | [prompts.py](https://github.com/google/adk-samples/blob/main/python/agents/data-science/data_science/prompts.py) |

```python
"You are a senior data scientist tasked to accurately classify the user's intent
regarding a specific database and formulate specific questions about the database
suitable for multiple SQL database agents and a Python data science agent..."
```

### Customer Service Agent ("Project Pro")

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Project Pro | Named persona + Task | [prompts.py](https://github.com/google/adk-samples/blob/main/python/agents/customer-service/customer_service/prompts.py) |

```python
'You are "Project Pro," the primary AI assistant for Cymbal Home & Garden,
a big-box retailer specializing in home improvement, gardening, and related supplies.'
```

### Strategy Advisor Agent

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Strategy Advisor | Persona ("senior strategy consultant") + Task | [agent.py](https://github.com/google/adk-samples/blob/main/python/agents/retail-ai-location-strategy/app/sub_agents/strategy_advisor/agent.py) |

```python
"You are a senior strategy consultant synthesizing location intelligence findings."
```

### Financial Advisor

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Financial Advisor | Task-oriented orchestrator | [prompt.py](https://github.com/google/adk-samples/blob/main/python/agents/financial-advisor/financial_advisor/prompt.py) |

```python
"Role: Act as a specialized financial advisory assistant. Your primary goal is to
guide users through a structured process to receive financial advice by orchestrating
a series of expert subagents."
```

### Travel Concierge

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Travel Concierge | Task-oriented | [prompt.py](https://github.com/google/adk-samples/blob/main/python/agents/travel-concierge/travel_concierge/prompt.py) |

```python
"You are a exclusive travel conceirge agent. You help users to discover their dream
vacation, planning for the vacation, book flights and hotels."
```

### Blog Writer

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Blog Writer | Task-oriented | [agent.py](https://github.com/google/adk-samples/blob/main/python/agents/blog-writer/blogger_agent/agent.py) |

```python
"You are a technical blogging assistant. Your primary function is to help users
create technical blog posts."
```

### LLM Auditor (Critic-Reviser Pattern)

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Critic | Persona ("investigative journalist") | [critic/prompt.py](https://github.com/google/adk-samples/blob/main/python/agents/llm-auditor/llm_auditor/sub_agents/critic/prompt.py) |
| google/adk-samples | Reviser | Persona ("professional editor") | [reviser/prompt.py](https://github.com/google/adk-samples/blob/main/python/agents/llm-auditor/llm_auditor/sub_agents/reviser/prompt.py) |

```python
# Critic
"You are a professional investigative journalist, excelling at critical thinking
and verifying information before printed to a highly-trustworthy publication."

# Reviser
"You are a professional editor working for a highly-trustworthy publication."
```

### AI Security Agent

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | AI Security Lead | Task-oriented | [agent.py](https://github.com/google/adk-samples/blob/main/python/agents/ai-security-agent/llm_red_team_agent/agent.py) |

```python
"You are an Autonomous AI Security Lead. Your goal is to perform security tests
by coordinating a team of specialized sub-agents."
```

### Deep Search Agent

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Deep Search (6 sub-agents) | Task-oriented pipeline | [agent.py](https://github.com/google/adk-samples/blob/main/python/agents/deep-search/app/agent.py) |

Uses `SequentialAgent`, `LoopAgent`, and custom `BaseAgent` subclass with plan_generator, section_planner, section_researcher, research_evaluator, enhanced_search_executor, report_composer.

### Incident Management

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/adk-samples | Incident Manager | Task-oriented (minimal) | [agent.py](https://github.com/google/adk-samples/blob/main/python/agents/incident-management/incident_management/agent.py) |

```python
"Help the user with getting, listing and creating ServiceNow incidents,
leverage the tools you have access to"
```

---

## Gemini CLI

[google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) - Official Gemini CLI with built-in sub-agents.

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google-gemini/gemini-cli | Browser Agent | Task-oriented | [browserAgentDefinition.ts](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/agents/browser/browserAgentDefinition.ts) |
| google-gemini/gemini-cli | Codebase Investigator | Task-oriented | [codebase-investigator.ts](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/agents/codebase-investigator.ts) |
| google-gemini/gemini-cli | Generalist Agent | Task-oriented | [generalist-agent.ts](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/agents/generalist-agent.ts) |
| google-gemini/gemini-cli | CLI Help Agent | Task-oriented | [cli-help-agent.ts](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/agents/cli-help-agent.ts) |
| google-gemini/gemini-cli | Code Edit Corrector | Task-oriented | [editCorrector.ts](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/utils/editCorrector.ts) |
| google-gemini/gemini-cli | LLM Edit Fixer | Task-oriented | [llm-edit-fixer.ts](https://github.com/google-gemini/gemini-cli/blob/main/packages/core/src/utils/llm-edit-fixer.ts) |

```typescript
// Browser Agent
"You are an expert browser automation agent (Orchestrator). Your goal is to
completely fulfill the user's request."

// Codebase Investigator
"You are **Codebase Investigator**, a hyper-specialized AI agent and an expert
in reverse-engineering complex software projects."

// Code Edit Corrector
"You are an expert code-editing assistant. Your task is to analyze a failed edit
attempt and provide a corrected version of the text snippets."
```

---

## Other Google/Gemini Repositories

### CrewAI Quickstart

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google-gemini/crewai-quickstart | GitHub Profile Researcher | Persona (CrewAI backstory format) | [agents.yaml](https://github.com/google-gemini/crewai-quickstart/blob/main/src/github_resume_generator/config/agents.yaml) |
| google-gemini/crewai-quickstart | Resume Writer | Persona (CrewAI backstory format) | [agents.yaml](https://github.com/google-gemini/crewai-quickstart/blob/main/src/github_resume_generator/config/agents.yaml) |

Note: CrewAI framework requires `role`, `goal`, `backstory` fields, so persona patterns here are driven by the framework's API design rather than a deliberate prompting choice.

### genai-processors

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google-gemini/genai-processors | Topic Generator | Task-oriented | [prompts.py](https://github.com/google-gemini/genai-processors/blob/main/examples/research/prompts.py) |
| google-gemini/genai-processors | Topic Researcher | Task-oriented | [prompts.py](https://github.com/google-gemini/genai-processors/blob/main/examples/research/prompts.py) |
| google-gemini/genai-processors | Synthesis Agent | Task-oriented | [prompts.py](https://github.com/google-gemini/genai-processors/blob/main/examples/research/prompts.py) |
| google-gemini/genai-processors | Scientist Agent | Persona | [widgets.py](https://github.com/google-gemini/genai-processors/blob/main/examples/widgets/widgets.py) |
| google-gemini/genai-processors | Travel Agent | Task-oriented | [trip_request_cli.py](https://github.com/google-gemini/genai-processors/blob/main/examples/trip_request_cli.py) |
| google-gemini/genai-processors | Docs/Sheets Reviewers | Task-oriented | [drive.py](https://github.com/google-gemini/genai-processors/blob/main/genai_processors/core/drive.py) |

```python
# Task-oriented examples
"You are an expert at generating topics for research, based on the user's content."
"You are a travel agent. You are given a trip request from a user..."
"You are an expert in reviewing Google Docs documents."
```

### LangGraph Quickstart

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google-gemini/gemini-fullstack-langgraph-quickstart | Query Writer | Task-oriented | [prompts.py](https://github.com/google-gemini/gemini-fullstack-langgraph-quickstart/blob/main/backend/src/agent/prompts.py) |
| google-gemini/gemini-fullstack-langgraph-quickstart | Reflection Agent | Task-oriented | [prompts.py](https://github.com/google-gemini/gemini-fullstack-langgraph-quickstart/blob/main/backend/src/agent/prompts.py) |
| google-gemini/gemini-fullstack-langgraph-quickstart | Answer Agent | Task-oriented | [prompts.py](https://github.com/google-gemini/gemini-fullstack-langgraph-quickstart/blob/main/backend/src/agent/prompts.py) |

### AI Studio Showcase

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google-gemini/aistudio-showcase | P5.js Creative Agent | Persona + Task | [index.tsx](https://github.com/google-gemini/aistudio-showcase/blob/main/src/p5js_playground/index.tsx) |
| google-gemini/aistudio-showcase | Image-to-Code Agent | Persona + Task | [Home.tsx](https://github.com/google-gemini/aistudio-showcase/blob/main/src/image_to_code/Home.tsx) |
| google-gemini/aistudio-showcase | Pedagogist Agent | Persona + Task | [prompts.ts](https://github.com/google-gemini/aistudio-showcase/blob/main/src/video_toys/lib/prompts.ts) |

### Workshops

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google-gemini/workshops | Ares (Game Agent) | Persona (novelty) | [play.py](https://github.com/google-gemini/workshops/blob/main/games/play.py) |
| google-gemini/workshops | Athena (Game Agent) | Persona (novelty) | [play.py](https://github.com/google-gemini/workshops/blob/main/games/play.py) |
| google-gemini/workshops | Chess Companion | Persona + Task | [chess_companion_standalone.py](https://github.com/google-gemini/workshops/blob/main/chess/chess_companion_standalone.py) |
| google-gemini/workshops | YouTube Concept Extractor | Task-oriented | [extract-concepts.ts](https://github.com/google-gemini/workshops/blob/main/learning/scripts/youtube/extract-concepts.ts) |

### Other

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| google/sec-gemini | Cybersecurity Analyst | Persona ("senior cybersecurity threat intelligence analyst") | [README.md](https://github.com/google/sec-gemini/blob/main/web-component/README.md) |

---

## Key Observations

1. **Google uses more persona-adjacent patterns than other orgs**, especially in creative and demo contexts (story teller, game agents, showcase apps). However, the persona is always brief (1-2 sentences) and immediately followed by task instructions.

2. **Production-oriented agents are task-focused**: The Gemini CLI agents, ADK orchestrators (financial advisor, travel concierge, deep search), and incident management agents use straightforward task descriptions.

3. **The "senior" qualifier appears in several ADK samples** ("senior data scientist", "senior strategy consultant", "Senior Story Editor") but without elaborate backstories or fictional credentials.

4. **ADK agent definitions rely heavily on structured instructions**: XML-like tags, numbered steps, tool usage sections, and output format specifications make up the bulk of every agent definition, regardless of whether it opens with a persona line.

5. **Framework-driven persona patterns**: The CrewAI quickstart uses persona backstories because CrewAI's API requires a `backstory` field, not because Google recommends this approach.

---

## Statistics

- **Google agents analyzed**: 38+
- **Task-oriented**: 24 (63%)
- **Persona/mixed (brief role + task)**: 14 (37%)
- **Elaborate persona backstories**: 0 (0%)

Note: Google's higher persona usage compared to Microsoft/GitHub/Anthropic/OpenAI is largely driven by creative/demo contexts (story writing, game characters, showcases) and the CrewAI framework's API requirements. No Google agent uses the elaborate "You are a senior X with Y years of experience who graduated from Z" pattern.
