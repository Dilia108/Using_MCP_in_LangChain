# Step 4
Agent created with MCP tools.
Bound tools: ['search_docs_by_lang_chain', 'query_docs_filesystem_docs_by_lang_chain']

Test query:
Using the LangChain docs, what is the recommended way to create an agent with MCP tools?

Agent response:
To create an agent using MCP (Model Context Protocol) tools in LangChain, you can follow these steps:

1. **Create a Configuration File**: You need to create a `.mcp.json` file at the root of your project. This file will define the MCP servers and their configurations. The format follows the Claude Desktop convention. Here’s an example configuration:

   ```json
   {
       "mcpServers": {
           "docs-langchain": {
               "type": "http",
               "url": "https://docs.langchain.com/mcp"
           }
       }
   }
   ```

2. **Launch the CLI**: After creating the configuration file, you can launch the Deep Agents CLI using the command:

   ```bash
   deepagents
   ```

   On startup, the CLI will automatically discover your `.mcp.json` file, spawn each configured server, and print a confirmation message indicating that the MCP tools have been loaded.

3. **Using the Tools**: Once the agent is running, it can use the tools defined in the MCP servers for the duration of the session. The sessions are kept alive, meaning that the servers are not restarted between tool calls.

4. **Auto-discovery of Configurations**: The CLI automatically searches for `.mcp.json` files in standard locations, so you don't need to specify flags. Just place the config file in the appropriate directory, and it will be picked up.

5. **Multiple Servers**: You can configure multiple MCP servers in the `.mcp.json` file. Tools from all configured servers will be merged and available to the agent.

For more detailed information, you can refer to the [MCP tools documentation](https://docs.langchain.com/oss/javascript/deepagents/cli/mcp-tools) for JavaScript or the [MCP tools documentation](https://docs.langchain.com/oss/python/deepagents/cli/mcp-tools) for Python.
