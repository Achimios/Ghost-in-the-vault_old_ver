# 14 GitHub 上传与分支管理完整流程

> 给零基础的你写的, 从注册到推送, 每一步都有命令和解释

---

## 一、准备工作

### 1.1 安装 Git

```powershell
# Windows: 下载安装
# https://git-scm.com/download/win
# 安装时全部默认即可

# 验证安装
git --version
# 输出类似: git version 2.43.0.windows.1
```

### 1.2 配置身份 (只需做一次)

```powershell
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的邮箱@example.com"

# 如果你用代理 (你之前设过):
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890
```

### 1.3 注册 GitHub 账号

> 去 github.com 注册, 记住用户名和密码

### 1.4 创建 Personal Access Token (PAT)

> **重要: GitHub 已不支持密码推送, 必须用 Token!**

```
步骤:
1. 登录 GitHub → 右上角头像 → Settings
2. 左侧最下方 → Developer settings
3. Personal access tokens → Tokens (classic) → Generate new token
4. 勾选权限:
   ✅ repo (全部)         — 读写仓库
   ✅ workflow            — 如果要用 GitHub Actions
5. 生成 → 复制 Token (类似 ghp_xxxxxxxxxxxxxxxxxxxx)
6. 保存好! 页面关了就再也看不到了!
```

---

## 二、在 GitHub 上创建空仓库

```
步骤:
1. 登录 GitHub → 右上角 "+" → New repository
2. Repository name: ESP32_Transmission_5Modes_V3  (或你喜欢的名字)
3. Description: ESP32 五模透传模块 (WiFi-TCP/UDP, BLE, SPP, USB)
4. 选择: Public (开源) 或 Private (私有)
5. ❌ 不要勾选 "Add a README file"
   ❌ 不要勾选 "Add .gitignore"
   ❌ 不要勾选 "Choose a license"
   → 全部留空! 因为你本地已有代码
6. 点 "Create repository"
7. 创建后会显示一个页面, 里面有远程地址:
   https://github.com/你的用户名/ESP32_Transmission_5Modes_V3.git
   → 复制这个地址!
```

---

## 三、本地项目初始化 Git

### 3.1 进入项目目录

```powershell
cd "D:\BaiduSyncdisk\Arduino\PIO_ESP_prj\ESP32_Transmission_5Modes_V3"
```

### 3.2 创建 .gitignore (重要! 排除不该上传的文件)

在项目根目录创建 `.gitignore` 文件, 内容:

```gitignore
# PlatformIO 构建产物 (占几百MB, 绝对不传!)
.pio/
.vscode/

# 其他
*.bak
*.tmp
__pycache__/
*.pyc

# 操作系统垃圾
Thumbs.db
.DS_Store
desktop.ini
```

### 3.3 初始化本地仓库

```powershell
# 初始化 git 仓库 (创建 .git 文件夹)
git init

# 查看状态 — 会列出所有未跟踪的文件
git status
```

### 3.4 添加所有文件到暂存区

```powershell
# 添加所有文件 (遵守 .gitignore 规则)
git add .

# 再次查看状态 — 确认文件列表正确
git status
```

### 3.5 第一次提交

```powershell
# 提交到本地仓库 (写有意义的消息!)
git commit -m "初始提交: ESP32 五模透传模块完整代码"
```

---

## 四、连接远程仓库并推送

### 4.1 添加远程仓库地址

```powershell
# origin 是远程仓库的别名 (惯例)
git remote add origin https://github.com/你的用户名/ESP32_Transmission_5Modes_V3.git

# 验证
git remote -v
# 应该显示:
# origin  https://github.com/你的用户名/xxx.git (fetch)
# origin  https://github.com/你的用户名/xxx.git (push)
```

### 4.2 推送到 GitHub

```powershell
# 第一次推送, 设置上游分支
git push -u origin main

# 如果你的默认分支叫 master 而非 main:
git branch -M main          # 重命名 master → main
git push -u origin main
```

> 第一次 push 会弹出登录窗口:
> - 用户名填你的 GitHub 用户名
> - 密码填你的 **Personal Access Token** (不是GitHub密码!)

### 4.3 推送成功!

```
去 GitHub 仓库页面刷新 → 你的代码已经在上面了! 🎉
```

---

## 五、日常工作流 (改代码 → 提交 → 推送)

```powershell
# 1. 修改代码... (正常写代码)

# 2. 查看改了什么
git status                    # 看修改了哪些文件
git diff                      # 看具体改了什么内容

# 3. 添加修改到暂存区
git add .                     # 添加所有修改
# 或者只添加特定文件:
git add src/main.cpp src/air_tcp.cpp

# 4. 提交
git commit -m "修复TCP断线重连逻辑, 增加超时处理"

# 5. 推送到 GitHub
git push                      # 后续 push 不需要 -u 了
```

### 提交消息规范 (建议)

```
feat: 新增BLE配对功能
fix: 修复UDP掉包问题
refactor: 重构WiFi配置模块
docs: 更新README
chore: 更新platformio.ini依赖版本
```

---

## 六、分支管理 (进阶但重要)

### 6.1 为什么要分支?

```
main (主分支)
  │
  ├── 稳定、可用的代码
  │
  └── 不在这里直接改代码!
  
feature/ble-改进 (功能分支)
  │
  ├── 你在这里改代码
  ├── 改好了 → 合并回 main
  └── 改坏了 → 删掉分支, main 不受影响!
```

### 6.2 分支操作

```powershell
# 查看当前所有分支
git branch                    # 本地分支
git branch -a                 # 包括远程分支

# 创建新分支并切换过去
git checkout -b feature/ble-upgrade
# 或者用新命令:
git switch -c feature/ble-upgrade

# 在新分支上正常开发...
git add .
git commit -m "feat: BLE 连接优化"

# 推送新分支到 GitHub
git push -u origin feature/ble-upgrade

# 切换回 main
git checkout main
# 或:
git switch main

# 合并分支到 main
git merge feature/ble-upgrade

# 删除已合并的分支 (可选)
git branch -d feature/ble-upgrade          # 删本地
git push origin --delete feature/ble-upgrade  # 删远程
```

### 6.3 典型工作流程图

```
main:     A ─── B ─────────── E (merge) ─── F
                 ↘           ↗
feature:          C ─── D ──╯
                  
A = 初始提交
B = 创建分支点
C, D = 在 feature 分支上的提交
E = 合并回 main (包含 C 和 D 的改动)
F = 继续在 main 上开发
```

---

## 七、常用命令速查表

| 命令 | 作用 |
|------|------|
| `git status` | 查看当前状态 (最常用!) |
| `git log --oneline -10` | 查看最近 10 次提交历史 |
| `git add .` | 暂存所有修改 |
| `git commit -m "消息"` | 提交 |
| `git push` | 推送到 GitHub |
| `git pull` | 从 GitHub 拉取最新代码 |
| `git branch` | 查看分支 |
| `git checkout -b xxx` | 创建并切换到新分支 |
| `git merge xxx` | 合并 xxx 分支到当前分支 |
| `git stash` | 临时保存未提交的修改 |
| `git stash pop` | 恢复临时保存的修改 |
| `git diff` | 查看未暂存的修改内容 |
| `git remote -v` | 查看远程仓库地址 |

---

## 八、遇到问题怎么办

### 8.1 push 被拒绝 (rejected)

```powershell
# 原因: 远程有你本地没有的提交
# 解决:
git pull --rebase origin main    # 先拉取并变基
git push                         # 再推送
```

### 8.2 合并冲突 (conflict)

```
Git 会在文件里标记冲突:
<<<<<<< HEAD
你的代码
=======
别人的代码
>>>>>>> branch-name

解决方法:
1. 手动编辑文件, 删掉标记, 保留正确的代码
2. git add 冲突文件
3. git commit -m "解决合并冲突"
```

### 8.3 不小心提交了不该提交的文件

```powershell
# 如果还没 push:
git reset HEAD~1               # 撤销最近一次提交 (文件还在)

# 如果已经 push 了, 想删除某个已跟踪的文件:
git rm --cached .pio/          # 从 git 里删除但保留本地文件
# 然后加入 .gitignore
git commit -m "删除误提交的构建产物"
git push
```

### 8.4 想回到之前的版本

```powershell
# 查看历史
git log --oneline

# 临时查看某个历史版本 (不修改当前代码):
git checkout abc1234           # abc1234 是 commit hash 的前几位

# 回到最新:
git checkout main
```

---

## 九、你的 5 模透传项目上传计划

```
推荐步骤:
1. 先整理 .gitignore → 排除 .pio/ .vscode/ 等
2. 写一个 README.md (中英文都行):
   - 项目名称、功能简介
   - 支持的模式: WiFi-TCP, WiFi-UDP, BLE, SPP, USB
   - 硬件: ESP32 什么开发板
   - 编译方法: PlatformIO
   - 接线图 (如果有)
3. git init → add → commit → push
4. 后续每次改动都 commit + push
5. 想大改某个功能 → 开分支 → 改好再合并
```

---

## 十、VS Code 集成 (更方便)

VS Code 自带 Git 图形界面, 不用记太多命令:

```
左侧栏 → 源代码管理 (分叉图标) →
  → 看到所有变更的文件
  → 点 '+' 暂存
  → 写消息 → 点 ✓ 提交
  → 点 '...' → Push 推送

分支管理:
  → 左下角会显示当前分支名 (如 "main")
  → 点它 → 可以创建/切换分支

推荐扩展:
  → GitLens — 看每行代码最后由谁修改
  → Git Graph — 可视化分支历史图
```

---
