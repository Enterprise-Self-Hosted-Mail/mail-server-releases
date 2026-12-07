# RomiMail

**English** | [简体中文](README.zh-CN.md)

RomiMail is a self-hosted mail server with a web administration console and a separate webmail interface. It supports a RocksDB single-node deployment and PostgreSQL deployments with shared services, with English and Chinese interfaces.

## Downloads

Get published binaries from [RomiMail Releases](https://github.com/Enterprise-Self-Hosted-Mail/mail-server-releases/releases). A download is available only after a release has been published. Runtime packages do not contain customer databases, mail, credentials or signing keys.

The [Linux x64 installer prerelease `installer-v0.0.1-a08c411`](https://github.com/Enterprise-Self-Hosted-Mail/mail-server-releases/releases/tag/installer-v0.0.1-a08c411) and its SHA-256 file are available. It is a distribution awaiting configuration on the destination machine. See [release contents and data boundary](docs/RELEASE-CONTENTS.md) for the audited payload and the separate disclosure of public npm publisher metadata, including account email.

An owner-issued license is required for normal operation. Its configured authorization file is stored at `<data-dir>/license/romimail-license.yaml`. Customers never need the issuer's private keys.

## Installation

Read the [deployment guide](docs/DEPLOYMENT.md) before starting. Use a dedicated installation directory and a fresh database for a new installation. Existing deployments require an upgrade procedure and backups.

The release workflow is configured for Linux x86_64 and ARM64. Each encrypted architecture archive contains a Rust installer with the server and console embedded. Choose deployment mode, database and coordinator in the wizard, which also configures the service user and systemd. Installation and runtime require no Python. The new workflow has not yet completed a full dual-architecture release run.

## Documentation

The operator MCP and Skill are distributed separately at [romimail-ops](https://github.com/Enterprise-Self-Hosted-Mail/romimail-ops). Install with `npm install -g romimail-ops`, then run `romimail-ops setup --server HTTPS_ORIGIN` to configure Codex and install the Skill. Only the operator client is public; private server source and deployment data are excluded.

| English | 简体中文 |
| --- | --- |
| [Deployment](docs/DEPLOYMENT.md) | [部署](docs/DEPLOYMENT.zh-CN.md) |
| [Licenses and activation](docs/LICENSING.md) | [许可证与激活](docs/LICENSING.zh-CN.md) |

These documents are maintained in the repository and synchronized separately to the releases repository. They are not installation archive contents.

## Distribution

The releases repository contains public documentation and published build assets; it is not a mirror of the development repository or its Git history. The license issuer is a separate owner-only utility and is not a server package asset. See the [license guide](docs/LICENSING.md) for issuance and renewal.
