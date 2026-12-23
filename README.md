# Hireko for ChatGPT (remote connector, prod)

This package provides a [plugin manifest](plugin.json), [MCP configuration](mcp.json), and [listing icon](assets/logo.png) for Hireko. ChatGPT connects to Hireko's hosted MCP server, and recruiters sign in through Hireko's own sign-in page. Availability in the public directory depends on marketplace review.

## What you need

- Your company's Hireko name (your **tenant**): the `{tenant}` part of `recruiter-{tenant}.hireko.ai`.
- A Hireko recruiter account in that company.
- A ChatGPT plan that allows custom connectors (developer mode).

## Connector URL

One URL for every company; you choose your company when you sign in:

```
https://g9i0f9d0uk.execute-api.us-west-1.amazonaws.com/hirekomcpoauthservice/stage/prod/tenant/alltenants/restricted/chatgpt/mcp
```

## Set up

1. In ChatGPT, open the connector settings and add a **custom connector**.
2. Name it **Hireko** and paste the connector URL above as it is.
3. Choose **OAuth** as the authentication method. ChatGPT finds Hireko's sign-in by itself; you don't enter a client ID or secret.
4. ChatGPT opens Hireko's sign-in page. Enter your company's Hireko name, sign in with your recruiter account and confirm.
5. You're returned to ChatGPT with the connector ready.

## Test the plugin locally (before submission)

This repo is also a local plugin marketplace: [.agents/plugins/marketplace.json](.agents/plugins/marketplace.json) points at the repo root (`"path": "./"`), so the files you edit here are what gets installed.

**Codex CLI**

```sh
codex plugin marketplace add <path-to-this-repo>
codex plugin add hireko-chatgpt@hireko-local
codex mcp list        # expect: hireko ... enabled  Not logged in
codex mcp login hireko
```

Then start `codex` and try the prompts under [Try Hireko](#try-hireko).

Installs are cached by version (`~/.codex/plugins/cache/hireko-local/hireko-chatgpt/<version>/`). After you change a file, run `codex plugin remove hireko-chatgpt@hireko-local`, then `codex plugin add` again and restart Codex.

When you are done: `codex plugin remove hireko-chatgpt@hireko-local` and `codex plugin marketplace remove hireko-local`.

**ChatGPT desktop app**

Add the marketplace as above (the desktop app uses the same Codex plugin runtime), restart the ChatGPT desktop app, open **Plugins**, and install **Hireko** from the *Hireko (local test)* source.

## Package for submission

Build the ZIP from committed files, with `plugin.json` at the archive root. Leave out `.agents/`, `listing.md`, `NOTICE.md` and `SUBMISSION.md`; they are not part of the plugin. See [SUBMISSION.md](SUBMISSION.md) for the submission steps and checklist.

```sh
git archive --format=zip -o hireko-plugin.zip HEAD plugin.json mcp.json skills assets README.md LICENSE
```

Don't use Windows PowerShell 5.1's `Compress-Archive`: it can write `\` path separators, and the upload rejects those (`archive_member_path_has_backslash`).

## What the connector can do

See [listing.md](listing.md).

## Data handling

- Your password is entered only on Hireko's own sign-in page, never in ChatGPT.
- ChatGPT receives your Hireko sign-in token for your company. It expires on its own within about an hour, and ChatGPT renews it through Hireko's sign-in service. To stop access, disconnect the connector in ChatGPT.
- Only recruiters in your company can connect.
- Privacy policy: https://hireko.ai/privacy

## License

MIT. See [LICENSE](LICENSE).

## Try Hireko

In a host that supports this MCP connection, try either request after setup:

- `What can Hireko do?`
- `Draft a screening link for a Data Engineer in Hireko.`

Review the draft and explicitly approve it before the host creates the job and link. A server URL connects the tools. Skill availability depends on what your host and installation support.
