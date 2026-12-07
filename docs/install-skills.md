# Install the hardware skills

A skill gives your assistant instructions and tools for a job, such as comparing
distributor offers for a part. The `hardware-skills` plugin installs all four
skills in this repository together. GitHub hosts the files. A **marketplace**
is the catalog your assistant reads to find the plugin and its updates.

## ChatGPT

**If your team has already added the plugin**, open **Plugins** in the ChatGPT
sidebar, select your workspace, find **hardware-skills**, and select **Install**
or **+**. Start a chat and try the prompt below.

**One-time setup for the workspace admin**

1. In **Admin → Plugins**, choose **Add → Import marketplace**.
2. Paste `https://github.com/hornej/hw-skills` into **Source**. Leave **Path**
   empty and use `main` for the branch.
3. Select **Import marketplace**, authorize GitHub access, and check the import
   results for **hardware-skills**. Set it to **Available** for your team, or
   **Installed** to give eligible members the plugin by default.

ChatGPT checks new GitHub marketplaces daily. An admin can choose **Sync now**
to pick up a change sooner. Coworkers install once. This route requires a
workspace with marketplace import and an admin for the initial setup.
[OpenAI workspace import and sync](https://learn.chatgpt.com/docs/enterprise/plugin-management)

If your account has **Plugins → Skills → Add → Upload from your computer**, you
can also upload an individual skill. On GitHub, choose **Code → Download ZIP**,
extract it, then compress just the skill folder you want, such as
`part-sourcing`, into a new ZIP. Upload that ZIP, keeping `SKILL.md` and its
supporting files together. An upload is a snapshot
and needs a fresh upload when the skill changes. If your account has neither
installation option, see the local Codex setup below.
[Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## Claude

1. In Claude on the web or desktop, open **Customize → Plugins**.
2. Select **Add → Add marketplace → Add from a repository**. Enter
   `https://github.com/hornej/hw-skills` and select **Sync**.
3. Open **hardware-skills** in the marketplace and choose **Add** or **Install**.
   Start a chat and try the prompt below.

This connects your personal marketplace to GitHub on supported paid Claude
plans. Your organization can restrict which marketplaces you can add. Anthropic
documents a separate auto-update setting for Claude Code below.
[Using plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude)

## Claude Code

In a Claude Code session, enter these commands one at a time.

```text
/plugin marketplace add hornej/hw-skills
/plugin install hardware-skills@hw-skills
```

For automatic updates, enter `/plugin`, go to **Marketplaces**, select
**hw-skills**, and turn **Auto-update** on. Third-party marketplaces start with
this setting off. Claude Code checks after startup. Updated skills load on
your next launch, or enter `/reload-plugins` to use them in the current session.
[Claude Code plugin updates](https://code.claude.com/docs/en/plugins/install#keep-plugins-updated)

## Codex

With the Codex CLI installed, run these commands in your terminal.

```sh
codex plugin marketplace add hornej/hw-skills --ref main
codex plugin add hardware-skills@hw-skills
```

Start a new Codex chat to use the skills. To refresh the GitHub marketplace on
demand, run `codex plugin marketplace upgrade hw-skills`.
[Codex marketplace commands](https://developers.openai.com/plugins/build/plugins#add-a-marketplace-from-the-cli)

## Try it

> Use the part-sourcing skill to show me the CSV headers for a parts list and
> one example row.

The required headers are `manufacturer,mpn`. This first check works without
supplier credentials. For live Octopart pricing and stock, configure a Nexar
Supply app for the environment that runs the lookup. The local Python helper
and the connection needed for a web chat are described in the
[Octopart API quickstart](../part-sourcing/references/nexar-quickstart.md).

## Publishing updates

Edit the skill in its existing folder and merge or push the change to `main`.
The marketplace uses those same folders. The plugin intentionally omits a fixed
version so Claude Code can use the Git revision to detect updates.
Share this guide once with coworkers
and choose a GitHub-connected install above for ongoing updates. The ChatGPT
workspace sync and Claude Code auto-update routes handle delivery without a
manual Git pull. A listing in OpenAI's public plugin directory is a separate
submission and review process.
[OpenAI public plugin submission](https://developers.openai.com/plugins/deploy/submission)
