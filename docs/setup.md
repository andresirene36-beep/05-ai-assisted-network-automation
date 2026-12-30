
# Setup and Environment

## 1. Prerequisites

The following software and components are required:

- Linux operating system
- GNS3
- OpenCode AI
- Python 3
- uv Python package manager
- GNS3 MCP Adapter
- FastMCP

## 2. Tested Environment

| Component | Version / Details |
|---|---|
| Operating System | Linux Mint 22.3 |
| GNS3 | 2.2.61 |
| OpenCode | 2.6.7 |
| Python | 3.12.3 |
| uv | 0.14.0 |
| MCP Server | gns3-readonly |

## 3. GNS3 Environment

GNS3 provides the network simulation environment.

The GNS3 server must be running and accessible through its local API.

The project uses an existing BGP Internet Routing Lab containing Cisco IOSv routers and VPCS end devices.

## 4. MCP Server Configuration

The project uses a local Python-based read-only MCP server from the GNS3 MCP Adapter.

The server is launched through uv using the Python module:

`src.mcp_readonly`

The MCP server communicates with OpenCode through standard input/output (stdio).

## 5. OpenCode Integration

OpenCode is configured to launch the local MCP server using its MCP configuration.

Example configuration structure:

```json
{
  "mcp": {
    "gns3-readonly": {
      "type": "local",
      "command": [
        "/path/to/uv",
        "run",
        "--directory",
        "/path/to/GNS3-MCP-Adapter",
        "python",
        "-m",
        "src.mcp_readonly"
      ],
      "enabled": true
    }
  }
}
```

Replace the example paths with the actual paths on the host machine.

## 6. Verification

After configuring the integration:

1. Start the GNS3 server.
2. Ensure the intended GNS3 project is available.
3. Open OpenCode.
4. Confirm that the `gns3-readonly` MCP server is connected.
5. Ask OpenCode to list the available GNS3 MCP tools.
6. Perform read-only project and topology discovery tests.

## 7. Security Considerations

- Do not publish credentials, API keys or private configuration files.
- Keep the MCP server in read-only mode for this project.
- Do not expose private local paths or sensitive environment information unnecessarily.
- Device inspection must stop when the console safety check refuses a connection.

## 8. Important Note

This documentation describes the tested local integration. It does not claim that every GNS3 MCP operation or live Cisco IOS configuration retrieval has been successfully validated.
