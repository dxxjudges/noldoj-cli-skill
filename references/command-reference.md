# noldoj 命令速查

`noldoj [全局选项] <分组> <命令> [选项]`。选项名统一 kebab-case，发送时自动转下划线（个别接口的驼峰字段已内置映射，如 `--problem-ids` → `problemIds`）。

## 全局选项

| 选项 | 说明 |
| --- | --- |
| `--site <名称\|URL>` | 选择站点，可直接写完整 URL |
| `--access-token <pat>` | 本次调用临时覆盖令牌，不落盘 |
| `--config-dir <path>` | 覆盖配置目录（默认 `~/.noldoj-cli`） |
| `--input <JSON\|文件\|->` | 统一请求体入口，与字段选项合并；`-` 读标准输入 |
| `--body-json` / `--body-json-file` | `--input` 的旧写法，等价 |
| `-o, --output <path>` | 输出写文件，`-` 为标准输出 |
| `--human` / `--pretty` | 强制易读输出（TTY 默认） |
| `--json` / `--raw` | 强制格式化 JSON / 单行 JSON |
| `--verbose` | 打印请求与响应摘要 |
| `-i, --include` | 输出状态行与响应头 |
| `--yes` | 破坏性操作直接确认（短写 `-y` 不会被解析成选项，请用长写法） |
| `-h, --help` / `-v, --version` | 帮助 / 版本 |

任意 String 或 JSON 类型的选项值都可以写 `@文件路径`，命令会读入文件内容。

## 站点与凭据

```bash
noldoj site add --name main --url https://oj.example.com --token noldoj_pat_xxx [--default-language cpp]
noldoj site list | site show | site use --name main | site remove --name main
noldoj auth tokeninfo            # 凭据类型 / 权限范围 / 到期时间
noldoj auth status               # 本地令牌状态
noldoj auth set-token --token noldoj_pat_xxx   # 或 --token-file token.txt
noldoj config show | config path
```

`auth change-password`、`user sudo-login`、`user reset-password` 仅允许网页登录会话，私人令牌调用必然失败。

## problem（题目）

| 命令 | 关键选项 |
| --- | --- |
| `list` | `--page --limit --search --tag --tags --category --difficulty --sort --order` |
| `get` | `--id` |
| `create` / `update` | `--title --description --background --input-desc --output-desc --hint --time-limit --memory-limit --problem-type --compare-mode --real-number-tolerance --spj-code --allowed-languages --subtask-mode --difficulty --samples --is-public --is-hidden --provider` |
| `delete` | `--id` |
| `reindex` | `--id --new-id` |
| `export` | `--id [--format json\|zip]`，默认落盘 `problem_<id>.<format>` |
| `import` | `--file <json\|zip>` |
| `visibility-get` / `visibility-set` | `--id [--visibility --group-ids]` |
| `testdata-list` | `--id` |
| `testdata-upload` | `--id --file 1.in --file 1.out`（`--file` 可重复） |
| `testdata-zip` | `--id --file testdata.zip` |
| `testcase-add` | `--id --test-cases @cases.json` |
| `testcase-update` | `--id --tcid --input-data --output-data --score --group-id --sort-order --time-limit --memory-limit` |
| `testcase-delete` / `testcase-clear` | `--id [--tcid]` |
| `batch-testcases` | `--id --score --time-limit --memory-limit --testcases` |
| `groups` / `group-create` / `group-update` / `group-delete` | `--id [--subtask-id --score --aggregator --dependency --scoring-script]` |
| `scoring-script` | `--id --scoring-script` |
| `solutions` / `solution-add` / `solution-remove` | `--id [--article-id --sort-order --show-after-contest]` |
| `discussions` | `--id --page --size` |
| `ac-submissions` | `--id` |
| `hint` | `--id`（AI 提示，比赛进行中禁用） |
| `ai-testdata` | `--id --samples --edge-cases` |
| `plagiarism-check` / `plagiarism-report` | `--id [--threshold --min-submissions --start-time --end-time]` |

## submission（提交）

| 命令 | 关键选项 |
| --- | --- |
| `list` | `--page --limit --user-id --username --problem-id --status --score-min --score-max` |
| `get` / `detail` / `diff` / `code` | `--id` |
| `create` | `--problem-id --language --source-file --source-code --files @f.json --answer-data --contest-id --virtual-contest-id --exam-id --homework-id --homework-question-id --watch` |
| `watch` | `--id`，轮询到终态后输出结果，退出码恒为 0 |
| `rejudge` | `--id`（教师+） |
| `delete` | `--id`（管理员） |

`--source-file` 与 `--source-code` 二选一；`--source-file -` 从标准输入读代码。

## ide（在线运行）

| 命令 | 关键选项 |
| --- | --- |
| `languages` | 无 |
| `run` | `--language --source-file --source-code --stdin --stdin-file --wait` |
| `run-status` | `--id` |
| `review` | `--language --source-code`（AI 安全审查） |

## contest（比赛）

```bash
noldoj contest list --page 1 --limit 20 --search weekly
noldoj contest get --id 42
noldoj contest create --title "周赛 #1" --start-time "2027-01-01T10:00:00Z" --end-time "2027-01-01T12:00:00Z" \
  --freeze-minutes 30 --team-mode 0
noldoj contest problem-add --id 42 --problem-id 1001 --alias A --sort-order 1
noldoj contest problem-remove --id 42 --pid 1001
noldoj contest invite --id 42 --user-id 7 | join | participants | participant-remove --uid 7
noldoj contest leaderboard --id 42
noldoj contest stats --id 42
noldoj contest unfreeze --id 42
noldoj contest announcements --id 42
noldoj contest virtual-start --id 42
noldoj contest plagiarism-check --id 42 --threshold 80 --min-submissions 2
noldoj contest ai-summary --id 42 --max-tool-rounds 6     # 仅已结束
noldoj contest export-csv --id 42 --scope all -o rank.csv
noldoj contest teams --id 42
noldoj contest team-create --id 42 --name teamA
noldoj contest team-join --id 42 --invite-code XXXXXXXX
noldoj contest team-mine --id 42 | team-leave --id 42 | team-dissolve --id 42 --tid 3
noldoj contest visibility-get --id 42 | visibility-set --id 42 --visibility groups --group-ids 1,2
```

## exam（试卷）

```bash
noldoj exam list --page 1 --limit 20 --search 期末
noldoj exam get --id 5 [--show-answers true]
noldoj exam create --title "期末" --time-limit 90 --pass-score 60 --questions @questions.json
noldoj exam update --id 5 --description @desc.md --questions @questions.json
noldoj exam submit --id 5 --answers @answers.json          # 交卷
noldoj exam submission --id 5 --sid 88                     # 考生答卷
noldoj exam submissions --id 5 --page 1 --limit 20         # 教师
noldoj exam grade --id 5 --sid 88 --input scores.json      # 手动批改
noldoj exam ai-grade --id 5 --sid 88
noldoj exam ai-summary --id 5 --max-tool-rounds 6          # 仅已结束
noldoj exam leaderboard --id 5 --limit 50
noldoj exam stats --id 5
noldoj exam export-csv --id 5 --scope all -o exam_5.csv
noldoj exam visibility-get --id 5 | visibility-set --id 5 --visibility groups --group-ids 1
```

## homework（作业）

```bash
noldoj homework list --page 1 --limit 20 --search 第一周
noldoj homework get --id 7
noldoj homework create --title "第一周" --start-time ... --end-time ... --questions @questions.json
noldoj homework submit --id 7 --qid 3 --answer @ans.txt
noldoj homework answers --id 7 --qid 3 --status pending
noldoj homework grading --id 7 --status pending
noldoj homework grade --id 7 --aid 21 --score 8 --comment "思路正确"
noldoj homework leaderboard --id 7 | stats --id 7 | export-csv --id 7 -o hw_7.csv
noldoj homework visibility-get --id 7 | visibility-set --id 7 --visibility groups --group-ids 1
```

编程题不用 `homework submit`：`noldoj submission create --homework-id 7 --homework-question-id 3 ...`。

## 内容与社区

```bash
noldoj article list|get|create|update|delete        # create 需 --title，正文 --content @post.md
noldoj announcement list|get|create|update|delete   # create 需 --title，正文 --content @notice.md
noldoj discussion get|create|update|delete|reply|delete-reply|pin|lock|official
noldoj upload list|create --file f.png|get --filename a.png|delete --id 3
noldoj tag list|get|create|update|delete|problem-get|problem-set
noldoj category list|get|create|update|delete|problem-add|problem-remove
noldoj problemset list|mine|get|create|update|delete|set-problems --problem-ids 1,2,3|progress|mark-progress
noldoj notification list|unread-count|read|read-all|delete
noldoj message list|unread-count|history|send|read|delete
noldoj favorite list|status|add|remove
noldoj notebook list|mark|remove
noldoj daily today|checkin
noldoj statistics me|wordcloud
noldoj achievement list
noldoj vcontest get|ranking
noldoj plagiarism task|pair
```

## 管理员工具

```bash
noldoj system health|stats|status|jobs|job
noldoj user list|get|create|delete|me|update-me|profile|rating|role|ban|unban|force-logout|set-rating|hide-rating|upload-limits|submit-lock-exempt|register-enabled|set-register-enabled|submission-enabled|set-submission-enabled
noldoj group list|mine|create|update|delete|members|member-add|member-remove|import
noldoj language list|create|update|delete
noldoj permission catalog|roles|role-create|role-update|role-reset|role-delete|user-get|user-set
noldoj mod public-ui|events|mixins|list|meta|upload|reload|toggle|config|delete|store-sources|store-source-add|store-source-update|store-source-delete|store-sources-reset|store-catalog|store-install
noldoj ai-settings get|set --entity-type problem|contest|exam --entity-id <id> [--settings @ai.json]
noldoj judge workers            # 需 --access-token 传后端 JUDGE_WORKER_TOKEN
```

## api（通用请求）

```bash
noldoj api <路径> [-X 方法] [-f k=v ...] [-F k=v ...] [-H "K: V" ...] [--input body] [--paginate] [--jq 表达式] [-i]
```

- `-f` 类型化（数字 / 布尔 / null / 数组按 JSON 解析），`-F` 恒为字符串，与 `gh api` 一致。
- 出现字段或 `--input` 时默认 POST；`--paginate` 未指定方法时按 GET 处理。
- GET / HEAD / DELETE / OPTIONS 的字段进查询串，其余方法进 JSON 请求体。
- `--paginate` 从 `page`/`pageSize`/`total`（或 `currentPage`/`limit`/`totalCount`/`hasNext`）推断终止；无分页字段时只请求一次。
- `--jq` 支持 `.a.b`、`[]`、`|`、`{k, k2: 表达式}` 与字面量。
- 路径前缀 `/api/v1` 可省略，`/auth/tokeninfo`、`auth/tokeninfo`、`/api/v1/auth/tokeninfo` 等价。
