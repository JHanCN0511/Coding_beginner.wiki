

# 💻 GitHub Desktop 项目及 Wiki 管理工作流指南

本文档旨在规范代码版本控制流程，涵盖日常开发中最常用的项目管理操作，以及如何高效地在本地同步更新项目代码与 Wiki 文档。本指南基于 **Windows** 系统，并结合 **Visual Studio Code (VS Code)** 作为默认代码编辑器。

## ⚙️ 0. 前置环境与基础设置

在开始之前，请确保已安装以下软件：
* **Miniconda**（用于 Python 环境与包管理）
* **Visual Studio Code**（用于编写代码）
* **GitHub Desktop**（用于可视化的 Git 版本控制）

> **💡 配置默认编辑器**
> 打开 GitHub Desktop，点击顶部菜单栏 `File` > `Options` > `Integrations`。在 **External editor** 下拉菜单中选择 **Visual Studio Code**。配置完成后，可直接从 GitHub Desktop 一键在 VS Code 中打开项目。

---

## 📥 1. 项目的获取与创建

### 1.1 克隆云端项目到本地 (Clone)
当您需要参与一个已经存在于 GitHub 上的项目时：
1.  打开 GitHub Desktop，点击左上角 `File` > `Clone repository...`（快捷键：`Ctrl + Shift + O`）。
2.  在弹出的窗口中，选择 **GitHub.com** 标签页（浏览账户下的项目），或者选择 **URL** 标签页（直接粘贴项目的 GitHub 链接）。
3.  在 **Local path** 中选择您想保存在 Windows 本地的文件夹路径。
4.  点击 **Clone**，项目即被下载到本地。

### 1.2 在本地新建项目并发布 (Create & Publish)
当您想从零开始写一个新项目，并将其托管到 GitHub 时：
1.  点击 `File` > `New repository...`（快捷键：`Ctrl + N`）。
2.  填写项目名称 (**Name**)、描述 (**Description**)，并选择本地保存路径 (**Local path**)。
3.  **强烈建议：** 勾选 `Initialize this repository with a README`。
4.  **重要：** 在 **Git ignore** 下拉菜单中选择您的主要编程语言（例如 `Python`）。这会自动生成一个忽略文件，防止将 Miniconda 的虚拟环境或多余的缓存文件传到云端。
5.  点击 **Create repository**。
6.  创建完成后，点击顶部蓝色的 **Publish repository** 按钮，将本地新建的项目上传到 GitHub 云端（可选择是否设为私有 `Private`）。

---

## 🔄 2. 日常开发闭环 (编辑、提交与同步)

### 2.1 在本地新建与编辑文件
1.  在 GitHub Desktop 主界面，左上角确认当前选中的是您的目标项目。
2.  点击界面上的 **Open in Visual Studio Code** 按钮（或快捷键 `Ctrl + Shift + A`）。
3.  在 VS Code 中进行日常开发：新建文件、编写代码、保存修改 (`Ctrl + S`)。
4.  如需使用 Miniconda 环境，可以在 VS Code 的终端 (Terminal) 中输入 `conda activate 您的环境名` 来运行代码。

### 2.2 提交更改 (Commit)
每次完成一个阶段性功能或修改后，都需要将更改“存档”：
1.  切回 GitHub Desktop，左侧列表会显示所有已修改、新增或删除的文件。
2.  确认无误后，在左下角的 **Summary** 框中输入简短明了的提交标题（例如：`新增用户登录功能` 或 `修复数据处理脚本的报错`）。
3.  （可选）在 **Description** 框中补充详细的修改说明。
4.  点击底部的蓝底按钮 **Commit to main**（`main` 是当前分支名）。

### 2.3 获取与推送更新 (Pull & Push)
为了保持本地与 GitHub 云端代码的一致性，请养成良好的拉取和推送习惯。
* **获取云端更新 (Fetch / Pull)：**
    * 每次写代码前，点击顶部栏的 **Fetch origin** 按钮。如果云端有新代码，按钮会变成向下的箭头并显示 **Pull origin**。点击它，将最新代码同步到本地。
* **推送本地代码 (Push)：**
    * 完成 Commit 后，顶部栏会出现向上的箭头并显示 **Push origin**。点击它，您的本地提交就会被安全地推送到 GitHub 云端。

---

## 📝 3. 项目 Wiki 的本地化联动管理

GitHub 将项目的代码和 Wiki 视为两个完全独立的 Git 仓库。若需在本地高频更新 Wiki，需要进行独立克隆与工作区配置。

### 3.1 获取 Wiki 专属克隆链接
1. 在浏览器中打开 GitHub 项目的主页，点击顶部的 **Wiki** 标签页。
2. 在页面右下角找到 **"Clone this wiki locally"** 区域。
3. 复制提供的 HTTPS 链接（格式通常为 `https://github.com/用户名/项目名.wiki.git`）。

### 3.2 在 GitHub Desktop 中独立克隆 Wiki
1. 打开 GitHub Desktop，点击 `File` > `Clone repository...`。
2. 切换到第三个标签页 **URL**，粘贴刚才复制的 `.wiki.git` 链接。
3. **选择本地路径 (Local path)：**
   * ⚠️ **严禁嵌套：** 请将 Wiki 文件夹放在与主代码文件夹**同级**的目录中，**绝对不要**放在主代码文件夹内部。
   * *正确示范：*
     * 代码路径：`C:\GitHub\MyProject`
     * Wiki 路径：`C:\GitHub\MyProject.wiki`
4. 点击 **Clone**。

### 3.3 在 VS Code 中配置联动工作区 (推荐工作流)
为了能在一个 VS Code 窗口中同时编辑代码和 Wiki：
1. 在 GitHub Desktop 中打开**主代码项目**并在 VS Code 中启动。
2. 在 VS Code 顶部菜单点击 `文件 (File)` > `将文件夹添加到工作区... (Add Folder to Workspace...)`。
3. 选择刚刚克隆下来的 **`.wiki` 文件夹**并添加。
4. 现在左侧资源管理器会同时显示代码和 Wiki。点击 `文件` > `将工作区另存为...` 保存该配置，方便日后一键双开。

### 3.4 代码与 Wiki 的同步提交流程
由于它们是两个独立的仓库，提交时需要分别操作：
1. **更新代码：** 在 GitHub Desktop 左上角的 `Current repository` 切换到 **代码项目** -> 填写 Commit -> Push。
2. **更新文档：** 点击 `Current repository` 切换到 **Wiki 项目** -> 填写关于文档更新的 Commit -> Push。
---

## 🚀 4. 高频进阶功能

### 4.1 分支管理 (Branching)
在开发新功能或修复严重 Bug 时，建议新建分支以免影响主干代码：
1.  **新建分支：** 点击顶部栏的 **Current Branch** > 点击 **New Branch** > 输入分支名称（如 `feature-login`） > 点击 **Create Branch**。
2.  **发布分支：** 切换到新分支后，点击 **Publish branch** 将其推送到云端。
3.  **合并代码：** 在新分支上完成开发并推送到云端后，可按 `Ctrl + Shift + M` 将新分支合并回主分支，或在 GitHub 网页端发起 Pull Request (PR)。

### 4.2 文件忽略 (.gitignore 管理)
对于不需要同步到 GitHub 的文件（如数据集、`.log` 日志、`.vscode` 缓存）：
* **操作方法：** 在 GitHub Desktop 左侧的修改列表中，右键点击不想上传的文件，选择 **Ignore file**（仅忽略该文件）或 **Ignore all .log files**（忽略所有同后缀文件）。

### 4.3 撤销与版本回退 (Undo & Revert)
* **撤销未推送的 Commit：** 刚点击 Commit 但未 Push，可在界面左下角提示框点击 **Undo**。
* **撤销历史 Commit：** 点击左侧栏的 **History** 标签页，右键点击任何历史提交记录，选择 **Revert changes in commit**。系统会自动生成一个抵消修改的新 Commit。

