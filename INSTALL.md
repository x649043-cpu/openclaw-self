# OpenClaw-myfork 安装指南

## 安装包

- 文件名：`openclaw-myfork-2026.3.14.tgz`
- 大小：约 28 MB

## 前置要求

在安装 OpenClaw 之前，请确保系统已安装以下软件：

### 1. Node.js 22+

```bash
# 使用 nvm 安装（推荐）
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install 22

# 或直接下载安装
# https://nodejs.org/
```

验证安装：
```bash
node --version  # 应显示 v22.x.x
```

### 2. pnpm

```bash
npm install -g pnpm
```

验证安装：
```bash
pnpm --version
```

---

## 安装步骤

### 方法一：全局安装（推荐）

```bash
# 1. 将 tgz 文件放到指定目录
# 假设文件在 ~/Downloads/openclaw-myfork-2026.3.14.tgz

# 2. 全局安装
npm install -g ~/Downloads/openclaw-myfork-2026.3.14.tgz

# 3. 验证安装
openclaw --version

# 4. 启动 Gateway
openclaw gateway run
```

### 方法二：本地安装

```bash
# 1. 创建项目目录
mkdir my-openclaw && cd my-openclaw

# 2. 安装
npm install ~/Downloads/openclaw-myfork-2026.3.14.tgz

# 3. 使用 npx 运行
npx openclaw --version
npx openclaw gateway run
```

---

## 首次配置

### 1. 运行设置向导

```bash
openclaw onboard
```

按照向导完成：
- 选择 AI Provider（OpenAI / Anthropic / Google 等）
- 输入 API Key
- 选择默认模型
- 配置消息渠道（可选）

### 2. 安装 Daemon（可选）

让 Gateway 在后台持续运行：

```bash
openclaw onboard --install-daemon
```

---

## 验证安装

### 检查 Gateway 状态

```bash
openclaw gateway status
```

### 访问控制面板

打开浏览器访问：http://localhost:18789

---

## 常用命令

| 命令 | 说明 |
|------|------|
| `openclaw gateway run` | 启动 Gateway |
| `openclaw gateway status` | 查看状态 |
| `openclaw gateway stop` | 停止 Gateway |
| `openclaw status` | 查看整体状态 |
| `openclaw doctor` | 诊断问题 |

---

## 故障排除

### 端口被占用

如果 18789 端口被占用：

```bash
# 查看占用进程
lsof -i :18789

# 或让 Gateway 自动选择端口
openclaw gateway run
```

### 查看日志

```bash
# 查看 Gateway 日志
openclaw logs

# 或实时查看
openclaw logs -f
```

---

## 更新版本

未来如有新版本：

```bash
# 重新下载新的 tgz 文件
# 然后重新安装
npm install -g ~/Downloads/openclaw-myfork-新版本.tgz
```

---

## 重新打包指南

如果你修改了源码，想要重新打包发布，可以按以下步骤操作：

### 1. 修改包名（可选）

编辑 `package.json`，修改 `name` 字段：

```json
{
  "name": "openclaw-myfork",
  "version": "x.x.x"
}
```

### 2. 安装依赖

```bash
pnpm install
```

### 3. 打包

```bash
npm pack
```

这会生成 `openclaw-myfork-x.x.x.tgz` 文件。

### 4. 分发

将生成的 `.tgz` 文件和本安装指南一起分发给他人。

---

## 联系支持

- 问题反馈：https://github.com/openclaw/openclaw/issues
- 文档：https://docs.openclaw.ai

---

版本：2026.3.14
