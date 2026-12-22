# 个人电脑环境配置

采集时间：2026-12-22
机器标识：`personal`

## 机器概况

- 架构：Apple Silicon（arm64）
- macOS：27.0.1（26A434）
- 系统前置：`xcode-select -p` 指向 `/Library/Developer/CommandLineTools`（CLT 27.2.0.0.1792721180）
- Xcode：27.3（`/Applications/Xcode.app`）
- 非 Brewfile 单独安装的开发相关应用：`/Applications/Android Studio.app`

## Shell 与 Antigen

- 默认 Shell：`/bin/zsh`，`/etc/shells` 中已有 `/bin/zsh`
- Antigen：v2.3.0（ca80840），位于 `~/antigen.zsh`
- Antigen 缓存目录：`~/.antigen`
- 安装方式：`cd ~ && curl -L git.io/antigen > antigen.zsh`

### `~/.zshrc`

```zsh
source ~/antigen.zsh

# Load the oh-my-zsh's library.
antigen use oh-my-zsh

# Bundles from the default repo (robbyrussell's oh-my-zsh).
antigen bundle git
antigen bundle heroku
antigen bundle pip
antigen bundle lein
antigen bundle command-not-found

# Syntax highlighting bundle.
antigen bundle zsh-users/zsh-syntax-highlighting

# Load the theme.
antigen theme robbyrussell

# Tell Antigen that you're done.
antigen apply
```

### `~/.zprofile`

```sh
eval "$(/opt/homebrew/bin/brew shellenv)"

# The following lines were added by Docker Desktop to add commands to your PATH.
export PATH="$PATH:/Users/xiaojiwei/.docker/bin"
# End of Docker Desktop section.

export PATH="/opt/homebrew/opt/python@3.15/libexec/bin:$PATH"

export PATH="$HOME/.local/bin:$PATH"
```

登录 Shell 中生效的 PATH 优先级：`~/.local/bin` → `/opt/homebrew/opt/python@3.15/libexec/bin` → `/opt/homebrew/bin` → `/opt/homebrew/sbin` → 系统路径 → `~/.docker/bin`。

## Homebrew

- Homebrew：7.0.21
- 安装前缀：`/opt/homebrew`
- 第三方 tap：无
- Homebrew Ruby：4.0.10
- Homebrew 使用的 Git：2.54.0（`/Library/Developer/CommandLineTools/usr/bin/git`）

### `~/Brewfile`

```ruby
# GitHub command-line tool
brew "gh"
# Deep clean and optimize your Mac
brew "mole"
# Open-source, cross-platform JavaScript runtime environment
brew "node@24", link: true
# Development kit for the Java programming language
brew "openjdk@25"
# Interpreted, interactive, object-oriented programming language
brew "python@3.15"
# Android SDK component
cask "android-platform-tools"
# App to build and share containerised applications and microservices
cask "docker-desktop"
# Terminal emulator that uses platform-native UI and GPU acceleration
cask "ghostty"
# Tool for multi-language users
cask "input-source-pro"
# Open-source code editor
cask "visual-studio-code"
vscode "likec4.likec4-vscode"
vscode "vscode-icons-team.vscode-icons"
npm "corepack"
npm "likec4"
```

### 已安装版本

Homebrew 直接安装的 Formula：

| Formula | 版本 |
| --- | --- |
| `gh` | 2.103.3 |
| `mole` | 1.77.0 |
| `node@24` | 24.24.0 |
| `openjdk@25` | 25.0.5.1 |
| `python@3.15` | 3.15.3 |

其余 Formula 为上述包的依赖，由 Homebrew 自动管理。

Homebrew Cask：

| Cask | 版本 |
| --- | --- |
| `android-platform-tools` | 37.0.1 |
| `docker-desktop` | 4.99.0,245822 |
| `ghostty` | 1.4.0 |
| `input-source-pro` | 2.14.0 |
| `visual-studio-code` | 1.150.0 |

VS Code 扩展：

| 扩展 | 版本 |
| --- | --- |
| `likec4.likec4-vscode` | 1.62.0 |
| `vscode-icons-team.vscode-icons` | 13.0.0 |

npm 全局包：

| 包 | 版本 |
| --- | --- |
| `npm` | 11.21.3 |
| `corepack` | 0.37.0 |
| `likec4` | 1.62.0 |

说明：采集时 `brew bundle check --file=~/Brewfile` 返回 1，原因是 `gh`、`node@24`、`android-platform-tools`、`docker-desktop`、`visual-studio-code` 已有可用更新。

## 语言运行时

### Node

- 命令：`/opt/homebrew/bin/node`
- 版本：v24.24.0
- npm：11.21.3
- corepack：0.37.0
- yarn：未安装
- pnpm：未安装
- `node@24` 通过 Brewfile 中的 `link: true` 链接到 `/opt/homebrew/bin/node`

### Python

- 命令：`/opt/homebrew/bin/python3`
- 版本：Python 3.15.3
- pip：26.3（对应 Python 3.15）

### Java

- Formula：`openjdk@25`
- 版本：OpenJDK 25.0.5.1
- `/usr/bin/java` 可用，输出 OpenJDK 25.0.5.1
- JDK 注册软链：`/Library/Java/JavaVirtualMachines/openjdk-25.jdk` → `/opt/homebrew/opt/openjdk@25/libexec/openjdk.jdk`
- `JAVA_HOME`：未设置
- PATH 中没有单独的 OpenJDK bin 目录，通过系统 `/usr/bin/java` 解析

## Docker

- Docker Desktop：4.99.0,245822
- Docker CLI：29.9.3
- `~/.docker/bin` 包含以下软链：
  - `docker`
  - `docker-compose`
  - `docker-credential-desktop`
  - `docker-credential-osxkeychain`
  - `kubectl`
  - `kubectl.docker`

## Git、SSH 与 GitHub CLI

### `~/.gitconfig`

```ini
[user]
	name = xiaojiwei.javen
	email = xiaojiwei.javen@gmail.com
```

### `~/.ssh/config`

```sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_github
    IdentitiesOnly yes
    AddKeysToAgent yes

Host ubuntu
    HostName 43.155.158.99
    User ubuntu
```

### SSH key

- 存在的公钥文件：`~/.ssh/id_ed25519.pub`、`~/.ssh/id_ed25519_github.pub`
- GitHub 使用 `~/.ssh/id_ed25519_github`
- 私钥内容不记录在仓库中

### GitHub CLI

- 版本：2.103.3
- 登录状态：已登录 `github.com`，账号 `christolan`
- 协议：ssh
- Token 存储：keyring

## 验证命令与基准结果

| 检查项 | 命令 | 基准结果 |
| --- | --- | --- |
| 默认 Shell | `echo $SHELL` | `/bin/zsh` |
| Antigen | `test -f ~/antigen.zsh && echo ok` | `ok` |
| Homebrew | `brew --version` | Homebrew 7.0.21 |
| Brewfile | `brew bundle check --file=~/Brewfile` | 依赖满足时退出码 0；有更新时会报告不满足 |
| Node | `node -v` | `v24.24.0` |
| Python | `python3 --version` | `Python 3.15.3` |
| Java | `java -version` | `openjdk version "25.0.5.1"` |
| Git 身份 | `git config --global user.name` / `user.email` | `xiaojiwei.javen` / `xiaojiwei.javen@gmail.com` |
| GitHub CLI | `gh auth status` | 已登录 `github.com` 账号 `christolan` |
