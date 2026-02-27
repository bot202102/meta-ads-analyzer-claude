# Security Analysis Report — meta-ads-analyzer-claude

**Date:** 2026-02-27
**Analyst:** Claude Code (automated security review)
**Scope:** Full repository audit — all files, scripts, configurations, and external dependencies

---

## Executive Summary

**Verdict: The repository is SAFE. No malware, viruses, backdoors, or malicious code detected.**

This is a lightweight, documentation-heavy project that provides a Claude Code "skill" (prompt/context framework) and shell scripts to configure an MCP server for Meta Ads API integration. The codebase contains **zero application code** (no JavaScript, Python, or compiled binaries) — only Markdown documentation, shell scripts, and JSON configuration templates.

---

## Repository Composition

| Type | Files | Risk Level |
|---|---|---|
| Markdown docs (skill/references) | 10 | None |
| Shell scripts | 2 | Low |
| JSON config template | 1 | None |
| Git config (.gitignore) | 1 | None |
| License (MIT) | 1 | None |
| **Total** | **15** | **Low** |

---

## Detailed Analysis

### 1. Shell Scripts (`scripts/`)

#### `setup.sh`
- **Purpose:** Interactive setup that collects Meta API credentials from user input and writes them to `.env.meta-ads` and `.mcp.json`.
- **Findings:**
  - Uses `read -p` for interactive credential collection (safe).
  - Writes credentials to local files only — never transmits them to third parties.
  - Makes a single `curl` call to `https://graph.facebook.com/v21.0/me/adaccounts` to verify the token works. This is Meta's **official** Graph API endpoint.
  - Uses `set -e` for safe error handling.
- **Minor observations:**
  - Token is passed as a URL query parameter (`-d "access_token=$META_TOKEN"`). This is standard for Meta's Graph API but means the token appears in process listings. Not a vulnerability in practice for local scripts.
- **Verdict:** Safe. Standard API setup script.

#### `refresh_token.sh`
- **Purpose:** Refreshes an expiring Meta long-lived token via the official OAuth token exchange endpoint.
- **Findings:**
  - Sources `.env.meta-ads` (local file) — does NOT source arbitrary files.
  - Calls `https://graph.facebook.com/v21.0/oauth/access_token` — Meta's **official** OAuth endpoint.
  - Uses `python3 -c` to parse JSON response (safe, no arbitrary code execution).
  - Updates local credential files only.
- **Verdict:** Safe. Standard token refresh flow.

### 2. MCP Configuration (`mcp/mcp.json.example`)

- **Content:** JSON template with placeholder values (`YOUR_META_ACCESS_TOKEN_HERE`, `YOUR_META_APP_SECRET_HERE`).
- **External dependency:** References `npx -y meta-ads-mcp` to start an MCP server.
- **Findings:**
  - No hardcoded real credentials — only placeholder strings.
  - `.mcp.json` (the actual config with real credentials) is properly excluded in `.gitignore`.
- **Verdict:** Safe. Properly templated.

### 3. External NPM Package: `meta-ads-mcp`

This is the **only external executable dependency** in the entire repository.

- **Package:** [meta-ads-mcp](https://registry.npmjs.org/meta-ads-mcp) on npm
- **Author:** brijr (bridgertower@gmail.com)
- **Latest version:** 1.1.0
- **License:** MIT
- **Dependencies:** `@modelcontextprotocol/sdk`, `zod`, `node-fetch` (all well-known, reputable packages)
- **GitHub:** [brijr/meta-mcp](https://github.com/brijr/meta-mcp)
- **Assessment:**
  - Legitimate MCP server for Meta's Marketing API.
  - Uses standard, reputable dependencies.
  - Single maintainer — this is normal for MCP ecosystem packages.
  - **Recommendation:** As with any third-party npm package executed via `npx -y`, review the source code at the GitHub repository before running it with your API credentials if you want maximum confidence.

### 4. Skill Documentation (`skill/`)

- **SKILL.md:** Contains analysis framework instructions, metric naming guidelines, and workflow steps. Pure Markdown — no embedded code or scripts.
- **Reference docs (9 files):** Educational content about Meta Ads mechanics (breakdown effect, learning phase, bid strategies, etc.). Pure Markdown documentation.
- **Findings:** No hidden code, no prompt injection attempts, no obfuscated content, no suspicious links. All URLs point to official Meta domains (`developers.facebook.com`, `graph.facebook.com`).
- **Verdict:** Safe. Pure documentation.

### 5. Credential Security

| Check | Result |
|---|---|
| Hardcoded tokens/secrets in code | **None found** |
| `.gitignore` excludes `.env`, `.env.*`, `.mcp.json` | **Yes** |
| Placeholder values in templates | **Correctly used** |
| Credentials committed to git history | **None found** |

### 6. Malicious Pattern Scan

| Pattern Searched | Result |
|---|---|
| `eval`, `exec`, `system`, `shell_exec`, `popen` | **Not found** |
| `base64_encode`, `base64_decode` | **Not found** |
| `wget`, `rm -rf`, `mkfifo`, `nc`, `netcat`, reverse shells | **Not found** |
| Hex/Unicode escape sequences, `fromCharCode` | **Not found** |
| Obfuscated code | **Not found** |
| Suspicious/unknown URLs | **Not found** — all URLs are official Meta or Anthropic domains |
| Data exfiltration patterns | **Not found** |
| Hidden files or binaries | **Not found** |

---

## All URLs in the Repository

Every URL found in the codebase points to legitimate, official sources:

| URL | Context |
|---|---|
| `https://docs.anthropic.com/en/docs/claude-code` | Anthropic's official docs |
| `https://nodejs.org/` | Official Node.js site |
| `https://developers.facebook.com/apps/` | Meta's official developer portal |
| `https://developers.facebook.com/tools/explorer/` | Meta's Graph API Explorer |
| `https://graph.facebook.com/v21.0/...` | Meta's official Graph API endpoints |

---

## Risk Summary

| Risk Category | Level | Notes |
|---|---|---|
| Malware / Virus | **None** | No executable code, no binaries |
| Backdoors | **None** | No hidden network calls, no data exfiltration |
| Credential exposure | **None** | Proper `.gitignore`, no hardcoded secrets |
| Supply chain (npm dependency) | **Low** | `meta-ads-mcp` is a small third-party package; review its source for full assurance |
| Shell injection in scripts | **None** | Scripts use standard patterns, no user-controlled input passed to `eval` |
| Prompt injection in skill docs | **None** | Documentation is straightforward instructional content |

---

## Recommendations

1. **Before using with real credentials:** Review the source code of the `meta-ads-mcp` npm package at its [GitHub repository](https://github.com/brijr/meta-mcp) to verify it handles your API tokens securely.
2. **Pin the npm version:** Consider changing `npx -y meta-ads-mcp` to `npx -y meta-ads-mcp@1.1.0` in your `.mcp.json` to prevent unexpected updates from a compromised package.
3. **Token rotation:** Follow the recommended ~55 day token refresh cycle as documented.

---

## Conclusion

This repository is **safe to use**. It contains no malicious code, no viruses, no backdoors, and no hardcoded credentials. The codebase is minimal (15 files, mostly Markdown documentation) and well-structured. The only area requiring trust is the external `meta-ads-mcp` npm package, which appears legitimate but should be independently reviewed if handling sensitive ad account credentials.
