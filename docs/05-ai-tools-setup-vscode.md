# Set up your AI tools in Visual Studio Code

[Back to the pre-work overview](../README.md)

In this guide, you will connect Copilot in VS Code to the ArcGIS agentic developer toolkit and install the three skill collections we use in the workshop. Everything installs **globally**, so you set it up once and it works in every folder you open.

> [!NOTE]
> New to the toolkit or skills? Read [Guide 04: The ArcGIS agentic developer toolkit and agent skills](04-arcgis-agentic-developer-toolkit.md) first. It explains what each piece does.

## Quick links

- [Before you begin](#before-you-begin)
- [Step 1: Open the training repository and turn on agent plugins](#step-1-open-the-training-repository-and-turn-on-agent-plugins)
- [Step 2: Install the ArcGIS agentic developer toolkit](#step-2-install-the-arcgis-agentic-developer-toolkit)
- [Step 3: Install Matt Pocock's skills](#step-3-install-matt-pococks-skills)
- [Step 4: Install Val's skills](#step-4-install-vals-skills)
- [Step 5: Turn on automatic updates](#step-5-turn-on-automatic-updates)
- [Step 6: Verify your setup](#step-6-verify-your-setup)
- [Keeping your skills up to date](#keeping-your-skills-up-to-date)
- [Troubleshooting](#troubleshooting)

## Before you begin

Make sure you have completed:

- [Guide 01](01-github-copilot-vscode-and-git.md): GitHub account, Copilot access, VS Code, and Git
- [Guide 02](02-coding-interface-and-repository.md): VS Code extensions, Copilot sign-in, and your cloned training repository
- [Guide 03](03-development-tools.md): Node.js. The skills installer needs **Node.js 22.20.0 or later**, and the workshop version (24.19.0) meets that requirement.

> [!IMPORTANT]
> Skills and MCP servers run with your permissions. Only install them from sources you trust, and read each approval prompt before you accept it. The three sources in this guide are the ones we use in the workshop.

[Back to Quick links](#quick-links)

## Step 1: Open the training repository and turn on agent plugins

1. In VS Code, select **File > Open Folder** and open the training repository you cloned in Guide 02.
2. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS) to open the Command Palette.
3. Type `Chat: Install Plugin From Source`.
   - If the command is listed, press `Esc` and continue to Step 2.
   - If the command is **not** listed, open **File > Preferences > Settings** (on macOS, **Code > Settings > Settings**), search for `chat.plugins.enabled`, and select the checkbox. Then try the Command Palette again.

> [!NOTE]
> **What is a plugin?** A plugin is an installable package that bundles skills, MCP servers, and other Copilot customizations. Plugins install for your user profile, not for one project, and they can update themselves.

[Back to Quick links](#quick-links)

## Step 2: Install the ArcGIS agentic developer toolkit

Esri publishes the toolkit as a plugin called `arcgis-sdks-and-apis-plugin`. It installs the **Esri developer agent skills** and the **Esri MCP server for developer documentation** in one step.

### Option A: Install the Esri plugin (recommended)

1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS) and run **Chat: Install Plugin From Source**.
2. Paste the following URL and press `Enter`:

   ```text
   https://github.com/Esri/esri-developer-agent-skills
   ```

3. If VS Code asks where to install the plugin, choose **User** so it works in every folder. If it asks which plugin to install, choose **arcgis-sdks-and-apis-plugin**.
4. If VS Code asks whether you trust the plugin or its MCP server, review the publisher (Esri) and the server URL (`https://developers-mcp.arcgis.com/mcp`), then select **Trust** or **Allow**.
5. Start the MCP server:
   1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS) and run **Chat: Open Customizations**.
   2. Select **MCP Servers**.
   3. Find `esri-mcp-server-for-developer-documentation`. If it is not running, select it and choose **Start**.

<!--
SCREENSHOT TODO: Esri plugin installed in VS Code
File: docs/assets/vscode-esri-plugin-installed.png
Capture: Show the Agent Customizations editor with the arcgis-sdks-and-apis-plugin listed under Plugins, and esri-mcp-server-for-developer-documentation running under MCP Servers.
Alt text: The VS Code Agent Customizations editor showing the Esri plugin installed and the Esri MCP server running.
-->

### Option B: Connect the MCP server and install the skills manually

Use this option only if you cannot use plugins. It follows Esri's [Install and set up](https://developers.arcgis.com/ai/arcgis-agentic-developer-toolkit/get-started/install-and-set-up/) instructions. **Do not complete both options**, or Copilot will see every Esri skill twice.

#### Connect the MCP server

1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS) and run **MCP: Add Server**.
2. Choose **HTTP** and enter this URL:

   ```text
   https://developers-mcp.arcgis.com/mcp
   ```

3. For the server name, enter:

   ```text
   esri-mcp-server-for-developer-documentation
   ```

4. When asked where to save it, select **Global**, then **Copilot Global**. This shares the server with every workspace and with the GitHub Copilot app on the same computer.
5. Review any trust prompt, then start the server from **Chat: Open Customizations > MCP Servers**.

If VS Code asks for JSON instead, use this configuration:

```json
{
  "servers": {
    "esri-mcp-server-for-developer-documentation": {
      "url": "https://developers-mcp.arcgis.com/mcp",
      "type": "http"
    }
  }
}
```

#### Install the Esri skills

1. Open a terminal in VS Code: **Terminal > New Terminal** (or `` Ctrl+` ``).
2. Run this command:

   ```shell
   npx skills@latest add Esri/esri-developer-agent-skills -g -a github-copilot
   ```

   > **Windows note:** If the command above returns an error, try:
   >
   > `npx.cmd skills@latest add Esri/esri-developer-agent-skills -g -a github-copilot`

3. If prompted with `Ok to proceed? (y)`, type `y` and hit `Enter`.
4. When the skills load, press the spacebar to select all skills, then press `Enter`.
5. If asked to choose an installation method, choose **Symlink**, then press `Enter`.
6. Press `Enter` to proceed with installation.

[Back to Quick links](#quick-links)

## Step 3: Install Matt Pocock's skills

Matt Pocock's skills also install as a plugin, so they are global and update themselves.

1. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` on macOS) and run **Chat: Install Plugin From Source**.
2. Paste the following URL and press `Enter`:

   ```text
   https://github.com/mattpocock/skills
   ```

3. If VS Code asks where to install the plugin, choose **User**. If it asks which plugin to install, choose **mattpocock-skills**.

> [!IMPORTANT]
> **Did you install Matt's skills in an earlier version of this workshop?** The previous workshop installed them into each project with `npx skills@latest add mattpocock/skills`. If you still have those project copies, Copilot sees every skill twice. In that project, delete the `.agents/skills` folder and the `skills-lock.json` file, or run the install command again and choose to remove them. Pick **one** install method per computer: the plugin.

[Back to Quick links](#quick-links)

## Step 4: Install Val's skills

Val's skills are not a plugin, so you install them with the `npx skills` command. Adding `-g` installs them globally, and `-a github-copilot` makes them available to Copilot in VS Code and the GitHub Copilot app.

1. Open a terminal in VS Code: **Terminal > New Terminal** (or `` Ctrl+` ``).
2. Run this command:

   ```shell
   npx skills@latest add valdesrosier/skills -g -a github-copilot
   ```

   > **Windows note:** If the command above returns an error, try:
   >
   > `npx.cmd skills@latest add valdesrosier/skills -g -a github-copilot`

3. If prompted with `Ok to proceed? (y)`, type `y` and hit `Enter`.
4. When the skills load, press the spacebar to select all skills. All the empty dots in the terminal turn green when they are selected. Press `Enter` to continue.
5. If asked to choose an installation method, choose **Symlink**, then press `Enter`.
6. Press `Enter` to proceed with installation.
7. If successful, you should see a message like this:

   `Done! Review skills before use; they run with full agent permissions.`

> [!NOTE]
> The repository used to be named `valdesrosier/arcgis-skills`. If you installed it under the old name in an earlier workshop, delete that project's `.agents/skills` folder and `skills-lock.json` so you do not get duplicate skills.

[Back to Quick links](#quick-links)

## Step 5: Turn on automatic updates

VS Code checks the plugins you installed from source for updates automatically when **Extensions: Auto Update** is turned on, which is the default. Complete this step once so that Copilot CLI and the GitHub Copilot app also keep both plugin marketplaces up to date.

1. In the VS Code terminal, open your personal Copilot settings file:

   ```powershell
   code $HOME\.copilot\settings.json

   # On macOS, use:
   # code ~/.copilot/settings.json
   ```

   If the file does not exist yet, VS Code opens a new, empty file with that name.

2. If the file is empty, paste the following and save it. If the file already has settings, add only the `extraKnownMarketplaces` section inside the outer braces, separated from the other settings with a comma.

   ```json
   {
     "extraKnownMarketplaces": {
       "esri-developer-agent-skills": {
         "source": { "source": "github", "repo": "Esri/esri-developer-agent-skills" },
         "autoUpdate": true
       },
       "mattpocock": {
         "source": { "source": "github", "repo": "mattpocock/skills" },
         "autoUpdate": true
       }
     }
   }
   ```

> [!NOTE]
> Val's skills do not update automatically. See [Keeping your skills up to date](#keeping-your-skills-up-to-date) for the one command to run when you want the latest version.

[Back to Quick links](#quick-links)

## Step 6: Verify your setup

1. Close and reopen VS Code so it loads the new plugins and skills.
2. Open **Copilot Chat** and select **New Chat** (`+`).
3. Make sure you are in **Agent** mode and select either **GPT-5.6 Sol** or **Claude Opus 5** as the model.
4. Copy this prompt from Esri's setup guide into Chat and send it. Approve any requests to use tools.

   ```text
   Return the URL of the Esri MCP server for developer documentation that I am connected to. Indicate if it is not connected or turned on yet. Also return the tools accessible from the MCP server and my installed Esri developer agent skills.
   ```

   Your toolkit is ready when Copilot reports:
   - The MCP server is connected at `https://developers-mcp.arcgis.com/mcp`.
   - The MCP tools `search_esri_developer_docs`, `fetch_esri_developer_doc`, and `fetch_esri_developer_focus_areas` are available.
   - The Esri skills `gather-arcgis-application-requirements` and `follow-arcgis-authentication-patterns` are installed.

5. Send this follow-up prompt in the same chat:

   ```text
   List every agent skill I have installed, grouped by where it came from: Esri developer agent skills, Matt Pocock's skills, and valdesrosier/skills. Flag any skill that appears more than once.
   ```

   You should see all three groups, including `grill-with-docs` and `setup-matt-pocock-skills` from Matt Pocock, and `arcgis-html-css` and `exb-widget` from Val. No skill should be flagged as a duplicate.

6. Type a forward slash (`/`) in the Chat input box. You should see skills such as `/grill-with-docs` and `/setup-matt-pocock-skills` in the list.

<!--
SCREENSHOT TODO: Verification prompt result in VS Code
File: docs/assets/vscode-toolkit-verify.png
Capture: Show Copilot Chat after the Esri verification prompt, listing the connected MCP server URL, the three MCP tools, and the two core Esri skills.
Alt text: Copilot Chat in VS Code confirming the Esri MCP server is connected and listing its tools and the Esri developer agent skills.
-->

> [!TIP]
> Want to try the toolkit before the workshop? Ask Copilot: `Give me example prompts to test each available agent skill and MCP tool.`

[Back to Quick links](#quick-links)

## Keeping your skills up to date

| Collection                   | How it updates                                                                                                    | To update it yourself                                                         |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Esri plugin (Option A)       | Automatically.                                                                                                    | Run **Chat: Update Plugins** from the Command Palette.                        |
| Esri skills (Option B)       | Manually.                                                                                                         | Run `npx skills@latest update -g` in a terminal.                              |
| Matt Pocock's skills         | Automatically.                                                                                                    | Run **Chat: Update Plugins** from the Command Palette.                        |
| Val's skills                 | Manually. Updates are pull-based, so nothing changes until you ask for it.                                       | Run `npx skills@latest update -g` in a terminal.                              |

> **Windows note:** If `npx` returns an error, use `npx.cmd` instead.

[Back to Quick links](#quick-links)

## Troubleshooting

| What you see                                              | What to try                                                                                                                                                                                                                  |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The Esri MCP server is not listed.                        | Confirm the plugin is installed **and** enabled in **Chat: Open Customizations > Plugins**. Adding a source alone does not install it. Then restart VS Code.                                                                |
| The MCP server is listed but disconnected.                | Start it from **Chat: Open Customizations > MCP Servers**. Check that your network or VPN allows HTTPS access to `https://developers-mcp.arcgis.com/mcp`.                                                                  |
| The server is connected but Copilot does not use its tools. | Make sure you are in **Agent** mode. Ask Copilot to test `search_esri_developer_docs` with a simple query, such as `ArcGIS API key authentication`.                                                                       |
| Skills are missing.                                       | Start a **New Chat** after installing. If they are still missing, restart VS Code.                                                                                                                                           |
| Every skill appears twice.                                | You have both a plugin and an `npx skills` install of the same collection, or a project copy left from an earlier workshop. Keep one and remove the other.                                                                   |
| `npx` returns an error on Windows.                        | Use `npx.cmd` instead of `npx`.                                                                                                                                                                                              |

Still stuck? Ask Copilot for help with this prompt from Esri, and include any error message you see:

```text
Help troubleshoot my ArcGIS agentic developer toolkit setup. Check the MCP configuration, connection errors, tool permissions, and installed skills where you have access. Otherwise, guide me through the checks. Ask before changing configuration, and rerun verification after the fix.
```

[Back to Quick links](#quick-links)

Next: [Exercise 0A — VS Code and GitHub Copilot Chat](../exercise-00-development-environment/exercise-00a-vscode-setup.md)
