# NoldOJ CLI Skill

一个给 AI 编码助手（TRAE / Claude Skills 等）用的技能包：教它用 `noldoj` 命令行完成 NoldOJ 站点上的**拉题、交题、查评测、云端试跑、出题改题面对、导出成绩**等工作。

正文规则按 `noldoj-cli 1.5.0` 的实际命令表校验；与在线帮助冲突时以 `noldoj help <分组>` 为准。

## 目录结构

| 路径 | 作用 |
| --- | --- |
| `SKILL.md` | 技能主文件，含 frontmatter（`name` / `description`）与全部规则 |
| `assets/problem-statement.md` | 题面骨架模板，写题时直接复制 |
| `references/command-reference.md` | 完整命令表与选项说明 |
| `references/markdown-extensions.md` | 题面 Markdown 扩展语法细则与坑位 |

## 安装

作为技能安装（推荐，需客户端支持从 GitHub 安装 skill）：

```
dxxjudges/noldoj-cli-skill
```

手动安装：把本仓库内容复制到客户端的技能目录，例如 TRAE 的 `.trae/skills/noldoj-cli/`，保持 `SKILL.md` 在目录根部。也可以从 [Releases](https://github.com/dxxjudges/noldoj-cli-skill/releases) 下载打包好的 zip，解压后把整个 `noldoj-cli-skill/` 目录放进技能目录。

## 技能覆盖的内容

### 1. 开工前自检

```bash
noldoj --version          # 需 1.5.0 及以上
noldoj site show          # 当前站点名与 URL
noldoj auth tokeninfo     # 凭据类型、权限范围、到期时间
```

- 命令不存在：`npm install -g noldoj-cli`；或用 Releases 里的平台二进制；自编译产物用 `NOLDOJ_CLI_BIN` 指向。
- 未配置站点：`noldoj site add --name main --url https://oj.example.com --token "$NOLDOJ_TOKEN"`，再 `noldoj site use --name main`。
- 私人令牌只能在网页「令牌」页创建，权限范围 `read` / `submit` / `write` / `account`，明文只显示一次。不要把令牌写进命令历史：用 `--access-token "$NOLDOJ_TOKEN"` 或 `noldoj auth set-token --token-file token.txt`。
- 配置目录默认 `~/.noldoj-cli`（Windows 为 `%USERPROFILE%\.noldoj-cli`），用 `noldoj config path` 确认；需要隔离环境时全局加 `--config-dir <dir>`。
- 多站点时每条命令都可 `--site <名称|URL>` 临时切站，不修改默认站点。

### 2. 输出与退出码

| 场景 | 用法 |
| --- | --- |
| 给人看 | 默认（TTY 下自动中文表格与状态徽章），也可 `--human` / `--pretty` |
| 给脚本 / 管道 | 显式 `--json`（格式化）或 `--raw`（单行） |
| 只取几个字段 | `noldoj api <路径> --jq '.a.b'` |
| 落盘 | `-o out.json`，`-o -` 表示标准输出 |
| 排查请求 | `--verbose`；需要状态行与响应头加 `-i` |

- **脚本里一律显式写 `--json`**，不要依赖终端交互与管道之间的默认差异。
- **`--watch` 轮询结束后退出码恒为 0**，AC 与 WA 同为 0；判题结论必须读返回体 `status`（终态：`accepted` / `wrong_answer` / `time_limit_exceeded` / `memory_limit_exceeded` / `runtime_error` / `compile_error` / `system_error`）。
- 失败退出码可能是服务端错误码 1–6：1 参数错误、2 服务端错误、3 未找到、4 限流或被拒绝、5 认证失败、6 权限不足；错误信息在 stderr。

### 3. 核心操作

**看题 / 拉题**

```bash
noldoj problem list --page 1 --limit 20 --search 图论 --difficulty 3
noldoj problem get --id 1000 --json --jq '{title, time_limit, memory_limit, compare_mode}'
noldoj problem export --id 1000 --format zip      # 整包：题面 + 测试点 + 样例
```

`problem get` 返回字段原文（Markdown 源码，不是渲染结果）。相关只读接口：`problem solutions` / `ac-submissions` / `discussions` / `hint`（AI 提示）/ `testdata-list`。

**提交代码并等待结果**

```bash
noldoj submission create --problem-id 1000 --language cpp --source-file main.cpp --watch
```

- 选项名是 `--source-file`，`--file` 不是该命令的合法选项（`--file` 只属于 `problem import` / `problem testdata-upload` / `problem testdata-zip` / `upload create`）。
- 语言省略时取站点默认语言；取值先用 `noldoj ide languages` 查，不要猜。
- 多文件提交用 `--files @files.json`；纯文本答案用 `--answer-data`。
- 上下文提交：`--contest-id`、`--virtual-contest-id`、`--exam-id`、`--homework-id`（配合 `--homework-question-id`）。

**查结果与复盘**

```bash
noldoj submission list --problem-id 1000 --status wrong_answer --limit 10
noldoj submission detail --id 12345     # 分测试点 / 子任务得分
noldoj submission diff --id 12345       # 与上一次提交的差异
noldoj submission rejudge --id 12345    # 重测（教师+）
```

**云端试跑**

```bash
noldoj ide run --language cpp --source-file main.cpp --stdin-file in.txt --wait
```

只编译运行并给退出码 / 耗时 / 峰值内存，**不产生提交记录、不判分**。

**出题与改题面**

```bash
noldoj problem create --title "A+B Problem" --time-limit 1000 --memory-limit 256 \
  --description @statement.md --input-desc @input.md --output-desc @output.md \
  --samples @samples.json --is-public true
noldoj problem update --id 1001 --description @statement.md
```

长文本与 JSON 类选项一律用 `@文件`；多字段一起写时优先 `--input payload.json`。

**测试数据与题目包**

```bash
noldoj problem testdata-list --id 1001
noldoj problem testdata-zip --id 1001 --file testdata.zip
noldoj problem testdata-upload --id 1001 --file 1.in --file 1.out
noldoj problem export --id 1001 --format json -o p1001.json
noldoj problem import --file p1001.zip
```

**比赛 / 作业 / 试卷**

```bash
noldoj contest leaderboard --id 42
noldoj contest export-csv --id 42 -o leaderboard.csv
noldoj contest ai-summary --id 42 --max-tool-rounds 6   # 仅已结束比赛
noldoj homework submit --id 7 --qid 3 --answer @ans.txt
noldoj exam submit --id 5 --answers @answers.json
noldoj exam ai-summary --id 5                           # 仅已结束试卷
```

作业里的编程题不走 `homework submit`，要用 `noldoj submission create --homework-id <id> --homework-question-id <qid>`；考试内提交必须带 `--exam-id`。

**通用接口 `noldoj api`**

```bash
noldoj api /auth/tokeninfo
noldoj api /problems -F page=1 -F limit=20
noldoj api /problems -f title=示例 -f is_public=true      # 有字段即默认 POST
noldoj api /contests/42/submissions --paginate -F limit=100 -o subs.json
```

`-f, --field` 类型化（按 JSON 解析），`-F, --raw-field` 强制字符串，与 `gh api` 一致。路径写 `/auth/tokeninfo`、`auth/tokeninfo`、`/api/v1/auth/tokeninfo` 等价。

### 4. Markdown 扩展语法

题面、试卷题面、文章、公告、讨论、题单说明共用同一条渲染管线：`renderMarkdown()` → DOMPurify 白名单清洗 → KaTeX 公式渲染。

| 写法 | 作用 |
| --- | --- |
| `$...$` / `$$...$$` | KaTeX 行内公式 / 展示公式 |
| `@[url](地址)` | 内嵌网页（`https://` 或站内 `/` 相对路径） |
| `@[bilibili](BV号)` | 内嵌 B 站视频 |
| `@[video](地址)` / `@[audio](地址)` | 内嵌视频 / 音频播放器 |
| `@[office](https://...)` | 预览 Office 文档（需公网 https） |
| `@[echarts](JSON)` | ECharts 图表，参数为合法 JSON |
| `@[mermaid] ... @[/mermaid]` | Mermaid 流程图 / 时序图 / 甘特图 |

硬规则：嵌入语法必须独占一行且紧贴行首；`@[echarts]` 的 JSON 必须单行且字符串内不能出现 `)`；只有 `*` 是强调符（`snake_case` 安全）；不支持 Setext 标题、自动链接、脚注、四空格缩进代码块；行内 HTML 会被清洗（`<details>`、`<kbd>`、`<mark>` 等保留，`<script>` 与 `on*` 被剥离）；围栏代码块无高亮；段落内单个换行等于 `<br>`。

细则见 [references/markdown-extensions.md](references/markdown-extensions.md)。

### 5. 常见错误与处置

| 现象 | 原因与处理 |
| --- | --- |
| `未知选项 --x` | 选项名写错（典型：`--source-file` 写成 `--file`），按提示改或 `noldoj help <分组>` |
| `缺少必填选项 --x` | 批量字段可整体用 `--input payload.json` 绕开逐项必填 |
| 退出码 5 / HTTP 401 | 令牌未配置、过期、被吊销或账号被封禁 |
| 退出码 6 / HTTP 403 | 权限范围不足或角色不够（如 `rejudge` 需教师） |
| 退出码 3 / HTTP 404 | 资源不存在或对你不可见，不是网络问题，不要重试 |
| 退出码 4 / HTTP 429 | 触发限流或 AI 每日配额，等待或换功能 |
| `problem create` 成功但题面空白 | 裸字符串被 shell 吃掉换行，改用 `--description @statement.md` |
| `--watch` 一直不结束 | 判题机队列积压，先 `judge workers` / `submission get` 确认状态 |
| 写请求用 JWT 报 CSRF 拒绝 | 写操作必须用 `noldoj_pat_` 开头的私人令牌 |

仅网页端可用、CLI 一定失败的接口：`auth change-password`、`user sudo-login`、`user reset-password`、双邮箱换绑——遇到时引导用户去 `/pages/settings.html`。

### 6. 口语到命令的映射

| 用户说法 | 执行 |
| --- | --- |
| 把 1000 题拉下来 / 看下这题 | `problem get --id 1000`；要整包 `problem export` |
| 帮我交一下 main.cpp | `submission create --problem-id <id> --language <lang> --source-file main.cpp --watch` |
| 上一发过了吗 | `submission list --problem-id <id> --limit 5` |
| 本地测一下这个输入 | `ide run --language <lang> --source-file <f> --stdin-file <in> --wait` |
| 改下题面 | `problem update --id <id> --description @statement.md` |
| 传测试数据 | `problem testdata-zip --id <id> --file <zip>` |
| 导出成绩 / 榜单 | `contest\|exam\|homework export-csv --id <id> -o <name>.csv` |

### 7. 不要做的事

- 不要在未确认站点与令牌的情况下批量操作；`delete` / `rejudge` / `import` 前先把目标 id 打印给用户确认。
- 不要把 `--json` 输出直接当题面喂给用户。
- 不要把 `--watch` 的退出码当作判题结论。
- 不要用 `2>&1` 掩盖错误，也不要对 403/404 自动重试。
- 不要手改 `credentials.json` 或复制 `master.key`；换机时重新 `site add`。

## 许可

与 NoldOJ 主项目一致。
