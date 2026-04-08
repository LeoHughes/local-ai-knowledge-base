# 本地 AI 知识库搭建全记录：从 Ollama 到 Dify 的完整实践

> 本文档记录了在 Windows 系统下，利用 RTX 3060 Laptop (6GB) 成功搭建本地 AI 知识库的全过程，包括 Ollama 模型管理、Docker + Dify 部署、模型选择与优化、局域网访问配置等核心环节。

---

## 1. 环境准备

- **硬件**：RTX 3060 Laptop (6GB 显存) + 16GB 内存  
- **系统**：Windows 11  
- **目标**：搭建完全本地、隐私安全的 AI 问答系统，支持私有文档知识库。

---

## 2. Ollama 安装与模型管理

### 2.1 安装 Ollama
1. 从 [ollama.com/download/windows](https://ollama.com/download/windows) 下载安装包。
2. **安装路径选择**（默认安装到 C 盘）：
   - 若想安装到 D 盘，使用命令行静默安装：
     ```cmd
     C:\Users\LeoHughes\Desktop\OllamaSetup.exe /DIR="D:\Ollama" /SILENT
     ```
3. 安装后，通过系统托盘图标或 `ollama list` 验证。

### 2.2 迁移模型存储位置（避免 C 盘爆满）
- 模型默认存储在 `C:\Users\<用户名>\.ollama\models`
- 设置环境变量 `OLLAMA_MODELS` 指向 D 盘：
  ```cmd
  setx OLLAMA_MODELS "D:\OllamaModels" /M
  ```
- 重启 Ollama 后，新下载的模型将自动存到 D 盘。

### 2.3 下载模型
```cmd
ollama pull qwen2.5:7b          # 中文问答首选
ollama pull nomic-embed-text     # 嵌入模型，用于知识库
```

### 2.4 删除模型
```cmd
ollama list                       # 查看已安装模型
ollama rm deepseek-r1:7b          # 删除指定模型
```

---

## 3. Docker Desktop 与 WSL2 配置

### 3.1 安装 WSL2（如遇 403 错误，离线安装）
- 开启 Windows 功能：`适用于 Linux 的 Windows 子系统`、`虚拟机平台`
- 下载 [WSL2 内核更新包](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi) 并安装
- 设置默认版本为 2：`wsl --set-default-version 2`
- 安装 Ubuntu 发行版（通过 Microsoft Store 或 `wsl --install -d Ubuntu`）

### 3.2 安装 Docker Desktop
- 从官网下载，安装时勾选 **"Use WSL 2 instead of Hyper-V"**
- 配置国内镜像加速（`docker.m.daocloud.io` 等）提升拉取速度

### 3.3 迁移 Docker 数据到 D 盘（可选）
- 停止 Docker Desktop 和 WSL：`wsl --shutdown`
- 导出 `docker-desktop-data` 发行版：
  ```cmd
  wsl --export docker-desktop-data D:\Docker\docker-desktop-data.tar
  wsl --unregister docker-desktop-data
  wsl --import docker-desktop-data D:\Docker\data D:\Docker\docker-desktop-data.tar --version 2
  ```
- 若出现“不存在具有所提供名称的分发”，可改用软链接方式迁移整个 `AppData\Local\Docker` 文件夹。

---

## 4. Dify 部署

### 4.1 克隆项目并启动容器
```cmd
git clone https://github.com/langgenius/dify.git
cd dify\docker
copy .env.example .env
docker compose up -d
```
等待拉取镜像（约 2-3GB），启动后访问 `http://localhost` 完成初始化（设置管理员账号）。

### 4.2 在 Dify 中添加 Ollama 模型
- 进入 **设置 → 模型供应商 → Ollama**
- 添加 **LLM**（对话模型）：
  - 模型名称：`qwen2.5:7b`
  - 基础 URL：`http://host.docker.internal:11434`
- 添加 **Text Embedding**（嵌入模型）：
  - 模型名称：`nomic-embed-text`
  - 基础 URL：`http://host.docker.internal:11434`

> ⚠️ 使用 `host.docker.internal` 而非 `localhost`，这是 Docker 容器访问宿主机的专用地址。

---

## 5. 知识库搭建

### 5.1 上传文档
- 创建知识库 → 导入已有文本（支持 PDF、Word、Markdown 等）
- 关键参数设置：
  - 分段标识符：按标题切分（自定义 `\n#` 或 `\n##`）
  - 分段最大长度：1000–1500 字符
  - 分段重叠长度：100–200 字符
  - 索引方式：**高质量**（调用嵌入模型）

### 5.2 关联应用
- 创建聊天助手应用，在 **上下文** 中关联知识库
- 设置提示词，限定模型严格基于文档回答

---

## 6. 模型差异与选择

### 6.1 原生命令行测试
当 Dify 回答不准确时，可直接在命令行测试模型：
```cmd
ollama run qwen2.5:7b
```
输入问题，观察原生输出。这有助于判断是模型问题还是知识库问题。

### 6.2 发现的问题
- `deepseek-r1:7b` 在回答 “Vue 3 响应式原理” 时，错误地引入了 Element Plus 的 “响应式布局” 概念。
- `qwen2.5:7b` 能给出正确回答（`reactive`、`ref`、`Proxy`）。

### 6.3 模型定位
| 模型 | 优势 | 适用场景 |
|------|------|----------|
| DeepSeek | 推理、代码生成 | 编程辅助、数学题解 |
| Qwen | 中文知识、指令遵循 | 知识库问答、文档理解 |

**结论**：对于知识库问答，优先选用 Qwen 系列。

---

## 7. 局域网访问

### 7.1 配置 Ollama 监听外部
- 设置环境变量 `OLLAMA_HOST=0.0.0.0`，重启 Ollama。
- 验证：本机浏览器访问 `http://你的IP:11434` 应显示 `Ollama is running`。

### 7.2 防火墙放行端口
- 添加入站规则，允许 TCP 80（Dify）和 11434（Ollama）。

### 7.3 Dify 中修改 URL
将 Ollama 模型的基础 URL 改为 `http://你的局域网IP:11434`（或继续使用 `host.docker.internal` 但需确保容器能访问宿主机）。

### 7.4 访问 Dify
其他设备通过 `http://你的电脑IP` 即可访问 Dify 应用。

---

## 8. 硬件与模型量化

### 8.1 7B 量化模型含义
- **7B**：70 亿参数，代表模型容量。
- **量化**：将模型精度从 16 位压缩到 4 位（Q4_K_M），显存占用从 14GB 降至约 4.5GB，使消费级显卡（6GB 显存）能流畅运行。

### 8.2 RTX 4060 选型建议
- 8GB 显存：可流畅运行 7B/8B Q4/Q5 模型，也可尝试 13B Q2 低质量量化。
- 推荐模型：`qwen2.5:7b`、`deepseek-coder:6.7b`。

---

## 9. 总结与后续

### 9.1 已实现功能
- ✅ 本地大模型服务（Ollama + Qwen2.5-7B）
- ✅ 私有知识库（Dify + nomic-embed-text）
- ✅ 局域网访问，多人可用
- ✅ 前端 API 调用（可集成到移动端或网页）

### 9.2 后续可扩展方向
- 创建多个知识库（按项目/主题拆分）
- 开发移动端 H5 聊天界面，调用 Dify API
- 利用工作流（Workflow）实现复杂自动化任务
- 定期更新知识库文档，保持内容新鲜

---

## 10. 常见问题速查

| 现象 | 可能原因 | 解决方案 |
|------|----------|----------|
| Dify 连接 Ollama 失败 | Ollama 未监听 0.0.0.0 或防火墙阻挡 | 设置 `OLLAMA_HOST=0.0.0.0`，放行 11434 端口 |
| 模型回答答非所问 | 模型自身知识偏差 | 换用 Qwen 系列测试 |
| 知识库检索不准 | 分段不合理 / Score 阈值过高 | 改用按标题分段，调低阈值至 0.6，增加 Top K |
| Docker 容器启动慢 | 镜像源慢 | 配置国内镜像加速 |
| 手机无法访问 Dify | 防火墙未放行 80 端口 | 添加入站规则，允许 TCP 80 |

---

**文档版本**：1.0  
**创建日期**：2026-04-01  
**适用环境**：Windows + Ollama + Docker + Dify