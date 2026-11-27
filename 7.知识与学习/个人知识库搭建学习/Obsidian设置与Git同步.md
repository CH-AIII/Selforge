---
type: knowledge
created: 2026-11-27
updated: 2026-11-27
reason: 方便按需检查 Obsidian 设置和笔记同步。
purpose: 让电脑和手机能打开同一批笔记，并按需下载资料。
tags: [Selforge, Obsidian, Git]
---

# Obsidian 设置与 Git 同步

## 设置每日笔记和附件

如果已经能打开每日笔记，直接写即可。想检查默认路径时，在 Obsidian 设置里找这些选项。

| 在哪里 | 设置成什么 |
| --- | --- |
| 核心插件 → 模板 | 启用，文件夹选 `0.模板` |
| 核心插件 → 每日笔记 | 启用，新建位置选 `1.每日小记`，日期格式填 `YYYYMMDD`，模板选 `0.模板/每日小记.md` |
| 文件与链接 → 新附件默认位置 | 指定文件夹 `Assets` |
| 文件与链接 → 自动更新内部链接 | 开启，方便改名时更新引用 |

## 用 Git 同步笔记

只有想用 Git 跨设备同步时才需要看这部分。先在电脑上为自己的笔记建一个私有 Git 仓库，连好远程。想在 Obsidian 里点按钮同步，可以安装系统 Git，再在社区插件里安装并启用 **Git**（`Vinzent03/obsidian-git`）。

先在一台设备写一篇测试笔记，提交并推送。用另一台设备拉取并打开，确认看得到新内容。两边手动同步顺畅后，再按需开启自动功能。

| 插件设置 | 什么时候用 |
| --- | --- |
| `Pull on startup` | 想每次打开 Obsidian 都拉取时开启 |
| `Auto pull interval (minutes)` | 想定时拉取时设置间隔，填 `0` 会关闭 |
| `Auto commit-and-sync interval (minutes)` | 想定时提交并同步时设置间隔，填 `0` 会关闭 |
| `Pull on commit-and-sync` | 想让一键同步先拉取远程改动时开启 |

换设备编辑前先拉取，编辑完再提交和推送。遇到冲突，打开有冲突的笔记，确认要保留的内容，然后再同步。模板和每日笔记设置可以共用，界面布局和登录凭据可以留在各自的设备上。[Obsidian Git 使用说明](https://publish.obsidian.md/git-doc/Getting%20Started)

## 手机只下载笔记

如果电脑还会存项目源码、大 PDF 或构建产物，可以给这些资料建一个独立仓库。在笔记仓库里用 Git 子模块指向它，电脑可以按需下载，手机可以跳过。手机常看的摘要和小附件留在笔记仓库。

移动版 Obsidian Git 不支持子模块。安卓可以用 Termux 同步，再用 Obsidian 打开笔记文件夹。

第一次在 Termux 中操作，先安装 Git，再允许 Termux 访问手机的共享存储。

```bash
pkg install git
termux-setup-storage
cd ~/storage/shared
```

运行 `termux-setup-storage` 时，根据系统提示授予权限。如果最后一条命令进不去，先检查 Termux 的存储权限。克隆完成后，在 Obsidian 里选手机上刚克隆出来的文件夹。[Termux 存储说明](https://github.com/termux/termux-tools/blob/master/doc/termux.1.md.in)

用 HTTPS 克隆私有 GitHub 仓库时，如果 Git 提示输入密码，就在提示框输入有相应权限的个人访问令牌。仓库地址保持普通 HTTPS 地址，凭据留在设备上。[GitHub 令牌设置](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

下面的地址和路径是示例，使用时换成自己的。手机克隆命令在共享存储目录运行，日常拉取时先进入已克隆的笔记文件夹。

| 想做什么 | 命令 |
| --- | --- |
| 在笔记仓库添加一个项目 | `git submodule add https://github.com/OWNER/project-archive.git "6.项目/项目资料"` |
| 手机第一次克隆笔记 | `git clone --no-recurse-submodules https://github.com/OWNER/notes.git` |
| 手机以后拉取笔记 | `git pull --no-recurse-submodules` |
| 电脑拉取笔记后，取回一个指定项目 | `git submodule update --init --recursive -- "6.项目/项目资料"` |

先把项目内容提交并推送到独立仓库，再添加子模块。主库提交时应同时包含 `.gitmodules` 和项目路径。以后先推送项目的新提交，再更新主库里的项目版本。旧 PDF 若仍在笔记仓库的 Git 历史里，首次完整克隆仍会下载相关历史。[Git 子模块说明](https://git-scm.com/book/en/v2/Git-Tools-Submodules)

## 手机卡顿时先看发生在哪一步

| 什么时候卡 | 可以先试什么 |
| --- | --- |
| 首次下载或拉取新附件 | 检查仓库体积和新加的附件，把手机用不到的大文件放到独立仓库 |
| Git 显示 `Getting status` | 暂关插件自动拉取和文件变化后的自动刷新，再用 Termux 运行 `time git status --short` 对比 |
| 打开内嵌 PDF | 改用普通链接或写个摘要，需要时再打开原件 |
| Obsidian 一打开就卡 | 到「设置 → 通用 → 高级」看启动耗时，分清是仓库加载、恢复界面还是插件慢 |

在安卓用 Termux 同步时，可以关闭 Obsidian Git 的自动任务，让同一台设备只用一个工具操作仓库。
