
# System Architecture

## 1. Overview

The project integrates OpenCode AI with GNS3 through a locally running, read-only Model Context Protocol (MCP) server.

This architecture provides a controlled interface through which the AI assistant can request information from the GNS3 environment.

## 2. Architecture Components

### OpenCode AI
The AI assistant used to discover and invoke available GNS3 MCP tools through natural-language requests.

### MCP Client
OpenCode communicates with the MCP server using the standard input/output (stdio) transport.

### GNS3 Read-Only MCP Server
A local Python-based MCP server that exposes GNS3 operations as tools.

### GNS3 Server API
The local GNS3 API provides project, topology, node, link and other simulation environment information.

### GNS3 Network Lab
The network simulation environment containing routers, end devices and topology connections.

## 3. Communication Flow

1. The user submits a network-related request to OpenCode AI.
2. OpenCode selects an appropriate available MCP tool.
3. The MCP request is sent to the local server through stdio.
4. The MCP server communicates with the GNS3 Server API.
5. GNS3 returns the requested information.
6. The MCP server returns the result to OpenCode.
7. OpenCode presents the retrieved information to the user.

## 4. Architecture Diagram

```text
+----------------------+
|       User           |
+----------------------+
           |
           v
+----------------------+
|     OpenCode AI      |
|    MCP Client        |
+----------------------+
           |
           | stdio
           v
+----------------------+
| GNS3 Read-Only MCP   |
|       Server         |
|   (Python / FastMCP) |
+----------------------+
           |
           | GNS3 API
           v
+----------------------+
|     GNS3 Server      |
+----------------------+
           |
           v
+----------------------+
|    GNS3 Network Lab  |
|                      |
|  Routers and VPCS    |
|  Nodes and Links     |
+----------------------+
```

## 5. Security Design

The current integration is designed for read-only network inspection.

- No topology creation or modification tools are exposed through the current MCP server.
- Device inspection uses a strict console safety check.
- Device inspection is refused when the safety check detects an initial configuration dialog.
- No configuration-writing workflow is included in the current integration.

## 6. Current Limitations

- Successful live Cisco IOS configuration retrieval remains unverified.
- Device console prompt detection requires further validation.
- The current integration does not provide configuration deployment or automated device changes.

## 7. Summary

The architecture demonstrates how an AI assistant can access network simulation information through a controlled MCP integration while keeping network configuration changes outside the current workflow.
