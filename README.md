# jar2docker

一个简单的 Web 服务，用于上传 JAR 文件并基于选定的 Dockerfile 模板构建 Docker 镜像。

## 功能特性

- 通过 Web 界面上传 JAR 文件
- 支持选择不同的 Dockerfile 模板
- 自动生成推荐的 Docker 镜像名称
- 支持构建和推送 Docker 镜像（如果 Docker 可用）

## 安装依赖

确保安装了以下依赖：

- Python 3.x
- Docker（可选，如果没有 Docker，则进入模拟模式）

## 使用说明

1. 启动服务：

   ```bash
   python jar2docker.py
   ```

2. 打开浏览器访问 `http://localhost:8000`。

3. 上传 JAR 文件并选择 Dockerfile 模板。

4. 输入镜像名称和标签，点击“构建”按钮开始构建 Docker 镜像。

## 配置

- 修改 `config.yml` 文件以配置服务器和 Docker 设置。
- 模板文件存放在 `templates` 目录中。

## 示例模板

默认提供了一个简单的 Dockerfile 模板：

```Dockerfile
FROM openjdk:11-jre
COPY app.jar app.jar
CMD ["java", "-jar", "app.jar"]
```

## 贡献

欢迎贡献代码和改进！请提交 Pull Request 到本仓库。

## 许可证

本项目采用 MIT 许可证。详情请查看仓库中的 LICENSE 文件。