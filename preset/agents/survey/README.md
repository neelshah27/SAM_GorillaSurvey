# Survey Agents for SAM

**Author:** Neel Shah
**Adapted from:** GorillaSurvey (original implementation by Neel Shah)

This folder contains survey conversation agents adapted from GorillaSurvey for the Solace Agent Mesh (SAM) framework. This contribution demonstrates how domain-specific conversational AI agents can be integrated into the SAM multi-agent architecture.

## Overview

These agents work together to conduct "invisible surveys" - natural DM-style conversations that collect product feedback without feeling like a traditional survey.

## Architecture

```
User Message
    ↓
[SurveyOrchestrator] - Manages state, coordinates flow
    ├→ [FieldExtractor] - Extracts survey fields from text
    ├→ [MetricsComputer] - Computes EFI/IDS/NPS
    └→ [SurveyWriter] - Generates next DM-style message
```

## Agents

### 1. SurveyOrchestrator
- **Purpose**: Central coordinator managing conversation flow and state
- **File**: `survey_orchestrator.yaml`
- **Responsibilities**:
  - Track session state (turn, status, collected fields)
  - Monitor engagement metrics
  - Apply message strategy policy
  - Coordinate with peer agents

### 2. SurveyWriter
- **Purpose**: Generates natural, on-brand DM messages
- **File**: `survey_writer.yaml`
- **Strategies**:
  - `opening` - Start conversation warmly
  - `continue_normal` - Natural topic transition
  - `empathize_followup` - Validate feeling, ask specifics
  - `quick_reply_options` - Offer emoji-labeled choices
  - `summarize_confirm` - Reflect back understanding
  - `one_last_question` - Frame as final, respect time
  - `ask_nps_direct` - Natural recommendation question
  - `exit_graceful` - Thank warmly, end conversation

### 3. FieldExtractor
- **Purpose**: Extracts survey field values from natural language
- **File**: `field_extractor.yaml`
- **Fields Extracted**:
  - `overall_satisfaction`: loved/liked/neutral/disappointed
  - `fit_rating`: perfect/slightly_small/slightly_large/wrong_size
  - `fabric_quality`: excellent/good/average/poor
  - `would_recommend`: yes/no/maybe
  - `improvement_suggestion`: open-ended text

### 4. MetricsComputer
- **Purpose**: Computes real-time engagement metrics
- **File**: `metrics_computer.yaml`
- **Metrics**:
  - **EFI** (Engagement Friction Index): 0-1, measures disengagement
  - **IDS** (Insight Depth Score): 0-1, measures response quality
  - **NPS** (Net Promoter Score): 0-1, infers advocacy likelihood

## Usage

### Run All Agents Together
```bash
sam run preset/agents/survey/survey_agents.yaml
```

### Run Individual Agents
```bash
sam run preset/agents/survey/survey_orchestrator.yaml
sam run preset/agents/survey/survey_writer.yaml
sam run preset/agents/survey/field_extractor.yaml
sam run preset/agents/survey/metrics_computer.yaml
```

## Configuration

### Environment Variables
```bash
# LLM Configuration
export LLM_SERVICE_ENDPOINT="https://api.openai.com/v1"
export LLM_SERVICE_API_KEY="your-api-key"
export LLM_SERVICE_PLANNING_MODEL_NAME="gpt-4o"
export LLM_SERVICE_GENERAL_MODEL_NAME="gpt-4o-mini"

# Solace Broker (for production)
export SOLACE_BROKER_URL="ws://localhost:8008"
export SOLACE_BROKER_USERNAME="default"
export SOLACE_BROKER_PASSWORD="default"
export SOLACE_BROKER_VPN="default"

# Survey Database
export SURVEY_DATABASE_URL="sqlite:///survey.db"

# Namespace
export NAMESPACE="survey"
```

## Strategy Policy

The orchestrator selects message strategies based on metrics:

| Condition | Strategy |
|-----------|----------|
| EFI >= 0.85 | `exit_graceful` |
| EFI >= 0.5, many fields left | `quick_reply_options` |
| EFI >= 0.5, few fields left | `one_last_question` |
| IDS < 0.3, not probed | `empathize_followup` |
| NPS uncertain, turn >= 4 | `ask_nps_direct` |
| Default | `continue_normal` |

## Adapting for Other Domains

To use these agents for different survey types:

1. **Update Survey Fields** in `field_extractor.yaml`:
   - Define new fields with valid values
   - Update extraction patterns

2. **Update Brand Voice** in `survey_writer.yaml`:
   - Change brand name and tone
   - Adjust strategy examples

3. **Update Metrics Thresholds** in `metrics_computer.yaml`:
   - Adjust EFI thresholds for your use case
   - Modify signal keywords for your domain

## Original GorillaSurvey

These agents are adapted from the GorillaSurvey project, originally developed by **Neel Shah**. GorillaSurvey implements:
- Conversational surveys that feel like DMs
- Real-time engagement monitoring (EFI, IDS, NPS metrics)
- Adaptive message strategies based on user engagement
- Field extraction from natural language

The SAM adaptation by **Neel Shah** enables:
- Distributed agent execution via Solace Event Mesh
- Persistent session storage with SQL backend
- Event-driven communication via A2A protocol
- Horizontal scalability for enterprise deployments

---

## License & Attribution

This contribution to SAM is provided by Neel Shah. The survey agent logic, metrics computation formulas (EFI, IDS, NPS), and conversation strategies are original work from the GorillaSurvey project.

For questions or collaboration, contact: Neel Shah
