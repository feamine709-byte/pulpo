# Security Policy

## Architecture Guarantees

Pulpo v1.0 is engineered for high-trust AI automation agencies and enterprise environments:

- **Memory Safety:** Compiled in pure safe Rust with `#![forbid(unsafe_code)]`.
- **Zero External Dependencies:** No third-party runtime databases, Python environments, or external npm/PyPI dependency trees.
- **Zero Prompt/Response Disk Persistence:** User prompts and LLM response payloads are never written to disk.
- **Automatic DLP Secret Redaction:** Sensitive API keys and bearer tokens are masked as `[REDACTED]` before logging.
- **Tamper-Evident Audit Chain:** Every security decision and failover event is recorded in `.dream-shield/audit.log` using a FIPS 180-4 `SHA-256` hash chain, verifiable offline via `pulpo --verify-audit`.
- **Constant-Time Authentication:** Active `--guard` endpoints enforce `X-Shield-Key` validation using constant-time comparison.

## Supported Versions

| Version | Supported |
| :--- | :--- |
| `1.0.x` | Yes |

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities in public GitHub issues.

Report security findings privately via **GitHub Security Advisories** (`Security` -> `Advisories` -> `Report a vulnerability` in this repository). Include:

1. A clear summary of the vulnerability and potential impact.
2. Minimal reproduction steps or proof-of-concept configuration.
3. Your Pulpo version and operating system (`linux-x64` or `windows-x64`).

We aim to acknowledge all security reports within 48 hours and coordinate a verified patch for licensed deployments.
