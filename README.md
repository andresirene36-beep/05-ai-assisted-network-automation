
# AI-Assisted Network Automation with OpenCode and GNS3

## 1. Project Overview

This project demonstrates the integration of OpenCode AI with GNS3 through the Model Context Protocol (MCP).

The integration allows an AI assistant to retrieve network lab information, discover projects, inspect topology structures, identify network nodes and retrieve available device metadata through a local read-only MCP server.

The main objective is to explore how AI can support network engineering workflows through structured access to network simulation environments.

## 2. Project Objectives

- Integrate OpenCode AI with GNS3 using MCP.
- Discover and inspect GNS3 projects.
- Retrieve network topology and node information.
- Identify connections between network devices and interfaces.
- Retrieve available router metadata.
- Evaluate safe, read-only device inspection.
- Document the capabilities and limitations of AI-assisted network operations.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| OpenCode AI | AI coding and network engineering assistant |
| GNS3 | Network simulation platform |
| GNS3 MCP Adapter | Communication between AI and GNS3 |
| Model Context Protocol (MCP) | Tool integration interface |
| Python | MCP server implementation |
| Linux Mint | Host operating system |

## 4. System Architecture

OpenCode AI communicates with a local GNS3 read-only MCP server through standard input/output (stdio).

The MCP server retrieves information from the local GNS3 server API and makes the available operations accessible to OpenCode.

**Architecture flow:**

OpenCode AI → MCP (stdio) → GNS3 Read-Only MCP Server → GNS3 Server API → Network Lab

### Architecture Diagram

![AI-Assisted Network Automation Architecture](diagrams/architecture.png)

## 5. Implemented Capabilities

The current integration exposes 10 GNS3 MCP tools:

- Project discovery
- Project details retrieval
- Topology inspection
- Node discovery
- Link discovery
- Link details retrieval
- Node status inspection
- Device configuration inspection
- Template discovery
- GNS3 server version retrieval

## 6. Practical Demonstration

Testing was performed against an existing GNS3 BGP Internet Routing Lab.

The inspected project contained:

- 10 QEMU router nodes
- 6 VPCS end devices
- 19 topology links

OpenCode successfully discovered the project, retrieved its topology, identified connected interfaces and inspected R1 node metadata.

## 7. Security Approach

The current OpenCode integration uses a read-only MCP server.

The tests were performed without intentionally changing device configurations or starting and stopping GNS3 projects.

The device inspection operation includes a strict console safety check. If an initial configuration dialog is detected, the connection is refused rather than interacting with the dialog.

## 8. Test Results

| Test | Result |
|---|---|
| MCP tool discovery | PASS |
| GNS3 project discovery | PASS |
| Network topology discovery | PASS |
| Detailed node metadata | PASS |
| Cisco IOS configuration inspection | BLOCKED SAFELY |

The Cisco IOS configuration inspection test was blocked because an initial configuration dialog was detected. The actual cause remains unverified.

Successful live configuration retrieval has not yet been demonstrated.

See [Test Results](docs/test-results.md) for details.

## 9. Repository Structure

```text
05-ai-assisted-network-automation/
├── README.md
├── docs/
│   └── test-results.md
├── diagrams/
└── evidence/
    ├── 01-mcp-tools-discovery.txt
    ├── 02-gns3-project-discovery.txt
    ├── 03-topology-discovery.txt
    ├── 04-node-metadata.txt
    └── 05-device-inspection-safety-check.txt
```

## 10. Future Improvements

- Validate live Cisco IOS configuration retrieval.
- Improve device prompt detection and console handling.
- Explore AI-assisted network troubleshooting.
- Develop controlled network configuration workflows with explicit authorization.
- Explore network automation using Python and MCP.

## 11. Conclusion

This project demonstrates how OpenCode AI can interact with a GNS3 network simulation environment through MCP.

The practical tests confirm successful project discovery, topology inspection and node metadata retrieval. The project also demonstrates the importance of safety checks when integrating AI with network infrastructure.
