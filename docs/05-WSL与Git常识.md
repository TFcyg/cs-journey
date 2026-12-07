# 05 · WSL 与 Git 常识（原理 + 踩坑手册）

> **定位**：这里放"**为什么**"和"**踩过的坑**"，**不用背**；要背的短条目在 [`04-需记忆清单.md`](04-需记忆清单.md)。
> **来源**：2026-11-25 ~ 11-28 环境搭建会话（WSL 安装 → GitHub 打通 → 路径/重定向/git 模型答疑）的整理。
> **用法**：概念卡住时来查；报错时先看第 8 节「踩坑记录」。

---

## 1. WSL 与 Ubuntu 是什么关系

| 名词 | 是什么 | 比喻 |
|---|---|---|
| **WSL**（Windows Subsystem for Linux） | Windows 里的一个"Linux 运行功能"，底层是一个轻量虚拟机 | **房子**（水电网都通好了） |
| **Ubuntu 24.04** | 装在 WSL 里的一个具体 Linux 发行版 | **房子里住的人** |

所以：**开始菜单里搜到的 "Ubuntu"、Windows Terminal 里的 "Ubuntu-24.04" 配置、PowerShell 里敲的 `wsl`，进去的都是同一个 Ubuntu**，只是入口不同。

**这台机器的实测参数**（2026-11-28）：

| 项 | 值 |
|---|---|
| WSL 版本 | 3.0.5.0，内核 6.18.58.1（WSL2 架构） |
| WSLg | 1.0.79（支持跑 Linux 图形程序，但没有桌面） |
| 发行版 | Ubuntu-24.04（WSL 版本 2） |
| 登录用户 | `chen`（uid 1000），shell = `/bin/bash` |
| 终端程序 | Windows Terminal 1.25 |
| 已装工具 | `git`、`nano`、`curl`、`code`（指向 Windows 版 VS Code） |

**为什么它开出来是黑窗口**：Linux 本来就用命令行干活，图形界面是额外的一层皮。日常分工应该是——**Windows 管图形（VS Code、浏览器、资源管理器），WSL 管跑命令和存代码**。

### 1.1 Windows Terminal 是什么（三层关系）

```
Windows Terminal      ← 窗口程序（终端模拟器）：只负责画字 + 收键盘
   └─ shell           ← 真正执行命令的解释器：PowerShell / cmd / bash
        └─ Ubuntu-24.04（跑在 WSL2 里）   ← 操作系统：有文件、有进程、有用户
```

- **Terminal 本身不执行任何 Linux 命令。** 它把按键转成字节流，经伪终端（pty）交给里面的 `bash`；`bash` 的输出再被它画到屏幕。它只是一块"会打字的屏幕"。
- 一个 Terminal **窗口**里可以开多个**标签页**，每个标签页跑不同的 shell（PowerShell、cmd、bash、甚至 ssh 到远程服务器）。
- 关掉标签 = 结束那个 shell 进程，**不等于关闭 Ubuntu/WSL**（用 `wsl -l -v` 看 STATE 是否为 Running）。

**你这台机器上已注册的 4 个 profile**（配置在 `%LOCALAPPDATA%\Packages\Microsoft.WindowsTerminal_8wekyb3d8bbwe\LocalState\settings.json`）：

| `∨` 菜单里的名字 | 实际启动的是什么 |
|---|---|
| Windows PowerShell ← **默认 profile**（按 `+` 打开的就是它） | `powershell.exe` |
| 命令提示符 | `cmd.exe` |
| Azure Cloud Shell | 微软云端的 shell（用不到） |
| **Ubuntu-24.04** | `wsl.exe -d Ubuntu-24.04` → 里面的 `bash` |

**五种打开方式**（快 → 慢）：

1. 已在 Terminal 窗口里：`Ctrl+Shift+Space`，或点标签栏最右端的 **`∨`** → 选 `Ubuntu-24.04`（同一个窗口里新开一个标签）
2. `Win+R` → 输入 `wt -p "Ubuntu-24.04"` → 回车（一步直达，最省事）
3. 开始菜单搜 `Ubuntu`，点那个圆形 Ubuntu 图标
4. PowerShell 或 cmd 里敲 `wsl`（进默认发行版），或 `wsl -d Ubuntu-24.04` 指定发行版
5. `Win+X` → 「终端」→ 再按第 1 条

> **最常见的误会**：以为 `+` 就是开 Ubuntu。**不是** —— `+` 只开"默认 profile"，你这台设的是 Windows PowerShell，所以按 `+` 出来的是 `PS C:\...>`。要进 Ubuntu 必须走 `∨`（或上面第 2–4 条）。

> **想改成"打开 Terminal 直接是 bash"**：把 `settings.json` 里的 `"defaultProfile"` 从 PowerShell 的 GUID `{61c54bbd-c2c6-5271-96e7-009a87ff44bf}` 改成 Ubuntu 的 `{1c9ae94e-015f-55bf-9f76-2fbc0bac8de3}`；或者在 Terminal 设置界面「启动 → 默认配置文件」里直接选。

### 1.2 WSL 的密码是什么、忘了怎么重置

**结论**：就是**你第一次启动 Ubuntu 时自己设的那个 password**（这台机器 `/etc/shadow` 里记录的最近修改时间是 2026-11-25）。它和 Windows 登录密码 / PIN / Microsoft 账号 / GitHub 密码**完全无关**，只用于 WSL 里 `sudo` 时的身份验证。

| 问题 | 答案 |
|---|---|
| 能查回原密码吗？ | **不能**。系统只存单向哈希（`/etc/shadow`，`-rw-r----- root:shadow`），普通用户连读都读不到，反推不可能 |
| 现在什么状态？ | `passwd -S chen` → `chen P 2026-11-25 ...`：`P` = 已设密码（`NP` 无密码、`L` 锁定）；`sudo -n true` 报 `a password is required` = sudo 确实要密码 |
| 什么时候才会用到？ | 只在 `sudo xxx`（装软件、改系统配置）时。**打开 Ubuntu 标签不会问密码**，因为 WSL 直接以 `chen` 身份启动、跳过了登录（见 `/etc/wsl.conf` 的 `[user] default=chen`） |

**验证某个候选密码对不对**（安全，不会锁号）：

```bash
sudo -v        # 提示 [sudo] password for chen: ；输对了直接回提示符（无输出=对），且 15 分钟内不用再输
su - chen      # 另一种验证方式
```

> **`[sudo] password for chen:` 停在那里不动，是在等你输密码 —— 这不是卡住。** Linux 输密码时**一个字符都不显示**（连 `*` 都没有），正常打字后回车即可。
>
> - 输错：`Sorry, try again.`；连错 3 次自动退出，**不会锁号**，再执行一次命令重输即可
> - 输对：无任何提示，直接执行你 `sudo` 后面的命令；同一窗口 **15 分钟内免密**（`sudo -k` 可立即清除）
> - 忘了：`Ctrl+C` 取消，回 PowerShell 用下面的 `wsl -u root passwd chen` 重设
>
> 这和 `head` 那种"程序霸占终端"的假死不同：**`sudo` 确实在等你的输入，只是故意不回显**；判断依据是屏幕上有 `[sudo] password for ...` 这个明确的提示。

**忘了就重置 —— 不需要旧密码**：WSL 允许从 Windows 侧以 `root` 启动，而 root 在 WSL 里默认没有设过密码，这条通道不经过 Linux 登录认证：

```powershell
# 在 PowerShell 里执行（不是在 Ubuntu 窗口里）
wsl -d Ubuntu-24.04 -u root passwd chen
```

按提示输两遍新密码即可。也可以先 `wsl -u root` 进去，再执行 `passwd chen`。

> **为什么能绕过**：`wsl -u root` 是 Windows 侧直接创建 root 进程，不走 Linux 的登录（PAM）流程。所以这条通道等于"物理接触机器的人就能改密码"——**WSL 的 root 通道要按管理员权限对待**。
>
> **不要做**：把密码写进 README / 笔记 / 仓库（公开仓库 = 全网可见）；也不要和邮箱、网银共用同一个密码。

---

## 2. 三种"黑窗口"怎么区分

长得几乎一样，但执行的语言完全不同：

| | 提示符 | `uname -a` | `pwd` 输出 | 路径写法 |
|---|---|---|---|---|
| cmd | `C:\Users\陈远刚>` | `'uname' 不是内部或外部命令` | `C:\Users\陈远刚` | `D:\my course` |
| PowerShell | `PS C:\Users\陈远刚>` | `无法将"uname"项识别为 cmdlet` | 同上 | `D:\my course` |
| **WSL bash** | `chen@TF16S:~$` | `Linux TF16S 6.18... microsoft-standard-WSL2 ... GNU/Linux` | `/home/chen` | `/mnt/d/my course` |

**一眼分辨法（唯一可靠的）：敲 `uname -a`**

| 看到什么 | 你在哪 |
|---|---|
| `Linux ... microsoft-standard-WSL2 ... GNU/Linux` | ✅ WSL bash（Linux） |
| `无法将"uname"项识别为 cmdlet、函数…` | PowerShell |
| `'uname' 不是内部或外部命令` | cmd |

> **`pwd` 不能当判据**：PowerShell 里 `pwd` 是 `Get-Location` 的**别名**，cmd 里是 `cd` 的无参形式，三个窗口都能"正常"执行。要分辨，必须用**只有 Linux 才有**的命令（`uname`、`head`、`grep`）。
>
> 反过来也一样好记：你在 PowerShell 里敲 `head`/`grep`/`ssh` 报 **`无法将…项识别为 cmdlet`**，就是在提示你"窗口开错了，这命令不是 Windows 的"。

**一条命令都不许敲时，看提示符**：

| 提示符长相 | 结论 |
|---|---|
| `chen@TF16S:~/cs/cs-journey$` | bash（`用户@主机:路径$`，路径用 `/`） |
| `PS C:\Users\陈远刚>` | PowerShell（开头有 `PS`，路径用 `\`） |
| `C:\Users\陈远刚>` | cmd（没有 `PS`） |

提示符 `chen@TF16S:/mnt/d/my course$` 的信息量：`chen` 用户名、`TF16S` 主机名、`/mnt/d/my course` **当前目录**、`$` 表示普通用户（root 是 `#`）。

---

## 3. 文件系统：一棵树 + 三个挂载点

```
/                       ← 根，唯一的起点（没有 C: D: 之分）
├── home/chen           ← 你的家目录，写作 ~
├── mnt/c   /mnt/d      ← Windows 的 C: D: 挂载点（慢，跨文件系统）
├── usr/bin             ← ls、git、curl 这些"命令"其实就是这里的文件
├── tmp                 ← 临时目录，重启可能清空
└── sys  /proc          ← 内核暴露的"硬件/进程信息"，读它能看到温度、电池
```

三条推论：

1. **Windows 盘是"外挂"**：`/mnt/d` 读写要经过文件系统转换，比 `/home` 慢好几倍 → **git 仓库一定放 `/home/chen`（`~/`）**，别放 `/mnt/d`。
2. **命令就是文件**：`which git` → `/usr/bin/git`。所以"找不到命令"= 那个文件不在 `PATH` 里。
3. **Linux 没有"盘符"概念**：只有一棵树，所有东西都挂在树上。

---

## 4. "本地仓库"到底是什么

### 4.1 定义：一个带 `.git/` 的普通目录

git 判断"这里是不是仓库"，是**从当前目录一级一级往上找 `.git/`**（不看目录名、不看盘符、不看是否联网）。所以：

- 你在 `docs/` 子目录里 `ls -a` 看不到 `.git`（实测：只有 `.` 和 `..`），但**你依然在这个仓库里**
- 所以「看当前目录有没有 `.git`」是个**会翻车的判据**；用 `git rev-parse --show-toplevel` 问 git 本人
- `.git/` 只需在**仓库根**有一份，所有子目录自动属于它

```
git rev-parse --show-toplevel     # 问 git：我现在属于哪个仓库？
```

- 输出 `/home/chen/cs/cs-journey` → 是正主
- 输出 `/mnt/d/my course/cs-journey` → 你在**废弃备份**里
- 输出 `fatal: not a git repository` → 你不在任何仓库里

### 4.2 一个 WSL 里能有几个仓库？

**无限个。** 每个仓库互相独立（独立历史、独立分支、独立远端）。开新仓库就是：

```bash
mkdir -p ~/code/hello && cd ~/code/hello && git init
```

### 4.3 三样"不属于任何仓库"的东西（多个仓库共用）

| 东西 | 位置 | 作用 |
|---|---|---|
| 身份（名字 + 邮箱） | `~/.gitconfig` | 每个 commit 署谁的名（**这决定了 GitHub 上头像挂谁**） |
| SSH 密钥 | `~/.ssh/id_*` | 向 GitHub 证明"我是 TFcyg"，一次配好免密 |
| GitHub 账号 | 云端 | 仓库的托管方 |

> **踩坑提醒（真实发生过）**：commit 的 author email 决定归属。用 `chen@example.com` 这种占位邮箱，提交会挂到**陌生人账号**上（那次挂到了 `Bug93`）。你的正确格式是 `<用户ID>+<用户名>@users.noreply.github.com` = `292031138+TFcyg@users.noreply.github.com`。
> 另一个坑：用**手机号邮箱**（`1770xxxx@163.com`）会把手机号永久写进公开仓库的提交记录里 —— 这就是当初必须改写作者的原因。

---

### 4.4 `.git/` 里面到底有什么（删了为什么回不去）

| 内容 | 是什么 | 删掉的后果 |
|---|---|---|
| `objects/` | **所有版本的内容**：每份文件按内容哈希命名、压缩存储（commit / tree / blob 全在这） | 历史全灭，`git log` 无从谈起 |
| `refs/heads/main` | 分支指针，就是个文本文件，内容一行哈希 | 不知道 `main` 指向哪个提交 |
| `HEAD` | 我此刻站在哪个分支 / 哪个提交 | `git status` 直接 `fatal: not a git repository` |
| `index` | **暂存区**：`git add` 放进去、还没 commit 的东西 | 暂存状态丢失 |
| `config` | 本仓库配置，`[remote "origin"] url = ...` 就在这 | 与 GitHub 的关联消失（这就是"不能 push"的直接原因） |
| `logs/`（reflog） | HEAD 的移动轨迹，误操作后的救命绳 | 救不回来 |

三种严重程度：

1. **工作区文件还在** —— `docs/*.md` 一个不少，目录退化成"普通文件夹"
2. `git status` → `fatal: not a git repository`（判据就是 §4.1 的 `git rev-parse --show-toplevel`）
3. 历史、分支、tag、stash、remote 地址**全部消失**

**能不能救**：

| 情况 | 结果 |
|---|---|
| **push 过** | `git clone <GitHub 地址>` 拿回"最后一次 push"的状态；**本地未推的提交永久丢失** |
| **没 push 过** | 永久丢失。`rm -rf .git` 不进回收站，没有恢复手段 |

> **一句话**：工作区是"当前这一页"，`.git` 是"整本账 + 目录 + 索引"。**删 `.git` 不是删文件，是烧账本。**
> 另外两条：`git init` = 在普通目录里新建一个 `.git`（文件夹 → 仓库）；**永远不要手动编辑 `.git` 里的文件**，要动就用 `git` 命令。

---

## 5. 仓库 ↔ GitHub 的关联存在哪里

**关键结论**：`git init` 只造了一个本地仓库，它**根本不知道 GitHub 存在**。关联是手动写进 `.git/config` 的一小段配置。

真实内容（你这台机器上的）：

```ini
[remote "origin"]                          # ★ 关联就是这三行
	url = git@github.com:TFcyg/cs-journey.git
	fetch = +refs/heads/*:refs/remotes/origin/*
[branch "main"]
	remote = origin                          # 让 git push 不带参数也知道推到哪
	merge = refs/heads/main
```

四种操作：

| 想干什么 | 命令 |
|---|---|
| 建关联 | `git remote add origin <地址>` |
| 改地址 | `git remote set-url origin <新地址>` |
| 断开关联 | `git remote remove origin` |
| 看当前关联 | `git remote -v` |

**两种通道**：

| 通道 | 地址长相 | 认证 |
|---|---|---|
| HTTPS | `https://github.com/TFcyg/cs-journey.git` | 用户名 + Token |
| **SSH（在用）** | `git@github.com:TFcyg/cs-journey.git` | `~/.ssh/` 密钥对，免密 |

**所以「有 `.git` 文件夹」≠「会被传到 GitHub」**。传不传取决于两件事：`.git/config` 里有没有 `remote`，以及你有没有主动 `push`。
（`D:\my course\cs-journey` 就是活教材：它有 `.git`，但 `remote -v` 是空的 → 一次也传不上去。）

---

## 6. `git push` 到底传什么（Word 会不会传）

### 6.1 传的是"提交"，不是"文件夹现状"

```
你的目录
   │ ① 被 .gitignore 挡住 → 永远看不见
   ▼
git 可见的文件
   │ ② 没 add → untracked（`??`），不带
   ▼
暂存区
   │ ③ 没 commit → 只停在暂存区，不带
   ▼
本地仓库（.git 里的提交历史）
   │ ④ 没 push → 只在你硬盘上
   ▼
GitHub
```

> **目录里有什么不算数，打过包的（commit）才上船。**

### 6.2 Word / 二进制文件：会传，但代价大

在你这台机器上做的实测：

| 操作 | `.git` 体积 |
|---|---|
| 放入 1 个 200 KB 的 `报告.docx` + 1 个 md，第 1 次 commit | **376 KB** |
| 往 Word 里再加 200 KB 内容，第 2 次 commit | **788 KB**（几乎翻倍） |

原因：git 按内容寻址，相同内容只存一份；**但 Word 每次修改整份内容都变了**，所以每次提交都新增一整份副本。后果：

| 后果 | 说明 |
|---|---|
| 体积失控 | 改 20 次 = 历史里 20 份；即使后来删掉，历史里的删不掉 |
| 无法比较 | GitHub 显示 `Binary file not shown`，`git diff` 只说 "Binary files differ" |
| 公网永久 | 推上去就能被 clone，敏感内容很难彻底清除 |
| 硬限制 | **单文件 > 100 MB 直接拒绝**，> 50 MB 每次警告 |

**取舍**：笔记用 `.md`（能 diff、体积小、可合并）；Word/PPT 只放最终交付版；视频/安装包/数据集放网盘，别进 git。

---

## 7. ahead / behind / diverged：三种"不同步"

git 是**分布式**的：本地 `.git` 是**完整仓库**，GitHub 只是"另一份拷贝"，**两者之间没有任何自动同步**。

`origin/main` 只是一个**本地书签**，记录"上次与远端交流时远端在哪"。

| `git status -sb` | 含义 | 处方 |
|---|---|---|
| `## main...origin/main` | 一致 | 无 |
| `[ahead N]` | 本地多 N 个提交（最常见） | `git push` |
| `[behind N]` | 远端多 N 个（网页改过 / 另一台机器推过） | `git pull` |
| `[ahead N, behind M]` | 分叉 | `git pull --rebase` → `git push` |

沙盒实测（`/tmp` 里造的假远端，已清理）：

```
本地提交 3 次、只推 1 次        → ## main...origin/main [ahead 2]
另一处又推了 1 个提交后 fetch   → ## main...origin/main [ahead 2, behind 1]
此时直接 push                  → ! [rejected] main -> main (non-fast-forward)
git rebase origin/main         → 回到 [ahead 2]，历史变成 c1 → c4 → c2 → c3
```

**真正的风险只有一个**：没推的提交**只存在于你这块硬盘**上。硬盘坏、重装、误删 `.git` → 那些工作就真的没了。
所以：**本地提交 ≠ 备份；`push` 之后才算存进银行。**

单人单机、不动网页的情况下，永远只是 `ahead`，**永远不会冲突**（push 是快进）。会分叉只有 4 种原因：在 GitHub 网页上改过文件、另一台机器 clone 过、多人协作、force push 后别处留了旧历史。

---

## 8. 踩坑记录（本次会话真实遇到，含解法）

| # | 现象 | 原因 | 解法 |
|---|---|---|---|
| 1 | 从 Windows 拷进 WSL 的 `.sh` 一跑就报 `set: -\r: invalid option` | 文件是 **CRLF**，`\r` 被 bash 当成参数 | `sed -i 's/\r$//' f.sh`，或 PowerShell 里 `-replace "\`r\`n","\`n"`。仓库已用 `.gitattributes` 强制 `*.md/*.sh/*.c text eol=lf` |
| 2 | `git log` 命令卡死不动 | 输出进了 `less` 分页器，非交互环境下不会自动退出 | 用 `git --no-pager log ...`，或 `git config --global core.pager cat` |
| 3 | 从 `/mnt/c` 复制进仓库的文件变成 `755`（可执行） | Windows 侧权限映射带来的副作用 | `chmod 644 f`；`.gitattributes`/`filemode` 会记录这个位 |
| 4 | 敲 `cat 第一<Tab>` 报 `syntax error near unexpected token 'newline'` | `<Tab>` 被当成字面文字，`<` 是输入重定向、`>` 后面空着 | Tab 是**按键**，不是要打的字符 |
| 5 | `cat D/my course/x.md` 报 `No such file or directory`（两条） | ① 没有 `D:` 盘符 → 要用 `/mnt/d`；② 空格把路径切成了两个参数 | `cat "/mnt/d/my course/x.md"` |
| 6 | 推上去的仓库是"旧备份"，内容比本地少 | `D:\my course\cs-journey` 里有 `_已迁移到WSL.txt` 声明它是废弃备份；真仓库在 `~/cs/cs-journey` | 用真仓库 force push 覆盖；并把旧备份的 `remote remove origin` 断开，防止再犯 |
| 7 | GitHub 上贡献者是陌生人账号 | commit 的 author email 是占位邮箱 / 手机号邮箱 | 改成 `<id>+<user>@users.noreply.github.com`，并 `rebase/filter-branch` 改写历史 |
| 8 | GitHub 网页打不开 / 注册页提示 "enable JS" | 前者是前端 IP 轮换（换节点/等 20 秒即可）；后者是 DataDome 风控挡住了 `/signup`（与浏览器设置无关） | 换网络 / 换手机热点 / 用 `+` → New repository 弹窗重试 |
| 9 | `cd \cs\cs-journey\docs` 报 `cd: cscs-journeydocs: No such file or directory` | **`\` 是转义符不是路径分隔符**，每个 `\` 都把自己和后面字符的"特殊性"一起吃掉，三段路径粘成一坨。前三条 `cd \cs` / `cd \cs-journey` / `cd \docs` 之所以"成功"，是因为它们恰好等于 `cd cs` / `cd cs-journey` / `cd docs`，**被同名目录掩盖了真实错误** | 用 `/`：`cd ~/cs/cs-journey/docs`（一条命令跨任意多层）。`\` 只用于转义空格 `my\ course`、`\$`、行尾续行 |
| 10 | 敲了 `head`（没带文件名），之后再敲 `q` `d` `exit` `end` `hed` 全无反应，像死机 | 不带文件名时 `head` 读 **stdin**（= 键盘），终端被它接管。此时 `q` 不再是 `less` 的退出键、`exit` 也不再是 bash 命令 —— 它们只是给 `head` 的**输入数据**（实测 `printf 'q\nd\nexit\n' \| head` 会原样打印出来） | `Ctrl+D`（发 EOF：`head` 把已输入内容原样吐出来再退出）或 `Ctrl+C`（直接杀掉）。正确用法 `head -n 20 文件`。**判断是否在 shell：按一下回车，看提示符回不回来** |

---

## 9. 一页速查（出问题先敲这几条）

```bash
pwd                                   # 我在哪
git rev-parse --show-toplevel         # 我属于哪个仓库
git status -sb                        # 有没有改动 / 领先落后的关系
git remote -v                         # 连着谁
git --no-pager log --oneline -5       # 最近 5 个提交
git ls-files                          # git 正在管哪些文件（当前 10 个）
git check-ignore -v 某文件             # 它为什么被忽略
cat -A 文件 | head -3                 # 看行尾有没有 ^M（CRLF 报警）
ls -l 文件                            # 权限位，有没有 x
```

---

## 10. 在国内网络装 GitHub 上的软件（Logisim 实战，2026-12-03 实测）

> 场景：`winget install logisim-evolution` 跑了 5 分钟没动静，最后靠"镜像 + 分段 + 校验 + UAC"四步装成。
> 这套流程对**任何** GitHub Release 软件都通用。

### 10.1 先分清卡在三层中的哪一层

```
① 命令行工具层：winget / 包管理器能不能拿到清单      → winget show / search
② 网络下载层  ：能不能把文件拉下来、多快            → curl -sIL -m 15 -o NUL -w '%{http_code}'
③ 安装权限层  ：MSI 要不要管理员、UAC 有没有点"是"  → Start-Process -Verb RunAs -PassThru -Wait
```

**别一看到"装不上"就重装/换源** —— 先定位是哪一层。

### 10.2 症状 → 病因 → 处方（本次全部真实遇到）

| 现象 | 真实原因 | 处方 |
|---|---|---|
| `winget install` 5 分钟零输出 | 不是"在装"，而是卡在**下载**（CDN 解析失败/龟速），或卡在没人点的 **UAC** | `Get-Process consent`（有=UAC 在等人）；`Get-ChildItem $env:TEMP\WinGet -Recurse`（没大文件=没在下载） |
| `objects.githubusercontent.com` **DNS 解析不了** | GitHub 的发布文件走这个 CDN，和 `github.com` 主站不是同一批 IP，**常被污染** | 走镜像前缀（10.3） |
| 直连 `github.com` 首页 200，但 release 文件只有 **11 KB/s** | 主站能通 ≠ CDN 能快 | 同上；或干脆多线程（10.4） |
| PowerShell 跑 `Invoke-WebRequest` **卡住**，并打印`安全警告: 脚本执行风险…是否要继续?` | **IE 首次运行配置弹窗**，非交互环境永远等不到人按 Y | 改用 `curl.exe`（无弹窗），或加 `-UseBasicParsing` |
| `Start-Process ... -Verb RunAs` 报 `操作已被用户取消` | UAC 窗口没人点「是」（或误点「否」） | 重来一次并**盯屏幕**；成功时 `ExitCode = 0` |
| `msiexec` 报 1925 / 1603 | MSI 里 `ALLUSERS=1`（装到 `Program Files`），**必须管理员** | 见 10.5；或用免安装 zip 版绕过 |

### 10.3 镜像前缀法（前缀拼接，不是替换域名）

用法：**在原 URL 前面加上镜像前缀**。

```powershell
# 原地址
https://github.com/OWNER/REPO/releases/download/v1.0/x.zip
# 加上前缀
https://ghfast.top/https://github.com/OWNER/REPO/releases/download/v1.0/x.zip
```

2026-12-03 实测（同一文件、同一时刻、单线程）：

| 前缀 | 结果 | 速度 |
|---|---|---|
| 直连 `https://github.com/` | 200，但龟速 | **11 KB/s**（75 MB 要 2 小时） |
| `https://ghfast.top/` | ✅ 206，支持断点续传 | **115 KB/s** |
| `https://gh-proxy.com/` | ✅ 206 | 92 KB/s |
| `https://ghproxy.net/` | ❌ 000 超时 | — |
| `https://gh.llkk.cc/`、`https://hub.gitmirror.com/` | ❌ 000 | — |

> 镜像会来会走，**别背域名，背测速命令**：
> `curl.exe -sIL -m 15 -o NUL -w '%{http_code}' 网址`

### 10.4 多线程分段下载 + 哈希校验（可复用）

服务器返回 **206** 就说明支持 `Range`，于是可以切成 N 段并行拉（本次 8 段：11 KB/s → 合计约 1 MB/s+）。

```powershell
# 1) 先问官方"这个文件应该是什么哈希"（GitHub API 的 digest 字段）
curl.exe -s -H "User-Agent: x" -o $env:TEMP\rel.json `
  https://api.github.com/repos/OWNER/REPO/releases/latest
$j = Get-Content $env:TEMP\rel.json -Raw | ConvertFrom-Json
$total = ($j.assets | Where-Object name -eq 'x.msi').size          # 精确字节数

# 2) 8 段并行下载
$rel = 'https://ghfast.top/https://github.com/OWNER/REPO/releases/download/v1.0/x.msi'
$n = 8; $chunk = [math]::Floor($total/$n); $dir = 'D:\software\_dl'
New-Item -ItemType Directory -Force $dir | Out-Null
$ps = @()
for ($i=0; $i -lt $n; $i++) {
  $s = $i*$chunk
  $e = if ($i -eq $n-1) { $total-1 } else { $s+$chunk-1 }
  $ps += Start-Process curl.exe -NoNewWindow -PassThru `
         -ArgumentList @('-s','-L','--fail','--retry','3','-r',"$s-$e",'-m','240','-o',"$dir\p$i",$rel)
}
$ps | Wait-Process -Timeout 250

# 3) 按 p0..p7 顺序拼接 + 校验
$fs = [IO.File]::Open('D:\software\x.msi','Create','Write'); $buf = New-Object byte[] (1MB)
for ($i=0; $i -lt $n; $i++) {
  $in = [IO.File]::Open("$dir\p$i",'Open','Read')
  while (($r = $in.Read($buf,0,$buf.Length)) -gt 0) { $fs.Write($buf,0,$r) }
  $in.Close()
}
$fs.Close()
(Get-FileHash 'D:\software\x.msi' -Algorithm SHA256).Hash.ToLower()   # 和官方 digest 逐位比对
```

三个必须注意的点：

| 坑 | 说明 |
|---|---|
| **顺序拼接** | `p0 p1 … p7` 必须按序号，乱序则整个文件报废 |
| **缺段必错** | 少一段 → 长度对不上（`Get-ChildItem` 看每段字节数是否都等于 `$chunk`） |
| **必须校验** | 镜像可能给错内容/被劫持；`Get-FileHash` 与官方 `digest` 一致才算下载成功 |

### 10.5 MSI 到底要不要管理员：查 `ALLUSERS`

```powershell
$wi = New-Object -ComObject WindowsInstaller.Installer
$db = $wi.OpenDatabase('D:\software\x.msi',0)
$v = $db.OpenView("SELECT Property,Value FROM Property WHERE Property='ALLUSERS' OR Property='ProductName'")
$v.Execute(); while($r=$v.Fetch()){ '{0} = {1}' -f $r.StringData(1), $r.StringData(2) }
# ALLUSERS = 1  → 装到 C:\Program Files，必须管理员（会弹 UAC）
# ALLUSERS 为空 / = 2 → 可以只装给当前用户（多半不弹 UAC）
```

装的时候三个开关：

| 开关 | 作用 |
|---|---|
| `/qb` | **带进度条**的简化界面（推荐：你能看见它在动） |
| `/qn` | 全静默，什么都不显示（容易误以为没反应） |
| `/L*v 日志路径` | 详细日志，装失败时看它（本次：`D:\software\msi-install.log`） |

带 UAC 的启动方式（`ExitCode = 0` 才算成功）：

```powershell
$p = Start-Process msiexec.exe `
     -ArgumentList @('/i','"D:\software\x.msi"','/qb','/norestart','/L*v','D:\software\msi.log') `
     -Verb RunAs -PassThru -Wait
$p.ExitCode
```

> `-Verb RunAs` = 请求提权 → **屏幕上会弹蓝色 UAC 窗口，必须有人点「是」**。没人点/点了「否」，PowerShell 直接抛 `操作已被用户取消`。

**绕开管理员的两条路**（以后遇到可省事）：

1. 下 **便携 zip 版**（Release 里带 `windows-amd64.zip` 的那种），解压即用，不写 `Program Files`、不写注册表
2. 如果 release 提供 **`all.jar`**（如本次 52 MB 版本），有 Java 17+ 就能 `java -jar xxx-all.jar` 直接跑

### 10.6 版本别信包管理器：winget ≠ 最新

| 来源 | 版本 |
|---|---|
| `winget show` 清单 | **5.0.0**（2026-09 提交的旧清单） |
| GitHub Releases 实际最新 | **5.1.0**（2026-11） |

包管理器的清单是社区人工提交的，**永远滞后**。要最新版就直接走 Releases；要省事就用 winget 的旧版本。查真实最新版：

```powershell
curl.exe -s -H "User-Agent: x" https://api.github.com/repos/OWNER/REPO/releases/latest
# 里面 "tag_name":"v5.1.0" + 每个资产的 size / digest
```

### 10.7 本次结果存档

| 项 | 值 |
|---|---|
| 装到的位置 | `C:\Program Files\logisim-evolution\`（内含 `app\` + `runtime\`，**自带 Java 21 运行时**，不依赖系统 Java） |
| 启动方式 | 开始菜单搜 `logisim-evolution`，或直接 `C:\Program Files\logisim-evolution\logisim-evolution.exe` |
| 安装包留档 | `D:\software\logisim-evolution-5.1.0-amd64.msi`（75,807,844 B） |
| SHA256（= 官方 digest） | `18142a3a874925f3a60ea951b70dba67317e12c2c08f153297e968e344ba87c0` |
| 卸载 | 设置 → 应用 → 已安装 → `logisim-evolution` |

> **为什么不在 WSL 里装**：Ubuntu 24.04 仓库里**没有** `logisim-evolution`（只有老版 `logisim 2.7.1`，界面和 TTL 库都旧）。GUI 程序装在 Windows 侧，双击 `.circ` 就能打开，还能和 `D:` 盘上的工程文件直接配合 —— **工具装"用得顺手"的一侧，代码放"要练习"的一侧**。

---

*本文件不用背。要背的条目 → [`04-需记忆清单.md`](04-需记忆清单.md)；D2 看课要点 → [`03-Shell基础.md`](03-Shell基础.md)。*



