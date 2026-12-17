<div align="center">

<img src="../assets/banner.svg" alt="M-Ultimate Eye of God" width="100%">

<img alt="status" src="https://img.shields.io/badge/status-v0.1--dev-00ff9c?style=for-the-badge&labelColor=0a0e14">
<img alt="edition" src="https://img.shields.io/badge/editions-Standard_%7C_Enterprise-5fafff?style=for-the-badge&labelColor=0a0e14">
<img alt="Rust" src="https://img.shields.io/badge/Rust-30363d?style=for-the-badge&logo=rust&logoColor=white">
<img alt="Go" src="https://img.shields.io/badge/Go-30363d?style=for-the-badge&logo=go&logoColor=white">
<img alt="Python" src="https://img.shields.io/badge/Python-30363d?style=for-the-badge&logo=python&logoColor=white">
<img alt="C" src="https://img.shields.io/badge/C-30363d?style=for-the-badge&logo=c&logoColor=white">

### `One Platform. Every Device. Total Governance.`

</div>

---

```console
┌──(root㉿eog)-[~]
└─# multimate audit verify
[+] audit chain valid: 8 entries, head 1def9e52…4a4401074
```

**M-Ultimate Eye of God** inventories, monitors, administers and audits the infrastructure **you
are authorised to manage**: servers, workstations, routers, switches, firewalls. Agents talk to the
core over mutual TLS, every action is predefined and approved, and every change lands in a
hash-chained, append-only audit log.

## ⟦ repositories ⟧

| repo | role | stack |
|---|---|---|
| [`multimate-contracts`](https://github.com/M-ultimate/multimate-contracts) | Single source of truth for every interface | Protobuf · OpenAPI 3.1 · WIT · C ABI |
| [`multimate-core`](https://github.com/M-ultimate/multimate-core) | Control plane: PKI, mTLS, RBAC, hash-chained audit | Rust |
| [`multimate-agent`](https://github.com/M-ultimate/multimate-agent) | Zero-shell Linux agent over mutual TLS | Rust |
| [`multimate-collector`](https://github.com/M-ultimate/multimate-collector) | Agentless SNMPv3, Syslog and LLDP collection | Go |
| [`multimate-console`](https://github.com/M-ultimate/multimate-console) | Web command center | TypeScript · React |
| [`multimate-cli`](https://github.com/M-ultimate/multimate-cli) | Command line for operators | Go |
| [`multimate-plugin-sdk`](https://github.com/M-ultimate/multimate-plugin-sdk) | Build, sign and verify plugins | Python · Rust (M3) · TypeScript (M4) |
| [`multimate-plugins-community`](https://github.com/M-ultimate/multimate-plugins-community) | Community plugins and examples | C · WASM |
| [`multimate-docs`](https://github.com/M-ultimate/multimate-docs) | Specification, decisions, diagrams | Markdown · draw.io |
| [`multimate-deployment`](https://github.com/M-ultimate/multimate-deployment) | Install, lab and end-to-end test | Docker · systemd · Bash |

Enterprise modules, certified connectors, advanced security services and release tooling live in
private repositories of this organisation.

## ⟦ quick start ⟧

```bash
git clone https://github.com/M-ultimate/multimate-deployment && cd multimate-deployment
cp compose/.env.example compose/.env
docker compose -f compose/compose.yaml --env-file compose/.env up -d
```

Specification, decisions and diagrams: [**multimate-docs**](https://github.com/M-ultimate/multimate-docs).

## ⟦ responsible use ⟧

> [!WARNING]
> Built for infrastructure you own or are explicitly authorised to administer. Discovery only
> targets declared ranges; using it against systems without authorisation is illegal and outside
> the scope of this project.

<div align="center"><sub><code>M-ULTIMATE // EYE OF GOD</code></sub></div>
