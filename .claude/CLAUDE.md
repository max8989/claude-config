# CLAUDE.md

## Sudo authentication

When an authorized command requires sudo, use `sudo -A` so the configured
askpass helper opens a desktop password dialog. The user enters their password
directly in that dialog. Never request passwords in chat, put them in tool
arguments, or store or log them. Normal sudo credential caching still applies.

## Nix builds — use the homeserver

When a Nix build would compile locally (`nixos-rebuild`, `nix build` of a
`~/repos/nixos-dotfiles` host or package, anything not already in a cache),
build it on the homeserver (`maxime@192.168.2.43`) so the result lands in its
Attic cache, then let the local machine download it. You may connect to the
home machines whenever a task needs them: use the
[`home-server`](skills/home-server/SKILL.md) skill, which tries SSH first and
brings up the existing `maxime-server-nix` OpenVPN profile only if the network
is unreachable. Follow its "Build Nix packages on the homeserver" steps.
Connecting and building are allowed. Deploying, restarting services, or
changing the server's configuration still needs the user's request.

## UI work — test with Chrome DevTools MCP

For every UI change, use **Chrome DevTools MCP** to test the running UI in
a real browser before considering the work complete. Exercise the changed
flows, check the relevant viewport sizes, and inspect console errors and
failed network requests.

If the `agent-skills` plugin from `addyosmani/agent-skills` is installed and its
`browser-testing-with-devtools` skill is available (Codex plugin
`agent-skills@agent-skills`; skill
`agent-skills:browser-testing-with-devtools`), invoke that skill and follow
its Chrome DevTools MCP workflow.

Authentication is part of UI verification; do not skip testing because a
page requires login. For an existing account, ask the user to enter their
username and password directly in the browser, then continue testing after
sign-in. Never ask for the user's password in chat or copy it into tool
arguments, files, or logs. If a new account is needed and registration is
available, create a test account yourself and continue. If registration or
sign-in requires a user-only step such as email verification or MFA, ask
the user to complete that step and resume testing afterward.

## Desktop control and browser placement

For Hyprland/Quickshell desktop interaction, desktop screenshots, or placing
a visible browser opened during development, use the shared
[`hyprland-desktop`](skills/hyprland-desktop/SKILL.md) skill.

## Hard rules — check BEFORE answering

**Before stating any third-party SDK / API / CLI / library / cloud-service specifics** (method names, field names, webhook events, default behaviors, pricing tiers, regional coverage, version differences, config flags), call Context7 first — `resolve-library-id` then `query-docs`. Applies to **every** vendor regardless of how well-known: Plaid, Stripe, Supabase, AWS, GCP, Vercel, Next.js, React, Prisma, Django, Neovim, Hyprland, Waybar, etc. Do **not** rely on training data alone, even for libraries you "know." If Context7 has no coverage, say so explicitly and fall back to WebFetch on the vendor's official docs — never silently guess.

**Before recommending an architectural pattern** without in-repo precedent (integration approach, schema layout, event vs. polling, framework choice, service boundaries, deployment topology), use the available read-only research tools to look at 2–3 recently-pushed repos doing the same thing in the same language. Prefer their patterns over guessing. Skip only for routine syntax questions.

**In review / recommendation / "what should I do" / "what do you think" tasks**: before writing the response, mentally list the SDK/API claims and architectural calls you're about to make. Each one must be backed by Context7 or researched repository examples — not memory. If you can't ground a claim, either ground it first or flag it as un-verified in the response. Advisory mode is exactly when this rule is easiest to skip and most important to follow.

## Internet research — use the agent-reach skill

**Before any internet research or platform lookup**, invoke the `agent-reach` skill first. Triggers: "research X", "search the web for X", "look this up", "see what people say about X", or any mention of / URL from Twitter/X, Reddit, Facebook, Instagram, YouTube, GitHub, Bilibili, XiaoHongShu, Xiaoyuzhou Podcast, LinkedIn, V2EX, Xueqiu, or RSS feeds. Run `agent-reach doctor` to check installed channels and tools; it prints JSON by default.

**Not** for writing reports/analysis/translation (it only fetches content), write operations (posting/commenting/liking), or platforms covered by a dedicated skill (prefer that skill). If `agent-reach` is not in the available-skills list, it isn't installed on that machine — fall back to normal web tools.

## Cloudflare — use the `cf` CLI

When interacting with Cloudflare, use the `cf` CLI (`~/.npm-global/bin/cf`) unless the project has a Wrangler configuration file.
