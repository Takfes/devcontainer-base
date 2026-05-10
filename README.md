# 🐳 devcontainer-base

A reusable [Dev Container](https://containers.dev/) base image that gives any project a fully configured cloud-native workspace in one copy-paste.

---

## 🤔 What is a Dev Container?

A Dev Container is a Docker-based development environment defined in code. Instead of each developer manually installing tools, VS Code (or any compatible editor) reads a `.devcontainer/` folder and spins up an identical, reproducible workspace inside a container — right tools, right extensions, right config, every time.

---

## 🚀 How to Use This

Copy the `.devcontainer/` folder into your project root, then open the project in VS Code and select **"Reopen in Container"**.

```
your-project/
└── .devcontainer/          ← copy this entire folder from this repo
    ├── devcontainer.json
    ├── Dockerfile
    ├── mcp_servers.json
    └── .alias_git
```

That's it. The container builds with everything below pre-installed.

---

## 📦 What's Included

### 🛠️ CLI Tools
| Tool | Purpose |
|------|---------|
| `uv` | Fast Python package and project manager |
| `fzf` + `zoxide` | Fuzzy finder + smart directory jumper |
| `bat`, `fd`, `ripgrep` | Modern replacements for `cat`, `find`, `grep` |
| `jq`, `yq` | JSON and YAML processors |
| `httpie` | Human-friendly HTTP client |
| `git-delta` | Diff viewer with syntax highlighting |
| `duf`, `gping` | Modern `df` and `ping` alternatives |
| `make`, `just` | Task runners |
| `lazygit` | Terminal UI for git |

### ☸️ Kubernetes & Cloud
| Tool | Purpose |
|------|---------|
| `kubectl`, `helm` | Kubernetes CLI and package manager |
| `kubectx`, `kubens` | Fast cluster and namespace switcher |
| `k9s` | Terminal UI for Kubernetes |
| `stern` | Multi-pod log tailing |
| `devspace` | Dev loop for Kubernetes workloads |
| `azure-cli` | Azure cloud management |

### 🤖 MCP Servers (for Claude Code)
| Server | Purpose |
|--------|---------|
| `context7` | Library documentation lookup |
| `playwright` | Browser automation |
| `sequentialthinking` | Structured reasoning |
| `tavily-remote-mcp` | Web search |
| `vibe-kanban` | Task board |

### 🧩 VS Code Extensions
Python (Pylance, Ruff, mypy), Jupyter, Kubernetes, Docker, Azure CLI, mirrord, GitLens, Git Graph, YAML, TOML, Code Spell Checker

### 🐚 Shell
Git aliases and interactive branch helpers via `.alias_git` (sourced automatically in `.bashrc`).

### 🔗 Host Mounts
`~/.kube` and `~/.azure` are mounted from the host so credentials are never baked into the image.

---

## 🗺️ Future Work

See [CHECKLIST.md](./CHECKLIST.md) for open items and known gaps.
