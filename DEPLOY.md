# 部署到另一台电脑（Windows + UE 5.9 + DSH）

适用条件：**DSH Desktop 与 UE 5.9 安装在同一台 Windows 电脑**，通过本机回环地址连接。已验证 DSH `0.3.0-rc.2` 和 `0.4.0-rc.1` 连接 UE 5.9。

仓库地址：<https://github.com/ItsRain-Gu/dsh-unreal-mcp>

## 1. 虚幻引擎设置

1. `Edit > Plugins`：启用 **Unreal MCP**、**All Toolsets**（以及在助手面板里用 DSH 时的 **Unreal Assistant**），按提示重启编辑器。
2. `Edit > Editor Preferences > Agentic Workflows > Model Context Protocol`：保持
   - Auto Start Server：开
   - Server Port Number：`8000`
   - Server URL Path：`/mcp`
   - Other Allowed Origins：留空
3. 确认只监听本机：`netstat -ano | findstr :8000` 应只显示 `127.0.0.1:8000`。
   该服务无身份验证，不要开防火墙入站、端口转发或反向代理。

## 2. DSH Desktop 直接用 MCP 控制 UE

1. 在新电脑安装 DSH Desktop 0.3.x 或 0.4.x，登录 DeepSeek 账号。DSH 0.4 用户请使用插件 1.0.1 或更高的兼容版本。
2. 在新电脑上 clone 或下载本仓库，得到 `dsh-unreal-mcp` 文件夹（本包即配置型 bundle，不需要 `pnpm install`）。
3. DSH 的 **Plugins > Add plugin** 选择 `dsh-unreal-mcp` 文件夹，启用 **虚幻引擎 MCP / Unreal Engine MCP**。
4. 测试：在 DSH 里让它调用 `mcp__unreal-mcp__list_toolsets`。
5. 如果 UE 改了端口或路径：编辑本目录 `cordis.patch.yml` 里的 `url`，然后在 Plugins 里关闭再启用该插件（或重启 DSH）。
6. 如果启动 DSH 时 UE 还没开：DSH 仍会启动并自动重试；连续失败后，打开编辑器，再重新启用插件或重启 DSH。

## 3. 在虚幻助手面板里运行 DSH（可选，ACP 方式）

1. 找到 DSH Desktop 自带的启动器：`<DSH 安装目录>\resources\runtime\cli\bin\dsh.cmd`。可先在终端运行 `dsh.cmd --version` 确认。
2. UE 里打开 `Edit > Editor Preferences > General > Unreal Assistant`：
   - External Agent：`Custom`
   - 勾选 **Use External Agent**
   - Custom Agent Command：填上面的 `dsh.cmd` 完整路径
   - Custom Agent Arguments：`--profile acp`
3. 打开 **Assistant** 面板，首次会弹出运行该命令的确认，点 **Allow**，然后在面板里选该 Agent 并对话。
4. 首次运行会自动创建 `%USERPROFILE%\.dsh\profiles\acp`。如果提示模型或登录错误，先在 DSH Desktop 登录；**不要**把 API Key 写进 UE 的命令或参数字段（会显示在面板和日志里）。

## 4. 网络与限制

- 这套集成只在本机回环上工作。若 DSH 与 UE 不在同一台电脑，UE MCP 没有认证且默认只绑定 `127.0.0.1`，不能直接改成局域网；不要暴露 8000 端口。可改用远程桌面到 UE 那台电脑，或把 DSH 与 UE 装在同一台机器。
- 助手面板的 `Custom` ACP 智能体由 UE 在本机启动，因此也必须和 UE 在同一台电脑。
- UE 的 Unreal Assistant 设置属于当前用户/项目，换电脑后需要重新填；DSH 的插件也需要在新电脑重新安装。
- 登录凭据不要复制，在新电脑上重新登录 DSH。
- 插件 1.0.1 声明的 DSH 兼容范围为 `^0.3.0-rc.2 || ^0.4.0-rc.1`。如果升级到 DSH 0.4 后仍提示插件 1.0.0 不兼容，请在插件管理器中更新并重新启用插件。
