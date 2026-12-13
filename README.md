# Orplo AI ERP · Linux 更新中心

本仓库后续仅发布 Orplo AI ERP 的 Linux 版本，停止更新 Windows x64。

[查看发布与升级说明](https://github.com/tjong57/OrploAiERP-Updates/releases) · [返回 ORPLO 产品目录](https://github.com/tjong57/tjong57)

## 选择安装包

在 Releases 中选择标题含 Linux 的版本，从 Assets 下载同一版本的 `-linux.tar.gz` 安装包和对应的 `.sha256` 文件。安装包包含 x64 和 ARM64 启动器。如果列表中只有 Windows 版本，请等待 Linux 发布。请勿安装 Windows ZIP 或 GitHub 自动生成的 Source code。

## 全新安装

在空目录中放入一个版本的安装包和校验文件。以普通用户执行以下命令。

```sh
sha256sum -c *-linux.tar.gz.sha256 &&
mkdir OrploAiERP &&
tar -xzf *-linux.tar.gz -C OrploAiERP &&
cd OrploAiERP &&
sh start.sh
```

首次启动若缺少 Node.js 24 或依赖，需要联网。浏览器打开终端显示的地址。

## 升级已有安装

先阅读对应版本的数据库迁移说明。停止服务，完整备份 `data/` 和 `.orplo-data-initialized`，保留旧程序。在独立目录验证新包。仅对已有的 `app/` 与 `data/` 同级安装布局替换 `app/`，保留数据与根启动脚本。源码部署和自定义服务需先核对实际数据路径。若已有站点提示首次创建管理员，请停止启动并检查数据位置。
