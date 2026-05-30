# AGENTS.md

Guidance for AI agents working in this repository.

## Cursor Cloud specific instructions

### Repository state

As of environment setup, **flyaiops** is a stub repository: only `README.md` exists (title: `# flyaiops`). There is no application source, dependency manifests (`package.json`, `go.mod`, `pyproject.toml`, etc.), Docker/Compose, Makefile, or CI configuration.

### Services

| Service | Required | Notes |
|---------|----------|-------|
| *(none)* | — | No runnable services are defined in the repo yet |

When application code is added, document required and optional services here (ports, env vars, startup order).

### Lint / test / build / run

No project scripts exist yet. After dependencies and tooling are added, record the canonical commands here (for example from `package.json` scripts, `Makefile`, or README).

### VM toolchain (for future development)

The Cloud Agent VM typically provides:

- **Git** — clone, branch, commit, push
- **Node.js** v22 + **npm**
- **Python** 3.12
- **curl** for HTTP checks

Docker is not guaranteed unless the repo adds Docker-based workflows and the environment is configured for it.

### Update script behavior

The VM startup update script is a no-op (`true`) because there are no dependencies to refresh. Once manifests exist (for example `package-lock.json`), change the update script to the appropriate install command (`npm ci`, `pip install -r requirements.txt`, etc.) via **SetupVmEnvironment**.

### Gotchas

- Do not assume Fly.io, AI, or ops tooling is present until it appears in the repository.
- If `git pull` shows only README changes, confirm you are on the intended branch and that upstream has been populated with application code.
