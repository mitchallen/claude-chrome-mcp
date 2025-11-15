# Chrome DevTools MCP Server Setup

This project is configured with the Chrome DevTools MCP server, which integrates Chrome's debugging capabilities with Claude Code through the Model Context Protocol.

## Setup

The `.mcp.json` file in this project configures the Chrome DevTools MCP server:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"]
    }
  }
}
```

## Getting Started

1. **Restart Claude Code** - Restart your Claude Code session for the MCP server to be loaded
2. **Approve the server** - When Claude Code restarts, it will detect the MCP server and prompt you to approve it
3. **Test it** - Once approved, you can test it by asking Claude something like: "Please check the LCP of web.dev"

## Capabilities

Once activated, Claude will have access to Chrome DevTools capabilities including:

- Real-time verification of code changes in the browser
- Network and console error diagnosis
- User behavior simulation (navigation, form filling)
- Live DOM and CSS inspection
- Performance tracing and audits

## Example Test Results

Here's an example of testing the Chrome MCP server to verify all capabilities:

### Core Functionality
- **Configuration**: Verified `.mcp.json` is properly configured with `chrome-devtools-mcp@latest`
- **Page Management**: Successfully listed and managed browser pages
- **Navigation**: Navigated to multiple URLs (example.com, iana.org, web.dev)

### Interaction Capabilities
- **Snapshots**: Captured page structure via accessibility tree showing all elements with UIDs
- **Click Events**: Successfully clicked links and navigated between pages
- **Screenshots**: Captured visual screenshots of pages
- **Script Execution**: Ran JavaScript to extract page info (title, URL, userAgent)

### DevTools Features
- **Network Monitoring**: Listed network requests with status codes and resource types
- **Console Logging**: Successfully checked for console messages
- **Performance Tracing**: Ran comprehensive performance analysis on web.dev including:
  - Core Web Vitals (LCP: 736ms, CLS: 0.07)
  - Performance insights (LCP breakdown, render blocking, third-party impact)
  - Network dependency analysis
  - Caching recommendations

All MCP tools verified working correctly, enabling Claude to:
- Navigate and interact with web pages
- Inspect DOM structure and styles
- Monitor network activity
- Run performance audits
- Execute custom JavaScript
- Take screenshots and snapshots

## More Information

For complete tool documentation, refer to the [Chrome DevTools MCP tool reference](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md).
