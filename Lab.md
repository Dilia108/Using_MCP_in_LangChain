GOAL: building a LangChain agent that needs to access external systems through MCP. 

What to do:

* Step 1: Setup and Installation => done

* Step 2: Connect to MCP Server => done

* Step 3: Load MCP Tools into LangChain

Connect to MCP server
Retrieve available tools
Convert to LangChain tool format (use langchain-mcp-adapters for automatic conversion)
Verify tools are accessible

Approach for step 3, need to use: MultiServerMCPClient.get_langchain_tools() for automatic conversion (recommended) and verify tools are properly loaded and accessible.

* Step 4: Create Agent with MCP Tools

Load MCP tools (from previous step)
Create LangChain agent with
create_agent
Test agent with MCP tools

Approach for step 4:Initialize LLM, Create a prompt that describes available MCP capabilities, Pass MCP tools to the agent, Test with queries that require MCP tool usage

* Step 5: Access MCP Resources, to provide context to the agent

List available resources using get_langchain_resources()
Read resource content using read_resource()
Use resources in agent context (add to prompt or use as context)

Approach for step 5:Resources provide read-only data for context, Can be included in agent prompts or used as background information, Useful for providing document context without requiring tool calls

* Step 6: Build a Complete MCP-Enabled Agent

Set up MCP client with the server
Load tools and resources
Create comprehensive agent
Test with real-world scenarios

Approach for step 6: Connect server and load their tools, Create agent with comprehensive prompt describing MCP capabilities, Test with various queries that exercise different MCP tools, disconnect MCP clients when done