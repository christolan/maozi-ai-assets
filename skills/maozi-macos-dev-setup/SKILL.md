---
name: maozi-macos-dev-setup
description: 用户的 macOS 开发环境配置与检查方法。用于在新 Mac 上初始化开发环境，或检查已有环境是否符合对应机器的环境参考。通过 references 中按机器区分的环境记录确定期望配置，涵盖 Zsh 与 Antigen、Homebrew、Brewfile、Node、Python、Java、Git、SSH 和 GitHub CLI。当用户提到配置 macOS 开发环境、初始化新电脑、检查开发环境、环境自检、安装 Zsh、配置 Antigen、安装 Homebrew 或恢复 Brewfile 时使用。
---

# macOS 开发环境配置与检查

## 环境参考

不同机器的配置存在差异，具体期望配置按机器记录在 `references/` 中：

- `references/personal.md`：个人电脑的完整环境配置
- 工作电脑：后续补充对应的 reference 文件

使用本 skill 时先确定当前机器对应的 reference：

1. 用户指定了个人电脑或工作电脑时，读取对应 reference。
2. 用户未指定时，根据当前机器的实际情况向用户确认，例如是否安装 GitHub CLI、Git 邮箱、Java 版本。
3. 没有对应 reference 时，先只做现状检查，向用户确认期望配置，不擅自套用其他机器的配置。

reference 是该机器当前配置的基准，其中的版本号用于记录现状。安装版本化工具前仍需向用户确认具体版本；用户明确要求更换版本时，以用户要求为准。

## 任务模式

### 检查模式

用户要求检查、自检或对比环境时，只做只读检查：

1. 读取当前机器对应的 reference，作为期望配置。
2. 逐项检查实际环境，输出包含检查项、期望、实际、结论的表格。
3. 结论分为三类：符合、不符合、跳过（受机器策略限制）。
4. 只汇报差异和缺失项，不自动安装、修改或修复；用户确认后再进入安装或修复模式。

### 安装或修复模式

用户要求初始化新电脑或修复环境时：

1. 读取对应 reference，列出计划执行的步骤和变更项，得到用户确认后再执行。
2. 每一步执行前先检查现状，已存在且符合预期的部分跳过。
3. 修改 `~/.zshrc`、`~/.zprofile` 等文件前先备份已有文件，例如 `cp ~/.zshrc ~/.zshrc.bak-$(date +%Y%m%d)`。已有文件包含自定义配置时逐段合并，避免整文件覆盖。
4. 安装完成后执行验证命令，汇报每项结果和仍需手动处理的步骤。

## 通用步骤

以下是所有 Mac 通用的初始化顺序，具体内容以对应 reference 为准。

1. **系统前置**：确认 Xcode Command Line Tools 已安装，`xcode-select -p` 有输出即可；没有时执行 `xcode-select --install`。
2. **Zsh 与 Antigen**：macOS 自带 `/bin/zsh`，通常只需检查 `echo $SHELL`，无需额外安装或 `chsh`。按 reference 安装 `~/antigen.zsh` 并配置 `~/.zshrc`。
3. **Homebrew**：按 [brew.sh](https://brew.sh/) 安装。安装完成后将 `brew shellenv` 写入 `~/.zprofile`，路径使用 `$(brew --prefix)`，兼容 Apple Silicon 与 Intel。
4. **PATH 配置**：所有与 PATH 相关的配置统一写入 `~/.zprofile`，`~/.zshrc` 只保留 Antigen 等交互式 Shell 配置。按 reference 补充版本化 Python、`~/.local/bin` 等路径。Docker Desktop 的 `~/.docker/bin` 由应用首次启动自动写入，无需手动配置。
5. **恢复 Brewfile**：将对应 reference 中的 Brewfile 写入 `~/Brewfile`，执行 `brew bundle install --file=~/Brewfile`，再用 `brew bundle check --file=~/Brewfile` 验证。`brew bundle check` 会把已安装但有新版本的项目也判为不满足，这种情况使用 `brew bundle install --upgrade` 或 `brew upgrade`。
6. **Git、SSH 与 GitHub CLI**：按 reference 配置 Git 身份、SSH key 和 `~/.ssh/config`。reference 标注允许安装 `gh` 时再安装并检查 `gh auth status`；受策略限制时跳过，不计入缺失项。个人电脑与工作电脑的 Git 邮箱、SSH key 和 GitHub 账号保持隔离。
7. **手动事项**：reference 中标注的独立安装应用（如 Android Studio、Xcode）、GUI 首次启动和授权事项，提醒用户手动完成。

## 注意事项

- 安装 Node、Python、Java 等版本化工具前，先向用户确认具体版本。个人电脑和工作电脑的版本、Git 身份、SSH 配置、允许安装的软件都可能不同，不要互相套用。
- 工作电脑可能禁止安装 `gh` 或由公司统一管理部分软件，检查时只报告现状，不擅自安装或修改系统配置。
- reference 记录机器特定的配置值。这些值只更新在对应机器的 reference 中，不要写进 SKILL.md。
- 检查结果按用户偏好排版：串行步骤使用有序列表，多项问题使用列表或表格。
