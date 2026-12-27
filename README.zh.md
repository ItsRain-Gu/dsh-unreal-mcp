# DSH Unreal MCP

一个纯配置的 [DeepSeek Harness（DSH）](https://github.com/deepseek-ai/deepseek-harness) bundle，用来把 DSH 连接到 **Unreal Engine 5.9** 内置的 Unreal MCP 服务器。

![DSH 通过本地 Unreal MCP 服务器连接虚幻编辑器](docs/preview.svg)

**非官方项目。** 与 Epic Games、DeepSeek 无关联，也未获其背书。Unreal Engine 是 Epic Games 的商标。

## 它做什么

- 在 DSH 中注册一条 MCP 客户端配置，指向 `http://127.0.0.1:8000/mcp`。
- 把虚幻编辑器的工具集通过 DSH 暴露为 `mcp__unreal-mcp__*` 工具。服务器默认启用工具搜索，因此最初看到的工具是 `list_toolsets`、`describe_toolsets`、`describe_tools` 和 `call_tool`。
- 复用 DSH 自带的 `@deepseek-ai/dsh-mcp-client`。这个包没有运行时代码，也没有依赖。

它**不包含** Unreal Engine、Unreal MCP 插件或 DSH 本身；实际的编辑器工具和连接由它们提供。

## 前置条件

- Unreal Engine 5.9（该版本的 Unreal MCP 是实验特性）
- 打开 Unreal Editor，并启用 **Unreal MCP** 和 **All Toolsets** 插件
- Unreal MCP 服务器监听在 `http://127.0.0.1:8000/mcp`（默认）
- DSH Desktop 0.3.x 或 0.4.x，包括 `0.3.0-rc.2` 和 `0.4.0-rc.1`
- DSH 和 Unreal Editor 在同一台电脑上。该服务器没有身份验证，不适合远程使用。

## 安装

**从 1.0.0 升级到 1.0.1** 时，如果通过 npm 安装，请在 DSH 插件管理器里更新，或在下方安装命令的包名末尾加上 `@latest`。如果从本地目录安装，请拉取最新代码或替换解压目录。重新加载后确认插件已启用，无需跳过版本检查。

1. clone 或下载本仓库，必要时解压：
   ```sh
   git clone https://github.com/ItsRain-Gu/dsh-unreal-mcp.git
   ```
2. 在 DSH 打开 **Plugins > Add plugin**，选择仓库文件夹（包含 `package.json` 的目录）。
3. 启用 **虚幻引擎 MCP** / **Unreal Engine MCP**。
4. 确认 Unreal Editor 正在运行且服务器已启动。然后在 DSH 里让它调用 `mcp__unreal-mcp__list_toolsets`，或直接说“列出可用工具集”。

如果 DSH 比编辑器先启动，DSH 仍会启动并自动重试连接。连续失败后，打开编辑器并重新加载插件（关闭再启用），或重启 DSH。

### 通过 npm 安装

包已发布为 `@itsraingu/dsh-unreal-mcp`。如果你有 DSH CLI，可以安装到 profile：

```sh
dsh plugin --profile desktop add @itsraingu/dsh-unreal-mcp
```

也可以在 DSH 的插件管理器里用包名安装 `@itsraingu/dsh-unreal-mcp`。如果之前装过本地目录版本，请先移除旧版本；两个版本注册的 MCP 服务器名都是 `unreal-mcp`。

### 修改端口或 URL

服务器地址在 [`cordis.patch.yml`](cordis.patch.yml) 中：

```yaml
url: http://127.0.0.1:8000/mcp
```

如果你在 **Edit > Editor Preferences > Agentic Workflows > Model Context Protocol** 里改了 Unreal MCP 的端口或路径，同步更新这个 URL，然后重新加载插件或重启 DSH。

## 验证

在 DSH 中调用 `mcp__unreal-mcp__list_toolsets`。启用 **All Toolsets** 后，结果中会包含 `BlueprintToolsets.BlueprintToolset` 和 `BlueprintToolsets.BlueprintDslToolset` 等工具集。工具前缀由 patch 中的 `serverName: unreal-mcp` 决定。

这个 patch 将单次 MCP 工具调用超时设为 180 秒，并开启了自动重连。Unreal MCP 服务器一次只处理一个工具调用，请避免并发重叠调用。

## 安全提醒

- Unreal MCP 默认只绑定 `127.0.0.1`，并且**没有身份验证**。
- 不要把 8000 端口暴露到网络，不要做端口转发、反向代理或内网穿透。不必要时 **Other Allowed Origins** 保持为空。
- 工具可以修改编辑器状态和项目资产（包括蓝图）。请检查你给 DSH 智能体的操作和权限。

## 兼容性与维护

- Unreal MCP 在 Unreal Engine 5.9 中属于实验特性；不同引擎版本之间，设置、工具和协议行为都可能变化。
- 兼容范围为 `^0.3.0-rc.2 || ^0.4.0-rc.1`。实测 DSH `0.4.0-rc.1` 自带的 MCP 客户端成功注册了上述 4 个工具，调用 `list_toolsets` 可获取 UE 5.9 的蓝图工具集。
- 如果 Epic Games 后续在 Unreal MCP 的客户端设置中原生支持 DSH，这个 bundle 可能就不再需要。

## 相关

- [Unreal MCP 官方文档](https://dev.epicgames.com/documentation/zh-cn/unreal-engine/unreal-mcp-in-unreal-editor)
- 完整的 Windows 部署步骤（包含在 Unreal Assistant 面板里以自定义 ACP 智能体运行 DSH 的可选方案）见 [DEPLOY.md](DEPLOY.md)。

## 许可证

[MIT](LICENSE)
