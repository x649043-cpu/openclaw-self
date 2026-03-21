# 零壹跃迁客户端 - 安装指南

## 前置要求

### 1. 安装 Rust

在 Windows PowerShell 或命令提示符中运行：

```powershell
# 安装 Rust (按提示选择 1)
winget install Rustlang.Rust.MSVC

# 或者使用官方安装脚本
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

安装完成后重启终端，然后验证：

```powershell
rustc --version
# 应该显示: rustc 1.x.x
```

### 2. 安装 Node.js (如已安装可跳过)

```powershell
winget install OpenJS.NodeJS.LTS
```

---

## 构建步骤

### 步骤 1: 构建前端 UI

```bash
cd ui
npm install
npm run build
```

### 步骤 2: 创建 Tauri 项目

```bash
# 安装 Tauri CLI
npm install -g @tauri-apps/cli

# 创建新项目 (选择 Vanilla JS/TS)
cd ..
npm create tauri-app@latest zeroone-client
```

### 步骤 3: 配置项目

1. 将 `ui/dist/` 复制到 Tauri 项目的 `src/`
2. 修改 `tauri.conf.json` 配置窗口
3. 添加自动启动逻辑

### 步骤 4: 构建客户端

```bash
cd zeroone-client
npm run tauri build
```

---

## 文件说明

- `ui/` - 前端源码 (已定制)
- `src/` - 后端源码
- `client/` - Tauri 客户端项目 (待创建)
