---
name: confluence-search
description: Search an internal Confluence instance from natural-language questions and answer with grounded summaries plus source links.
---

# Confluence Search

Use this skill when the user asks about internal wiki content, system docs, team process docs, or other Confluence knowledge.

## Prerequisites

Expect a credentials file such as `~/.confluence-credentials` that exports the values needed to call the API, for example:
- `CONFLUENCE_BASE_URL`
- `CONFLUENCE_AUTH_TYPE`
- `CONFLUENCE_TOKEN`

If credentials are missing, stop and tell the user exactly what is required.

## Workflow

1. Convert the user question into two or three focused search terms.
2. Use a one-off shell or Python command to call the Confluence search API.
3. Fetch the top relevant pages.
4. Summarize only what is relevant to the user question.
5. Include page titles and links in the answer.

## Guardrails

- Read only. Do not perform write operations.
- Prefer a small number of relevant pages over broad dumping.
- Quote sparingly and synthesize aggressively.
- If the top results are weak, refine the search terms once before giving up.
