# 03 · Shell 基础（MIT《Missing Semester》Lec 1）

> 日期：2026-11-28 ｜ 计划：Week 1 · D2 ｜ 状态：✅ 已完成（2026-12-08：5 组练习 + §0 五问 4.5/5）
> 课程页：<https://missing.csail.mit.edu/2020/course-shell/>（B 站搜「Missing Semester 中文字幕」有整套）
> 环境：WSL2 · Ubuntu-24.04 ｜ 用户 `chen` ｜ shell `/bin/bash`

---

## 0. 今天要能答出来的 5 个问题

1. `pwd` 和 `ls` 分别回答什么问题？
2. `cat` 和 `less` 什么时候用哪个？
3. `>` 与 `>>` 差一个字符，行为差在哪？`2>&1` 是干什么的？
4. 管道 `|` 里流动的到底是什么？
5. 为什么 `./semester` 跑不起来，而 `sh semester` 可以？

不查笔记能答完这 5 题，D2 就算过关。

> **2026-12-08 实测：4.5 / 5。** 唯一失分是第 4 题——答成"进程"，正确是**字节流（文本流）**：`|` 只是把左边程序的 stdout 接到右边程序的 stdin，两端才是进程。

---

## 1. 看课要点（约 50 分钟，1.5–2 倍速）

| 段落 | 主题 | 必须记住的结论 |
|---|---|---|
| 0:00–05:00 | 为什么要 shell | 图形界面只能做「按钮已经存在」的事；shell 能把已有程序组合起来，做没人预先设计过的任务 |
| 05:00–15:00 | 提示符与文件系统 | `missing:~$` = 主机名 + 当前目录；`~` 是家目录；路径分隔符是 `/` |
| 15:00–25:00 | 移动与查看 | `pwd` `cd` `ls` `man` `cat` `less`；`ls -l` 行首 `d` 表示目录、`-` 表示普通文件 |
| 25:00–35:00 | 重定向 | `<` 输入、`>` 覆盖输出、`>>` 追加；**重定向是 shell 干的，不是程序干的** |
| 35:00–45:00 | 管道 | `\|` 把左边程序的 stdout 接到右边程序的 stdin |
| 45:00–50:00 | 权限与 sudo | `chmod +x` 加执行位；`sudo echo x > f` 会 Permission denied，要用 `echo x \| sudo tee f` |

**一句话记住重定向**：程序只管「从标准输入读、往标准输出/标准错误写」，**把一个流接到另一个身上，是 shell 的工作**。

| 编号 | 名字 | 默认去处 | 重定向写法 |
|---|---|---|---|
| 0 | stdin | 键盘 | `< file` |
| 1 | stdout | 屏幕 | `> file` / `>> file` |
| 2 | stderr | 屏幕 | `2> file` / `2>> file` |
| — | 两个流一起 | — | `> file 2>&1`（顺序不能颠倒） |

---

## 2. 命令速查（贴墙版）

| 命令 | 作用 | 常用写法 |
|---|---|---|
| `pwd` | 我在哪 | `pwd` |
| `ls` | 有什么 | `ls -la`（含隐藏文件 + 权限 + 大小） |
| `cd` | 去哪 | `cd ~/cs/cs-journey`；`cd -` 回到上一个目录 |
| `cat` | 一次全打出来（短文件） | `cat README.md` |
| `less` | 分页看（长文件） | `less docs/02-学习计划.md`，空格下翻、`q` 退出 |
| `man` | 手册 | `man ls`（`q` 退出）；`ls --help` 更快 |
| `head` / `tail` | 头 / 尾几行 | `head -n 20 f`、`tail -f app.log` |
| `grep` | 搜内容 | `grep -n "Week" docs/02-学习计划.md` |
| `touch` | 建空文件 / 更新时间戳 | `touch a.txt` |
| `rm` | 删（**没有回收站**） | `rm -i a.txt` 先问一次 |
| `chmod` | 改权限 | `chmod +x run.sh` |

---

## 3. 动手练习（D2 主场，逐条打勾）

> 规则：每条先**猜**结果，再敲回车。猜错的地方，就是今天真正的收获。

### 3.1 认路（5 分钟）

```bash
pwd
ls -la ~
cd ~/cs/cs-journey
pwd
ls -la
cd docs && ls && cd -      # cd - 回到上一个目录
```

### 3.2 cat 还是 less（5 分钟）

```bash
cd ~/cs/cs-journey
cat README.md                        # 短，一屏打完
less docs/02-学习计划.md              # 929 行，空格下翻，q 退出
head -n 20 docs/02-学习计划.md
```

### 3.3 重定向（10 分钟，核心）

```bash
cd ~/cs/cs-journey
echo hello > /tmp/a.txt          # 覆盖
echo world >> /tmp/a.txt         # 追加
cat /tmp/a.txt                   # 应该是两行

ls /nonexistent > /tmp/out.txt 2> /tmp/err.txt    # 两个流分家
cat /tmp/out.txt                 # 空文件
cat /tmp/err.txt                 # 报错信息在这

ls /nonexistent > /tmp/both.txt 2>&1              # 合成一份
cat /tmp/both.txt
```

### 3.4 管道（10 分钟，核心）

```bash
ls /usr/bin | grep "^git"                     # 只看以 git 开头的
cat docs/02-学习计划.md | grep -n "Week 1"
ls -la ~ | sort -k5 -n | tail -5              # 家目录最大的 5 个（第 5 列是字节数）
```

### 3.5 权限与 shebang（10 分钟，Lec 1 结尾的重头戏）

```bash
mkdir -p /tmp/missing && cd /tmp/missing
touch semester
nano semester        # 写入下面两行；Ctrl+O 回车保存，Ctrl+X 退出
```

`semester` 的内容（`#!` 这一行必须逐字一致）：

```sh
#!/bin/sh
curl --head --silent https://missing.csail.mit.edu
```

然后：

```bash
ls -l semester        # 注意权限位里没有 x
./semester            # Permission denied —— 为什么？
sh semester           # 能跑！因为 sh 自己读文件当脚本，不需要 x 位
chmod +x semester     # 加上执行位
ls -l semester        # 现在多了 x
./semester            # 能跑了
./semester | grep -i "last-modified" > ~/last-modified.txt
cat ~/last-modified.txt
```

---

## 4. 原课练习（选做，今晚做够 3 道即可）

- [ ] `echo $SHELL` 确认自己跑的是 `/bin/bash`
- [x] `/tmp/missing` 里 `touch semester`，写入 shebang + curl 两行（2026-12-08）
- [x] `./semester` 失败 → `man chmod` → `chmod +x` → 成功（2026-12-08）
- [x] 用 `|` 和 `>` 把 last-modified 写进 `~/last-modified.txt`（2026-12-08，`last-modified: Thu, 08 Oct 2026 16:46:36 GMT`）
- [ ] 解释 `#!/bin/sh` 为什么必须写、写成 `#!/ bin/sh` 会怎样

---

## 5. Week 1 验收三项（D6 前完成即可）

- [ ] 不查教程完成：「找出当前目录下所有 >1MB 的文件，按大小排序，只显示前 10 个」
- [x] 能解释 `|`、`>`、`>>`、`2>&1` 各做什么（2026-12-08）
- [x] GitHub 仓库存在且有提交（`d14406d`，2026-11-28）

## 6. 我的笔记 / 卡点

（每条练习「猜错了什么」写这里；卡住超过 30 分钟记进计划第 12 节「卡点手册」）

### 2026-12-08 · D2 五组练习实测

| 组 | 得分 | 猜错的地方 / 学到的东西 |
|---|---|---|
| 3.1 认路 | ✅ | `cd -` 会**额外打印**切换后的目录路径；`&&` = 前面成功了才执行后面 |
| 3.2 cat/less | 4/5 | 问"`/Logisim` 跳到哪里"，只答"搜索"不算答对，要报**第 45 行** |
| 3.3 重定向 | **5/5** | `ls /nonexistent > out.txt` 会出现**0 字节文件** —— 证明 `>` 是"先开门、后执行" |
| 3.4 管道 | 4/5 | ① `grep -n "Week 1"` 猜 3 行、实际 **4 行**；② `sort -k5` 是第 5 **列**不是第 5 行；③ **`ls` 第 5 列对目录恒为 4096**，所以 `ls -la ~ \| sort -k5 \| tail -5` 排出来的是目录，不是大文件（要查真实占用得用 `du -sh`） |
| 3.5 权限 | **5/5** | `./semester` → `-bash: ./semester: Permission denied`；`chmod +x` 后变 `-rwxr-xr-x`；`sh semester` 不需要 `x`、也不看 shebang |

**§0 五问：4.5/5**（第 4 题"C 管道里流动的是什么"答成"进程"，应为**字节流**）。

**顺带搞懂的（不在原题里）**：

- 新建文件默认 `644`、目录默认 `755`（`umask` 022 的结果），**`x` 位要人手动加**；
- Linux **只看权限位，不看内容和后缀** —— 内容明明是脚本、第一行还写着 `#!`，没有 `x` 照样不能跑；
- 例外：`gcc -o a.out a.c` 生成的可执行文件自带 `755`，所以"新文件都没 `x`"只对 `touch` / `>` / 编辑器新建成立；
- `#!/bin/sh` 里的 `/bin/sh` 就是 **dash**（`ls -l /bin/sh` 可见 `-> dash`）；shebang 只在**直接执行**（`./x`）时由内核读取。
