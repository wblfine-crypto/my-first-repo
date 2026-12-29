# Git 与 GitHub 学习日志

> 姓名：________　学号/班级：________　日期：2026-12-29 至 2026-12-30
>
> 说明：这份 Markdown 日志用 Typora 打开、检查并截图；文中的本地操作记录和提交哈希来自本机真实执行结果，远程仓库部分按第七节完成后再把截图和输出补到对应位置。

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

## 六、在 GitHub 上创建仓库并同步（按此操作并补截图）

### 1. 在 GitHub 网页创建远程仓库

登录 GitHub → 右上角 `+` → New repository → 仓库名填 `my-first-repo` → 选择 Public（公开，方便评阅）→ 不要勾选 Add a README（本地已经有了，避免两边历史不一致）→ Create repository。

### 2. 关联远程并第一次 push

在本地 `my-first-repo` 文件夹中打开终端：

```bash
git remote add origin https://github.com/<你的GitHub用户名>/my-first-repo.git
git remote -v
git branch -M main
git push -u origin main
```

第一次 push 时 Git Credential Manager 可能弹出浏览器窗口，按提示登录 GitHub 并授权即可。成功后刷新 GitHub 页面能看到 README 和学习日志，并且提交时间、提交说明与本地一致。

【此处补图：GitHub 仓库主页截图】

【此处粘贴 `git remote -v` 和 `git push -u origin main` 的成功输出】

### 3. 在网页修改文件，再用 pull 拉回本地

在 GitHub 网页打开 `README.md` → 点编辑铅笔 → 在文末添加一行“本行是在 GitHub 网页端修改的。” → Commit changes。然后回到本地终端执行：

```bash
git pull
git log --oneline -3
```

观察本地 `README.md` 是否出现了网页上新增的那一行。这一步验证：远程有新提交时，本地必须先 pull 才能拿到最新内容，直接 push 自己的新提交会被拒绝。

【此处粘贴 `git pull` 输出并附网页修改前后的对比截图】

### 4. 把练习进度勾选完成并再次 push

在 Typora 中编辑本地 `README.md`，把远程同步相关的勾选框改为 `[x]`，保存后在终端执行：

```bash
git status
git add README.md
git commit -m "docs: 完成远程仓库同步练习"
git push
git status
```

看到 `Your branch is up to date with 'origin/main'`、工作区干净，说明本地和远程已经同步。

【此处补图：Typora 编辑界面截图、`git log --oneline --graph` 输出】

仓库公开地址：https://github.com/<你的GitHub用户名>/my-first-repo

## 七、遇到的问题与解决办法

1. **提交时出现 `warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it`**
   - 原因：Windows 使用 CRLF 换行，Git 仓库内部通常保存 LF，`core.autocrlf` 自动转换时会提示；
   - 这不是错误，不影响提交。保持默认即可，不要随便改全局配置。
2. **`git commit` 提示没有可提交内容**
   - 原因：忘了 `git add`，或者没有修改；
   - 解决：先 `git status` 看是否在暂存区，再 `git add` 后提交。
3. **`git push` 被拒绝（rejected，fetch first）**
   - 原因：远程有本地没有的新提交，比如在网页上直接改过文件；
   - 解决：先 `git pull`，解决可能的冲突并提交，再 `git push`。
4. **不记得是否配置了用户名邮箱**
   - 解决：`git config --global --list` 查看；没配置就重新执行 `git config --global user.name` 和 `user.email`。
5. **`git remote add origin` 报 remote origin already exists**
   - 原因：之前已经添加过；
   - 解决：`git remote -v` 查看，用 `git remote set-url origin <新地址>` 修改，不要重复 add。

## 八、学习总结

通过这次练习，我理解了 Git 的提交保存在本地 `.git` 中，每次提交都是对当时文件状态的快照；工作区修改后要先 `add` 到暂存区，再 `commit` 形成本地历史。GitHub 是远程仓库，必须通过 `push` 上传本地提交、通过 `pull` 拉取远程更新，两端不会自动同步。以后写代码时，应该先 `git status` 和 `git diff` 看清改动，再提交；提交说明要写清楚这次做了什么。
