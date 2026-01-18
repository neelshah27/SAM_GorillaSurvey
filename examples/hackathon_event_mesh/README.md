# Hackathon Event Mesh Example

This example wires a simple two-agent flow to a Solace event mesh. A user message
is ingested from a topic, `ScenarioAgent` replies in a human tone, and an
invisible helper (`ContextAgent`) analyzes the message and provides guidance to
`ScenarioAgent`.

## What It Does

- Subscribes to `sam/hackathon/input` for plain-text messages.
- Sends the text to `ScenarioAgent` via A2A.
- `ScenarioAgent` consults `ContextAgent` before replying.
- Publishes the final response to `sam/hackathon/output`.

## Setup

1. Install the Event Mesh Gateway plugin:

```sh
sam plugin add hackathon-event-mesh --plugin sam-event-mesh-gateway
```

2. Set your broker and LLM environment variables (example values):

```sh
export NAMESPACE="demo/hackathon"
export SOLACE_BROKER_URL="ws://localhost:8008"
export SOLACE_BROKER_VPN="default"
export SOLACE_BROKER_USERNAME="default"
export SOLACE_BROKER_PASSWORD="default"
export LLM_SERVICE_ENDPOINT="https://api.openai.com/v1"
export LLM_SERVICE_API_KEY="$OPENAI_API_KEY"
export LLM_SERVICE_GENERAL_MODEL_NAME="gpt-4.1-mini"
```

3. Run the config:

```sh
sam run examples/hackathon_event_mesh/simple_human_reply.yaml
```

## Try It

Publish a text message to `sam/hackathon/input` (for example, using Solace
Broker Manager Try Me, or your preferred publisher). Then subscribe to
`sam/hackathon/output` to see the reply.

Example input text:

```
I saw your post on instagram and you were wearing a tshirt of my company. I thought you looked amazing but also wanted to see how did you feel about it?
```

## Orchestrated Web UI Flow (4 Agents + Orchestrator)

This config routes the Web UI through an Orchestrator that calls:
- Agent1 (goal_map from survey)
- Agent2 (personal_context from social post)
- Agent3 (human conversation)
- Agent4 (scoring + survey mapping)

Run:

```sh
sam run examples/hackathon_event_mesh/orchestrated_webui.yaml
```

Open:
- http://localhost:8000/ui/

In the UI, select **OrchestratorAgent** as the active agent.
