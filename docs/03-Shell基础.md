# 03 · Shell 基础（MIT《Missing Semester》Lec 1）

> 日期：2026-11-28 ｜ 计划：Week 1 · D2 ｜ 状态：进行中
> 课程页：<https://missing.csail.mit.edu/2020/course-shell/>（B 站搜「Missing Semester 中文字幕」有整套）
> 1环境：WSL2 · Ubuntu-24.04 ｜ 用户 `chen` ｜ shell `/bin/bash`

---

## 0. 今天要能答出来的 5 个问题

1. `pwd` 和 `ls` 分别回答什么问题？
2. `cat` 和 `less` 什么时候用哪个？
3. `>` 与 `>>` 差一个字符，行为差在哪？`2>&1` 是干什么的？
4. 管道 `|` 里流动的到底是什么？
5. 为什么 `./semester` 跑不起来，而 `sh semester` 可以？

不查笔记能答完这 5 题，D2 就算过关。

--- test

## 1. 看课要点（约 50 分钟，1.5–2 倍速）

| 段落 | 主题 | 必须记住的结论 |
|---|---|---|
| 0:00–05:00 | 为什么要 shell | 图形界面只能做「按钮已经存在」的事；shell 能把已有程序组合起来，做没人预先设计过的任务 |
| 05:00–15:00 | 提示符与文件系统 | `missing:~$` = 主机名 + 当前目录；`~` 是家目录；路径分隔符是 `/` |
| 15:00–25:00 | 移动与查看 | `pwd` `cd` `ls` `man` `cat` `less`；`ls -l` 行首 `d` 表示目录、`-` 表示普通文件 |
| 25:00–35:00 | 重定向 | `<` 输入、`>` 覆盖输出、`>>` 追加；**重定向是 shell 干的，不是程序干的** |
| 35:00–45:00 | 管道 | `\|` 把左边程序的 stdout 接到右边程序的 stdin |
| 45:00–50:00 | 权限与 sudo | `chmod +x` 加执行位；`sudo echo x > f` 会 Permission denied，要用 `echo x \| sudo tee f` |

**一句话gggg记住重定向**：程序只管「从标准输入读、往标准输出/标准错误写」，**把一个流接到另一个身上，是 shell 的工作**。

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
- [ ] `/tmp/missing` 里 `touch semester`，写入 shebang + curl 两行
- [ ] `./semester` 失败 → `man chmod` → `chmod +x` → 成功
- [ ] 用 `|` 和 `>` 把 last-modified 写进 `~/last-modified.txt`
- [ ] 解释 `#!/bin/sh` 为什么必须写、写成 `#!/ bin/sh` 会怎样

---

## 5. Week 1 验收三项（D6 前完成即可）

- [ ] 不查教程完成：「找出当前目录下所有 >1MB 的文件，按大小排序，只显示前 10 个」
- [ ] 能解释 `|`、`>`、`>>`、`2>&1` 各做什么
- [x] GitHub 仓库存在且有提交（`d14406d`，2026-11-28）

## 6. 我的笔记 / 卡点

（每条练习「猜错了什么」写这里；卡住超过 30 分钟记进计划第 12 节「卡点手册」）

-
