# DocPilot — API Documentation Copilot

DocPilot is an AI-powered assistant that generates accurate, version-compatible, and verified API integration code using actual API documentation and OpenAPI specifications[cite: 2].

## Problem Statement

AI-generated code often relies solely on model memory and can use outdated API versions, incorrect endpoints, or invalid request formats[cite: 2]. Even when code appears right, it can fail at runtime and add debugging overhead[cite: 2]. DocPilot makes generated API code more accurate, reliable, and aligned with real documentation[cite: 2].

## Proposed Solution & How It Works

- **Documentation-Grounded Retrieval (RAG):** Retrieves relevant details from API documentation and OpenAPI specifications based on API version, endpoint, HTTP method, and query relevance[cite: 2].
- **Code & Reference Output:** Generates API code examples along with documentation references using the retrieved context[cite: 2].
- **Verification Mechanisms:** Applies syntax checking, schema validation, and sandboxed execution where possible to catch errors before presenting code to the developer[cite: 2].

## Tech Stack

- **Backend:** Python, FastAPI[cite: 2]
- **Frontend:** React[cite: 2]
- **AI & Retrieval:** Gemini API, ChromaDB[cite: 2]
- **Execution & Testing:** Docker (isolated execution), Pytest[cite: 2]

## Evaluation Plan

DocPilot will be compared against a base language model, supervised fine-tuning, and standard RAG across the following metrics:

- Endpoint correctness
- Code executability
- Version mismatch
- Schema compliance
- Response time[cite: 2]

## Goal

Move beyond basic code generation to produce code that is documentation-grounded, version-compatible, and verified wherever possible[cite: 2].
