# Cherry Blossom skills — agent guide

There is deliberately no `CLAUDE.md`: Claude Code reads this file when there isn't one. The plugin
is the whole repo, so a `CLAUDE.md` would ship in it, and the plugin directory flags both kinds: a
real one is never loaded from a plugin (`claude plugin validate --strict` fails on it) and a symlink
isn't followed, which holds the plugin as one it can't read completely. Nothing in the repo may be
a symlink.

One plugin for every AI agent: Cherry Blossom's MCP server and its skills. It is published from this
repo to Claude Code, Codex and Cursor, and the skills to any agent through `npx skills`.

## Only Markdown, text, JSON, YAML and images

The plugin is the whole repo, and Anthropic's directory accepts from an organization it hasn't
verified only Markdown, plain text, JSON, YAML and PNG, JPEG, GIF, WebP or ICO images, each text
file UTF-8 with no NUL bytes. Version 0.2.0 was refused for a sync script (`scripts/sync.mjs`), the
`package.json` that ran it and an SVG logo. So the repo holds:

- No scripts or programs, nothing that starts with `#!`, and no package manager file
  (`package.json`, lockfiles, `pnpm-workspace.yaml` and the like).
- No SVG: the logo is `assets/logo.png`, 512 px with a transparent background.
- No `CLAUDE.md` and no symlinks (see above).

A check that needs code runs in CI from a published tool, as the skill check does, never from a
file in the repo.

## One description, many manifests

The plugin is described once, at the root, in the vendor-neutral
[Agent Plugins](https://agent-plugins.org) format:

| File | What it is | Read by |
|---|---|---|
| `plugin.json` | The manifest. `extensions["com.openai"]` is OpenAI's listing | Codex, Cursor, any Agent Plugins client |
| `mcp.json` | The MCP server | Codex, Cursor |
| `skills/<name>/SKILL.md` | The skills ([Agent Skills](https://agentskills.io/specification)) | every agent |

The other agents' files repeat parts of those two, by hand:

| File | For | Repeats |
|---|---|---|
| `.claude-plugin/plugin.json` | Claude Code, which doesn't read the root manifest ([reference](https://code.claude.com/docs/en/plugins/manifest-reference)) | the metadata, OpenAI's display name, logo (`icon`) and links, each server's `url` as `type: "http"` |
| `.claude-plugin/marketplace.json` | `claude plugin marketplace add cherryblossomhq/skills` ([reference](https://code.claude.com/docs/en/plugins/marketplace-reference)) | name, short description, owner |
| `.cursor-plugin/plugin.json` | Cursor's own format, which carries the logo ([reference](https://cursor.com/docs/reference/plugins)) | the metadata, the logo, each server's `url` |
| `.cursor-plugin/marketplace.json` | Cursor's Import from Repo and team marketplaces | name, owner |
| `.agents/plugins/marketplace.json` | `codex plugin marketplace add cherryblossomhq/skills` ([reference](https://developers.openai.com/plugins/build/plugins)) | name, display name, category |

Edit the root first, then the files that repeat what you changed, in the same commit. CI fails when
the two `plugin.json` files' metadata (name, version, description, homepage, repository, license,
keywords) or server URLs differ from the root's, when a skill breaks the Agent Skills spec
(`agentskills validate`, the spec's reference validator) and on `claude plugin validate --strict`.
Those checks are one action (`.github/actions/validate`), which the `sync` workflow runs too before
it pushes.

**Adding an agent**: prefer one that reads the root files as they are; write a file of its own only
for what Agent Plugins can't say, and add it to the table above.

The MCP server signs in with OAuth and takes no key. Give each manifest only the server's `url`:
the directory's scan holds a plugin that passes along anything credential-shaped, such as
`headers`.

## Skills: made by the server, copied here

**Don't edit `skills/` by hand.** The plugin has one skill, written by Cherry Blossom's MCP server
(`packages/editor/src/mcp/pluginSkills.ts` in the monorepo): its description plus one line, call
the server's `read_guide` tool with the guide for the task. It is one rather than one a task
because an agent keeps every skill's description in its context all session. The steps
themselves are the server's guides, so an install of any age reads the current one: a plugin keeps the
skills it was installed with, and Claude Code updates a plugin from a marketplace other than
Anthropic's own only once its user turns that on. Until December 2026 the skills here held the
whole guide, and installs fell releases behind.

- **To change what an assistant does**, change the guide in the monorepo. It is live once the
  website deploys, with nothing to release here.
- **To describe the skill differently**, change `PLUGIN_SKILL` in the monorepo. The website serves
  the files at https://www.trycherryblossom.com/api/mcp/skills, and
  the `sync` workflow (`.github/workflows/sync.yml`) copies them once a day, deletes a skill the
  server no longer lists, bumps the patch version, validates and pushes to `main`. Run it by hand
  from the Actions tab to publish at once.
- Skills that send the agent to the guide were measured against skills that held it, in December
  2026: they drew as well (24 runs each, blind Opus examiner), so nothing is lost by keeping the
  steps on the server.
- The drawing standard in the `design-a-board` guide was measured, not guessed
  (`packages/editor/bench/schematic` in the monorepo): change it with a run of that benchmark.
- `name` matches the directory: lowercase words and single hyphens, 64 characters at most.
  `description` says what it does and when to use it, in at most 1024 characters. The monorepo's
  tests hold the generated files to both.

## Releasing

The `sync` workflow releases what the server changed. Anything else (the manifests, the README, a
logo) is released by hand: bump `version` in `plugin.json`, `.claude-plugin/plugin.json` and
`.cursor-plugin/plugin.json`. Claude Code keeps installed copies on the version they have until it
changes.

Listings in the vendors' directories are submitted by hand:

- Anthropic: https://claude.ai/directory/manage (`claude plugin validate --profile directory .` first)
- OpenAI: https://developers.openai.com/plugins/deploy/submission
- Cursor: https://cursor.com/marketplace/publish

## Commits

Title only by default. No AI co-author trailers.
