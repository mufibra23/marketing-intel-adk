# Marketing Intelligence ADK Agent

An ADK-powered marketing intelligence agent that connects to BigQuery GA4 ecommerce data via Model Context Protocol (MCP). Retrieves campaign metrics, detects anomalies, and generates CMO-level strategic briefings using Gemini.

## Architecture

User > ADK Agent (Gemini 2.5 Flash) > MCP BigQuery Toolset > BigQuery GA4 Data > Marketing Briefing

## Tech Stack

- **Google Agent Development Kit (ADK)** - agent framework
- **Model Context Protocol (MCP)** - standardized AI-to-data connection
- **BigQuery** - GA4 ecommerce sample dataset
- **Gemini 2.5 Flash** - LLM reasoning via Vertex AI
- **Cloud Run** - serverless deployment

## What It Does

- Connects to BigQuery GA4 data via MCP
- Queries sessions, purchases, revenue, and channel breakdowns
- Detects anomalies (>20% day-over-day changes)
- Generates CMO-level marketing briefings with executive summary, ranked insights, and recommended actions

## Sample Prompts

- How many sessions and purchases were there in January 2021?
- Give me a marketing performance briefing for January 2021
- Break down revenue by traffic source and flag any anomalies

## Run Locally

pip install google-adk
adk web --port 8000

Requires: gcloud auth application-default login

## Built For

Google Cloud Gen AI Academy APAC Edition - Track 2: Connect AI agents to real-world data and tools using Model Context Protocol (MCP)
