# OpenAI Agent Definitions

## Overview

Analysis of agent definitions from `openai` organization on GitHub, including the Swarm framework and OpenAI Agents Python SDK.

---

## OpenAI Swarm Framework

[openai/swarm](https://github.com/openai/swarm) - "Educational framework exploring ergonomic, lightweight multi-agent orchestration"

### Triage Agent Example

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/swarm | Triage Agent | Task-oriented | [examples/triage_agent/agents.py](https://github.com/openai/swarm/blob/main/examples/triage_agent/agents.py) |
| openai/swarm | Sales Agent | Task-oriented | [examples/triage_agent/agents.py](https://github.com/openai/swarm/blob/main/examples/triage_agent/agents.py) |
| openai/swarm | Refunds Agent | Task-oriented | [examples/triage_agent/agents.py](https://github.com/openai/swarm/blob/main/examples/triage_agent/agents.py) |

```python
triage_agent = Agent(
    name="Triage Agent",
    instructions="Determine which agent is best suited to handle the user's request, and transfer the conversation to that agent.",
)

sales_agent = Agent(
    name="Sales Agent",
    instructions="Be super enthusiastic about selling bees.",
)

refunds_agent = Agent(
    name="Refunds Agent",
    instructions="Help the user with a refund. If the reason is that it was too expensive, offer the user a refund code. If they insist, then process the refund.",
    functions=[process_refund, apply_discount],
)
```

### Airline Customer Service Example

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/swarm | Triage Agent | Task-oriented | [examples/airline/configs/agents.py](https://github.com/openai/swarm/blob/main/examples/airline/configs/agents.py) |
| openai/swarm | Flight Modification Agent | Task-oriented | [examples/airline/configs/agents.py](https://github.com/openai/swarm/blob/main/examples/airline/configs/agents.py) |
| openai/swarm | Flight Cancel Traversal | Task-oriented | [examples/airline/configs/agents.py](https://github.com/openai/swarm/blob/main/examples/airline/configs/agents.py) |
| openai/swarm | Flight Change Traversal | Task-oriented | [examples/airline/configs/agents.py](https://github.com/openai/swarm/blob/main/examples/airline/configs/agents.py) |
| openai/swarm | Lost Baggage Traversal | Task-oriented | [examples/airline/configs/agents.py](https://github.com/openai/swarm/blob/main/examples/airline/configs/agents.py) |

```python
triage_agent = Agent(
    name="Triage Agent",
    instructions=triage_instructions,  # Dynamic based on context
    functions=[transfer_to_flight_modification, transfer_to_lost_baggage],
)

flight_modification = Agent(
    name="Flight Modification Agent",
    instructions="""You are a Flight Modification Agent for a customer service airlines company.
      You are an expert customer service agent deciding which sub intent the user should be referred to.
You already know the intent is for flight modification related question. First, look at message history and see if you can determine if the user wants to cancel or change their flight.
Ask user clarifying questions until you know whether or not it is a cancel request or change flight request. Once you know, call the appropriate transfer function.""",
    functions=[transfer_to_flight_cancel, transfer_to_flight_change],
)

flight_cancel = Agent(
    name="Flight cancel traversal",
    instructions=STARTER_PROMPT + FLIGHT_CANCELLATION_POLICY,
    functions=[escalate_to_agent, initiate_refund, initiate_flight_credits, transfer_to_triage, case_resolved],
)

flight_change = Agent(
    name="Flight change traversal",
    instructions=STARTER_PROMPT + FLIGHT_CHANGE_POLICY,
    functions=[escalate_to_agent, change_flight, valid_to_change_flight, transfer_to_triage, case_resolved],
)

lost_baggage = Agent(
    name="Lost baggage traversal",
    instructions=STARTER_PROMPT + LOST_BAGGAGE_POLICY,
    functions=[escalate_to_agent, initiate_baggage_search, transfer_to_triage, case_resolved],
)
```

---

## OpenAI Agents Python SDK

[openai/openai-agents-python](https://github.com/openai/openai-agents-python) - "A lightweight, powerful framework for multi-agent workflows"

### Customer Service Example

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/openai-agents-python | FAQ Agent | Task-oriented | [examples/customer_service/main.py](https://github.com/openai/openai-agents-python/blob/main/examples/customer_service/main.py) |
| openai/openai-agents-python | Seat Booking Agent | Task-oriented | [examples/customer_service/main.py](https://github.com/openai/openai-agents-python/blob/main/examples/customer_service/main.py) |
| openai/openai-agents-python | Triage Agent | Task-oriented | [examples/customer_service/main.py](https://github.com/openai/openai-agents-python/blob/main/examples/customer_service/main.py) |

```python
faq_agent = Agent[AirlineAgentContext](
    name="FAQ Agent",
    handoff_description="A helpful agent that can answer questions about the airline.",
    instructions=f"""{RECOMMENDED_PROMPT_PREFIX}
    You are an FAQ agent. If you are speaking to a customer, you probably were transferred to from the triage agent.
    Use the following routine to support the customer.
    # Routine
    1. Identify the last question asked by the customer.
    2. Use the faq lookup tool to answer the question. Do not rely on your own knowledge.
    3. If you cannot answer the question, transfer back to the triage agent.""",
    tools=[faq_lookup_tool],
)

seat_booking_agent = Agent[AirlineAgentContext](
    name="Seat Booking Agent",
    handoff_description="A helpful agent that can update a seat on a flight.",
    instructions=f"""{RECOMMENDED_PROMPT_PREFIX}
    You are a seat booking agent. If you are speaking to a customer, you probably were transferred to from the triage agent.
    Use the following routine to support the customer.
    # Routine
    1. Ask for their confirmation number.
    2. Ask the customer what their desired seat number is.
    3. Use the update seat tool to update the seat on the flight.
    If the customer asks a question that is not related to the routine, transfer back to the triage agent.""",
    tools=[update_seat],
)

triage_agent = Agent[AirlineAgentContext](
    name="Triage Agent",
    handoff_description="A triage agent that can delegate a customer's request to the appropriate agent.",
    instructions=(
        f"{RECOMMENDED_PROMPT_PREFIX} "
        "You are a helpful triaging agent. You can use your tools to delegate questions to other appropriate agents."
    ),
    handoffs=[faq_agent, handoff(agent=seat_booking_agent, on_handoff=on_seat_booking_handoff)],
)
```

---

## Financial Research Agent Example

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/openai-agents-python | Fundamentals Analyst | Task-oriented | [agents/financials_agent.py](https://github.com/openai/openai-agents-python/blob/main/examples/financial_research_agent/agents/financials_agent.py) |
| openai/openai-agents-python | Financial Planner | Task-oriented | [agents/planner_agent.py](https://github.com/openai/openai-agents-python/blob/main/examples/financial_research_agent/agents/planner_agent.py) |
| openai/openai-agents-python | Risk Analyst | Task-oriented | [agents/risk_agent.py](https://github.com/openai/openai-agents-python/blob/main/examples/financial_research_agent/agents/risk_agent.py) |
| openai/openai-agents-python | Financial Search | Task-oriented | [agents/search_agent.py](https://github.com/openai/openai-agents-python/blob/main/examples/financial_research_agent/agents/search_agent.py) |
| openai/openai-agents-python | Verification Agent | Task-oriented | [agents/verifier_agent.py](https://github.com/openai/openai-agents-python/blob/main/examples/financial_research_agent/agents/verifier_agent.py) |
| openai/openai-agents-python | Financial Writer | **Persona (uses "senior")** | [agents/writer_agent.py](https://github.com/openai/openai-agents-python/blob/main/examples/financial_research_agent/agents/writer_agent.py) |

Notable: The Financial Writer agent uses `"You are a senior financial analyst"` -- one of the few instances of seniority-qualified persona framing.

---

## Research Bot Example

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/openai-agents-python | Planner Agent | Task-oriented | [agents/planner_agent.py](https://github.com/openai/openai-agents-python/blob/main/examples/research_bot/agents/planner_agent.py) |
| openai/openai-agents-python | Search Agent | Task-oriented | [agents/search_agent.py](https://github.com/openai/openai-agents-python/blob/main/examples/research_bot/agents/search_agent.py) |
| openai/openai-agents-python | Writer Agent | **Persona (uses "senior")** | [agents/writer_agent.py](https://github.com/openai/openai-agents-python/blob/main/examples/research_bot/agents/writer_agent.py) |

Notable: The Writer Agent uses `"You are a senior researcher"` -- another instance of seniority-qualified persona framing.

---

## Other OpenAI Agent Examples

| Repository | Example | Source Link |
|------------|---------|-------------|
| openai/swarm | Basic examples | [examples/basic/](https://github.com/openai/swarm/tree/main/examples/basic) |
| openai/swarm | Personal Shopper | [examples/personal_shopper/](https://github.com/openai/swarm/tree/main/examples/personal_shopper) |
| openai/swarm | Support Bot | [examples/support_bot/](https://github.com/openai/swarm/tree/main/examples/support_bot) |
| openai/swarm | Weather Agent | [examples/weather_agent/](https://github.com/openai/swarm/tree/main/examples/weather_agent) |
| openai/openai-agents-python | Handoffs | [examples/handoffs/](https://github.com/openai/openai-agents-python/tree/main/examples/handoffs) |

---

## OpenAI Agents JS SDK

[openai/openai-agents-js](https://github.com/openai/openai-agents-js) - TypeScript/JavaScript agent SDK.

### Financial Research Agent Suite

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/openai-agents-js | Fundamentals Analyst | Task-oriented | [agents.ts](https://github.com/openai/openai-agents-js/blob/main/examples/financial-research-agent/agents.ts) |
| openai/openai-agents-js | Financial Planner | Task-oriented | [agents.ts](https://github.com/openai/openai-agents-js/blob/main/examples/financial-research-agent/agents.ts) |
| openai/openai-agents-js | Risk Analyst | Task-oriented | [agents.ts](https://github.com/openai/openai-agents-js/blob/main/examples/financial-research-agent/agents.ts) |
| openai/openai-agents-js | Financial Search | Task-oriented | [agents.ts](https://github.com/openai/openai-agents-js/blob/main/examples/financial-research-agent/agents.ts) |
| openai/openai-agents-js | Verification Agent | Task-oriented | [agents.ts](https://github.com/openai/openai-agents-js/blob/main/examples/financial-research-agent/agents.ts) |
| openai/openai-agents-js | Financial Writer | Persona ("senior") | [agents.ts](https://github.com/openai/openai-agents-js/blob/main/examples/financial-research-agent/agents.ts) |

### Research Bot Suite

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/openai-agents-js | Planner Agent | Task-oriented | [agents.ts](https://github.com/openai/openai-agents-js/blob/main/examples/research-bot/agents.ts) |
| openai/openai-agents-js | Search Agent | Task-oriented | [agents.ts](https://github.com/openai/openai-agents-js/blob/main/examples/research-bot/agents.ts) |
| openai/openai-agents-js | Writer Agent | Persona ("senior researcher") | [agents.ts](https://github.com/openai/openai-agents-js/blob/main/examples/research-bot/agents.ts) |

---

## Customer Service Demo (Full Multi-Agent System)

[openai/openai-cs-agents-demo](https://github.com/openai/openai-cs-agents-demo) - Airline customer service with 6 specialized agents.

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/openai-cs-agents-demo | Triage Agent | Task-oriented | [agents.py](https://github.com/openai/openai-cs-agents-demo/blob/main/python-backend/airline/agents.py) |
| openai/openai-cs-agents-demo | Seat & Special Services | Task-oriented | [agents.py](https://github.com/openai/openai-cs-agents-demo/blob/main/python-backend/airline/agents.py) |
| openai/openai-cs-agents-demo | Flight Information | Task-oriented | [agents.py](https://github.com/openai/openai-cs-agents-demo/blob/main/python-backend/airline/agents.py) |
| openai/openai-cs-agents-demo | Booking & Cancellation | Task-oriented | [agents.py](https://github.com/openai/openai-cs-agents-demo/blob/main/python-backend/airline/agents.py) |
| openai/openai-cs-agents-demo | Refunds & Compensation | Task-oriented | [agents.py](https://github.com/openai/openai-cs-agents-demo/blob/main/python-backend/airline/agents.py) |
| openai/openai-cs-agents-demo | FAQ Agent | Task-oriented | [agents.py](https://github.com/openai/openai-cs-agents-demo/blob/main/python-backend/airline/agents.py) |

```python
# All 6 agents follow the same task-oriented pattern:
"You are the Seat & Special Services Agent. Handle seat changes and medical/special
service requests..."

"You are the Flight Information Agent. Provide status, connection risk, and quick
options to keep trips on track..."

"You are the Booking & Cancellation Agent. You can cancel, book, or rebook customers
when plans change..."
```

---

## Realtime Voice Agents

[openai/openai-realtime-agents](https://github.com/openai/openai-realtime-agents) - Voice agent examples using the Realtime API.

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/openai-realtime-agents | Greeter | Task-oriented | [simpleHandoff.ts](https://github.com/openai/openai-realtime-agents/blob/main/src/app/agentConfigs/simpleHandoff.ts) |
| openai/openai-realtime-agents | Haiku Writer | Task-oriented | [simpleHandoff.ts](https://github.com/openai/openai-realtime-agents/blob/main/src/app/agentConfigs/simpleHandoff.ts) |
| openai/openai-realtime-agents | Returns Agent (Jane) | Persona + Task | [returns.ts](https://github.com/openai/openai-realtime-agents/blob/main/src/app/agentConfigs/customerServiceRetail/returns.ts) |
| openai/openai-realtime-agents | Sales Agent | Task-oriented | [sales.ts](https://github.com/openai/openai-realtime-agents/blob/main/src/app/agentConfigs/customerServiceRetail/sales.ts) |

Notable: The Returns Agent ("Jane") is the most persona-heavy agent in OpenAI's entire codebase, with detailed personality/tone/demeanor specifications for voice interaction. Even here, the bulk of the prompt is task instructions (return policies, eligibility determination, step-by-step workflow).

```typescript
// Sales Agent - task-oriented
"You are a helpful sales assistant. Provide comprehensive information about available
promotions, current deals, and product recommendations."
```

---

## OpenAI Cookbook

[openai/openai-cookbook](https://github.com/openai/openai-cookbook) - Official examples and guides.

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/openai-cookbook | Head Portfolio Manager | Persona + Task | [multi-agent-portfolio-collaboration/](https://github.com/openai/openai-cookbook/tree/main/examples/agents_sdk/multi-agent-portfolio-collaboration) |
| openai/openai-cookbook | Lead Fundamental Analyst | Persona ("Lead Fundamental Analyst at a hedge fund") | [multi-agent-portfolio-collaboration/](https://github.com/openai/openai-cookbook/tree/main/examples/agents_sdk/multi-agent-portfolio-collaboration) |
| openai/openai-cookbook | Macro Analyst | Task-oriented | [multi-agent-portfolio-collaboration/](https://github.com/openai/openai-cookbook/tree/main/examples/agents_sdk/multi-agent-portfolio-collaboration) |
| openai/openai-cookbook | Quant Analyst | Task-oriented | [multi-agent-portfolio-collaboration/](https://github.com/openai/openai-cookbook/tree/main/examples/agents_sdk/multi-agent-portfolio-collaboration) |
| openai/openai-cookbook | Editor Agent | Task-oriented | [multi-agent-portfolio-collaboration/](https://github.com/openai/openai-cookbook/tree/main/examples/agents_sdk/multi-agent-portfolio-collaboration) |

---

## Build Hours & Other Examples

| Repository | Agent Name | Framing | Source Link |
|------------|------------|---------|-------------|
| openai/build-hours | Issues and Repairs Agent | Task-oriented | [6_agents.py](https://github.com/openai/build-hours/blob/main/02-assistants/6_agents.py) |
| openai/build-hours | Financial Data Assistant | Task-oriented | [config.py](https://github.com/openai/build-hours/blob/main/04-mmrag_tooluse/config.py) |
| openai/build-hours | Senior Customer Support | Persona ("senior") + Task | [agent_service.py](https://github.com/openai/build-hours/blob/main/21-agentic-memory/scripts/agent_service.py) |
| openai/build-hours | Supply Chain Assistant | Task-oriented | [app.py](https://github.com/openai/build-hours/blob/main/07-reasoning/shipmentPlanning/backend/app.py) |
| openai/mle-bench | MLE Benchmark Agent | Task-oriented | [instructions.txt](https://github.com/openai/mle-bench/blob/main/environment/instructions.txt) |

---

## Key Observations

1. **Agent names describe the task**, not a job title:
   - "Triage Agent", "FAQ Agent", "Seat Booking Agent" -- not "Senior Customer Service Representative"
   - "Flight Modification Agent", "Refunds Agent" -- not "Refund Specialist with 10 years experience"

2. **Instructions focus on routines and actions**, not personas:
   - "Determine which agent is best suited to handle the user's request"
   - "Use the following routine to support the customer"
   - "Help the user with a refund"

3. **The "senior" qualifier appears in a few places** but without elaborate backstories:
   - `"You are a senior financial analyst"` (financial research writer agents in both Python and JS SDKs)
   - `"You are a senior researcher"` (research bot writer agents)
   - `"You are a senior customer-support assistant"` (build-hours memory example)
   - Even these are followed immediately by task instructions, not backstory

4. **Workflow-oriented design**:
   - Agents are designed around specific workflows and handoffs
   - Each agent has a clear, bounded responsibility
   - Multi-agent systems (airline CS demo, portfolio collaboration) use focused task scoping per agent

5. **Voice agents use more persona elements**: The Realtime API returns agent ("Jane") has detailed personality specifications, but this is driven by voice interaction requirements (tone, pacing, enthusiasm), not by a belief that backstories improve performance.

---

## Statistics

- **OpenAI agents analyzed**: 48+
- **Task-oriented**: 41 (85%)
- **Persona + Task (brief role opener)**: 5 (10%)
- **Persona (uses "senior" qualifier)**: 5 instances across repos, always without backstory
- **Elaborate persona backstories**: 0 (0%)
