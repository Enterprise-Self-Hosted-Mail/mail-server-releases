# 许可证与激活

[English](LICENSING.md) | **简体中文**

## 客户激活

向签发者取得与服务器真实 `defaultHostname`、账户额度和期限匹配的许可证。许可证是签名授权文件，不是程序解密密钥；不要索取或交付签发私钥。

首次安装向原生程序提供 --license-file，指向完整签发的 token 文件。程序在初始化前验签，并将授权保存到数据目录的 license/romimail-license.yaml。

服务端公钥固定在程序中，必须同时通过 ML-DSA-65 和 Ed25519 验签。启动和周期检查会核对签名、期限、主机名及账户额度。

## 续期

停服后，将数据目录中 license/romimail-license.yaml 的 licenseKey 替换为完整的新签发值，保持服务用户所有权和私有读取权限，再使用 --data-dir 启动。原生程序会验证新授权。

Python 和 OpenSSL 用于独立的所有者签发工具。

## 独立签发程序

在开发工作区单独构建，不放入公开服务器运行包；需要 Python 3 与 OpenSSL 3.5+：

```bash
mkdir -p .build/license-issuer
python3 scripts/licensing/build-issuer.py \
  --output .build/license-issuer/romimail-license-issuer.pyz
python3 .build/license-issuer/romimail-license-issuer.pyz --help
```

该 `.pyz` 只公开 `init`、`issue`，沿用服务端协议；它是 Python 应用，不是加密原生程序。程序不包含私钥、客户授权或使用文档，作为签发者工具单独保管，不作为公开服务器发行资产。

已有部署沿用原签发身份，不重新生成密钥：

```bash
python3 .build/license-issuer/romimail-license-issuer.pyz issue \
  --issuer .private/licensing \
  --passphrase-file .private/licensing/issuer-passphrase.secret \
  --to '客户名称' --domain mail.example.com \
  --accounts 100 --days 365 --output customer.license
```

永久授权用 `--permanent` 替代限时选项；多个准确主机名重复传 `--domain`。输出文件必须不存在。工具验签成功后才保存文件，只把签发结果交给客户。

`init` 仅创建新签发身份，不会更新服务端固定公钥。已有部署必须在规划好公钥轮换和兼容重建后再换身份。安全备份密钥，不提交或发布 `.private/`、私钥 PEM 或解密口令。

## 授权范围

归档加密、代码加固与授权验签是不同能力，现有 RML1 不提供程序加密。
