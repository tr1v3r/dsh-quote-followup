# dsh-quote-followup

[English](README.md) | 中文

[![npm version](https://img.shields.io/npm/v/dsh-quote-followup.svg)](https://www.npmjs.com/package/dsh-quote-followup)
[![license](https://img.shields.io/npm/l/dsh-quote-followup.svg)](LICENSE)
[![DSH Market](https://raw.githubusercontent.com/2BingLing/dsh-market/master/assets/readme/badge-listed-zh.svg)](https://dsh.market/)

一个仅支持 Web 的 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 插件：选中对话文本，将其追加到输入框，再进行针对性追问。

<p align="center">
  <img src="docs/assets/quote-followup-demo.gif" width="960" alt="划选对话片段，插入 DSH 原生引用 chip，再输入针对性追问">
</p>

<p align="center"><strong>划选、引用、继续追问。</strong></p>

## 功能

- 在 Web 对话区选中文本后显示浮动的 **❐ 引用** 按钮。
- 通过会话级输入接口将 DSH 原生对话引用 chip 追加到现有草稿，不覆盖已输入内容，也不直接读取 Lexical 私有节点注册表。
- chip 使用与 `@文件` / `@对话` 相同的 `ReferenceChipNode`、对话图标和业务色，可整体删除。
- chip 只展示摘录正文，引用语义由气泡图标表达，减少重复标签。
- 浮动按钮和发送时的引用框架跟随 DSH 当前语言。
- 选区两端属于同一 DSH 聊天行时，序列化引用附带对话轮次编号；跨消息选区保留摘录，但不标注归属不明的角色与轮次。
- 可连续引用多段内容；发送时由插件 codec 将各 chip 展开为模型可读的 Markdown 引用块。
- 通过 DSH 0.1.7 的 UI 会话适配器确定当前会话，同时兼容旧版会话列表的选中态；未取得会话 binding 时不会把引用作为无会话归属的文本插入。
- 旧版 DSH 缺少原生 chip 能力时，自动降级为纯文本引用。
- 输入框缺失或暂不可编辑时显示本地化提示，恢复原选区，便于重试引用。

本插件不再适配 TUI。

## 边界

这是一个 Web 客户端侧扩展。composer 和发送路径由浏览器 client 拥有：chip 只存在于 Lexical 编辑器中，模型只会看到发送时 codec 展开的 Markdown 引用块，永远不会看到 chip 本身，不涉及任何 host 侧插件接口。

chip 刻意只存文本：包含摘录正文、仅供显示的角色提示、可用的对话轮次编号和截断标记，不含全局 session-message 引用，因此在 compaction 折叠与会话轮转后依然有效。


## 安装

DSH 兼容范围通过顶层 `engines.dsh` 声明：`>=0.1.2-rc.1 <0.2.3-0`。支持 `0.2.2` 全部候选版本（已在 `0.2.2-rc.5` 的实际 Web 运行时验证）；`0.2.3` 及以上需单独验证。

```bash
dsh plugin --profile web add dsh-quote-followup
```

将 `dsh-quote-followup` 加入 Web profile 的 `dsh.profile.bundles`，然后重启 `dsh web`，让服务端重新生成启动时缓存的 client bundle。重启后还需刷新或重新打开此前一直未关闭的浏览器页；旧页面已经加载的 JavaScript 不会从新服务进程自动更新。

## 使用

1. 在对话消息中划选任意片段。
2. 点击 **❐ 引用**。
3. 如需补充，可继续选中并引用其他片段。
4. 在引用 chip 后输入追问并发送。

## 开发验证

```bash
npm test
```

回归测试覆盖新版与旧版会话选中态、无选中会话或 binding、精简的原生引用 chip、中英文 locale 切换、同消息与跨消息的来源判定、输入框缺失/不可编辑时的提示与重试、连续引用、已有草稿后的间距、codec 序列化、Firefox 文本降级路径，以及热替换后新版 client 接管旧按钮/单例状态。

可选的[真实 DSH Web 集成回归](https://github.com/tr1v3r/dsh-quote-followup/blob/master/test/integration/README.md)通过固定版本、已构建的 DSH 和 Chromium 加载插件，验证已有草稿、连续引用、撤销重做、会话隔离、发送序列化及 Host 驱动的不可写输入状态。

## 许可证

MIT
