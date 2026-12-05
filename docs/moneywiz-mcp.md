# 把 MoneyWiz 自带的 MCP 接进 Claude Code

MoneyWiz（Standard 或 Premium 订阅）自带一个只读的 MCP 连接器，余额、收支、分类这些数字由 MoneyWiz 自己算，和 App 界面一致。账单插件查数据时，会话里有名为 `moneywiz` 的 MCP 就用它，没有就读数据库。

MoneyWiz「偏好设置 > AI Connections」官方只支持 Claude 桌面版和 Codex，下面是接进 Claude Code 的办法。插件本身不写这些步骤：连接值只能通过命令行参数交给连接程序，插件的凭证规范不允许插件经手它。

**拿到连接值就能读全部账目。**下面的命令都在你自己的终端里执行，不要贴进对话，也不要在 Claude Code 里用 `!` 运行（输出会进对话记录）。

## 步骤

1. **在 Claude 桌面版完成配对。**MoneyWiz「偏好设置 > AI Connections」里连接 Claude，桌面版会弹出扩展安装页，装上就完成了配对。如果组织设置禁用了自定义扩展，先临时放开，装完可以再关上。配对完成后，桌面版不用一直开着。

2. **注册到 Claude Code。**在终端里进入账单工作目录（插件启用的那个目录）执行。命令从桌面版扩展里读出连接值，注册成只在这个目录可用的 `moneywiz`：

   ```bash
   V=$(plutil -extract server.mcp_config.args.2 raw -o - "$HOME/Library/Application Support/Claude/Claude Extensions/local.mcpb.silverwiz-llc.moneywiz/manifest.json") && claude mcp add -s local moneywiz -- /Applications/MoneyWiz.app/Contents/Helpers/MoneyWizConnector.app/Contents/MacOS/moneywiz-mcp --connection "$V" >/dev/null && unset V && echo 已添加
   ```

   以前注册过的，先执行 `claude mcp remove -s local moneywiz` 再注册。

3. **重连。**回到 Claude Code 运行 `/mcp`，选 moneywiz 点 Reconnect，或者重开会话。

4. **删掉临时扩展包。**点「连接」时，MoneyWiz 会在自己的临时目录留一个扩展包，里面是明文的连接值：

   ```bash
   rm -rf ~/Library/Containers/com.moneywiz.personalfinance/Data/tmp/MoneyWiz-MCP-*
   ```

## 用的时候要知道

- **MoneyWiz 要在运行。**只关窗口没关系；⌘Q 退出后 MCP 就用不了，报错是 "still preparing this data … longer than 15 seconds"，这句话有误导性，实际原因是 MoneyWiz 没开。
- **在 MoneyWiz 里每点一次「连接」，都会生成新的连接值，旧的立即作废**，报错是 "This connection was turned off in MoneyWiz"。这时要从第 1 步重来：在桌面版装新的扩展完成配对，再重新注册。
- **连接值存在哪**：明文存在 Claude Code 的配置 `~/.claude.json` 里；MCP 运行时，它也会出现在连接程序的命令行参数里，`ps` 看得到。
- **查状态用 `/mcp`。**不要用 `claude mcp get` 或 `claude mcp list`，它们会把连接值打印出来。
- **`/mcp` 重连不会结束旧的连接程序进程**，可能留下残余进程。要找它，只看进程号，不要显示命令参数。

不接也没关系：插件每个会话第一次查数据时会提醒一次，你不想接，它就读数据库，结果一样能用。
