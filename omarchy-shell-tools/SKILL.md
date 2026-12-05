---
name: omarchy-shell-tools
description: >
  Omarchy 机器上的 shell 工具选择规则：用 rg / fd / bat / eza / tldr 代替
  grep -r / find / cat / ls / man，并避开 eza 别名、管道丢行号、fd 忽略规则这些
  实测过的陷阱。Triggers: 搜索代码内容、按文件名找文件、读文件某一段、看目录结构、
  查某个 CLI 怎么用、纠结该用哪个 shell 工具、grep/find/cat/ls/man 的结果不满意、
  在大仓库里定位符号、fzf/zoxide/ripgrep/eza/fd/bat/tldr/yt-dlp/try/rtk。
  Not for: 改业务代码、跑测试、Omarchy 桌面配置（用 omarchy skill）、Omarchy 源码开发。
---

# Omarchy Shell 工具选择

目标只有一个：拿到同样的信息，花更少的 token。选错工具的代价不是输出长一点，而是多出十轮
来回——每轮都要重发整个上下文。

下面每条命令都在本机实测过（Omarchy 自带别名 + rg 15.2 / fd 10.5 / eza / bat）。

## 决策表

| 要做的事 | 用这个 | 别用 | 为什么省 |
|---|---|---|---|
| 搜代码内容 | `rg -n <模式> <路径>` | `grep -r` | 默认跳过 .gitignore 和二进制，输出自带文件名+行号 |
| 按文件名找 | `fd <模式> <路径>` | `find <路径> -name` | 语法短，默认跳过忽略项，不用管引号 |
| 只想要文件清单 | `rg --files -g '*.ts' src` | `find . -name '*.ts'` | 忽略规则与 rg 一致 |
| 精确定位一行 | `rg -n '<模式>' <file>` | 通读整个文件 | 只回目标行 |
| 读文件某段 | `bat --decorations=always --paging=never -r 10:40 <file>` | `cat <file>` | 只读需要的行，带行号可直接改 |
| 看目录结构 | `eza --tree --level=2 --git <path>` | `ls -R` | 层级可控，不会炸出几千行 |
| 列目录详情 | `eza -l <path>` | `ls -l` | 本机 `ls` 就是 eza，写全名更稳 |
| 查命令用法 | `tldr <cmd>` | `man <cmd>` | 直接给常用调用，不翻手册 |
| 想快速了解文件/模块结构 | `ast-grep outline <path>` | `cat` 整个文件 / `rg 'function '` 手数 | 一次给出顶层符号、签名和行号 |
| 结构化搜索（语法而非文本） | `ast-grep -p '<pattern>' -l ts <path>` | `rg` 正则拼凑 | 不会误中字符串、注释、同名变量 |
| 下载视频 | `yt-dlp <url>` | — | 已安装 |

## 实战配方

```bash
# 搜内容：限定目录、排除产物、每文件只回 1 条
rg -n --max-count 1 --glob '!dist' 'Electrobun' src/

# 找文件：按扩展名，多个 -e 是"或"
fd -e ts -e tsx . src

# 找文件：正则匹配名字，隐藏文件要 -H
fd -H -d 1 '^\.' .

# 读一段：管道/非 TTY 下不加 --decorations=always 就没有行号
bat --decorations=always --paging=never -r 1:4 package.json

# 目录结构：限制层级，--git 带工作区状态
eza --tree --level=1 --git src

# 按修改时间排序（eza 的正确写法）
eza -l --sort=modified src
```

## ast-grep：看结构，不要用文本猜

`ast-grep` 认语法树，所以能一次回答「这个文件里有什么」，而 `rg` 只能给你文本行。
接手一个不熟悉的文件或模块，先 `outline`，不要再 `cat` 整个文件。

```bash
# 概览单个文件：签名 + 成员摘要，自带行号（文件输入默认 digest 视图）
ast-grep outline src/container.ts

# 概览整个模块：按文件分组，只列名字（目录输入默认 names 视图）
ast-grep outline src/shared

# 要完整签名而不是名字
ast-grep outline --view signatures src/shared

# 只要某几类符号
ast-grep outline --type function src/shared
ast-grep outline --type class,interface src

# 按名字过滤（正则，只匹配顶层项，不匹配成员）
ast-grep outline --match 'Service' src/container.ts

# 只看导出 / 只看导入
ast-grep outline --items exports src/shared
ast-grep outline --items imports src/shared

# 给程序消费：--json 必须用等号传值
ast-grep outline --json=compact src/shared
```

| 参数 | 用途 |
|---|---|
| `--items structure\|exports\|imports\|all` | 顶层项范围；文件默认 `structure`，目录默认 `exports` |
| `--view names\|signatures\|digest\|expanded` | 从「只有名字」到「每个直接成员一行」 |
| `--type class,enum,function,...` | 按符号类型过滤，逗号分隔 |
| `--match <regex>` | 按名字/签名/首行源码过滤，不匹配成员 |
| `--pub-members` | 成员视图只显示 public |
| `-l <lang>` | 从 stdin 读时必须给语言 |

结构化搜索与改写（`run` 是默认子命令，可以省略）：

```bash
# 找所有 console.log 调用：AST 匹配，不会误中字符串或注释
ast-grep -p 'console.log($$$A)' -l ts src

# 改写前先不加 --update-all，确认命中范围再加 -U
ast-grep -p 'console.log($$$A)' -l ts -r '' src

# 用项目里的 YAML 规则集批量扫描 / 修复（没有 sgconfig.yml 会报错，提示 ast-grep new）
ast-grep scan
```

其他子命令：`scan`（规则集）、`test`（测规则）、`new`（生成规则模板）、`lsp`（编辑器用）。
`sg` 这个短名已废弃，会打 deprecated 警告，写全 `ast-grep`。
`rtk ast-grep <...>` 就是同一个命令加输出压缩，不要手动套。

## 陷阱（都在本机踩过）

1. **`ls` 是 `eza` 别名，`-t` 不再是"按时间排序"。** `ls -1t` 直接报
   `error: a value is required for '--time <FIELD>'`；`eza -l -t src` 会把 `src`
   当成 `--time` 的值再报错。要按时间排序写 `eza -l --sort=modified`。
2. **`lt` / `lsa` / `lta` / `ff` 是别名和函数，不是二进制。** 它们定义在交互式 shell
   里，`bash -c` 调用时不存在。一律写全名：`eza --tree --level=2`、`fzf`。
3. **`bat` 在管道里默认摘掉装饰。** `bat --style=numbers --paging=never f | head`
   其实没有行号；必须 `--decorations=always`，否则你以为有行号、改错位置。
4. **`fd` 的忽略规则分两种情况。** 从仓库根搜：`fd -d 2 '^zod$' .` 搜不到
   `node_modules/zod`（被 .gitignore 跳过）；但显式把目录当参数传进去
   （`fd . node_modules`）就会进去。要穿透写 `--no-ignore`，要隐藏文件写 `-H`。
   正因为如此，`fd` 和 `find` 结果不一致时先怀疑忽略规则，别怀疑文件不存在。
5. **`try` 是 shell 函数**，非交互 shell 里没有这个命令。
6. **项目的 `bin/` 不在 PATH。** 写 `./bin/dev`、`bin/rails` 这种显式相对路径，
   不要指望 `bin/dev` 能跑。
7. **`rtk` 已经在 hook 里自动改写命令了**（Claude Code 的 PreToolUse）。不要再手动套
   一层 `rtk`；只有输出明显坏掉（该有输出却是空、与退出码矛盾、乱码）才用
   `rtk bypass <cmd>`；想看看省了多少用 `rtk gain`。
8. **`ast-grep outline` 的视图跟着输入变。** 传文件默认 `digest`（签名+成员摘要），传目录
   默认 `names`（只有名字）。要两边一致就显式 `--view`，否则你会以为目录里没有函数签名。
9. **`--json` 必须用等号传值**：`--json=compact`。写成 `--json compact` 时 `compact`
   会被当成路径参数，然后你会看到一个莫名其妙的「找不到 compact 文件」。

## 交互式工具：AI 不要调用

这些需要 TTY 和按键，agent 一调用就挂住或等输入，白烧 token：

| 工具 | 真实形态 | 想用时的替代 |
|---|---|---|
| `ff` | `fzf --preview 'bat ...'` | `fd` / `rg` 直接给结果 |
| `zoxide` 的 `cd` | 改写交互式 cd | `cd <绝对或相对路径>` |
| `lt` / `lsa` / `lta` | eza 别名 | `eza --tree --level=2` / `eza -la` |
| `Ctrl+R` 历史搜索 | 按键绑定 | 直接写命令 |
| `try` | shell 函数 | 需要实验目录时自己 `mkdir ~/Work/tries/<name>` |

需要用户动手时，告诉他用哪个，而不是自己执行。

## 反模式

- `grep -rn 'x' .` → `rg -n 'x'`
- `find . -name '*.ts'` → `fd -e ts`
- `cat 大文件` → `rg -n <关键词>` 定位，再 `bat -r a:b`
- `ls -1t` / `ls -R` → `eza -l --sort=modified` / `eza --tree --level=2`
- `fd .` 全盘扫 → 先 `eza --tree --level=2`，再往下钻
- 命令输出接 `| head -50` 兜底 → 优先用工具自带的 `--max-count` / `-d` / `-r`
- 想知道文件里有哪些函数/类 → `ast-grep outline <file>`，不要 `rg 'function '` 手数

## 自检

拿不准工具是否可用时，一条命令问清楚：

```bash
for c in rg fd bat eza tldr ast-grep zoxide fzf; do printf '%-6s %s\n' "$c" "$(command -v $c || echo MISSING)"; done
```

`tldr <cmd>` 没命中（本地缓存缺条目）时再退回 `man`，不要一开始就 `man`。