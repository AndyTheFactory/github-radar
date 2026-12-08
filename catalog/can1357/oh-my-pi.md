---
repository: "can1357/oh-my-pi"
github_id: 1125856365
url: "https://github.com/can1357/oh-my-pi"
description: "⌥ Coding agent with the IDE wired in. Built by Stencil Labs."
starred_at: "2026-12-08T06:29:46Z"
language: "TypeScript"
topics: ["ai-agent", "ai-coding-agent", "anthropic", "bun", "claude", "cli", "coding-assistant", "llm", "mcp", "multi-provider", "openai", "rust", "terminal", "tui", "typescript"]
homepage: "https://omp.sh"
license: "MIT"
archived: false
---

# can1357/oh-my-pi

⌥ Coding agent with the IDE wired in. Built by Stencil Labs.

**GitHub:** https://github.com/can1357/oh-my-pi

## README excerpt

> A coding agent with the IDE wired in.
> omp.sh
>
>
> Language: English | 简体中文
>
>
>
>
> Built by Stencil Labs · Fork of Pi by @mariozechner
>
> The most capable agent surface that ships. Continuously tuned by real-world use — complete out of the box, open all the way down.
> **60+** providers · **31** built-in tools · **14** lsp ops · **28** dap ops · **~80k** lines of Rust core.
> > [!NOTE]
> > Pull requests are **temporarily open to everyone** as a trial. We previously
> > required a vouch before accepting PRs; that requirement is lifted for now
> > while we evaluate how open contributions go. Depending on the results, the
> > vouch system may return.
> ## Install
> **macOS · Linux**
> curl -fsSL https://omp.sh/install | sh
> The install scripts fetch the prebuilt binary from `build.stencil.so` and check its SHA-256 before installing it; pass `--source` (PowerShell: `-Source`) to install the package with bun instead. Pin a release with `curl -fsSL https://omp.sh/install | sh -s -- --binary --ref v` (PowerShell: `-Binary -Ref v`).
> > **Alpine / musl:** the prebuilt musl binary links `libstdc++`/`libgcc` dynamically, which stock Alpine does not ship. Install them first: `apk add libstdc++ libgcc`.
> **Homebrew**
> brew install can1357/tap/omp
> **Bun (recommended)**
> bun install -g @oh-my-pi/pi-coding-agent
> **Nix**
> # Run without installing
> nix run github:can1357/oh-my-pi
> # Or install into the active profile (Nix < 2.30: `nix profile install`)
> nix profile add github:can1357/oh-my-pi
> Flake consumers can use `packages..omp`, `overlays.default`, `nixosModules.default`, or `homeManagerModules.default`. A Home Manager configuration can install OMP and own its settings declaratively:
> {
> inputs.omp.url = "github:can1357/oh-my-pi";
> # In your Home Manager module:
> imports = [ inputs.omp.homeManagerModules.default ];
> programs.omp = {
> enable = true;
> settings.startup.quiet = true;
> };
> }
> **Windows (PowerShell)**
> irm https://omp.sh/install.ps1 | iex
> **Pinned versions (mise)**
> mise use -g github:can1357/oh-my-pi
> macOS · Linux · Windows · bun ≥ 1.4.4
> ### Uninstall
> curl -fsSL https://omp.sh/install | sh -s -- --uninstall
> & ([scriptblock]::Create((irm https://omp.sh/install.ps1))) -Uninstall
> The uninstaller removes what the install scripts installed: the standalone binary (`~/.local/bin/omp`, or `$PI_INSTALL_DIR/omp`; on Windows `%LOCALAPPDATA%\omp\omp.exe` and the user `PATH` entry the installer added) or the bun global package. It also removes an npm global install of `@oh-my-pi/pi-coding-agent`. For a Homebrew ins

## Personal notes

<!-- Optional. Manual notes are never overwritten by sync. -->


<!-- github-radar:enrichment:start -->

## AI-generated catalog summary

A terminal-based coding agent (CLI/TUI) with built-in tools, LSP and DAP operations, and support for many LLM providers. It is distributed via curl installer, Homebrew, Bun, Nix, and Windows PowerShell.

### Classification

```json
{
  "enrichment": {
    "version": 1,
    "model": "claude-haiku-5.5",
    "source_sha256": "3675f9eac932ec1eea6e01497fd7ce24a926863b766e262d5e026c419395140a"
  },
  "primary_domain": "developer-tools",
  "secondary_domains": [
    "ai-ml"
  ],
  "repository_type": "application",
  "capabilities": [
    "code-generation",
    "agent-orchestration",
    "api-integration"
  ],
  "technologies": [
    "TypeScript",
    "Rust",
    "Bun",
    "MCP",
    "LSP",
    "DAP"
  ],
  "summary": "A terminal-based coding agent (CLI/TUI) with built-in tools, LSP and DAP operations, and support for many LLM providers. It is distributed via curl installer, Homebrew, Bun, Nix, and Windows PowerShell.",
  "use_cases": [
    "Running an AI coding assistant from the terminal",
    "Using multiple LLM providers within a coding workflow"
  ],
  "limitations": [
    "README excerpt is truncated and feature claims are self-reported by the project",
    "Prebuilt Alpine/musl binary requires manually installing libstdc++ and libgcc"
  ],
  "suggested_terms": [
    "coding agent",
    "AI coding assistant",
    "terminal agent",
    "MCP client",
    "LSP agent"
  ],
  "confidence": "high"
}
```

<!-- github-radar:enrichment:end -->
