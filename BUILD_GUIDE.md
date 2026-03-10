# Ollama-k80 编译指南

## 📦 编译环境说明

**项目位置**: `/data/ollama-k80`

**目标平台**: Linux AMD64 (x86_64)

**CUDA 版本**: CUDA 11.8 (支持 Tesla M40 GPU)

---

## 🚀 快速编译命令

### 标准编译（推荐）
```bash
cd /data/ollama-k80
sudo docker buildx build --load --platform=linux/amd64 -f Dockerfile -t ollama-k80:0.13.5-cuda11.
```

### 编译参数说明
- `--load`: 将镜像加载到本地 Docker
- `--platform=linux/amd64`: 指定 x86_64 架构
- `-f Dockerfile`: 使用 Dockerfile 构建
- `-t ollama-k80:0.13.5-cuda11`: 镜像标签名称

---

## ⏱️ 编译时间参考

根据上次编译记录：
- **总耗时**: ~33 分钟 (2020 秒)
- **最耗时的步骤**:
 1. CUDA 11 toolkit 安装：~12 分钟
  2. Go 代码编译：~4 分钟
  3. CMake C++ 编译：~21 分钟

---

## 📋 编译流程

Dockerfile 会执行以下步骤：

1. **基础环境准备**
   - Ubuntu 24.04 + RockyLinux 8.5
   - CMake 3.31.2
   - GCC Toolset 11

2. **CUDA 11.8 安装**
   - 安装 cuda-toolkit-11-8
   - 配置 CUDA 编译环境

3. **Go 依赖下载**
   - 安装 Go 1.22+
   - 下载 go.mod 依赖包

4. **C++ 代码编译**
   - CPU 版本编译
   - CUDA 11 版本编译（带 GPU 加速）

5. **打包镜像**
   - 合并 CPU 和 GPU 组件
   - 创建最终镜像

---

## 🔧 常用操作

### 查看当前镜像
```bash
docker images | grep ollama-k80
```

### 运行新容器测试
```bash
docker run --gpus all --rm -p 11435:11434 ollama-k80:0.13.5-cuda11
```

### 替换现有容器
```bash
# 停止旧容器
docker stop ollama

# 删除旧容器
docker rm ollama

# 启动新容器
docker run -d --gpus all -p 11434:11434 \
  -v /data/models:/root/.ollama/models \
  -e OLLAMA_LLM_LIBRARY=cuda_v11\
  -e OLLAMA_NUM_GPUS=1 \
  -e OLLAMA_NUM_PARALLEL=2 \
  --name ollama \
  ollama-k80:0.13.5-cuda11
```

---

## ⚠️ 注意事项

1. **编译前清理缓存**（可选）
   ```bash
   docker builder prune -f
   ```

2. **确保有足够磁盘空间**
   - 编译过程需要至少 20GB 可用空间
   - 最终镜像大小约 1.6GB

3. **保持网络畅通**
   - 需要下载 Go 依赖
   - 需要下载 CUDA toolkit

4. **编译警告可以忽略**
   ```
   WARN: FromPlatformFlagConstDisallowed
   ```
   这是正常的，不影响编译结果。

---

## 💡 优化建议

### 加速后续编译
利用 Docker 缓存，第二次编译会快很多：
```bash
# 第一次：~33 分钟
# 第二次：~10-15 分钟（如果代码改动不大）
```

### 只重新编译代码部分
如果只修改了 Go 代码，没改 C++ 部分：
```bash
# Docker 会自动复用缓存层，大大加快编译速度
```

---

## 📊 版本信息

- **Ollama 版本**: 0.13.5
- **CUDA 版本**: 11.8
- **支持的 GPU**: Tesla M40 (Compute Capability 5.2)
- **ROCm 版本**: 6.3.3 (用于 AMD GPU 编译)

---

## 🆘 故障排查

### 编译失败常见原因
1. 网络连接问题 → 检查是否可以访问 GitHub、Golang.org
2. 磁盘空间不足 → 清理 Docker 缓存
3. Docker Buildx 未启用 → 确保已安装 buildx 插件

### 查看编译日志
```bash
docker buildx build --load --progress=plain -f Dockerfile-t ollama-k80:0.13.5-cuda11 .
```

---

**最后更新**: 2026-03-10
**编译状态**: ✅ 成功
