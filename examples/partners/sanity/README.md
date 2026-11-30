# Sanity Context with the OpenAI Agents SDK

Companion to the [Answer from Sanity content with the OpenAI Agents SDK](sanity_context_agents_sdk.ipynb) cookbook. Refer to the notebook for the technique and its trade-offs. This README covers the steps to run it.

From the repository root, change to this example directory:

```bash
cd examples/partners/sanity
```

## Prerequisites

- Python 3.10+
- An OpenAI API key
- A Sanity organization with Sanity Context, and:
  - a Context MCP endpoint URL, from the Context app in the Sanity Dashboard or `npx sanity@latest context mcp create`
  - an organization API token with the Context permission (Viewer), from Manage under your organization's API > Tokens

There's no sample data to load: the notebook reads your own endpoint. Its saved outputs come from a fictional store.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyter
cp .env.example .env   # then fill in the values
```

## Run

```bash
jupyter lab sanity_context_agents_sdk.ipynb
```

Run the cells top to bottom. Section 5 runs when `SANITY_CONTEXT_KB_MCP_URL` is set. Section 6 (`HostedMCPTool`) runs only when you set `RUN_HOSTED_MCP = True` in the setup cell, because it sends the Sanity token to OpenAI so its servers can call Sanity Context.

## Cost

Each question is one agent run, with one to four tool calls and two to four model calls. The notebook asks seven questions with the default settings. Sanity Context calls count toward your Sanity plan's usage.
