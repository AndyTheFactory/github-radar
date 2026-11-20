---
repository: "ai-openshell/openshell"
github_id: 1166129534
url: "https://github.com/ai-openshell/openshell"
description: "OpenShell is the safe, private runtime for autonomous AI agents."
starred_at: "2026-10-09T14:09:51Z"
language: "Rust"
topics: []
homepage: "https://docs.nvidia.com/openshell/latest/"
license: "Apache-2.0"
archived: false
---

# ai-openshell/openshell

OpenShell is the safe, private runtime for autonomous AI agents.

**GitHub:** https://github.com/ai-openshell/openshell

## README excerpt

> > [!NOTE]
> > OpenShell is now part of the CNCF! Development has moved to [ai-openshell/openshell](https://github.com/ai-openshell/openshell). Use this repository for code, issues, and pull requests.
> > [!IMPORTANT]
> > **New in OpenShell 0.1.x:** a stable release cadence, new isolation primitives, an expanded extension surface, and new APIs. [Read the 0.1.0 upgrade guide](https://docs.nvidia.com/openshell/latest/upgrade/0-1-0).
> OpenShell is the safe, private runtime for fleets of autonomous AI agents. Agents are most useful when they can read files, install packages, call APIs, and use credentials. OpenShell gives them that capability without giving them unrestricted access to your data, secrets, or network. You declare what each agent can touch in a policy, and OpenShell enforces it.
> ## How It Works
> OpenShell governs what agents can do in two ways: it instruments the kernel to enforce policy on every file access, system call, and network connection at runtime, and it uses formal verification to check what a policy change would allow before it is applied.
> - **Kernel-level enforcement.** Each agent runs in an isolated sandbox. Kernel controls confine which files it can access and which system calls it can make, and every network connection passes through a policy check before it leaves the sandbox. Agents never see real credentials; OpenShell adds them only to requests bound for approved endpoints.
> - **Formally verified policy changes.** Before a policy change is approved, OpenShell uses formal verification to flag risky new access it would grant, such as reaching a new host with credentials or calling a new API method, so those changes wait for human review.
> See [Architecture](https://docs.nvidia.com/openshell/latest/about/architecture) for how the gateway, supervisor, and sandbox fit together.
> ## Quickstart
> You need Linux, macOS on Apple Silicon, or Windows with WSL 2 (experimental), plus Docker, Podman, or host virtualization. See the [Support Matrix](https://docs.nvidia.com/openshell/latest/about/support-matrix) for details.
> curl -LsSf https://raw.githubusercontent.com/ai-openshell/openshell/main/install.sh | sh
> openshell sandbox create --name demo
> The installer sets up the CLI and a local gateway. The default sandbox image is minimal Ubuntu with no agent installed. To run a real agent, follow [Run Your First Agent](https://docs.nvidia.com/openshell/latest/about/run-your-first-agent): it runs OpenCode against a free OpenRouter model and shows how to appr

## Personal notes

<!-- Optional. Manual notes are never overwritten by sync. -->


<!-- github-radar:enrichment:start -->

## AI-generated catalog summary

OpenShell is a runtime for autonomous AI agents that runs each agent in an isolated sandbox. It enforces file, system call, and network policies, and injects credentials only for approved endpoints.

### Classification

```json
{
  "enrichment": {
    "version": 1,
    "model": "claude-haiku-5.5",
    "source_sha256": "74307634f1bb8251a434964fc477b8f1203f53258e1c9c3db173a7a453be935a"
  },
  "primary_domain": "security",
  "secondary_domains": [
    "infrastructure",
    "developer-tools"
  ],
  "repository_type": "application",
  "capabilities": [
    "authorization",
    "containerization",
    "virtualization",
    "networking",
    "monitoring"
  ],
  "technologies": [
    "Rust",
    "Docker",
    "Podman",
    "WSL 2",
    "OpenRouter",
    "OpenCode"
  ],
  "summary": "OpenShell is a runtime for autonomous AI agents that runs each agent in an isolated sandbox. It enforces file, system call, and network policies, and injects credentials only for approved endpoints.",
  "use_cases": [
    "Running autonomous AI agents with restricted file, network, and credential access",
    "Reviewing policy changes before they are applied"
  ],
  "limitations": [
    "Windows support is experimental and limited to WSL 2",
    "Default sandbox image is minimal Ubuntu with no agent installed",
    "Requires Linux, macOS on Apple Silicon, or Windows with WSL 2 plus Docker, Podman, or host virtualization"
  ],
  "suggested_terms": [
    "AI agent sandbox",
    "agent policy enforcement",
    "kernel-level sandboxing",
    "agent runtime security",
    "OpenShell"
  ],
  "confidence": "medium"
}
```

<!-- github-radar:enrichment:end -->
