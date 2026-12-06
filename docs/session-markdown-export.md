# 会话 Markdown 导出：运行说明与验收清单

> 适用作业：实践 07｜使用 GitHub Projects 协作开发 Pi Agent
> 小组仓库：https://github.com/softh-dev/pi-hunnu-2026
> 关联需求：[#1 实践课6：Pi Agent已有功能分析与需求设计 [12组]](https://github.com/softh-dev/pi-hunnu-2026/issues/1)
> 关联任务：[#4 编写导出功能运行说明与验收清单](https://github.com/softh-dev/pi-hunnu-2026/issues/4)
> 需求分析：[docs/06-requirement-analysis.md](06-requirement-analysis.md)

## 1. 这个功能是什么

在 Pi 的交互界面里，`/export` 的输出路径以 `.md` 或 `.markdown` 结尾时，会把当前会话导出为一份可读的 Markdown 交接记录，可以直接放进仓库、在 GitHub 上阅读和 diff。

| 命令 | 结果 |
| --- | --- |
| `/export notes.md` 或 `/export notes.markdown` | 导出 Markdown（本次新增） |
| `/export out.jsonl` | 导出 JSONL（行为不变） |
| `/export out.html` 或不带参数 `/export` | 导出 HTML（行为不变） |

本次交付范围：只增加 TUI 内 `/export` 对 `.md` / `.markdown` 的支持。无参数 `/export` 仍默认导出 HTML，命令行 `--export` 仍只导出 HTML。不导出 thinking、工具结果全文、token 与费用明细。

## 2. 版本信息

| 项 | 值 |
| --- | --- |
| 基线提交号 | `c3cc91632d0a1950fb122605b190233f2aa0006e`（2026-11-15，`feat(p2): ordered file pills in the composer, files marked in place for the model`） |
| 交付提交号 | `<实践 08 时填入>` |
| 本文用例验证所用的 main 提交 | `fd5b264b7`（已包含 PR #5 序列化内核与 PR #6 导出路由） |
| 课程版 Pi 版本 | `1.5.2`（`.\pi-test.bat --version`） |

## 3. 环境要求

| 项 | 要求 |
| --- | --- |
| 操作系统 | Windows，使用 PowerShell |
| Node.js | 课程要求 `>= 22.19`，建议 `v24.x` |
| npm | 随 Node 安装，`npm --version` 能输出版本即可 |
| Git | 能 clone 小组仓库 |
| 模型与密钥 | 交互验证需要一个可用的模型 API Key，由使用者自行在本机配置 |

检查命令：

```powershell
node --version
npm --version
git --version
```

## 4. 安装、构建与启动

在一个全新的目录里执行：

```powershell
git clone https://github.com/softh-dev/pi-hunnu-2026.git
cd pi-hunnu-2026
npm install --ignore-scripts
npm run build
.\pi-test.bat --version
```

`--version` 应输出 `1.5.2`。

启动交互界面：

```powershell
.\pi-test.bat
```

说明：

- `.\pi-test.bat` 会调用 `pi-test.ps1`，用 `node` 直接运行 `packages/coding-agent/src/cli.ts`，也就是小组仓库里的源码。验证必须用它启动，不能用全局的 `pi` 命令代替。
- 不要用 `node packages\coding-agent\dist\cli.js` 启动来验证。`dist` 是构建产物，如果在拉取最新代码后没有重新构建，里面没有 `.md` 分支，`.md` 会被当成 HTML 导出，得到“改了后缀的 HTML”。
- 启动后可能提示有新版本（例如 `Update Available`），请忽略，不要执行 `pi update`，否则验证的就不再是课程版 1.5.2。
- API Key 通过环境变量或 Pi 自带的登录方式配置，只在自己的终端里设置。不要写进文档、命令历史截图、PR 或 Issue。

## 5. 扩展加载说明

`/export` 是 Pi 的内建斜杠命令，本功能直接改在内建命令里，**不需要加载任何扩展**，也不需要额外配置。在命令面板里输入 `/ex`，应能看到 `export` 的描述包含 `.html/.jsonl/.md/.markdown`。

## 6. 示例

### 6.1 导出 Markdown

在 Pi 里与模型进行几轮对话（其中包含工具调用），然后输入：

```
/export notes.md
```

状态行会显示导出的绝对路径，例如 `Session exported to: D:\lab2\pi-hunnu-2026\notes.md`。退出 Pi 后查看：

```powershell
Get-Content .\notes.md -Encoding UTF8 -TotalCount 12
```

> PowerShell 5.1 默认按系统编码读文件，不加 `-Encoding UTF8` 时中文会显示为乱码。文件本身是 UTF-8，没有损坏。

### 6.2 输出格式

```markdown
# Session <会话 id>

- Session: <会话 id>
- Time: <创建时间，ISO 格式>
- Cwd: <启动时的工作目录>
- Entries: <分支条目数>

## 用户

<用户消息文本>

## 助手

<助手回复文本>

- 工具调用：read {"limit":50,"offset":1,"path":"package.json"}
```

格式规则：

1. 第一行是一级标题，默认为会话名；没有会话名时为 `Session <id>`。
2. 标题后紧跟四行元信息：`Session`、`Time`、`Cwd`、`Entries`。
3. 按顺序输出用户消息（`## 用户`）和助手消息（`## 助手`），文本原样保留段落换行。
4. 助手消息中的每个工具调用输出一行 `- 工具调用：<名称> <JSON 参数>`，参数超过 200 字符时截断并追加 `…`。
5. 跳过 thinking、工具结果、用量、模型切换等非消息条目；内容为空的消息不输出。
6. 文件为 UTF-8 编码、LF 换行、末尾恰好一个换行；输出目录不存在时自动递归创建。

## 7. 验收用例

每条用例包含操作、预期结果与证据位置。“证据位置”指本文所在 PR 的描述与评论，以及 [PR #6 上的复核评论](https://github.com/softh-dev/pi-hunnu-2026/pull/6#issuecomment-7456311956)。

### 7.1 正常用例

| 编号 | 操作 | 预期结果 | 证据位置 |
| --- | --- | --- | --- |
| N-01 | 构造含 3 条用户消息、2 次工具调用的会话，执行 `/session` 记录数字，再执行 `/export notes.md`，退出后检查文件 | 生成 `notes.md`；首行以 `# ` 开头；有 3 个 `## 用户`；`## 助手` 的数量等于内容非空的助手回复数；有 2 行 `- 工具调用`；不含 `<!DOCTYPE html>` | PR #6 复核评论；本文 PR 描述中的截图 S-01、S-02 |

检查命令：

```powershell
Get-Content .\notes.md -Encoding UTF8 -TotalCount 1
(Select-String .\notes.md -Pattern '^## 用户').Count
(Select-String .\notes.md -Pattern '^## 助手').Count
(Select-String .\notes.md -Pattern '^- 工具调用').Count
Select-String .\notes.md -Pattern '<!DOCTYPE html>'
```

最后一条应没有任何输出。

已记录的实测结果（2026-12-06，main 在 `fd5b264b7`，Pi 1.5.2）：首行为 `# Session 01a24af0-b7b1-7636-bd29-a5081923c5a3`，`## 用户` 3 个，`## 助手` 5 个，`- 工具调用` 2 行，不含 `<!DOCTYPE html>`。

### 7.2 边界用例

| 编号 | 操作 | 预期结果 | 证据位置 |
| --- | --- | --- | --- |
| B-01 | 输出到不存在的子目录：执行 `/export notes\a.md` | 目录 `notes` 被自动创建，文件生成，内容为合法 Markdown | 截图 S-04 |
| B-02 | 空会话：执行 `/new` 后立即 `/export empty.md` | 不报错；文件只含标题与四行元信息，没有 `## 用户`、`## 助手` | 截图 S-05 |
| B-03 | 中文内容：用 `-Encoding UTF8` 读取 N-01 生成的文件 | 中文不乱码；换行为 LF；末尾恰好一个换行 | 截图 S-02 |

已记录的实测结果：B-01 生成成功，内容以 `# Session ...` 开头并带元信息；B-02 的 `empty.md` 只有标题与四行元信息，状态行显示导出路径为绝对路径。

关于 `Entries`：它是会话当前分支的条目总数，包含模型切换、思考级别等非消息条目，所以空会话的 `Entries` 也不是 0（实测为 2），而 `/session` 的 `Messages Total` 只统计消息，空会话为 0。两者含义不同，不能互相对照。

### 7.3 回归用例

| 编号 | 操作 | 预期结果 | 证据位置 |
| --- | --- | --- | --- |
| R-01 | 执行 `/export out.jsonl`，检查首行 | 首行含 `"type":"session"`，仍是 JSONL | 截图 S-06 |
| R-02 | 执行 `/export out.html`，检查首行 | 首行为 `<!DOCTYPE html>`，仍是 HTML | 截图 S-06 |
| R-03 | 执行 `/session` | 正常输出 Session Info，含 Messages、Tokens 等统计，数字与对话一致 | 截图 S-01 |
| R-04 | 命令行执行 `.\pi-test.bat --export "<会话文件路径>" cli-out.html` | 输出 `Exported to: cli-out.html`；首行为 `<!DOCTYPE html>`，`--export` 仍只导出 HTML | 截图 S-07 |
| R-05 | 在输入框键入 `/ex`，查看命令面板（只看，不要按回车） | `export` 的描述为 `Export session (HTML default, or specify path: .html/.jsonl/.md/.markdown)` | 截图 S-08 |

检查命令：

```powershell
Get-Content .\out.jsonl -Encoding UTF8 -TotalCount 1
Get-Content .\out.html -Encoding UTF8 -TotalCount 1
Get-Content .\cli-out.html -Encoding UTF8 -TotalCount 1
```

会话文件路径可在 `/session` 输出的 `File:` 一行找到。

已记录的实测结果：R-01 首行为 `{"type":"session","version":3,...}`；R-02 首行为 `<!DOCTYPE html>`；R-03 输出正常（Total 12 / User 2 / Assistant 8 / Tools 1 calls, 1 results）；R-04 输出 `Exported to: cli-out.html`，首行为 `<!DOCTYPE html>`；R-05 以源码 `packages/coding-agent/src/core/slash-commands.ts` 中的 `export` 描述为准。

## 8. 人工截图清单

| 编号 | 内容 |
| --- | --- |
| S-01 | `.\pi-test.bat --version` 输出 `1.5.2`，以及用于 N-01 的会话的 `/session` 输出 |
| S-02 | N-01 导出文件的前 12 行与三个计数命令的输出 |
| S-03 | 不含 `<!DOCTYPE html>` 的检查命令（无输出） |
| S-04 | B-01：子目录自动创建后的文件内容 |
| S-05 | B-02：空会话导出的 `empty.md` 全文 |
| S-06 | R-01、R-02：`out.jsonl` 与 `out.html` 的首行 |
| S-07 | R-04：CLI `--export` 的输出与首行 |
| S-08 | R-05：命令面板中 `export` 的描述 |


## 9. 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| `.md` 导出的文件首行是 `<!DOCTYPE html>` | 运行的是未重新构建的旧 `dist\cli.js`，或没有拉取最新 `main`。用 `git pull` 更新后，必须用 `.\pi-test.bat` 启动 |
| 中文显示为乱码 | PowerShell 5.1 读文件的编码问题，用 `Get-Content -Encoding UTF8` |
| 模型返回 429 限流 | 免费模型的上游限流，稍后重试。失败的请求会留下内容为空的助手消息 |
| `/session` 的 `Assistant` 比 `## 助手` 多 | `/session` 计入内容为空的助手消息（例如 429 失败产生的），Markdown 导出按设计跳过空消息，对照时应以内容非空的回复数为准 |
| 输入 `/ex` 后按回车没有反应 | 回车只是把 `/export` 选中填入输入框，不会执行；看描述不需要按回车，按 `Esc` 取消 |
| 提示有新版本 | 忽略，不要执行 `pi update` |

## 10. 在全新目录复验的步骤

实践 08 的复验需要在新的检出目录或另一台机器上、以干净工作区执行，不能沿用带有实践 04 插桩的旧工作区：

1. 按第 4 节克隆并安装、构建，`.\pi-test.bat --version` 得到 `1.5.2`。
2. 在 Pi 中构造会话，依次完成第 7 节的 N-01、B-01、B-02、R-01 至 R-05。
3. 对照预期结果逐条记录，并把基线提交号、交付提交号填入第 2 节。
