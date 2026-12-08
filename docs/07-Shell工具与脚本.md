# 07 · Shell 工具与脚本（MIT《Missing Semester》Lec 2）

> 日期：2026-12-08 ｜ 计划：Week 1 · D3 ｜ 状态：进行中
> 课程页：<https://missing.csail.mit.edu/2020/shell-tools/>
> 环境：WSL2 · Ubuntu-24.04 ｜ 用户 `chen` ｜ shell `/bin/bash`
> 与 `03` 的分工：`03` 只记 Lec 1（看路 + 重定向 + 管道 + 权限）；本文只记 Lec 2（变量、参数、脚本、find/grep/xargs）

---

## 0. 今天要能答出来的 6 个问题

1. `$foo`、`$1`、`$?` 各是什么？
2. `"$foo"` 和 `'$foo'` 差在哪？
3. `$(cmd)` 和 `<<'EOF'` 是干什么的？
4. `&&` 和 `||` 各在什么情况下继续执行？
5. `find` 和 `grep -r` 分别搜什么？
6. `xargs` 解决的是哪个具体问题？

不查笔记能答完这 6 题，D3 就算过关。

---

## 1. 今天新语句速查

> 判定标准：**这些写法在 `03`（Lec 1）里一次都没出现过**，是今天才第一次用的。

| 写法 | 作用 | 例子 |
|---|---|---|
| `foo=bar` | 定义变量。**等号两边不能有空格**（`foo = bar` 会被当成"执行 foo 命令"） | `foo=bar` |
| `$foo` / `${foo}` | 取变量的值 | `echo $foo` |
| `"$foo"` | **双引号：会展开变量**，但把整串当成**一个**参数（含空格的路径靠它） | `echo "$foo"` |
| `'$foo'` | **单引号：一律不展开**，原样输出 | `echo '$foo'` → 打印 `$foo` |
| `$1` `$2` … | 脚本的第 1、2 个**参数**（`$0` 是脚本名本身） | `sh mcd.sh test1` 里 `$1` = `test1` |
| `$?` | 上一条命令的**退出码**：`0` = 成功，非 0 = 失败 | `ls /nope; echo $?` → `2` |
| `$(cmd)` | **命令替换**：把命令的输出当成一段文字插进来 | `echo "今天是 $(date +%F)"` |
| `cmd <<'EOF' … EOF` | **heredoc**：把下面几行文字当标准输入；`'EOF'` 加引号 = 里面的 `$` 不展开 | 写多行脚本 |
| `a && b` | a **成功**（退出码 0）才执行 b | `cd docs && ls` |
| `a || b` | a **失败**才执行 b | `ls /nope || echo 没有这个目录` |
| `find 起点 -name '*.md'` | 按**文件名/属性**找**文件**（递归、能按大小/时间过滤） | `find . -size +1M` |
| `grep -rn 词 .` | 按**文件内容**搜（`-r` 递归、`-n` 显示行号、`-i` 忽略大小写） | `grep -rn Week docs/` |
| `... \| xargs cmd` | 把左边输出的**每一行**变成右边命令的**参数**（`grep`/`rm` 这类只吃参数的命令靠它接管道） | `find . -name '*.md' \| xargs wc -l` |
| `source f` 或 `. f` | 在**当前 shell** 里执行脚本 —— `cd` 会真的生效（`sh f` 不会） | `source mcd.sh test1` |

---

## 2. 动手练习（逐组打勾）

### 2.1 变量、引号、脚本参数

```bash
mkdir -p /tmp/d3 && cd /tmp/d3

foo=bar
echo $foo            # bar
echo "$foo"          # bar
echo '$foo'          # $foo（单引号不展开）

cat > mcd.sh <<'EOF'
#!/bin/sh
mkdir -p "$1"
cd "$1"
EOF

cat mcd.sh
sh mcd.sh test1      # 建了 test1，但当前目录没变 —— 脚本是子进程
pwd                  # 还是 /tmp/d3
ls                   # test1 出现了
```

**核心结论**：**脚本在子进程里跑，`cd` 影响不到你的 shell**。想改变当前 shell 的目录，只能 `source mcd.sh test1` 或写成函数。

### 2.2 待续

（按今天的顺序逐组补）

---

## 3. Week 1 验收第 1 项

- [ ] 不查教程完成：「找出当前目录下所有 >1MB 的文件，按大小排序，只显示前 10 个」
  - 提示：`find . -size +1M -printf '%s %p\n' | sort -rn | head -10`

---

## 4. 我的笔记 / 卡点

（每组"猜错了什么"写这里）
