---
repository: "boldsoftware/shoulder"
github_id: 1402480648
url: "https://github.com/boldsoftware/shoulder"
description: ""
starred_at: "2026-12-17T13:42:00Z"
language: "Go"
topics: []
homepage: ""
license: null
archived: false
---

# boldsoftware/shoulder

No description provided.

**GitHub:** https://github.com/boldsoftware/shoulder

## README excerpt

> # shoulder
> go run github.com/boldsoftware/shoulder@latest
> \
> Shoulder lets an agent look "over your shoulder" at the same terminal session
> you're staring at.
> Say you're doing some ops: `for x in $(cat hosts.txt); do ssh $x some stuff; done`.
> The stuff logs a lot, and, well, you've started at it for a minute or two, and now
> it's getting boring. You want an agent to keep an eye on it! You started the driving,
> but you just want a heads up!
> The idea came from our experience with Athena (see
> https://blog.exe.dev/athena-deploys-exe) which supervises deployments. I wanted
> the same thing for ad-hoc ops work.
> The technical idea is that this is just the session sharing part of tmux
> or dtach (see also https://blog.exe.dev/exe-scroll), but your agent
> can connect to it. We have several connection mechanisms available, since
> your agent might be in a very different place than you. Kudos to tailcat
> for making this easy. (Tailcat makes this similar to https://github.com/tmate-io/tmate (rip)
> or https://upterm.dev/.)
> The implementation is vibe-coded.
> \
> ## Sharing a browser
> shoulder can share browser tabs instead of a terminal: an agent reads the
> page, takes screenshots, clicks, types, and runs JavaScript over the same
> kind of curl API. On the first screen, press `[2]` for Chrome or `[3]` for
> Safari, or start with:
> shoulder browser            # your Chrome: the tab you're on
> shoulder browser -tabs new  # a new tab, just for the agent
> shoulder browser -tabs all  # every tab of the profile, and new ones
> shoulder browser -profile Work  # a Chrome profile other than the one you used last
> shoulder browser -standalone  # a standalone Chrome: no setup
> shoulder browser safari     # Safari (macOS)
> The agent gets the tab you're on, plus the tabs and popups it opens
> itself; it can close only the tabs it opened. Paste the first screen's
> text to the agent and it finds out the rest (`GET /` is the guide).
> While sharing, your terminal shows the shared tabs and what the agent does;
> `[q]` stops sharing.
> **Chrome** (version 144 or later) is shared over the DevTools protocol.
> Once, open `chrome://inspect/#remote-debugging` and turn on "Allow remote
> debugging for this browser instance"; Chrome remembers it. Then each time
> sharing starts, Chrome asks "Allow remote debugging?": click Allow. While
> it's shared, Chrome shows a "controlled by automated test software" bar.
> The first screen tells you if Chrome isn't running or remote debugging is
> off. shoulder never closes your tabs or your Chrome: when

## Personal notes

<!-- Optional. Manual notes are never overwritten by sync. -->


<!-- github-radar:enrichment:start -->

## AI-generated catalog summary

Shoulder is a Go command-line tool that shares a terminal session or browser tabs so an agent can observe them and interact over a curl-accessible API. The README describes the browser sharing modes for Chrome and Safari, and states that the implementation is vibe-coded. The README excerpt is truncated and the repository has no description.

### Classification

```json
{
  "enrichment": {
    "version": 1,
    "model": "claude-haiku-5.5",
    "source_sha256": "b75f5a8079ba50e481a79268c2e448c394be0d47351418a7b8ad8a31e6ad06a7"
  },
  "primary_domain": "developer-tools",
  "secondary_domains": [
    "productivity"
  ],
  "repository_type": "application",
  "capabilities": [
    "collaboration",
    "automation",
    "api-integration",
    "monitoring"
  ],
  "technologies": [
    "Go",
    "Chrome DevTools Protocol",
    "Safari",
    "tailcat",
    "HTTP API"
  ],
  "summary": "Shoulder is a Go command-line tool that shares a terminal session or browser tabs so an agent can observe them and interact over a curl-accessible API. The README describes the browser sharing modes for Chrome and Safari, and states that the implementation is vibe-coded. The README excerpt is truncated and the repository has no description.",
  "use_cases": [
    "Letting an agent watch a long-running terminal ops session and alert the user",
    "Allowing an agent to read, screenshot, and interact with a shared browser tab"
  ],
  "limitations": [
    "Chrome sharing requires version 144 or later and remote debugging enabled",
    "Safari sharing is limited to macOS",
    "README states the implementation is vibe-coded; the excerpt is truncated"
  ],
  "suggested_terms": [
    "terminal session sharing",
    "agent browser automation",
    "tmux alternative",
    "Chrome DevTools Protocol",
    "remote debugging"
  ],
  "confidence": "medium"
}
```

<!-- github-radar:enrichment:end -->
