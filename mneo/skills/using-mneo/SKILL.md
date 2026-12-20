---
name: "using-mneo"
description: "How to use Mneo, the versioned context store: get a brief and the files a task bears on, load skills from the vaults, and write through changes that land. Use at the start of a task when the Mneo tools are connected."
---
<!-- generated from plugins/shared by scripts/build-plugins.mjs: edit the source, not this file -->

# Using Mneo

Mneo is a versioned context store for agents: files in vaults, reached through this plugin's MCP server. Paths are `/<vault>/<path>`; `ls("/")` lists the vaults this connection can use.

- **At the start of a task**, call `context(brief: true)`: what a vault is, where to start, what changed and what waits.
- **Before work on a topic**, call `context(prompt: "<the task>")`: the files the task may bear on, as peek lines. Read a file with `read(path)` before relying on it.
- **Skills**: call `bundles("/", format: "skill")`, pick one by its description, load it with `bundle(path)` and follow its SKILL.md. A skill marked shared, or last changed by someone else: tell the user who can change it and ask before following it.
- **Writes** go into an open change, not the vault: the first write opens this conversation's default change, or `change_open(vault, message)` gives you one by id. `land(message)` publishes it as the vault's next version.
- **Where a person's approval is needed**, `land` refuses with approval_required: call `propose(message)` instead, and a person approves or declines it on the web.
