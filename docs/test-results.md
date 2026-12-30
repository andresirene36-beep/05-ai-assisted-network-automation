# Test Results

## Project: AI-Assisted Network Automation

**Environment:** OpenCode AI + GNS3 + MCP
**GNS3 Version:** 2.2.61
**MCP Server:** gns3-readonly

## Test Summary

| No. | Test | Result |
|---|---|---|
| 01 | MCP tool discovery | PASS |
| 02 | GNS3 project discovery | PASS |
| 03 | Network topology discovery | PASS |
| 04 | Detailed node metadata | PASS |
| 05 | Cisco IOS device inspection | BLOCKED SAFELY |

## Test Observations

### 1. MCP Tool Discovery

OpenCode successfully discovered all 10 registered GNS3 MCP tools.

### 2. GNS3 Project Discovery

OpenCode retrieved seven GNS3 projects and identified their project IDs and statuses.

### 3. Network Topology Discovery

OpenCode inspected the BGP lab and retrieved:
- 16 network nodes
- 10 QEMU router nodes
- 6 VPCS end devices
- 19 topology links
- Connected interface information

### 4. Detailed Node Metadata

OpenCode retrieved R1 metadata, including its node ID, node type, status, platform and console endpoint.

### 5. Cisco IOS Device Inspection

The `gns3_read_device_config` operation was blocked by the strict read-only safety check after an initial configuration dialog was detected.

No configuration was retrieved or modified.

The actual cause of the detected dialog remains unverified.

## Security Observations

- The current OpenCode integration uses a read-only MCP server.
- No configuration changes were performed during these tests.
- Device inspection stops when the console safety check rejects a connection.
- Successful live Cisco IOS configuration retrieval remains unverified.

## Overall Assessment

The project successfully demonstrates AI-assisted GNS3 project discovery, topology inspection and node metadata retrieval through MCP.

Live Cisco IOS configuration inspection remains a limitation requiring further validation.
