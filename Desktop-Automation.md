This guide contains instructions, MCP Servers, and Extensions on how to configure desktop automations with specific Desktop Environments

## Gnome
For Gnome, there is [Gnome MCP Server](https://github.com/bilelmoussaoui/gnome-mcp-server).
This server provides tools for screenshots, window management, calendar, contacts, toggle management and much more.
Installation instructions:

**Warning**: If you are on Newelle <1.4.5, this is not supported on flatpak version. For native version you need to specify the full path `//home/user/.cargo/bin/gnome-mcp-server`.

1. If you are running the flatpak version ensure that [sandbox escape is enabled](https://github.com/qwersyk/Newelle#permission) 
1. Install Gnome MCP server (Follow instructions [here](https://github.com/bilelmoussaoui/gnome-mcp-server))
2. Go to Newelle's settings
3. Go in the "Tools" section
4. Scroll down to MCP servers
5. Expand "Add Server"
6. Select "Stdio" as server type
7. put `~/.cargo/bin/gnome-mcp-server` as executable path, leave the rest blank

<img width="631" height="568" alt="image" src="https://github.com/user-attachments/assets/2bfae276-9af4-4628-84cf-4514c5e12ea6" />


8. Add server

The AI will now have new tools to interact with the Gnome Desktop.
<img width="645" height="698" alt="image" src="https://github.com/user-attachments/assets/f196cb9b-cb34-4d91-bfb6-5cc8e9c98230" />

