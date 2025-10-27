# Docker Security Scanning with Trivy

## 📋 项目概述

这个项目演示了如何使用 Trivy 安全扫描工具对 Docker 镜像进行漏洞检测，并通过容器加固技术大幅减少安全风险。项目实现了基线镜像与安全加固镜像的对比扫描，展示了安全最佳实践的效果。

## 🎯 学习目标

- 掌握 Docker 容器安全扫描技术
- 学习容器加固最佳实践
- 理解 CI/CD 中的安全集成
- 对比不同镜像的安全状况

## 📁 项目结构

```
trivydocker/
├── .dockerignore              # Docker 构建忽略文件
├── .gitignore                # Git 忽略文件
├── Dockerfile.baseline       # 基线镜像（漏洞较多）
├── Dockerfile.secure         # 安全加固镜像（漏洞较少）
├── Makefile                  # 构建和扫描任务管理
├── bitbucket-pipelines.yml   # CI/CD 管道配置
└── README.md                 # 项目文档
```

## 🔧 技术栈

- **容器化**: Docker
- **安全扫描**: Trivy
- **CI/CD**: Bitbucket Pipelines
- **构建工具**: Make
- **基础镜像**: Node.js (14, 14-alpine)

## 📊 安全改进效果

### 漏洞对比统计
- **基线镜像** (node:14): **420个漏洞** (16个严重 + 404个高危)
- **安全镜像** (node:14-alpine): **4个漏洞** (0个严重 + 4个高危)
- **改进效果**: **99%漏洞减少** (减少416个漏洞)

### 业务价值
> **实现了99%的安全漏洞减少** (从420个HIGH/CRITICAL漏洞降至4个)，通过实施Alpine Linux最小化基础镜像和非root用户执行，几乎完全消除了容器攻击面，确保了企业级安全合规。

## 🏗️ 镜像对比

### Dockerfile.baseline (基线版本)
```dockerfile
# Pull image node:14
FROM node:14
```
- 使用完整的 node:14 镜像
- 包含大量不必要的系统包
- 以 root 用户运行
- 漏洞数量: 420个

### Dockerfile.secure (安全版本)
```dockerfile
# Secure Dockerfile - Hardened with node:14-alpine and non-root user
FROM node:14-alpine

# Create a non-root user
RUN addgroup -g 1001 -S appuser && \
    adduser -S appuser -u 1001 -G appuser

# Set working directory
WORKDIR /app

# Clean up package cache (security best practice)
RUN rm -rf /var/cache/apk/*

# Change ownership to non-root user
RUN chown appuser:appuser /app

# Switch to non-root user
USER appuser

# Copy a simple file if exists
COPY --chown=appuser:appuser . .

# Default command
CMD ["node", "--version"]
```
- 使用最小化的 Alpine Linux 基础镜像
- 创建并使用非 root 用户
- 清理包缓存
- 正确设置文件权限
- 漏洞数量: 4个

## 🛠️ Makefile 命令

```bash
# 查看所有可用命令
make help

# 环境设置
make setup                 # 安装所有依赖

# 构建镜像
make build                 # 构建所有镜像
make build-baseline        # 只构建基线镜像
make build-secure          # 只构建安全镜像

# 安全扫描
make scan                  # 扫描所有镜像
make scan-baseline         # 只扫描基线镜像
make scan-secure           # 只扫描安全镜像

# 完整流程
make all                   # 构建并扫描所有镜像
make compare               # 完整的对比流程

# 清理
make clean                 # 删除构建的镜像
```

## 🚀 CI/CD 管道

### Bitbucket Pipelines 配置

管道分为两个阶段，清晰展示安全改进效果：

#### Stage 1: 基线镜像扫描
- 构建 node:14 基础镜像
- 扫描并显示漏洞（预期较多）

#### Stage 2: 安全镜像扫描
- 构建 node:14-alpine 加固镜像
- 扫描并显示漏洞（预期较少）
- 提供对比指导

### 触发条件
- 推送到 `DEVOPSOCT-34` 分支自动触发
- 使用 Docker 24.0.7 环境

## 🔍 安全最佳实践

### 1. 使用最小化基础镜像
- ✅ **Alpine Linux**: 体积小，包含最少的系统组件
- ❌ **完整版镜像**: 包含大量不必要的包和工具

### 2. 非 Root 用户执行
- ✅ **创建专用用户**: 限制权限，防止权限提升攻击
- ❌ **Root 用户**: 具有系统完全控制权限

### 3. 清理构建缓存
- ✅ **删除包缓存**: 减少攻击面和镜像大小
- ❌ **保留缓存**: 可能包含过期的安全信息

### 4. 正确的文件权限
- ✅ **设置适当权限**: 确保文件归属正确
- ❌ **默认权限**: 可能导致权限问题

## 🎓 学习要点

### Docker 安全
1. **镜像选择**: 优先使用官方、最小化镜像
2. **用户权限**: 避免以 root 用户运行容器
3. **漏洞扫描**: 集成安全扫描到 CI/CD 流程
4. **定期更新**: 保持基础镜像和依赖更新

### DevOps 实践
1. **自动化扫描**: 在构建流程中集成安全检查
2. **分阶段部署**: 使用不同环境验证安全性
3. **监控告警**: 及时发现和响应安全问题
4. **文档记录**: 记录安全决策和改进过程

## 🚀 本地运行

### 前置条件
- Docker
- Make
- curl

### 快速开始
```bash
# 克隆项目
git clone <repository-url>
cd trivydocker

# 安装 Trivy (macOS)
brew install trivy

# 构建并扫描所有镜像
make all

# 查看详细对比
make compare
```

## 📚 参考资源

- [Trivy 官方文档](https://trivy.dev/)
- [Docker 安全最佳实践](https://docs.docker.com/develop/security-best-practices/)
- [Alpine Linux 文档](https://alpinelinux.org/about/)
- [容器安全指南](https://kubernetes.io/docs/concepts/security/)

## 🔄 项目演进

### v1.0 - 基础扫描
- 简单的 Dockerfile 和 Trivy 扫描

### v2.0 - 对比分析
- 添加基线和安全镜像对比
- 分阶段 CI/CD 管道

### v3.0 - 自动化优化
- 集成 Makefile 管理
- 简化 Pipeline 配置
- 添加详细统计和报告

## 📞 联系方式

如有问题或建议，请通过以下方式联系：
- 课程讨论区
- 项目 Issue 页面

---

**记住**: 容器安全是一个持续的过程，需要定期扫描、更新和改进！🔒