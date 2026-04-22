# macOS 安装 Bun 最全指南：3 种方法 + 避坑攻略

## 前言

Bun 是一个极速的 JavaScript 运行时和工具链，被设计用来替代 Node.js。作为一个长期用 Node.js 的开发者，我最近需要给一个项目（AionUi）安装 Bun，遇到不少坑。今天就把 macOS 上安装 Bun 的几种方法整理一下，尤其是国内开发者最容易遇到的网络问题。

## 一、3 种安装方法对比

| 方法 | 命令 | 速度 | 难度 |
|------|------|------|------|
| **官方脚本** | `curl -fsSL https://bun.sh/install \| bash` | 慢（需访问 GitHub） | ⭐ |
| **Homebrew** | `brew install oven-sh/bun/bun` | 慢（需下载 brew tap） | ⭐⭐ |
| **npm 全局安装** | `npm install -g bun` | **快**（国内镜像） | ⭐ |

### 最快方式：npm + 国内镜像

如果你在国内，**推荐使用 npm 安装**，只需要先配置一个国内镜像源：

```bash
# 第一步：配置淘宝镜像
npm config set registry https://registry.npmmirror.com

# 第二步：全局安装 bun
npm install -g bun
```

**安装时间：约 10-20 秒**（实测）

## 二、我是如何成功安装的？

### 问题背景

我在安装 AionUi 项目时，需要 Bun 作为包管理器。按照官方文档的 `curl -fsSL https://bun.sh/install | bash` 命令，下载速度非常慢，甚至超时失败。

尝试 Homebrew 安装：
```bash
brew install oven-sh/bun/bun
```
虽然能添加 tap，但下载 bun 二进制文件时依然龟速。

### 最终方案：npm + 淘宝镜像

```bash
# 1. 配置 npm 使用国内淘宝镜像
npm config set registry https://registry.npmmirror.com

# 2. 通过 npm 全局安装 bun
npm install -g bun

# 3. 验证安装成功
bun --version
```

**结果：10 秒完成安装！**

### 额外配置：让 bun 也使用国内镜像

npm 安装好 bun 后，bun install 默认还是会从 GitHub 下载依赖。需要进一步配置：

```bash
# 设置 bun 的 install 镜像源
bun config install.autocomplete https://registry.npmmirror.com

# 或者在项目根目录创建 .bunfig.toml
echo 'install.registry = "https://registry.npmmirror.com"' > .bunfig.toml
```

## 三、常见坑及解决方案

### 坑 1：官方安装脚本访问 GitHub 龟速

**症状**：`curl -fsSL https://bun.sh/install | bash` 下载到一半卡住或超时

**原因**：GitHub 在国内访问不稳定

**解决方案**：
- 使用 npm 安装（推荐）
- 使用 GitHub 镜像代理，如 `https://ghproxy.com/`

### 坑 2：Homebrew 每次都自动更新

**症状**：执行 `brew install xxx` 时，Homebrew 先更新自己，耗时很长

**解决方案**：禁用自动更新
```bash
# 在 ~/.zshrc 中添加
export HOMEBREW_NO_AUTO_UPDATE=1

# 然后重新加载配置
source ~/.zshrc
```

### 坑 3：Homebrew tap 慢

**症状**：`brew install oven-sh/bun/bun` 添加 tap 时卡住

**原因**：从 GitHub 克隆 brew tap 仓库慢

**解决方案**：使用 npm 方案，完全绕过 Homebrew

### 坑 4：bun install 依赖下载慢

**症状**：bun 安装成功，但 `bun install` 下载项目依赖时很慢

**解决方案**：配置 bun 使用国内镜像
```bash
# 方式一：环境变量
export BUN_INSTALL_REGISTRY=https://registry.npmmirror.com

# 方式二：项目配置 .bunfig.toml
echo '[install]
registry = "https://registry.npmmirror.com"' > .bunfig.toml
```

### 坑 5：权限问题

**症状**：`npm install -g bun` 报错 `EACCES: permission denied`

**解决方案**：
```bash
# 方案一：创建 npm 配置目录
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH

# 方案二：直接用 sudo（不推荐）
sudo npm install -g bun
```

## 四、三种方案完整安装流程

### 方案一：npm 方案（推荐国内开发者）

```bash
# 1. 配置淘宝镜像
npm config set registry https://registry.npmmirror.com

# 2. 全局安装 bun
npm install -g bun

# 3. 验证
bun --version
```

### 方案二：官方脚本 + 代理（如果你能访问 GitHub）

```bash
# 使用 ghproxy 代理
curl -fsSL https://ghproxy.com/https://github.com/oven-sh/bun/releases/latest/download/bun-darwin-arm64.zip -o /tmp/bun.zip

# 解压到 /usr/local/bin
unzip -o /tmp/bun.zip -d /usr/local/bin
chmod +x /usr/local/bin/bun-*/

# 验证
bun --version
```

### 方案三：Docker（适合服务器环境）

```bash
docker pull oven/bun:latest
docker run --rm --init --ulimit memlock=-1:-1 oven/bun bun --version
```

## 五、验证安装成功

无论哪种方式，安装完成后执行：

```bash
bun --version
```

如果输出版本号（如 `1.3.13`），说明安装成功。

## 六、卸载 Bun

如果需要卸载：

```bash
# npm 安装的
npm uninstall -g bun

# 手动安装的
rm -rf ~/.bun
rm -f /usr/local/bin/bun
```

## 七、总结

| 场景 | 推荐方案 |
|------|----------|
| **国内开发者** | npm + 淘宝镜像（最快） |
| **能访问 GitHub** | 官方脚本 `curl -fsSL https://bun.sh/install \| bash` |
| **已有 Homebrew** | `brew install oven-sh/bun/bun`（需先禁用自动更新） |
| **服务器环境** | Docker |

**我的最终选择**：npm + 淘宝镜像，10 秒完成安装，强烈推荐给国内开发者！

---

**参考资料**：
- [Bun 官方文档](https://bun.com/docs/installation)
- [bun.net.cn 中文文档](https://bun.net.cn/docs/installation)
- [npm 淘宝镜像](https://npmmirror.com/)
