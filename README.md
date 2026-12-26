# QG crypto policy (GitHub Action)

Finds the cryptography in your source code with **QG Scanner** and checks it against your QG Infra crypto policy:
RSA, elliptic-curve and Diffie-Hellman keys, broken hashes and ciphers, ECB mode, old TLS settings, turned-off
certificate checks, hard-coded private keys, and post-quantum algorithms already in use.

- Runs on your runner. **Source code is never uploaded**: only the algorithm, rule, file path and line number.
- Fails the build when the policy says so (for example "no RSA-2048 after 2027-03-01"), with annotations on the lines.
- Writes SARIF for GitHub code scanning, and can add the findings to your QG Infra crypto inventory.

QG Scanner is available to approved QG Infra crypto inventory workspaces. You need the workspace's API token (`qgi_…`).

## Use

Add the token as a repository secret named `QG_TOKEN`, then:

```yaml
name: crypto-policy
on: [push, pull_request]
permissions: { contents: read, security-events: write }
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: qg-infra/scan-action@v1
        with:
          token: ${{ secrets.QG_TOKEN }}
      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with: { sarif_file: qg-results.sarif }
```

## Inputs

| Input | Default | What it does |
|---|---|---|
| `token` | (required) | QG Infra inventory API token (`qgi_…`) |
| `path` | `.` | Folder to scan |
| `policy` | `server` | Policy file in the repository, or `server` for the policy saved on your inventory page |
| `fail-on` | (empty) | Also fail on findings at or above `critical`, `high`, `medium` or `low` |
| `upload` | `true` | Add the findings to your crypto inventory (scope `code:<owner/repo>`) |
| `sarif` | `qg-results.sarif` | Where to write SARIF |
| `server` | `https://qginfra.com` | QG Infra address |

Exit code 3 means the policy failed. Linux runners (x64 and arm64).

## Documentation

https://qginfra.com/docs/code-scanning

## Licence

[Apache License 2.0](LICENSE). Security reports: use **Report a vulnerability** on the Security tab.
