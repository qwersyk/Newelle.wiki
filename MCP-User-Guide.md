The MCP (Model Context Protocol) is a standard way to give tools for LLMs. 
Newelle only supports HTTP streamable MCP servers.

### Adding a MCP server
You can easily add a MCP server by opening the settings, going in the "Tools" page and adding the server at the bottom.
 
<img width="641" height="576" alt="image" src="https://github.com/user-attachments/assets/3145c2bd-ade7-4e89-83f4-7b0a1cde5f1c" />

After that, the server and its tools will be added.
<img width="641" height="576" alt="image" src="https://github.com/user-attachments/assets/19dc7676-d397-4bc5-8529-5904edc3d560" />

### Converting stdio MCP servers to HTTP servers
Because of flatpak constraints, we can only support HTTP.
Follow [this guide](https://thesof.medium.com/bridging-mcp-transports-turning-an-stdio-server-into-sse-and-the-other-way-around-da23a36e074a).

### Where to find MCP servers
- [mcpservers.org](https://mcpservers.org/)
- [MCP Market](https://mcpmarket.com/server)
- [Smithery](https://smithery.ai/)