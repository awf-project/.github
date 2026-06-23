# AWF Project

**AI Workflow Framework** — orchestrate AI agents through deterministic, auditable YAML workflows.

🌐 **Website:** [awf-project.ai](https://awf-project.ai) &nbsp;|&nbsp; 💬 **Community:** [r/awf_project](https://www.reddit.com/r/awf_project/) &nbsp;|&nbsp; 📦 **Core CLI:** [awf-project/cli](https://github.com/awf-project/cli)

---

## What is AWF?

AWF (AI Workflow Framework) lets you define complex AI-assisted automations as **state-machine YAML workflows**. Instead of stitching together ad-hoc scripts, you declare steps, transitions, and agents — then let the CLI execute them with full observability, retry logic, audit trails, and safety controls.

Supported AI providers include **Claude**, **Gemini**, **Codex**, **GitHub Copilot**, **Mistral Vibe**, **OpenCode**, and any **OpenAI-compatible API** (Ollama, vLLM, Groq, …).

```yaml
# .awf/workflows/review.yaml
name: code-review
states:
  initial: analyze
  analyze:
    type: agent
    provider: claude
    prompt: "Review this file for bugs: {{.inputs.file}}"
    on_success: done
  done:
    type: terminal
    status: success
```

```bash
awf run code-review --input file=main.go
```

---

## Repositories

### 🚀 Core

| Repository | Language | Description |
|------------|----------|-------------|
| [cli](https://github.com/awf-project/cli) | Go | Main CLI — YAML workflow execution engine, state machines, agent orchestration, TUI, REST API, MCP proxy, plugin system, workflow packs |
| [awf-project.github.io](https://github.com/awf-project/awf-project.github.io) | HTML | Source for the [awf-project.ai](https://awf-project.ai) website |

### 🔌 Plugins & Workflow Packs

| Repository | Language | Description |
|------------|----------|-------------|
| [awf-marketplace](https://github.com/awf-project/awf-marketplace) | Shell | Plugin marketplace for the AWF CLI, compatible with Claude Code and Codex |
| [awf-plugin-time](https://github.com/awf-project/awf-plugin-time) | Go | AWF plugin — injects system date/time into workflow steps |
| [awf-workflow-hello](https://github.com/awf-project/awf-workflow-hello) | Makefile | Example AWF workflow pack to get started |
| [awf-workflow-speckit](https://github.com/awf-project/awf-workflow-speckit) | Shell | Speckit integration for AWF |

### 🧰 Companion Tools

| Repository | Language | Description |
|------------|----------|-------------|
| [ztick](https://github.com/awf-project/ztick) | Zig | Push-driven, time-based job scheduler — schedule AWF workflows via TCP/HTTP |
| [zpm](https://github.com/awf-project/zpm) | Zig | High-performance MCP server bridging LLMs with a Prolog inference engine for deterministic reasoning |
| [tower](https://github.com/awf-project/tower) | Rust | *Experimental* — VFS indexing engine driven by AI via the MCP protocol |

### 🛠️ Development Environment

| Repository | Language | Description |
|------------|----------|-------------|
| [devcontainer-features](https://github.com/awf-project/devcontainer-features) | Shell | Dev Container features for AWF-based projects |
| [devcontAIner](https://github.com/awf-project/devcontAIner) | Shell | AI-augmented Dev Container base image |
| [setup-awf](https://github.com/awf-project/setup-awf) | Shell | GitHub Actions step to install and configure AWF |

---

## Quick Install

```bash
# Install the AWF CLI
curl -fsSL https://raw.githubusercontent.com/awf-project/cli/main/scripts/install.sh | sh

# Initialise AWF in your project
awf init

# Run your first workflow
awf run example
```

---

## Community & Support

- 💬 **Reddit:** [r/awf_project](https://www.reddit.com/r/awf_project/) — questions, showcases, discussion
- 🐛 **Issues:** open an issue in the relevant repository
- ❤️ **Sponsor:** [github.com/sponsors/pocky](https://github.com/sponsors/pocky)

---

## License

All AWF repositories are released under the [EUPL-1.2](https://joinup.ec.europa.eu/collection/eupl/eupl-text-eupl-12) (European Union Public Licence).  
Individuals and companies are free to use AWF under its open-source terms. A commercial licence is available — see the [cli README](https://github.com/awf-project/cli#license) for details.

---

*Maintained by [Alexandre Balmes](https://github.com/pocky) with ❤️*
