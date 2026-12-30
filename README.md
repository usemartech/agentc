# agentc

A skill that helps an AI client use a crmagentic workspace through its MCP server: what to ask the AI to do, what to do by hand in the app, and where each setting is.

The skill is in the `agentc/` folder: `SKILL.md` and its `references/`. It covers sixteen jobs: build a form, build a landing page (with funnels, blog posts and chatbots), draft an email (with campaign drafts, sources and the content calendar), make a custom block for emails, find and move contacts and deals (with tags, tasks, products and personas), build a list (with lead scoring, website tracking and dynamic content), build a workflow (with saved views, custom fields, tags and snippets), set up a pipeline, set up webhooks and background jobs (outgoing webhooks and job schedules), receive events from another system (incoming webhooks: one header with a secret, or how a sender signs, a test event that proves the settings, rules that turn its events into contacts, and the Webhook received workflow trigger), brief the other system's developer (the brief the CRM makes for whoever builds the sender), research a contact or company, do design work handed to the AI client, check how things are going (the numbers the tools read, and the screen for every report), read Xero invoices and payments (no tool reads Xero, so the read goes back to the person at Settings → Xero), and undo a mistake. It names every tool the MCP server has. It also has a map of every screen and setting, the rules the AI client follows, and, for each job, what to do when a tool refuses.

This repository is generated from the crmagentic user guide and a reviewed set of opinion files. Do not edit it by hand; changes are overwritten on the next release. Report problems as issues.

## If you have the `crmagentic` skill

Until 30 Dec 2026 this skill was named `crmagentic` and lived at https://github.com/usemartech/skill. It is the same skill under a new name and a new address. The old copy stays where it was, with a note that says it moved, and it gets no more updates.

Install `agentc` as below, then remove the old one, because both answer the same requests:

- Claude Code: delete the folder `~/.claude/skills/crmagentic/`, or `.claude/skills/crmagentic/` in a project.
- Claude.ai and Claude Desktop: in **Settings → Capabilities**, remove `crmagentic` under **Skills**.
- Another client: delete the `crmagentic/` folder from the place where it keeps its skills.

## The MCP server and the manual

The skill does not hold either. The MCP server is part of each workspace: **Settings → MCP server** in the app gives its address and the key. The manual for people who work in the app is at https://crmagentic-manual.web.app.

## Before you install

Connect your AI client to your workspace first. In the app, go to **Settings → MCP server** and follow **Connect your AI client**. Only an admin can issue a key. A **read only** key can look things up; a **read + write** key can also make drafts and changes.

## Install

### Claude Code

For yourself, in every project:

```sh
git clone --depth 1 https://github.com/usemartech/agentc.git /tmp/usemartech-agentc
mkdir -p ~/.claude/skills
cp -R /tmp/usemartech-agentc/agentc ~/.claude/skills/
```

For one project only, copy the folder to `.claude/skills/agentc/` in that project instead. Start a new Claude Code session, then ask, for example: *Build a welcome workflow for new contacts as a draft.*

### Claude.ai and Claude Desktop

Download `agentc.zip` from the latest release on this repository. In Claude, open **Settings → Capabilities** and upload the zip under **Skills**.

### Other AI clients

A client that reads skills as a folder with a `SKILL.md` takes the `agentc/` folder as it is. Put it where that client keeps its skills.

## Versions

The skill names the crmagentic version that it was built for. When it connects, it compares that with the version the workspace reports. If they differ, it tells you to update the skill, and it follows the tools' own descriptions where the two disagree. To update, repeat the install with the latest release.
