# RomiMail

[English](README.md) | **简体中文**

RomiMail 是自托管邮件服务器，提供网页管理控制台和独立邮箱前端。支持 RocksDB 单节点部署，以及依赖共享服务的 PostgreSQL 部署，界面支持中英文。

## 下载

从 [RomiMail Releases](https://github.com/Enterprise-Self-Hosted-Mail/mail-server-releases/releases) 获取正式发布的二进制。只有完成发布的版本才可下载。运行包不包含客户数据库、邮件、凭据或签发私钥。

当前可下载 [Linux x64 预发布安装器 `installer-v0.0.1-a08c411`](https://github.com/Enterprise-Self-Hosted-Mail/mail-server-releases/releases/tag/installer-v0.0.1-a08c411)，同时提供 SHA-256 校验文件。该版本是等待在目标机器配置的分发包。已上传内容及 npm 发布者邮箱等平台元数据的区别，见[发行内容与数据边界](docs/RELEASE-CONTENTS.md)。

正常运行需要签发者提供的许可证，配置后的授权文件位于数据目录的 `license/romimail-license.yaml`。客户不需要签发私钥。

## 安装

安装前阅读[部署指南](docs/DEPLOYMENT.zh-CN.md)。新安装使用独立目录与全新数据库；已有部署必须使用升级流程并先备份。

发行工作流已配置 Linux x86_64、ARM64 两种架构。加密归档内的 Rust 安装器内嵌服务程序与控制台，分步选择单节点或集群、RocksDB 或 PostgreSQL 及协调器，并配置服务用户和 systemd。安装与运行无需 Python。新工作流尚未完成一次完整双架构发行验收。

## 文档

运维 MCP 与 Skill 单独发布到 [romimail-ops 公开仓库](https://github.com/Enterprise-Self-Hosted-Mail/romimail-ops)。使用 `npm install -g romimail-ops` 安装，再运行 `romimail-ops setup --server HTTPS_ORIGIN` 配置 Codex 并安装 Skill。公开内容仅包含客户端，不包含私有服务源码或部署数据。

| English | 简体中文 |
| --- | --- |
| [Deployment](docs/DEPLOYMENT.md) | [部署](docs/DEPLOYMENT.zh-CN.md) |
| [Licenses and activation](docs/LICENSING.md) | [许可证与激活](docs/LICENSING.zh-CN.md) |

这些说明在仓库中维护并单独同步到发行仓库，不放入安装归档。

## 发行

发行仓库只包含公开文档和正式构建产物，不镜像开发源码或 Git 历史。许可证签发器是单独的签发者工具，不作为服务器包资产发布；签发与续期见[许可证指南](docs/LICENSING.zh-CN.md)。
