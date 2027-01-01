# NoldOJ Markdown 扩展语法参考

实现见 `frontend/js/markdown.js` 的 `renderMarkdown()`，在线演示页 `/pages/markdown-demo.html`。题面、试卷题面、作业说明、文章、公告、讨论、题单介绍、个人简介全部走这一条管线：

```
原始 Markdown → renderMarkdown() → DOMPurify 白名单清洗 → KaTeX 公式渲染
```

写题面、写公告、生成题目包 JSON 时，正文按本文语法书写即可；`noldoj problem create/update --description @file` 与 `problem import` 都会原样保存这些字符串。

## 一、块级语法

| 语法 | 说明 | 注意 |
| --- | --- | --- |
| `#` ~ `######` | 1–6 级标题 | 井号后必须有空格；行尾多余的 `#` 会被去掉 |
| 围栏代码块 ` ``` ` / `~~~` | 可标注语言 | 无语法高亮，内容原样保留；语言名只作为 `language-xxx` 类名 |
| 表格 | 首行表头 + 分隔行 + 数据行 | 首尾都要有 `|`；分隔行只能由 `-`、`:`、`|`、空格组成 |
| `>` | 引用 | 可多行、可嵌套；引用内容会递归解析 |
| `-` `*` `+` / `1.` `1)` | 无序 / 有序列表 | 缩进两格以上算续行，不会新建列表项 |
| `- [ ]` / `- [x]` | 任务列表 | `]` 后必须有一个空格再接内容 |
| `---` `***` `___`（三个以上） | 分隔线 | `---` 永远是分隔线，不能当作 Setext 标题下划线 |
| `$$ ... $$` | 展示公式，居中 | 优先于行内公式匹配，可跨行 |
| `@[mermaid] ... @[/mermaid]` | 流程图块 | 两个标记各自独占一行 |
| `@[url]` `@[office]` `@[echarts]` `@[bilibili]` `@[video]` `@[audio]` | 富内容嵌入 | 必须独占一行且行首无缩进 |

表格对齐方式：

```markdown
| 左对齐 | 居中 | 右对齐 |
|:---|:---:|---:|
| a | b | c |
```

## 二、行内语法

| 语法 | 说明 | 注意 |
| --- | --- | --- |
| `**文本**` | 加粗 | 可嵌套行内语法 |
| `*文本*` | 斜体 | 内容内不能跨行；`_` 不参与解析 |
| `~~文本~~` | 删除线 | 单个 `~` 无效 |
| `` `代码` `` | 行内代码 | 内部符号原样显示，不解析 `*` 与 `$` |
| `![alt](url)` | 图片 | 仅 `http(s)` 与站内 `/` 开头路径可用，其它协议被替换为 `/` |
| `[文本](url)` | 链接 | 新窗口打开；`javascript:` 等危险协议被替换 |
| `$...$` | 行内公式 | 内容首尾不能是空格，否则不识别 |
| `<kbd>` `<mark>` `<sup>` `<sub>` `<details>` `<summary>` | 行内 HTML 透传 | 仍过 DOMPurify 白名单 |

## 三、嵌入语法详解

统一形如 `@[类型](参数)`，除 mermaid 外都写在一行里。

### `@[url](地址)`

内嵌网页 iframe，高度 `min-h-500px`。

```markdown
@[url](/pages/index.html)
@[url](https://example.com/doc)
```

只接受 `http://`、`https://` 与站内相对路径（以 `/` 开头）。写 `javascript:` 或其它协议会被替换成 `/`。

### `@[bilibili](BV号)`

```markdown
@[bilibili](BV1xx411c7mD)
```

只匹配 `BV` 开头的号，自动拼 `player.bilibili.com`，`autoplay=0`，16:9。

### `@[video](地址)` / `@[audio](地址)`

```markdown
@[video](/uploads/demo.mp4)
@[audio](https://cdn.example.com/a.mp3)
```

渲染为原生 `<video controls>` / `<audio controls>`，宽度撑满。

### `@[office](https://...)`

```markdown
@[office](https://cdn.example.com/statement.docx)
```

走微软 Office Online 预览，**必须是公网可访问的 https 地址**。内网地址或 http 会退化为一行灰色提示文字。

### `@[echarts](JSON)`

```markdown
@[echarts]({"height":260,"xAxis":{"type":"category","data":["一月","二月","三月"]},"yAxis":{"type":"value"},"series":[{"type":"bar","data":[120,200,150]}]})
```

- 参数是 ECharts 的 `setOption` 配置，`height` 支持 80–2000 像素，缺省 380。
- JSON 非法时降级为代码块，页面上会看到 `[echarts] JSON 配置无效`。
- 参数截取到最后一个 `)`，所以 JSON 字符串里不要出现 `)`。
- 图表库走站点本地的 `/js/echarts.min.js`，离线站点也能渲染。

### `@[mermaid]`

````markdown
@[mermaid]
graph TD
  A[读入] --> B{合法?}
  B -- 是 --> C[计算]
  B -- 否 --> D[退出]
@[/mermaid]
````

- 结束标记 `@[/mermaid]` 之后建议留一个空行。
- 支持 flowchart / sequenceDiagram / gantt / classDiagram 等 mermaid 10 语法。
- 语法错误时原样显示源码并提示 `[mermaid] 语法错误`。
- 流程图库走 `cdn.jsdelivr.net`，纯离线环境会提示加载失败。

## 四、公式

```markdown
时间复杂度 $O(n \log n)$，递推式 $T(n) = 2T(n/2) + O(n)$。

$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$

$$E = mc^2$$
```

- 行内公式内容两端不能是空格：`$5 到 $10` 不会渲染成公式。
- 公式内容被抽出后不参与 `*`、`_` 的强调解析，所以 `$a*b*c$` 安全。
- 公式在客户端由 KaTeX 渲染（`renderMathDefaults`），服务端只输出 `\(...\)` / `\[...\]` 占位。

## 五、不支持 / 会出错的写法

| 写法 | 结果 |
| --- | --- |
| Setext 标题（文字下垫 `===` 或 `---`） | `---` 被当作分隔线，`===` 原样输出 |
| `<https://example.com>` 自动链接 | 原样输出，不转链接 |
| 脚注 `[^1]`、定义列表 | 不解析 |
| 反斜杠转义 `\*` | 不处理，`\` 会保留 |
| 四空格缩进代码块 | 不识别，按普通段落输出 |
| `<script>`、`on*` 事件属性、`javascript:` | 被 DOMPurify 整体剥离 |
| 围栏代码块语法高亮 | 不支持 |
| 缩进的 `@[xxx]` 嵌入 | 行首有空格时按普通文字输出 |

## 六、题面排版建议

1. 先写输入格式、输出格式，再给样例，顺序与站内题目详情页展示一致。
2. 数据范围用表格或列表，别堆在一段里；单行换行在本站等于 `<br>`，长段落会自动成为紧贴的多行。
3. 多组样例写进 `samples` 数组（`{input, output, note}`），不要只塞在 `description` 里；单条 `input`、`output` ≤ 64 KB，`note` ≤ 500 字符。
4. 复杂算法题用 `@[mermaid]` 画数据流，用 `$$...$$` 写状态转移式。
5. 需要隐藏的提示用 `<details><summary>点开看提示</summary> ... </details>`。
6. 题目背景里避免出现成对的 `$`，否则会被当成公式。
