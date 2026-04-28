# Token Consumption & Cost Calculation (n8n Workflows)

## Overview
This repository/package contains two n8n workflow export files designed to provide an AI-powered Chatbot API while automatically tracking, calculating, and logging the exact token consumption and financial cost of each API request. 

The system relies on a **Main Workflow** that handles the user-facing chat operations, and an asynchronous **Sub-Workflow** that acts as a background job to calculate the execution costs based on the specific Large Language Model (LLM) used.

## Architecture & Workflow Relationship
The solution follows an Event-Driven architecture separated into two distinct phases to ensure the chat response remains fast for the user:

1. **Synchronous Phase (Main Workflow):** Receives the user message, processes it via an AI Agent, returns the structured JSON response to the user, and triggers the billing workflow asynchronously.
2. **Asynchronous Phase (Sub-Workflow):** Waits for the main execution to finalize, retrieves the execution logs via the n8n API, extracts the exact token usage metrics, and calculates the cost in USD.

---

## File Descriptions

### 1. `Token Consumption & Cost Calculation.json` (Main Workflow)
This is the primary user-facing workflow. It acts as an API endpoint for an AI chatbot.

* **Trigger**: Webhook (`POST /cost-calculation`)
* **Core Logic**: 
  * Parses incoming JSON containing a `message` and `sender_id`.
  * Passes the payload to a LangChain **AI Agent**.
  * The AI Agent is configured to use either an **OpenAI Chat Model** (defaulting to GPT-4o-mini) or a **Groq Chat Model** (Llama-3.3-70b-versatile).
  * A **Structured Output Parser** ensures the AI always replies in a strict JSON format.
* **Outputs**:
  * Responds immediately to the initial webhook with the AI's reply.
  * Calls the Sub-Workflow via the **Execute Workflow** node, passing metadata: `time`, `workflow_name`, `workflow_id`, and `execution_id`.

### 2. `Token Consumption & Cost Calculation Sub Flow.json` (Sub-Workflow)
This workflow handles the background telemetry and cost calculation.

* **Trigger**: Execute Workflow Trigger (invoked by the Main Workflow).
* **Core Logic**:
  * **Wait Node**: Delays execution for **1 minute**. This is a crucial step to ensure the Main Workflow has completely finished and its execution data has been committed to the n8n database.
  * **HTTP Request (Token Finder)**: Calls the native n8n API (`/api/v1/executions/{execution_id}?includeData=true`) to fetch the full execution trace of the parent workflow.
  * **Switch Node (LLM Switcher)**: Analyzes the execution trace to determine which model was successfully used (`OpenAI Chat Model` vs. `Groq Chat Model`).
  * **JavaScript Code Nodes**: Extracts token counts recursively from LangChain trace data and calculates the cost.
    * *OpenAI Pricing*: $0.15 / 1M Input Tokens | $0.60 / 1M Output Tokens.
    * *Groq Pricing (Llama 3.3 70B)*: $0.59 / 1M Input Tokens | $0.79 / 1M Output Tokens.
* **Outputs**: A structured JSON object containing the `workflow_name`, `ai_node_duration_ms`, `model_used`, `tokens` (prompt, completion, total), and `total_cost_usd`.

---

## Key Fields & Data Schemas

### Input Payload (To Main Webhook)
```json
{
  "sender_id": "0001",
  "message": "Hi, What's Up?"
}
