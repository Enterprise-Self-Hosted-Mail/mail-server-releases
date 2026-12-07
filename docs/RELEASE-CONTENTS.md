# 发行内容与数据边界 / Release contents and data boundary

核对日期：2026-12-07。本页记录已经公开上传的指定版本，不代表尚未发布的工作区修改。

## 已核对版本

| 内容 | 公开位置 | 包内内容 |
| --- | --- | --- |
| Linux x64 安装器，`installer-v0.0.1-a08c411` | [安装器及 SHA-256](https://github.com/Enterprise-Self-Hosted-Mail/mail-server-releases/releases/tag/installer-v0.0.1-a08c411) | Rust 安装器、服务程序、控制台静态资源 |
| MCP npm 包，`romimail-ops@0.1.0` | [npm](https://www.npmjs.com/package/romimail-ops) / [发行附件](https://github.com/Enterprise-Self-Hosted-Mail/romimail-ops/releases/tag/v0.1.0) | 命令入口、说明、六个平台的原生客户端及摘要、Skill，共 11 个文件 |
| 独立 Skill | 同一 MCP 发行中的 `romimail-ops-skill.zip` | `romimail-ops/SKILL.md` |
| MCP 公开源码 | [romimail-ops](https://github.com/Enterprise-Self-Hosted-Mail/romimail-ops) | 客户端、Skill、npm 包入口、测试和发行工作流；独立 Git 历史 |

安装器 SHA-256：`a588b81c4e59a849d3269c401b1434d6a3635b0edaad8b504c6f2315aea96d75`。

npm tarball SHA-256：`e79d313b1072ffc281314e77f8d141779eceb5734c4ebac46fa970dc6bef96b4`。npm registry 的 SHA-512 integrity 与上传的同一 tarball 一致。

## 包体中的数据

本次核对未发现部署数据：邮件正文与附件、邮箱账号、通讯录、日历、数据库、备份、投递队列、历史事件、运行日志、登录令牌、数据库/Redis 密码、已签发许可证、TLS 私钥、许可证签发私钥、npm/GitHub 发布令牌、操作系统钥匙串内容。

构建入口只嵌入明确指定的程序和控制台 ZIP。没有把现成的 `.data/`、`.private/`、个人配置、缓存或整个开发目录作为安装包输入。安装器在目标机器运行后，才根据操作者输入生成配置、实例身份和管理员凭据；MCP 在运行和授权后，才读取服务地址并使用本机凭据存储。

包体仍包含产品名、版本、公开项目链接、依赖和构建元数据，以及用于许可证验签的公钥。验签公钥属于分发内容，不是许可证签发私钥。

## 公开平台上的发布身份

“未打包部署数据”不等于“匿名发布”。实际核对发现，npm 的公开元数据包含发布账号和账号邮箱，字段包括 `_npmUser`、`maintainers`。GitHub 也公开提交署名、账号及公开仓库地址。本页不复述个人邮箱、令牌或任何凭据值。

本次检查的两个公开 GitHub 仓库，提交邮箱均使用 `users.noreply.github.com` 地址；发布账号及提交署名仍公开可见。

需要以项目身份发布时，应先配置相应发布账号及项目邮箱。已有版本的历史元数据需要单独核对；仅修改安装包、仓库 README 或后续账号设置，不能保证历史信息消失。现有 npm 版本的包体不可原地改写，新包体需要新版本。

## 核对方式与范围

本次核对以实际上传附件的摘要为准：检查安装器内嵌控制台 ZIP 的 341 项资源；展开检查 npm 的 11 个文件；检查独立 Skill ZIP；核对构建输入及公开源码导出白名单；检索核对时的账号邮箱、部分已知个人姓名/构建用户名、原部署域名和完整私钥 PEM 块，未在包体发现这些指定标记。npm 平台发布者邮箱则确实可见，已单独披露于上节。

这是指定版本的清单、输入边界和内容标记检查，不是对任意未来构建或任意编码秘密的绝对保证。后续发行需要重新核对。发布后在部署机器生成的 `.data/`、日志、数据库和凭据，不应重新打包上传。

## English

The listed installer, npm tarball and Skill were checked against their published digests. No deployment mail, databases, contacts, runtime configuration/state, passwords, tokens, issued customer licenses or private signing/TLS keys were found in their payloads. The installer contains the server and static console, including 341 ZIP entries; the npm tarball contains the command wrapper, six platform binaries, a manifest, README, package metadata and Skill, totaling 11 files.

Product/version information, public project links, dependency/build metadata and the license verification public key remain distribution metadata. Runtime configuration and credentials are created or read on the destination machine.

Publishing is not anonymous: the public npm metadata for this release includes the publisher account and account email (`_npmUser` / `maintainers`); GitHub exposes commit attribution and account/repository identifiers. Personal email values and credentials are not reproduced here. Historical metadata needs separate review; editing a README or later account settings does not guarantee its removal.

This audit covers the specified published artifacts, their input allowlists, archive members and known content markers. It is not an absolute guarantee for future builds or every possible secret encoding. Recheck each release and keep deployed data out of distribution artifacts.
