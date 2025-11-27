# 将本地笔记上传到 GitHub 自己账户



流程非常简单，以下是详细步骤（假设你已经安装了 Git 并拥有 GitHub 账户）：

------

### 📌 前提条件

1. **GitHub 账户**：已有 [github.com](https://github.com/) 账号。
2. **Git 已安装**：在终端输入 `git --version` 验证是否安装。
3. **本地笔记文件夹**：例如 `~/Documents/my-notes/`。

------

### ✅ 步骤一：在 GitHub 上创建新仓库（Repository）

1. 登录 GitHub。
2. 点击右上角 **+** → **New repository**。
3. 填写：
   - Repository name（如 `my-notes`）
   - 描述（可选）
   - 选择 **Private**（如果你不想公开）或 **Public**
   - **不要勾选** “Initialize this repository with a README”（因为你已有本地文件）
4. 点击 **Create repository**。

------

### ✅ 步骤二：在本地初始化 Git 并关联远程仓库

打开终端（Terminal / CMD / PowerShell），进入你的笔记文件夹：

```bash
cd ~/Documents/my-notes
```

然后依次执行以下命令：

```bash
# 1. 初始化本地 Git 仓库
git init

# 2. 添加所有笔记文件到暂存区
git add .

# 3. 提交更改（写一个有意义的提交信息）
git commit -m "Initial commit: upload my notes"

# 4. 关联 GitHub 远程仓库（替换 YOUR-USERNAME 和 REPO-NAME）
git remote add origin https://github.com/YOUR-USERNAME/my-notes.git

# 5. 推送到 GitHub（首次推送需指定主分支）
git branch -M main
git push -u origin main
```

> 💡 注意：把 `YOUR-USERNAME` 替换成你自己的 GitHub 用户名，`my-notes` 替换成你刚创建的仓库名。

------

### 🔐 身份验证（首次推送时）

- 如果你是通过 HTTPS 方式推送（如上面的 URL），GitHub 会要求身份验证。
- **推荐使用 Personal Access Token (PAT)** 而非密码（GitHub 已禁用密码登录）：
  1. 在 GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
  2. 生成一个 token（勾选 `repo` 权限）
  3. 推送时，用户名填你的 GitHub 用户名，密码处粘贴这个 token

> 或者更方便的方式是配置 **SSH 密钥**（一次性设置，后续无需输 token）。

------

### ✅ 后续更新笔记

以后只要在该文件夹中修改了笔记，只需：

```bash
git add .
git commit -m "Update note about XYZ"
git push
```

------

### 📝 小建议

- 可以在笔记目录加一个 `README.md` 文件，说明笔记内容。
- 如果笔记包含敏感信息（如密码、密钥），**不要上传**，或使用 `.gitignore` 忽略。
- 定期 `git pull` 可同步其他设备上的更改（如果你多端编辑）。

------

需要我帮你生成具体命令（比如根据你的用户名和仓库名）吗？或者你想用 SSH 方式配置？