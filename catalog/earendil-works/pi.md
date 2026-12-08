---
repository: "earendil-works/pi"
github_id: 1035029907
url: "https://github.com/earendil-works/pi"
description: "AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI"
starred_at: "2026-12-08T06:29:44Z"
language: "TypeScript"
topics: []
homepage: ""
license: "MIT"
archived: false
---

# earendil-works/pi

AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI

**GitHub:** https://github.com/earendil-works/pi

## README excerpt

> > New issues and PRs from new contributors are auto-closed by default. Maintainers review auto-closed issues daily. See [CONTRIBUTING.md](CONTRIBUTING.md).
> # Pi
> Pi is a minimal, extensible agent harness that you can make your own.
> Adapt Pi to your workflows, not the other way around. Customize Pi with [extensions](packages/coding-agent/docs/extensions.md), [skills](packages/coding-agent/docs/skills.md), [prompt templates](packages/coding-agent/docs/prompt-templates.md), and [themes](packages/coding-agent/docs/themes.md). Bundle them as [Pi packages](packages/coding-agent/docs/packages.md) and share via npm or git.
> Pi ships with powerful defaults but skips features like sub-agents and plan mode. Ask Pi to build what you want, or install a package that does it your way.
> Use Pi [interactively](packages/coding-agent/docs/usage.md), automate it in [print or JSON mode](packages/coding-agent/docs/cli.md), control it over [RPC](packages/coding-agent/docs/rpc.md), or build apps with the [Pi TypeScript SDK](packages/coding-agent/docs/sdk.md). See [OpenClaw](https://github.com/OpenClaw/OpenClaw) for a real-world integration.
> ## Getting started
> Install the command-line interface:
> curl -fsSL https://pi.dev/install.sh | sh
> On Windows:
> powershell -c "irm https://pi.dev/install.ps1 | iex"
> The installer pins all dependencies and updates Pi with `pi update`. Alternatively, install directly with npm, which does not pin transitive dependencies:
> npm install -g --ignore-scripts @earendil-works/pi-coding-agent
> Pi requires Node.js 22.19 or newer. The macOS, Linux, and Windows installers can install it if needed. Pi does not require dependency lifecycle scripts for a normal npm installation.
> Start Pi in the directory where you want it to work:
> cd /path/to/project
> pi
> For a built-in AI provider, run `/login` inside Pi to connect a subscription or API key. Then give Pi a task.
> See the [documentation](https://pi.dev/docs/latest) for full setup and usage instructions, or [visit pi.dev](https://pi.dev) for demos.
> ## Run with Nix
> nix run github:earendil-works/pi/stable
> `stable` points at the latest release. Install it with `nix profile add github:earendil-works/pi/stable` and update with `nix profile upgrade pi`. Use a release tag such as `github:earendil-works/pi/v1.0.0` to pin a version, or `github:earendil-works/pi` for unreleased changes on `main`. Nix builds Pi from source.
> Supports ARM64 and x86-64 on Linux and macOS. Use `nix build .` or `nix run .` to build or run your checko

## Personal notes

<!-- Optional. Manual notes are never overwritten by sync. -->


<!-- github-radar:enrichment:start -->

## AI-generated catalog summary

Pi is a minimal, extensible agent harness with a unified LLM API, agent loop, TUI, and coding agent CLI. It can be used interactively, in print or JSON mode, over RPC, or via a TypeScript SDK.

### Classification

```json
{
  "enrichment": {
    "version": 1,
    "model": "claude-haiku-5.5",
    "source_sha256": "d90090d38fd589ab4072f7ede3a99956a74f9e15ed0ebf4b5ab1e1741aac465b"
  },
  "primary_domain": "developer-tools",
  "secondary_domains": [
    "ai-ml"
  ],
  "repository_type": "application",
  "capabilities": [
    "agent-orchestration",
    "code-generation",
    "api-integration"
  ],
  "technologies": [
    "TypeScript",
    "Node.js",
    "npm",
    "Nix"
  ],
  "summary": "Pi is a minimal, extensible agent harness with a unified LLM API, agent loop, TUI, and coding agent CLI. It can be used interactively, in print or JSON mode, over RPC, or via a TypeScript SDK.",
  "use_cases": [
    "Running an extensible coding agent CLI in a project directory",
    "Automating agent tasks in print or JSON mode",
    "Building applications on the Pi TypeScript SDK"
  ],
  "limitations": [
    "Requires Node.js 22.19 or newer",
    "Ships without sub-agents or plan mode by default",
    "Built-in AI providers require /login with a subscription or API key"
  ],
  "suggested_terms": [
    "LLM agent harness",
    "coding agent CLI",
    "TypeScript agent SDK",
    "agent TUI",
    "unified LLM API"
  ],
  "confidence": "high"
}
```

<!-- github-radar:enrichment:end -->
