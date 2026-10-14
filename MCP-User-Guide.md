The MCP (Model Context Protocol) is a standard way to give tools for LLMs.
Newelle supports both **HTTP streamable** MCP servers and **stdio** (local command) MCP servers.

### Adding a MCP server
You can easily add a MCP server by opening the settings, going in the "Tools" page and adding the server at the bottom.

<img width="641" height="576" alt="image" src="https://github.com/user-attachments/assets/3145c2bd-ade7-4e89-83f4-7b0a1cde5f1c" />

After that, the server and its tools will be added.
<img width="641" height="576" alt="image" src="https://github.com/user-attachments/assets/19dc7676-d397-4bc5-8529-5904edc3d560" />

### stdio MCP servers
stdio servers are launched as a local executable. Set the server type to **Stdio** and enter the executable separately from its arguments; for example, **Command** `python` with **Arguments** `-m my_mcp_server`. Optional environment variables are entered as a JSON object. The command field expands `~`. The Arguments field splits on whitespace; it does not interpret shell quoting, variables, or pipelines. Use absolute paths for directory arguments and account for this when an argument contains spaces.

When Newelle runs as a **Flatpak**, the command is executed **on the host system** through `flatpak-spawn`, so `npx`, `node`, `python`, etc. resolve against your machine just like outside the sandbox. This requires sandbox-escape permission. The shipped Flatpak manifest permits the host connection, but local overrides can disable it. If sandbox escape is unavailable, Newelle tries launching the command inside the sandbox instead.

If you prefer to run a stdio server as HTTP instead, you can bridge it following [this guide](https://thesof.medium.com/bridging-mcp-transports-turning-an-stdio-server-into-sse-and-the-other-way-around-da23a36e074a).

### Where to find MCP servers
- [mcpservers.org](https://mcpservers.org/)
- [MCP Market](https://mcpmarket.com/server)
- [Smithery](https://smithery.ai/)
