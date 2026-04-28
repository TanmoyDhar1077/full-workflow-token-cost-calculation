# Token Consumption & Cost Calculation (n8n Workflows)

## Overview
This repository contains two n8n workflow export files designed to provide an AI-powered Chatbot API while automatically tracking, calculating, and logging the exact token consumption and financial cost of each API request. 

The system relies on a **Main Workflow** that handles the user-facing chat operations, and an asynchronous **Sub-Workflow** that acts as a background job to calculate the execution costs based on the specific Large Language Model (LLM) used.

## Architecture & Workflow Relationship
The solution follows an Event-Driven architecture separated into two distinct phases to ensure the chat response remains fast for the user:

1. **Synchronous Phase (Main Workflow):** Receives the user message, processes it via an AI Agent, returns the structured JSON response to the user, and triggers the billing workflow asynchronously.
2. **Asynchronous Phase (Sub-Workflow):** Waits for the main execution to finalize, retrieves the execution logs via the n8n API, extracts the exact token usage metrics, and calculates the cost in USD.

---

## Prerequisites & Dependencies

To successfully import and run these workflows, your n8n environment must meet the following requirements:

### 1. System Requirements
* **n8n Version:** Must be running a recent version of n8n (v1.0 or higher) that supports the Advanced AI / LangChain nodes (`@n8n/n8n-nodes-langchain`).
* **Environment Variables:** * `EXECUTIONS_DATA_SAVE_ON_SUCCESS=true` (or equivalent execution saving settings). The Sub-Workflow relies on the n8n API to read the execution trace of the Main Workflow. If successful executions are not saved to the database, the Token Finder node will fail.

### 2. Required Credentials
You will need to set up the following credentials in your n8n instance:
* **OpenAI API Key:** Required for the `OpenAI Chat Model` node (GPT-4o-mini).
* **Groq API Key:** Required for the `Groq Chat Model` node (Llama-3.3-70b-versatile).
* **n8n API Key:** Required for the `Token Finder` (HTTP Request) node in the Sub-Workflow to query your own n8n instance. 

### 3. Workflow Modifications
* **Host URL Update:** The Sub-Workflow's `Token Finder` node uses a hardcoded URL (`https://n8n.egeneration.co/...`). You **must** update this to match your actual n8n instance's base URL.

---

## File Descriptions

### 1. `Token Consumption & Cost Calculation.json` (Main Workflow)
This is the primary user-facing workflow. It acts as an API endpoint for an AI chatbot.

* **Trigger**: Webhook (`POST /cost-calculation`)
* **Core Logic**: 
  * Parses incoming JSON containing a `message` and `sender_id`.
  * Passes the payload to a LangChain **AI Agent**.
  * The AI Agent is configured to use either an **OpenAI Chat Model** or a **Groq Chat Model**.
  * A **Structured Output Parser** ensures the AI always replies in a strict JSON format.
* **Outputs**:
  * Responds immediately to the initial webhook with the AI's reply.
  * Calls the Sub-Workflow via the **Execute Workflow** node, passing metadata: `time`, `workflow_name`, `workflow_id`, and `execution_id`.

### 2. `Token Consumption & Cost Calculation Sub Flow.json` (Sub-Workflow)
This workflow handles the background telemetry and cost calculation.

* **Trigger**: Execute Workflow Trigger (invoked by the Main Workflow).
* **Core Logic**:
  * **Wait Node**: Delays execution for **1 minute**. This is a crucial step to ensure the Main Workflow has completely finished and its execution data has been committed to the n8n database.
  * **HTTP Request (Token Finder)**: Calls the native n8n API to fetch the full execution trace of the parent workflow.
  * **Switch Node (LLM Switcher)**: Analyzes the execution trace to determine which model was successfully used.
  * **JavaScript Code Nodes**: Extracts token counts recursively from LangChain trace data and calculates the cost.
    * *OpenAI Pricing*: $0.15 / 1M Input Tokens | $0.60 / 1M Output Tokens.
    * *Groq Pricing (Llama 3.3 70B)*: $0.59 / 1M Input Tokens | $0.79 / 1M Output Tokens.
* **Outputs**: A structured JSON object containing the `workflow_name`, `ai_node_duration_ms`, `model_used`, `tokens`, and `total_cost_usd`.

---

## Key Fields & Data Schemas

### Input Payload (To Main Webhook)
```json
{
  "sender_id": "0001",
  "message": "Hi, What's Up?"
}
```
### Final Cost Metric Output (From Sub-Workflow)
```json
{
  "workflow_name": "Token Consumption & Cost Calculation",
  "execution_time": "2026-04-23T05:25:17.602-04:00",
  "ai_node_duration_ms": 490,
  "model_used": "Groq (llama-3.3-70b-versatile)",
  "original_execution_id": "3215",
  "tokens": {
    "prompt_tokens": 524,
    "completion_tokens": 41,
    "total_tokens": 565
  },
  "cost_metrics": {
    "total_cost_usd": "0.000341"
  }
}
```
