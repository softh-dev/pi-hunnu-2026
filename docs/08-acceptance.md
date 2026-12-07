# 实践 08：会话 Markdown 导出功能验收

> 小组：第 12 组  
> 小组仓库：https://github.com/softh-dev/pi-hunnu-2026  
> 关联需求：[实践课 6 需求 Issue #1](https://github.com/softh-dev/pi-hunnu-2026/issues/1)  
> 运行说明：[07-session-markdown-export.md](07-session-markdown-export.md)

## 1. 固定版本

| 项目 | 完整提交号与说明 |
| --- | --- |
| 课程原版基线 | [`c3cc91632d0a1950fb122605b190233f2aa0006e`](https://github.com/softh-dev/pi-hunnu-2026/commit/c3cc91632d0a1950fb122605b190233f2aa0006e) |
| 功能交付版本 | [`fd5b264b7afec48e6e9697cf180e91d8a66db78c`](https://github.com/softh-dev/pi-hunnu-2026/commit/fd5b264b7afec48e6e9697cf180e91d8a66db78c)，包含 PR #5 序列化内核和 PR #6 导出路由 |
| 运行说明与截图合入版本 | [`ef0cd4e95527869bd29b56e47334326845a52bd7`](https://github.com/softh-dev/pi-hunnu-2026/commit/ef0cd4e95527869bd29b56e47334326845a52bd7)，对应 PR #7，只增加文档和验收图片 |

功能复现应检出功能交付版本的完整提交号，不以移动中的 `main` 代替。后续验收报告和文档修正不改变受验功能版本。

## 2. 验收分工与环境

- 真实 Pi 功能复验：成员 C（GitHub：`pupycyper`），不是序列化内核和导出路由的主要实现者。
- 功能复验时间：2026-12-06。
- 功能复验版本：`fd5b264b7afec48e6e9697cf180e91d8a66db78c`，课程版 Pi `1.5.2`。
- 启动方式：Windows PowerShell 中运行 `.\pi-test.bat`，直接运行小组仓库源码，不使用全局安装的 `pi`，不运行旧 `dist`。
- 功能复验原始记录：[PR #6 复核评论](https://github.com/softh-dev/pi-hunnu-2026/pull/6#issuecomment-7456311956)。
- 新目录确认：成员 C 在 [PR #8 确认评论](https://github.com/softh-dev/pi-hunnu-2026/pull/8#issuecomment-7486350908) 中说明，真实 Pi 复验使用独立的新检出目录 `D:\lab2\pi-hunnu-2026-acceptance`，检出版本为 `fd5b264b7afec48e6e9697cf180e91d8a66db78c`；验收期间只有生成的 `notes.md`、`out.md` 未跟踪文件，没有源码修改。
- 干净工作区技术复核：2026-12-07 在新的 Git 工作区检出 `ef0cd4e95527869bd29b56e47334326845a52bd7`，Node.js `v24.18.0`、npm `11.16.0`。该复核用于确认安装、构建、单测和 CLI 回归，不替代成员 C 的真实 Pi 界面验收。

`/export` 是内建命令，本功能不需要加载扩展。安装、启动、示例输入和预期结果见[运行说明第 3—6 节](07-session-markdown-export.md#3-环境要求)。

## 3. 正常用例：原版与小组版对比

操作均为在 Pi 交互界面中把当前会话导出到 `.md` 文件。

| 版本 | 实际结果 | 证据 |
| --- | --- | --- |
| 课程原版基线 | `/export notes.md` 虽显示导出路径，但生成文件首行为 `<!DOCTYPE html>`，实际仍是 HTML，不能得到 Markdown 交接记录 | [需求 Issue #1 的基线实测记录](https://github.com/softh-dev/pi-hunnu-2026/issues/1) |
| 小组功能交付版 | 导出的 Markdown 首行以 `# ` 开头，随后为 Session、Time、Cwd、Entries 四行元信息；包含 3 个 `## 用户`、5 个有内容的 `## 助手`、2 行 `- 工具调用`，不含 `<!DOCTYPE html>` | [PR #6 复核评论](https://github.com/softh-dev/pi-hunnu-2026/pull/6#issuecomment-7456311956)；截图 S-01、S-03 |

`/session` 统计的 Assistant 数量包含模型请求失败留下的空消息，Markdown 按约定跳过这些空消息，因此两者数量可以不同。本例 5 条有内容的助手回复与导出的 5 个 `## 助手` 一致。

## 4. 边界用例

| 编号 | 操作 | 实际结果 | 证据 |
| --- | --- | --- | --- |
| B-01 | 执行 `/export notes\a.md`，输出到不存在的子目录 | 自动创建 `notes` 目录并生成合法 Markdown，内容以 `# Session ...` 开头且带元信息 | 截图 S-04 |
| B-02 | `/new` 后立即执行 `/export empty.md` | 不报错；文件只含标题与四行元信息，没有用户或助手小节 | 截图 S-04、S-05 |
| B-03 | 以 UTF-8 读取包含中文的导出文件，检查换行 | 中文不乱码；文件使用 LF 换行，末尾一个换行 | 截图 S-03；序列化单测 |

`Entries` 统计当前分支的全部条目，包含非 message 条目；`/session` 的 Messages 只统计消息。空会话的 Entries 实测为 2、Messages 为 0，属于不同口径，不是计数错误。

## 5. 回归用例

| 编号 | 操作 | 实际结果 | 证据 |
| --- | --- | --- | --- |
| R-01 | 执行 `/export out.jsonl` | 首行含 `"type":"session"`，仍导出 JSONL | PR #6 复核评论 |
| R-02 | 执行 `/export out.html` | 首行为 `<!DOCTYPE html>`，仍导出 HTML | PR #6 复核评论 |
| R-03 | 执行 `/session` | Session Info 正常显示 Messages、Tokens 等统计 | 截图 S-01 |
| R-04 | 执行 `.\pi-test.bat --export "<会话文件>" cli-out.html` | 输出 `Exported to: cli-out.html`，文件首行为 `<!DOCTYPE html>`；CLI 仍只导出 HTML | 截图 S-06；本次干净工作区复核 |
| R-05 | 输入 `/ex` 查看命令面板 | `export` 描述包含 `.html/.jsonl/.md/.markdown` | 截图 S-07 |

## 6. 干净工作区技术复核

复核目录为新的 Git 工作区，未沿用带实践 04 插桩的旧目录。执行结果如下：

| 命令 | 实际结果 |
| --- | --- |
| `npm install --ignore-scripts` | 安装完成 |
| `npm run build` | 全部工作区包构建成功，退出码 0 |
| `.\pi-test.bat --version` | 输出 `1.5.2` |
| `cd packages/coding-agent; node "$(git rev-parse --show-toplevel)/node_modules/vitest/dist/cli.js" --run test/session-markdown.test.ts` | Test Files 1 passed，Tests 8 passed |
| `.\pi-test.bat --export packages/coding-agent/test/fixtures/session-markdown/sample-session.jsonl <临时输出.html>` | 输出 `Exported to: ...`，生成文件首行为 `<!DOCTYPE html>` |

## 7. 证据清单

- 功能实现 PR：[PR #5：序列化内核与单测](https://github.com/softh-dev/pi-hunnu-2026/pull/5)。
- 导出路由 PR：[PR #6：`/export` 支持 `.md` 与 `.markdown`](https://github.com/softh-dev/pi-hunnu-2026/pull/6)。
- 真实 Pi 复核：[成员 C 在 PR #6 的复核评论](https://github.com/softh-dev/pi-hunnu-2026/pull/6#issuecomment-7456311956)。
- 独立新目录确认：[成员 C 在 PR #8 的确认评论](https://github.com/softh-dev/pi-hunnu-2026/pull/8#issuecomment-7486350908)。
- 文档与截图 PR：[PR #7：运行说明与验收材料](https://github.com/softh-dev/pi-hunnu-2026/pull/7)。
- 运行说明与逐条用例：[07-session-markdown-export.md](07-session-markdown-export.md)。
- 七张运行截图：[docs/07-images](07-images/)，编号 S-01 至 S-07。

截图和导出示例如实使用构造会话；公开材料不写入 API Key、令牌或私人会话内容。

## 8. 验收结论

正常、边界、回归三类功能用例均有成员 C 的真实 Pi 运行记录，结果符合需求 Issue #1 的验收条件。干净工作区的安装、构建、版本检查、8 项序列化单测和 CLI HTML 回归也已通过。

功能交付版本 `fd5b264b7afec48e6e9697cf180e91d8a66db78c` 作为第 12 组实践 08 的固定验收版本。验收材料合入后，在需求 Issue #1 留下本报告和固定版本链接，将看板需求移至 Done，并以完成状态关闭需求 Issue。
