# Licenses and activation

**English** | [简体中文](LICENSING.zh-CN.md)

## Customer activation

Ask the issuer for a license matching the server's actual `defaultHostname`, account allowance and term. A license is a signed authorization file, not a program decryption key. Never ask for or distribute issuer private keys.

For first installation, supply the issued token file to the native executable with --license-file. It validates the license before initializing the installation and saves license/romimail-license.yaml in the data directory.

The native server pins the issuer public key and requires both ML-DSA-65 and Ed25519 signatures. Startup and periodic checks validate the signatures, term, hostname and account allowance.

## Renewal

Stop the service, replace the licenseKey value in the data directory's license/romimail-license.yaml with the complete newly issued token, retain the service user's ownership and private file permissions, then start with --data-dir. The executable validates the replacement before normal operation.

Python and OpenSSL are used by the separate owner-only issuing tools.

## Separate owner-only issuer

The issuer is built independently of server runtime packages. In the development checkout:

```bash
mkdir -p .build/license-issuer
python3 scripts/licensing/build-issuer.py \
  --output .build/license-issuer/romimail-license-issuer.pyz
python3 .build/license-issuer/romimail-license-issuer.pyz --help
```

The `.pyz` exposes only `init` and `issue` and uses the same protocol as the native server. It requires Python 3 and OpenSSL 3.5+; it is a portable Python application, not an encrypted or native executable. It contains no signing keys, customer licenses or documentation. Keep it in the owner's tooling distribution, separate from public server release assets.

Issue with the existing signing identity; do not generate replacement keys for an already distributed server:

```bash
python3 .build/license-issuer/romimail-license-issuer.pyz issue \
  --issuer .private/licensing \
  --passphrase-file .private/licensing/issuer-passphrase.secret \
  --to 'Customer name' --domain mail.example.com \
  --accounts 100 --days 365 --output customer.license
```

`--permanent` replaces the time-limited option. Repeat `--domain` for multiple exact authorized server hostnames. The output file must not exist. The issuer verifies the signed output before saving it. Deliver only the issued license to the customer.

`init` creates a new identity and does not update the server's pinned public key. Existing deployments retain their original identity until a planned public-key rotation and compatible rebuild are completed. Back up signing identities securely; never commit or publish `.private/`, private PEMs or passphrases.

## Scope of authorization

Package encryption and code hardening are separate from license signature validation and are not provided by the existing RML1 token.
