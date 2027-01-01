---
name: noldoj-cli
description: Run NoldOJ CLI tasks for auth, problem fetch, code submit, judge watch, cloud test runs, and Markdown statements. Use when the user asks 拉题/交题/查评测/写题面 or any noldoj command. Do not use for other OJ platforms.
---

# NoldOJ CLI 操作技能

用 `noldoj` 完成 NoldOJ 站点上的刷题、出题与赛后工作。下文参数均按 `noldoj-cli 1.5.0` 的实际命令表校验；与在线帮助冲突时以 `noldoj help <分组>` 为准。

## 1. 开工前自检

```bash
noldoj --version          # 需 1.5.0 及以上
noldoj site show          # 当前站点名与 URL
noldoj auth tokeninfo     # 凭据类型、权限范围、到期时间
```

- 命令不存在：`npm install -g noldoj-cli`；或用 Releases 里的平台二进制；自编译产物用 `NOLDOJ_CLI_BIN` 指向。
- 提示未配置站点：`noldoj site add --name main --url https://oj.example.com --token "$NOLDOJ_TOKEN"`，再 `noldoj site use --name main`。
- 私人令牌只能在网页「令牌」页创建，权限范围 `read` / `submit` / `write` / `account`，明文只显示一次。不要把令牌写进命令历史：用 `--access-token "$NOLDOJ_TOKEN"` 或 `noldoj auth set-token --token-file token.txt`。
- 配置目录默认 `~/.noldoj-cli`（Windows 为 `%USERPROFILE%\.noldoj-cli`），用 `noldoj config path` 确认；需要隔离环境时全局加 `--config-dir <dir>`。
- 多站点时每条命令都可 `--site <名称|URL>` 临时切站，不修改默认站点。

## 2. 输出与退出码

| 场景 | 用法 |
| --- | --- |
| 给人看 | 默认（TTY 下自动中文表格与状态徽章），也可 `--human` / `--pretty` |
| 给脚本 / 管道 | 显式 `--json`（格式化）或 `--raw`（单行） |
| 只取几个字段 | `noldoj api <路径> --jq '.a.b'`，无需再叠 `--raw` |
| 落盘 | `-o out.json`，`-o -` 表示标准输出 |
| 排查请求 | `--verbose`；需要状态行与响应头加 `-i` |

- 终端交互默认易读、重定向或管道默认 JSON，但**脚本里一律显式写 `--json`**，不要依赖默认行为。
- **`--watch` 轮询结束后退出码恒为 0**，AC 与 WA 同为 0。判断结果必须读返回体 `status`（终态：`accepted` / `wrong_answer` / `time_limit_exceeded` / `memory_limit_exceeded` / `runtime_error` / `compile_error` / `system_error`）。
- 失败退出码可能是服务端错误码 1–6：1 参数错误、2 服务端错误、3 未找到、4 限流或被拒绝、5 认证失败、6 权限不足；错误信息在 stderr。

## 3. 核心操作

### 3.1 看题 / 拉题

```bash
noldoj problem list --page 1 --limit 20 --search 图论 --difficulty 3
noldoj problem get --id 1000                          # 易读题面与资源限制
noldoj problem get --id 1000 --json --jq '{title, time_limit, memory_limit, compare_mode}'
noldoj problem get --id 1000 --json -o p1000.json     # 存原始题面字段
```

- `problem get` 返回的是字段原文（Markdown 源码，不是渲染结果）；需要给人看题面时保留 Markdown 原文并按下文第 4 节理解其扩展语法。
- 整包（题面 + 测试点 + 样例）用 `noldoj problem export --id 1000 --format zip`，默认落盘 `problem_1000.zip`，`-o` 改名；`--format json` 取可分发的单文件。
- 相关只读接口：`problem solutions`（题解）、`problem ac-submissions`（通过代码）、`problem discussions`、`problem hint`（AI 提示）、`problem testdata-list`。

### 3.2 提交代码并等待结果

```bash
noldoj submission create --problem-id 1000 --language cpp --source-file main.cpp --watch
```

- **选项名是 `--source-file`**，`--file` 不是该命令的合法选项（`--file` 只属于 `problem import` / `problem testdata-upload` / `problem testdata-zip` / `upload create`）。
- 语言省略时取站点的默认语言；取值先用 `noldoj ide languages` 查，不要猜。
- 多文件提交用 `--files @files.json`（JSON 数组，`@` 表示读文件）；纯文本答案用 `--answer-data`。
- 上下文提交：`--contest-id`、`--virtual-contest-id`、`--exam-id`、`--homework-id`（配合 `--homework-question-id`）。
- 不想阻塞就省掉 `--watch`，拿到提交号后单独 `noldoj submission watch --id <id>`。

### 3.3 查结果与复盘

```bash
noldoj submission list --problem-id 1000 --status wrong_answer --limit 10
noldoj submission get --id 12345
noldoj submission detail --id 12345     # 分测试点 / 子任务得分
noldoj submission diff --id 12345       # 与上一次提交的差异
noldoj submission code --id 12345       # 读取已公开的通过代码
noldoj submission rejudge --id 12345    # 重测（教师+）
```

### 3.4 云端试跑（本地测试）

```bash
noldoj ide run --language cpp --source-file main.cpp --stdin-file in.txt --wait
```

- 只编译运行并给退出码 / 耗时 / 峰值内存，**不产生提交记录、不判分**。需要判分就回到 `submission create`。
- 无标准输入文件时用 `--stdin "..."`，或 `--stdin-file -` 从标准输入读。
- 超时未完成时命令会给出 `ide run-status --id <id>` 让用户稍后自查，别重复提交。

### 3.5 出题与改题面

```bash
noldoj problem create --title "A+B Problem" --time-limit 1000 --memory-limit 256 \
  --description @statement.md --input-desc @input.md --output-desc @output.md \
  --samples @samples.json --is-public true

noldoj problem update --id 1001 --description @statement.md
```

- 长文本一律用 `@文件`（`--description`、`--background`、`--input-desc`、`--output-desc`、`--hint`、`--spj-code` 都支持），避免 shell 引号与换行转义。
- JSON 类型的选项同样支持 `@文件`：`--samples`、`--test-cases`、`--real-number-tolerance`、`--files`、`--questions`。
- 字段语义固定：`description` 题面、`background` 背景、`input-desc` 输入格式、`output-desc` 输出格式、`hint` 提示。它们共用同一条 Markdown 渲染管线，第 4 节的扩展语法在这些字段里都生效。
- 多字段一起写时优先 `--input payload.json`（与命令行字段选项合并；用 `--input` 时请求体字段的必填校验会放宽），比拼十几个参数可靠。
- 题面骨架直接复制 `assets/problem-statement.md`。

### 3.6 测试数据

```bash
noldoj problem testdata-list --id 1001
noldoj problem testdata-zip --id 1001 --file testdata.zip        # 整包上传
noldoj problem testdata-upload --id 1001 --file 1.in --file 1.out # 成对上传，可重复
noldoj problem batch-testcases --id 1001 --score 10 --time-limit 1000
noldoj problem testcase-add --id 1001 --test-cases @cases.json
```

### 3.7 题目包导入导出

```bash
noldoj problem export --id 1001 --format json -o p1001.json
noldoj problem import --file p1001.zip
```

题目包里 `description` / `background` / `input_desc` / `output_desc` / `hint` 是 Markdown 字符串，`samples` 为 `{input, output, note}` 数组（单条 `input`、`output` ≤ 64 KB，`note` ≤ 500 字符）。手工改包时保持这些字段原样即可，扩展语法不受影响。

### 3.8 比赛 / 作业 / 试卷

```bash
noldoj contest list --page 1 --limit 20
noldoj contest leaderboard --id 42
noldoj contest export-csv --id 42 -o leaderboard.csv
noldoj contest ai-summary --id 42 --max-tool-rounds 6      # 仅已结束比赛

noldoj homework get --id 7
noldoj homework submit --id 7 --qid 3 --answer @ans.txt     # 主观/填空题
noldoj homework export-csv --id 7 -o homework_7.csv

noldoj exam get --id 5
noldoj exam submit --id 5 --answers @answers.json
noldoj exam submissions --id 5                              # 教师视角
noldoj exam ai-summary --id 5                               # 仅已结束试卷
```

- 作业里的编程题不走 `homework submit`，用 `noldoj submission create --homework-id <id> --homework-question-id <qid> ...`。
- 考试內提交必须带 `--exam-id`，否则成绩不计入试卷。
- AI 总结在比赛/试卷完全结束前会返回 400，不要重试，先确认 `end_time`。

### 3.9 通用接口 `noldoj api`

```bash
noldoj api /auth/tokeninfo
noldoj api /problems -F page=1 -F limit=20
noldoj api /problems -f title=示例 -f is_public=true      # 有字段即默认 POST
noldoj api /contests/42/submissions --paginate -F limit=100 -o subs.json
noldoj api /mods --jq '.data[] | {name, version}'
```

- `-f, --field` 类型化（按 JSON 解析），`-F, --raw-field` 强制字符串——与 `gh api` 一致，别写反。
- GET / HEAD / DELETE / OPTIONS 的字段进查询串，其它方法进 JSON 请求体；显式 `-X` 只在需要覆盖默认方法时才写。
- `--input` 支持 JSON 字符串、文件路径、`-`（标准输入）。
- 路径写 `/auth/tokeninfo`、`auth/tokeninfo`、`/api/v1/auth/tokeninfo` 都等价，前缀会被自动剥掉。

### 3.10 日常小工具

```bash
noldoj daily today && noldoj daily checkin
noldoj notebook list --page 1 --size 20
noldoj favorite add --problem-id 1000
noldoj problemset progress --id 12
noldoj notification unread-count
noldoj statistics me
```

## 4. Markdown 扩展语法（写题面、公告、文章、讨论时必读）

题面、试卷题面、文章、公告、讨论、题单说明共用同一条渲染管线：`renderMarkdown()` → DOMPurify 白名单清洗 → KaTeX 公式渲染。完整规则与坑位见 `references/markdown-extensions.md`。

| 写法 | 作用 |
| --- | --- |
| `$...$` / `$$...$$` | KaTeX 行内公式 / 独占一行的展示公式 |
| `@[url](地址)` | 内嵌网页（`https://` 或站内 `/` 开头的相对路径） |
| `@[bilibili](BV号)` | 内嵌 B 站视频 |
| `@[video](地址)` / `@[audio](地址)` | 内嵌视频 / 音频播放器 |
| `@[office](https://...)` | 预览 Office 文档，必须是公网可访问的 https 地址 |
| `@[echarts](JSON)` | ECharts 图表，参数是一份合法 JSON 配置 |
| `@[mermaid] ... @[/mermaid]` | Mermaid 流程图 / 时序图 / 甘特图 |
| `**加粗**`、`*斜体*`、`~~删除线~~`、`` `行内代码` `` | 行内强调 |
| `- [ ]` / `- [x]` | 任务列表复选框 |
| 表格、围栏代码块、`>` 引用、`---` 分隔线 | 标准块级语法 |

硬规则（违反即渲染异常）：

1. 嵌入语法必须**独占一行**且紧贴行首，前面不要有缩进或文字。
2. `@[mermaid]` 与 `@[/mermaid]` 各自独占一行，中间写流程图源码。
3. `@[echarts]` 的 JSON 必须单行合法；字符串里不要出现 `)`，否则会被参数解析截断。
4. 只有 `*` 是强调符，`_` 不解析，所以 `snake_case` 安全；`$5 到 $10` 不会被误判成公式（内容两端不能是空格）。
5. 不支持 Setext 标题（`===` / `---` 垫底）、自动链接、脚注、反斜杠转义、四空格缩进代码块；`---` 永远是分隔线。
6. 行内 HTML 可用但会被清洗：`<details>`、`<summary>`、`<kbd>`、`<mark>`、`<sup>`、`<sub>` 保留，`<script>` 与 `on*` 事件属性会被剥离。
7. 围栏代码块没有语法高亮，只按纯文本保留；块内 `**`、`$` 不会被解析。
8. 段落内单个换行等于 `<br>`，空行才是新段落——写样例表格与提示时按此排版。

## 5. 常见错误与处置

| 现象 | 原因与处理 |
| --- | --- |
| `未知选项 --x；该命令可用选项: ...` | 选项名写错（典型：把 `--source-file` 写成 `--file`）。按提示里列出的选项改，或 `noldoj help <分组>` |
| `缺少必填选项 --x` | 该命令的必填项未给；批量字段可整体用 `--input payload.json` 绕开逐项必填 |
| 退出码 5 / HTTP 401 | 令牌未配置、过期、被吊销或账号被封禁。`noldoj auth tokeninfo` 确认后重新 `auth set-token` |
| 退出码 6 / HTTP 403 | 权限范围不足（令牌只有 `read` 时不能提交，写操作需 `submit`/`write`），或角色不够（如 `rejudge` 需教师） |
| 退出码 3 / HTTP 404 | 资源不存在或对你不可见（隐藏题、未开赛的赛题、他人私有题单）。不是网络问题，不要重试 |
| 退出码 4 / HTTP 429 | 触发限流或 AI 每日配额；等待或换功能，被拒绝的请求不计数 |
| `problem create` 成功但题面空白 | `--description` 传了裸字符串被 shell 吃掉换行，改用 `--description @statement.md` |
| 提交后 `--watch` 一直不结束 | 判题机队列积压；先 `judge workers` 或 `submission get` 确认状态，不必重复提交 |
| `noldoj api` 报 404 但网页能打开 | 路径多写了 `/api/v1` 之外的前缀；用相对路径 `/problems` 形式 |
| 写请求用 JWT 报 CSRF 拒绝 | `--access-token` 传了网页登录的 JWT；写操作必须用 `noldoj_pat_` 开头的私人令牌 |

仅网页端可用、CLI 一定失败的接口：`auth change-password`、`user sudo-login`、`user reset-password`、双邮箱换绑。遇到时直接引导用户去 `/pages/settings.html`，不要反复尝试。

## 6. 用户口语到命令的映射

| 用户说法 | 执行 |
| --- | --- |
| 把 1000 题拉下来 / 看下这题 | `problem get --id 1000`；要整包 `problem export` |
| 帮我交一下 main.cpp | `submission create --problem-id <id> --language <lang> --source-file main.cpp --watch`，再读 `status` |
| 上一发过了吗 | `submission list --problem-id <id> --limit 5` 或 `submission get --id <sid>` |
| 本地测一下这个输入 | `ide run --language <lang> --source-file <f> --stdin-file <in> --wait` |
| 改下题面 | 先写 `statement.md`，再 `problem update --id <id> --description @statement.md` |
| 传测试数据 | `problem testdata-zip --id <id> --file <zip>` |
| 导出成绩 / 榜单 | `contest|exam|homework export-csv --id <id> -o <name>.csv` |
| 给我看下接口原始返回 | 对应命令加 `--json`；未封装接口用 `noldoj api <路径>` |

## 7. 不要做的事

- 不要在未确认站点与令牌的情况下批量操作；`delete` / `rejudge` / `import` 前先把目标 id 打印出来给用户确认。
- 不要用 `--json` 输出直接喂给用户当题面，先按第 4 节读懂字段再组织答复。
- 不要把 `--watch` 的退出码当作判题结论。
- 不要用 `2>&1` 掩盖错误，也不要对 403/404 做自动重试。
- 不要手改 `credentials.json` 或复制 `master.key`；换机时重新 `site add`。
