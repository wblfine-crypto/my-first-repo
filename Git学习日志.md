# Git 与 GitHub 学习日志

> 姓名：王玢力　班级：卓计2501　日期：2026-12-29 至 2026-12-30
>
> 说明：这份 Markdown 日志用 Typora 打开和查看；文中的本地与远程操作记录、提交哈希均来自本机实际执行结果。仓库公开地址：https://github.com/wblfine-crypto/my-first-repo 。

## 一、Git 和 GitHub 是什么关系

- **Git** 是一个装在电脑上的分布式版本控制工具。它把每次提交保存成快照，可以查看历史、比较差异、回退版本，没有网络也能在本地提交。
- **GitHub** 是一个托管 Git 仓库的网站，属于远程仓库平台。它负责让多个人协作、备份代码、在线查看和发起 Pull Request。
- 两者的关系：Git 负责“版本管理”，GitHub 负责“远程存放和协作”。用 Git 可以向 GitHub 推送提交；不用 GitHub，Git 仍然可以单独工作。

## 二、安装与基础配置

本机已经安装 Git，查看版本：

```text
$ git --version
git version 2.53.0.windows.2
```

配置提交时使用的名字和邮箱：

```bash
git config --global user.name "h_h"
git config --global user.email "你的邮箱"
```

我的本机已经配置好了 `user.name`（h_h）和 `user.email`（日志中不公开完整邮箱）。这两个信息会写入每一次提交记录，用来标识提交者。

## 三、本地仓库实际操作记录

### 1. 创建仓库

新建文件夹 `my-first-repo`，进入后执行：

```bash
git init -b main
```

真实输出：

```text
Initialized empty Git repository in D:/h_h/laboratory/ipc/IPC20作业提交/05-Git学习日志/my-first-repo/.git/
```

`git init` 在当前目录生成隐藏的 `.git` 文件夹，它就是这个本地仓库的“数据库”。`-b main` 表示把初始分支命名为 `main`。

### 2. 第一次修改、暂存、提交

在仓库里创建 `README.md` 并写入标题和说明，然后查看状态：

```text
$ git status --short
?? README.md
```

`??` 表示这是尚未被 Git 跟踪的新文件。执行 `git add` 和 `git commit`：

```bash
git add README.md
git commit -m "docs: 创建仓库并添加 README"
```

真实输出：

```text
[main (root-commit) 4814172] docs: 创建仓库并添加 README
 1 file changed, 5 insertions(+)
 create mode 100644 README.md
```

`root-commit` 表示第一次提交。提交哈希 `4814172` 是这次提交的唯一编号，以后可以用它查看或回退。

### 3. 第二次修改并提交

在 `README.md` 中补充“学习目标”和“练习进度”，再次查看状态和差异：

```text
$ git status
On branch main
Changes not staged for commit:
        modified:   README.md

$ git diff
diff --git a/README.md b/README.md
--- a/README.md
+++ b/README.md
@@ -3,3 +3,19 @@
 创建日期：2026-12-29
+## 学习目标
+...（新增的学习目标和练习进度）
```

`git diff` 显示的是**工作区相对于暂存区**的改动，也就是“我改了但还没 add 的内容”。确认无误后再暂存、提交：

```bash
git add README.md
git commit -m "docs: 补充学习目标与练习进度"
```

真实输出：

```text
[main 4246433] docs: 补充学习目标与练习进度
 1 file changed, 16 insertions(+)
```

查看提交历史：

```text
$ git log --oneline
4246433 docs: 补充学习目标与练习进度
4814172 docs: 创建仓库并添加 README
```

再加上本学习日志的提交，仓库里就有三次清晰的本地提交记录。

## 四、常用命令及用途

| 命令 | 作用 | 我的理解 |
|---|---|---|
| `git --version` | 查看 Git 版本 | 确认安装成功 |
| `git config --global user.name/email` | 配置提交者身份 | 不配置可能无法提交 |
| `git init` | 初始化本地仓库 | 生成 `.git` 文件夹 |
| `git status` | 查看工作区和暂存区状态 | 最常用，先看状态再操作 |
| `git diff` | 查看未暂存的改动 | 提交前检查自己改了什么 |
| `git add <文件>` | 把改动放入暂存区 | 相当于“选中这次要提交的内容” |
| `git commit -m "说明"` | 把暂存区保存为一次本地提交 | 只提交已经 add 的内容 |
| `git log --oneline` | 查看提交历史 | 每个哈希是一次快照 |
| `git remote add origin <地址>` | 给本地仓库添加远程仓库地址 | origin 是远程仓库的默认别名 |
| `git push -u origin main` | 把本地 main 推送到远程并建立跟踪关系 | 第一次推送要加 `-u` |
| `git pull` | 拉取远程更新并合并到当前分支 | 相当于 fetch + merge |
| `git clone <地址>` | 把远程仓库完整复制到本地 | 新电脑参与项目时用 |

## 五、本地仓库与远程仓库的区别

| 对比项 | 本地仓库 | 远程仓库（GitHub） |
|---|---|---|
| 位置 | 自己电脑的 `.git` 文件夹 | GitHub 服务器 |
| 是否联网 | 不需要，能离线提交 | 需要网络访问 |
| 内容 | 完整历史、分支和提交对象 | 同样保存 Git 对象，但通常没有工作区 |
| 谁在用 | 自己 | 团队多人共享、备份 |
| 同步方式 | `commit` 只在本地生效 | 必须 `push` 上传、`pull` 拉取才能同步 |

本地有三个容易混淆的区域：

1. **工作区**：正在编辑的文件，比如 `README.md`；
2. **暂存区（Index）**：`git add` 后等待提交的内容；
3. **本地仓库**：`git commit` 后正式保存的历史快照。

`git push` 不是“上传文件”，而是把本地多出来的提交发送给远程仓库；`git pull` 不是“下载覆盖”，而是把远程新提交取回来并合并。如果本地和远程改了同一处，可能会产生冲突，需要手动解决后重新提交。

## 六、在 GitHub 上创建仓库并同步（真实操作记录）

### 1. 登录 GitHub 账号

本机使用 GitHub CLI 完成网页授权登录（`gh auth login --hostname github.com --git-protocol https --web`），登录的账号为 **wblfine-crypto**，并配置 Git 使用 GitHub CLI 作为 github.com 的凭证助手：

```bash
gh auth setup-git
```

### 2. 创建远程仓库并关联 origin

在 GitHub 上创建了公开仓库 `my-first-repo`，描述为“IPC20 信息入班作业：Git 与 GitHub 学习练习仓库”。然后在本地仓库执行：

```bash
git remote add origin https://github.com/wblfine-crypto/my-first-repo.git
git remote -v
git push -u origin main
```

`git remote -v` 的输出：

```text
origin  https://github.com/wblfine-crypto/my-first-repo.git (fetch)
origin  https://github.com/wblfine-crypto/my-first-repo.git (push)
```

第一次 push 的真实输出：

```text
To https://github.com/wblfine-crypto/my-first-repo.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

这一步把本地的 4 次提交（`4814172`、`4246433`、`93dfa5c`、`a107322`）全部上传到了 GitHub。打开 https://github.com/wblfine-crypto/my-first-repo 可以看到 `README.md`、`Git学习日志.md` 以及提交历史，提交说明和本地一致。

### 3. 在 GitHub 端新建文件，再 fetch 和 pull 到本地

为了练习 `fetch` 与 `pull`，在 GitHub 端通过 GitHub API 新建了远程文件 `remote-note.md`，该远程提交的哈希为 `21f6f6d`，提交说明是“docs: 在 GitHub 端新建 remote-note.md”。

随后在本地仓库执行：

```bash
git fetch origin
git status
git log --oneline --all --decorate -5
```

`git fetch` 后的真实状态：

```text
On branch main
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)
nothing to commit, working tree clean
```

此时 `git fetch` 已经把远程提交下载到 `origin/main`，但本地分支 `main` 还没有移动，文件也还没有出现在工作区。接着执行：

```bash
git pull origin main
```

真实输出：

```text
From https://github.com/wblfine-crypto/my-first-repo
 * branch            main       -> FETCH_HEAD
Updating a107322..21f6f6d
Fast-forward
 remote-note.md | 1 +
 1 insertion(+)
 create mode 100644 remote-note.md
```

`git pull` 完成了“获取远程更新 + 快进合并”两步，本地工作区出现了 `remote-note.md`。这验证了：远程有新提交时，本地必须先 `fetch`/`pull` 才能拿到最新内容；直接 `push` 自己新的提交会被拒绝。

### 4. 把练习进度勾选完成并再次 push

在本地把 `README.md` 里的练习进度勾选为 `[x]`，把 `remote-note.md` 的换行格式整理好，然后提交并推送：

```bash
git add README.md remote-note.md
git commit -m "docs: 完成远程同步练习并修正格式"
git push
git status
```

真实输出（节选）：

```text
[main 4bb2d1e] docs: 完成远程同步练习并修正格式
 2 files changed, 10 insertions(+), 3 deletions(-)
To https://github.com/wblfine-crypto/my-first-repo.git
   21f6f6d..4bb2d1e  main -> main
## main...origin/main
```

最后 `git status -sb` 只显示 `## main...origin/main`，没有 ahead/behind，说明本地和远程已经同步；`git log --oneline --all --decorate` 显示：

```text
4bb2d1e (HEAD -> main, origin/main, origin/HEAD) docs: 完成远程同步练习并修正格式
21f6f6d docs: 在 GitHub 端新建 remote-note.md
a107322 docs: 补充个人信息并修正章节引用
93dfa5c docs: 添加 Git 学习日志
4246433 docs: 补充学习目标与练习进度
4814172 docs: 创建仓库并添加 README
```

仓库公开地址：**https://github.com/wblfine-crypto/my-first-repo**

### 5. GitHub 页面截图

![GitHub 仓库首页](图片/1_GitHub仓库首页.jpg)

仓库首页截图时可以看到 `README.md`、`Git学习日志.md`、`remote-note.md` 三个文件以及当时最新的 7 次提交。

![GitHub 提交记录](图片/2_GitHub提交记录.jpg)

提交记录中可以看到在 GitHub 端新建 `remote-note.md` 的提交 `21f6f6d`，以及之后本地同步并 push 的提交。

![remote-note.md 文件](图片/3_remote-note文件.jpg)

`remote-note.md` 是先在 GitHub 端创建、再用 `git pull` 拉回本地的文件。


## 七、遇到的问题与解决办法

1. **网络不稳定，git fetch/pull 偶尔报 TLS connect error 或 EOF**
   - 实际运行时通过本地代理访问 GitHub，第一次 `git fetch` 报 `TLS connect error: error:0A000126:SSL routines::unexpected eof while reading`，重新执行后成功；
   - `git pull` 也有一次在重新连接远程时失败，此时 `git fetch` 已成功、`git status` 明确显示 `behind 'origin/main' by 1 commit`，重试后 Fast-forward 成功；
   - 体会：遇到网络导致的 fetch/pull 失败时，先看 `git status` 分清到底是“没有拉到新提交”还是“拉到了但没合并”，再决定重试或继续操作，不要急着重置本地仓库。
2. **`warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it`**
   - 原因：Windows 使用 CRLF 换行，Git 仓库内部通常保存 LF，`core.autocrlf` 自动转换时会提示；
   - 这不是错误，不影响提交，保持默认即可。
3. **`git commit` 提示没有可提交内容**
   - 原因：忘了 `git add`，或者没有修改；
   - 解决：先 `git status` 看改动是否在暂存区，再 `git add` 后提交。
4. **`git push` 被拒绝（rejected，fetch first）**
   - 原因：远程有本地没有的新提交，例如本次在 GitHub 端新建了 `remote-note.md`；
   - 解决：先 `git pull`（或 `git fetch` 后查看差异并合并），再 `git push`。
5. **不记得是否配置了用户名邮箱或远程地址**
   - `git config --global --list` 查看全局配置；`git remote -v` 查看远程仓库地址；`git status -sb` 查看当前分支与远程的领先/落后关系。

## 八、学习总结

这次练习完整走通了“本地修改 → git add 暂存 → git commit 提交 → git remote add 关联 → git push 推送 → 远程新建文件 → git fetch 查看落后状态 → git pull 拉取合并 → 再次提交和 push”的流程。我理解了 Git 的提交先保存在本地 `.git` 中，每次提交都是当时文件状态的快照；GitHub 上的远程仓库与本地仓库相互独立，不会自动同步，必须通过 push 上传本地提交、通过 pull 拉取远程更新。以后写代码时，应该先 `git status` 和 `git diff` 看清改动，再提交；遇到 push 被拒绝时先 pull 而不是强推；提交说明要简洁写清楚这次做了什么。

