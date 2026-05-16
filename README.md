# Shopify Analytics Chatbot

> Natural-language to SQL assistant that turns business questions into live database queries, auto-generated charts, and formatted analytics for Shopify stores.

## Overview

A production-ready analytics tool that lets Shopify store owners query their data using plain English. Ask "What are my top 5 best-selling products?" or "Show revenue by month" and the system generates SQL, executes it against a synced PostgreSQL database, auto-selects the best chart type, and returns a complete analytics response — no SQL knowledge required.

The pipeline is a three-step process: LLM-generated SQL → validated execution with auto-retry on errors → LLM-formatted analysis with chart configuration. The result is a chat interface where every response includes a markdown explanation, the generated SQL, a data table, and an interactive chart — all in a mobile-first UI.

## Key Features

- **Natural Language to SQL** — Converts business questions into PostgreSQL queries using a schema-aware prompt that includes table descriptions, join key documentation, enum value hints, data profiles (row counts, date ranges), and few-shot examples
- **Auto Chart Generation** — A second LLM call analyzes query results and determines the optimal chart type (bar, line, area, pie, or horizontal bar), axis mappings, and labels — rendered with Recharts
- **SQL Safety Guard** — Regex-based validation blocks all non-SELECT/WITH statements (INSERT, UPDATE, DELETE, DROP, etc.) before execution, and cleans common LLM SQL generation mistakes (trailing commas, missing semicolons)
- **Auto-Retry with Self-Correction** — Failed queries are sent back to the LLM with the error message for up to 2 correction attempts, dramatically reducing "sorry, I can't answer that" failures
- **Schema-Aware Prompt Engineering** — The system prompt is dynamically built from the live database schema, enum values, and data profiles — cached for the server lifetime and invalidated when the schema changes
- **Mobile-First Design** — Safe area padding for notched phones, auto-resizing textarea, responsive layouts, and touch-optimized controls

## Tech Stack

| Category | Technology |
|----------|-----------|
| Framework | Next.js 14 (App Router) |
| AI Runtime | Vercel AI SDK |
| LLM | OpenAI GPT-4o-mini (configurable) |
| Database | PostgreSQL (Shopify data sync) |
| Charts | Recharts (bar, line, area, pie, horizontal bar) |
| Markdown | react-markdown, remark-gfm |
| Frontend | React 18, Tailwind CSS, CSS variables |
| Auth | Cookie-based token auth |
| Deployment | Vercel |

## Highlights

- **12-table Shopify schema mastered** — The system prompt documents all join relationships across products, variants, orders, line items, fulfillments, transactions, customers, and addresses with exact column names — enabling accurate multi-table JOINs from natural language
- **Three-stage LLM pipeline** — Separate model calls for SQL generation (temperature 0, deterministic), chart configuration (temperature 0.2, creative), and error correction (temperature 0, precise), each with purpose-built system prompts
- **Enum-aware query generation** — The system pulls distinct values from key columns (financial_status, fulfillment_status, gateway, product_type, etc.) at startup and injects them into the prompt, preventing the LLM from guessing filter values
- **JSON field support** — Handles Shopify's JSON columns (shipping_address, billing_address) with `->>` operator documentation, enabling queries like "average order value by country"
- **Conversation context** — Maintains a rolling window of the last 13 messages for follow-up questions ("now break that down by month")

## Live Demo

Available upon request — deployed with authentication.

---

*Part of the [NabCom](https://github.com/agentic-nabcom) portfolio*
