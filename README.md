# LAB | Using MCP in LangChain

This project shows how to connect LangChain to an MCP server and use the loaded tools and resources inside an agent.

## What is included

- `Lab.md`: lab instructions and step breakdown
- `MCP_LangChain.ipynb`: notebook implementation of the lab
- `Agent created with MCP tools.md`: saved output from step 4
- `Output_MCP-eneabled_agent.md`: saved output from the initial agent testing
- `Output_realistic_examples.md`: saved output from agent with realistic examples

## What the notebook does

1. Installs the required packages
2. Connects to the LangChain MCP server
3. Loads MCP tools into LangChain
4. Creates an agent that can use those tools
5. Loads MCP resources and turns them into context
6. Builds a complete MCP-enabled agent and tests it with realistic prompts

## Key APIs used

- `MultiServerMCPClient`
- `get_tools()`
- `get_resources("langchain-docs")`
- `create_agent()`
- `agent.ainvoke()`
- `load_mcp_tools(session)`
- `load_mcp_resources(session)`

## Project goal

The goal of this lab is to build a LangChain agent that can:

- use external MCP tools
- read MCP resources for context
- answer documentation questions with live, server-backed information

## Current implementation notes

- The notebook uses the LangChain documentation MCP server at `https://docs.langchain.com/mcp`
- Tool calls are handled asynchronously
- Step 6 uses a dedicated MCP session so tools and resources are loaded and cleaned up in one complete flow

## How to run

1. Open `MCP_LangChain.ipynb`
2. Make sure `.env` contains `OPENAI_API_KEY`
3. Run the cells from top to bottom
4. Review the printed test outputs for steps 4, 5, and 6

## Expected result

The final agent should be able to:

- answer LangChain documentation questions
- search documentation content through MCP tools
- inspect MCP resources
- summarize resource content

Disconnect when is done

## Note

- If the MCP server is unreachable, tool/resource loading will fail early with a clear error.
