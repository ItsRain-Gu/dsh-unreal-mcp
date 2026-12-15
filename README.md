# DSH Unreal MCP

A configuration-only [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness) bundle that connects DSH to the built-in Unreal MCP server in **Unreal Engine 5.9**.

![DSH connected to Unreal Editor through the local Unreal MCP server](docs/preview.svg)

**Unofficial project.** Not affiliated with or endorsed by Epic Games or DeepSeek. Unreal Engine is a trademark of Epic Games.

## What it does

- Registers a DSH MCP client entry that points at `http://127.0.0.1:8000/mcp`.
- Exposes Unreal Editor's toolsets to DSH as `mcp__unreal-mcp__*` tools. The server uses tool search by default, so the first tools are `list_toolsets`, `describe_toolsets`, `describe_tools`, and `call_tool`.
- Reuses DSH's built-in `@deepseek-ai/dsh-mcp-client`. This package has no runtime code and no dependencies.

It does **not** include Unreal Engine, the Unreal MCP plugin, or DSH itself. Those provide the actual editor tools and the connection.

## Requirements

- Unreal Engine 5.9 (Unreal MCP is experimental in this release)
- Unreal Editor running with the **Unreal MCP** and **All Toolsets** plugins enabled
- The Unreal MCP server listening at `http://127.0.0.1:8000/mcp` (default)
- DSH Desktop 0.3.x, verified with `0.3.0-rc.2`; the bundle declares `engines.dsh: ^0.3.0-rc.2`
- DSH and Unreal Editor on the same machine. The server has no authentication and is not designed for remote use.

## Install

1. Clone or download this repository, then extract it if needed:
   ```sh
   git clone https://github.com/ItsRain-Gu/dsh-unreal-mcp.git
   ```
2. In DSH, open **Plugins > Add plugin** and select the repository folder (the folder containing `package.json`).
3. Enable **Unreal Engine MCP** (or **虚幻引擎 MCP**).
4. Make sure Unreal Editor is running with the server started. Then ask DSH to call `mcp__unreal-mcp__list_toolsets` (or simply "list the available toolsets").

If DSH starts before the editor, it still starts and retries the connection. After repeated failures, start the editor and reload the plugin (toggle it off/on) or restart DSH.

### From npm

The package is published as `@itsraingu/dsh-unreal-mcp`. If you have the DSH CLI available, install it into your profile with:

```sh
dsh plugin --profile desktop add @itsraingu/dsh-unreal-mcp
```

You can also install `@itsraingu/dsh-unreal-mcp` by package name through DSH's plugin manager. If you previously installed a local checkout, remove that copy first; both register the MCP server name `unreal-mcp`.

### Changing the port or URL

The server URL is set in [`cordis.patch.yml`](cordis.patch.yml):

```yaml
url: http://127.0.0.1:8000/mcp
```

If you change the Unreal MCP port or path in **Edit > Editor Preferences > Agentic Workflows > Model Context Protocol**, update this URL to match, then reload the plugin or restart DSH.

## Verify

Call `mcp__unreal-mcp__list_toolsets` from DSH. With **All Toolsets** enabled, the result includes toolsets such as `BlueprintToolsets.BlueprintToolset` and `BlueprintToolsets.BlueprintDslToolset`. The tool prefix comes from `serverName: unreal-mcp` in the patch.

The patch sets a 180-second timeout per MCP tool call and enables reconnection. The Unreal MCP server processes tool calls one at a time, so avoid overlapping calls.

## Security

- Unreal MCP is local-only by default, binds to `127.0.0.1`, and has **no authentication**.
- Do not expose port 8000, add port forwarding, or set up a reverse proxy or tunnel. Keep **Other Allowed Origins** empty unless you fully understand the risk.
- Tools can modify editor and project state, including assets and Blueprints. Review the actions and permissions you give your DSH agent.

## Compatibility and maintenance

- Unreal MCP is experimental in Unreal Engine 5.9; settings, tools, and protocol behavior may change between engine versions.
- This bundle declares `engines.dsh: ^0.3.0-rc.2`. Newer DSH releases outside that range may require updating the range and re-verifying the bundle.
- If Epic Games later supports DSH natively in its Unreal MCP client settings, this bundle may become unnecessary.

## Related

- [Unreal MCP documentation](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor)
- A complete Windows walkthrough, including the optional route of running DSH inside the Unreal Assistant panel as a custom ACP agent, is in [DEPLOY.md](DEPLOY.md) (Chinese).

## License

[MIT](LICENSE)
