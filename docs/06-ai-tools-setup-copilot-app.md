# Set up your AI tools in the GitHub Copilot app

[Back to the pre-work overview](../README.md)

In this guide, you will install the **GitHub Copilot app**, connect it to the ArcGIS agentic developer toolkit, and install the three skill collections we use in the workshop. The app is a desktop application for running Copilot agent sessions. It is built on GitHub Copilot CLI, so the plugins, skills, and MCP servers you install here are **global** and also show up in Copilot CLI and in VS Code.

> [!NOTE]
> New to the toolkit or skills? Read [Guide 04: The ArcGIS agentic developer toolkit and agent skills](04-arcgis-agentic-developer-toolkit.md) first. It explains what each piece does.

> [!TIP]
> You do not need VS Code on this path. The Copilot app has panels for reviewing changes, running terminal commands, and previewing pages. If you also set up VS Code, you can keep it open on the same folder to browse files.

## Quick links

- [Before you begin](#before-you-begin)
- [Step 1: Install and sign in to the GitHub Copilot app](#step-1-install-and-sign-in-to-the-github-copilot-app)
- [Step 2: Add the training repository](#step-2-add-the-training-repository)
- [Step 3: Install the ArcGIS agentic developer toolkit](#step-3-install-the-arcgis-agentic-developer-toolkit)
- [Step 4: Install Matt Pocock's skills](#step-4-install-matt-pococks-skills)
- [Step 5: Install Val's skills](#step-5-install-vals-skills)
- [Step 6: Turn on automatic updates](#step-6-turn-on-automatic-updates)
- [Step 7: Start a session and verify your setup](#step-7-start-a-session-and-verify-your-setup)
- [Working in the Copilot app during the exercises](#working-in-the-copilot-app-during-the-exercises)
- [Keeping your skills up to date](#keeping-your-skills-up-to-date)
- [Troubleshooting](#troubleshooting)

## Before you begin

Make sure you have completed:

- [Guide 01](01-github-copilot-vscode-and-git.md): GitHub account, Copilot access, and Git
- [Guide 02](02-coding-interface-and-repository.md): Copilot app sign-in and your cloned training repository
- [Guide 03](03-development-tools.md): Node.js. The skills installer needs **Node.js 22.20.0 or later**, and the workshop version (24.19.0) meets that requirement.

> [!IMPORTANT]
> Skills and MCP servers run with your permissions. Only install them from sources you trust, and read each approval prompt before you accept it. The three sources in this guide are the ones we use in the workshop.

[Back to Quick links](#quick-links)

## Step 1: Install and sign in to the GitHub Copilot app

If you completed [Guide 02, Step 3](02-coding-interface-and-repository.md#step-3-set-up-the-github-copilot-app), the app is already installed and signed in. Open it and continue to Step 2.

If not, follow [Guide 02, Step 3](02-coding-interface-and-repository.md#step-3-set-up-the-github-copilot-app) now.

[Back to Quick links](#quick-links)

## Step 2: Add the training repository

If you completed [Guide 02, Step 5](02-coding-interface-and-repository.md#in-the-github-copilot-app), your training repository is already in the app. Continue to Step 3.

If not, add the clone you created in Guide 02 so that Copilot works in that folder.

1. In the left sidebar, click **+** next to **Sessions**.
2. Choose **Open local folder**.
3. Browse to your training repository folder (for example, `C:\dev\SE-Led-Training-AIAssistedCoding`) and select it.

> [!NOTE]
> You can also choose **Add GitHub repository** or **Clone repository**, but those options can create a second copy of the repository. Using **Open local folder** keeps everything in the clone you already set up.

[Back to Quick links](#quick-links)

## Step 3: Install the ArcGIS agentic developer toolkit

Esri publishes the toolkit as a plugin called `arcgis-sdks-and-apis-plugin`. It installs the **Esri developer agent skills** and the **Esri MCP server for developer documentation** in one step. In the app, you add Esri's repository as a **marketplace** and then install the plugin from it.

### Option A: Install the Esri plugin (recommended)

1. In the left sidebar, select **Customize**.
2. Next to the marketplace dropdown, select the marketplace settings control and add a marketplace.
3. Enter the following GitHub repository and confirm:

   ```text
   Esri/esri-developer-agent-skills
   ```

4. Select the new marketplace from the dropdown, or search for `arcgis`.
5. Select **arcgis-sdks-and-apis-plugin** and click **Install**.
6. Review any trust prompt. The publisher is Esri and the MCP server URL is `https://developers-mcp.arcgis.com/mcp`.
7. Select **Installed** and confirm that **arcgis-sdks-and-apis-plugin** is listed and turned on.

> [!IMPORTANT]
> Adding the marketplace only makes Esri's plugin available to browse. You must also **install** the plugin in step 5.

<!--
SCREENSHOT TODO: Esri plugin in the Copilot app
File: docs/assets/copilot-app-esri-plugin.png
Capture: Show Customize in the GitHub Copilot app with the esri-developer-agent-skills marketplace selected and the arcgis-sdks-and-apis-plugin Install button.
Alt text: The Customize page in the GitHub Copilot app showing the Esri plugin ready to install.
-->

### Option B: Connect the MCP server and install the skills manually

Use this option only if you cannot install plugins. It follows Esri's [Install and set up](https://developers.arcgis.com/ai/arcgis-agentic-developer-toolkit/get-started/install-and-set-up/) instructions. **Do not complete both options**, or Copilot will see every Esri skill twice.

#### Connect the MCP server

1. In the left sidebar, select **Customize**, then **MCP**.
2. Choose to add a custom server and enter:

   | Field | Value                                         |
   | ----- | --------------------------------------------- |
   | Name  | `esri-mcp-server-for-developer-documentation` |
   | Type  | HTTP                                          |
   | URL   | `https://developers-mcp.arcgis.com/mcp`       |

3. Save the server and confirm it appears under **Installed**.

> [!TIP]
> Already connected the server in VS Code with **Global > Copilot Global**? Then you can skip this step. VS Code and the Copilot app share that configuration.

#### Install the Esri skills

1. Open a terminal: **Windows Terminal** or **PowerShell** on Windows, or **Terminal** on macOS. You can also use the terminal panel in the Copilot app or the terminal in VS Code.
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

## Step 4: Install Matt Pocock's skills

Matt Pocock's skills also install as a plugin from a marketplace.

1. In **Customize**, select the marketplace settings control next to the marketplace dropdown and add this GitHub repository:

   ```text
   mattpocock/skills
   ```

2. Select the new marketplace, or search for `mattpocock`.
3. Select **mattpocock-skills** and click **Install**.
4. Select **Installed** and confirm that **mattpocock-skills** is listed and turned on.

> [!IMPORTANT]
> **Did you install Matt's skills in an earlier version of this workshop?** The previous workshop installed them into each project with `npx skills@latest add mattpocock/skills`. If you still have those project copies, Copilot sees every skill twice. In that project, delete the `.agents/skills` folder and the `skills-lock.json` file. Pick **one** install method per computer: the plugin.

[Back to Quick links](#quick-links)

## Step 5: Install Val's skills

Val's skills are not a plugin, so you install them from a terminal with the `npx skills` command. Adding `-g` installs them globally, and `-a github-copilot` puts them in `~/.copilot/skills`, where the Copilot app, Copilot CLI, and VS Code all find them.

1. Open a terminal: **Windows Terminal** or **PowerShell** on Windows, or **Terminal** on macOS. You can also use the terminal panel in the Copilot app or the terminal in VS Code.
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

8. In the Copilot app, select **Customize**, then **Skills**, and confirm that skills such as `arcgis-html-css` and `exb-widget` appear. If they do not appear, restart the app.

> [!NOTE]
> The repository used to be named `valdesrosier/arcgis-skills`. If you installed it under the old name in an earlier workshop, delete that project's `.agents/skills` folder and `skills-lock.json` so you do not get duplicate skills.

[Back to Quick links](#quick-links)

## Step 6: Turn on automatic updates

Complete this step once so that the Copilot app keeps the Esri and Matt Pocock plugins up to date automatically.

1. Open your personal Copilot settings file in a text editor. In a terminal, run one of these commands:

   ```powershell
   # Windows, in Notepad:
   notepad $HOME\.copilot\settings.json

   # Windows, in VS Code:
   code $HOME\.copilot\settings.json
   ```

   ```shell
   # macOS, in TextEdit (creates the file first if it does not exist):
   touch ~/.copilot/settings.json && open -e ~/.copilot/settings.json

   # macOS, in VS Code:
   code ~/.copilot/settings.json
   ```

   If the file does not exist yet, Notepad asks whether to create it. Select **Yes**. VS Code opens a new, empty file with that name.

2. If the file is empty, paste the following and save it. If the file already has settings, for example `extraKnownMarketplaces` entries added by the app in Steps 3 and 4, merge these values into the existing section instead of adding a second one. The important part is `"autoUpdate": true` for each marketplace.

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

3. Restart the GitHub Copilot app.

> [!NOTE]
> Val's skills do not update automatically. See [Keeping your skills up to date](#keeping-your-skills-up-to-date) for the one command to run when you want the latest version.

[Back to Quick links](#quick-links)

## Step 7: Start a session and verify your setup

1. In the left sidebar, click **+** next to **Sessions**.
2. Under **Start session in**, choose your training repository.
3. Set up the session:

   | Setting          | Choose                                                                                       |
   | ---------------- | -------------------------------------------------------------------------------------------- |
   | Environment      | **This computer**                                                                            |
   | Workspace        | **Current checkout**. This keeps Copilot's changes in your training repository folder.       |
   | Mode             | **Interactive**                                                                              |
   | Model            | A frontier Claude or OpenAI model                                                            |
   | Tool permissions | **Ask every time**. You approve each action, which is the best way to learn what Copilot does. |

4. Copy this prompt from Esri's setup guide into the prompt box and send it. Approve any requests to use tools.

   ```text
   Return the URL of the Esri MCP server for developer documentation that I am connected to. Indicate if it is not connected or turned on yet. Also return the tools accessible from the MCP server and my installed Esri developer agent skills.
   ```

   Your toolkit is ready when Copilot reports:
   - The MCP server is connected at `https://developers-mcp.arcgis.com/mcp`.
   - The MCP tools `search_esri_developer_docs`, `fetch_esri_developer_doc`, and `fetch_esri_developer_focus_areas` are available.
   - The Esri skills `gather-arcgis-application-requirements` and `follow-arcgis-authentication-patterns` are installed.

5. Send this follow-up prompt in the same session:

   ```text
   List every agent skill I have installed, grouped by where it came from: Esri developer agent skills, Matt Pocock's skills, and valdesrosier/skills. Flag any skill that appears more than once.
   ```

   You should see all three groups, including `grill-with-docs` and `setup-matt-pocock-skills` from Matt Pocock, and `arcgis-html-css` and `exb-widget` from Val. No skill should be flagged as a duplicate.

6. Type a forward slash (`/`) in the prompt box. You should see skills such as `/grill-with-docs` and `/setup-matt-pocock-skills` in the list.

<!--
SCREENSHOT TODO: Verification prompt result in the Copilot app
File: docs/assets/copilot-app-toolkit-verify.png
Capture: Show a Copilot app session after the Esri verification prompt, listing the connected MCP server URL, the three MCP tools, and the two core Esri skills.
Alt text: A GitHub Copilot app session confirming the Esri MCP server is connected and listing its tools and the Esri developer agent skills.
-->

> [!TIP]
> Want to try the toolkit before the workshop? Ask Copilot: `Give me example prompts to test each available agent skill and MCP tool.`

[Back to Quick links](#quick-links)

## Working in the Copilot app during the exercises

Each exercise step that differs between interfaces has an **In the GitHub Copilot app** section. Use this table as a quick reference for how VS Code actions map to the Copilot app.

| In VS Code, you...                           | In the GitHub Copilot app, do this                                                                                     |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Open a **New Chat**                          | Click **+** next to **Sessions** and start a session in your training repository with **Current checkout**.            |
| Use **Agent** mode                           | Use **Interactive** mode. Use **Plan** mode when you want Copilot to plan before it changes files.                     |
| Pick a model                                 | Use the model dropdown in the session.                                                                                 |
| Run a skill such as `/grill-with-docs`       | Type `/` in the prompt box and choose the skill.                                                                       |
| Attach a file                                | Type `@` in the prompt box and choose the file.                                                                        |
| Review Copilot's changes                     | Open **Changes** to review the diff.                                                                                   |
| Run a terminal command                       | Open the terminal panel in the session, or ask Copilot to run the command.                                             |
| Preview a page with Live Preview             | Ask Copilot to start a local web server, then open the URL in the browser panel or in your web browser.                |

[Back to Quick links](#quick-links)

## Keeping your skills up to date

| Collection             | How it updates                                                              | To update it yourself                                                                 |
| ---------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Esri plugin (Option A) | Automatically, after you complete Step 6.                                   | In **Customize > Installed**, check the plugin for updates, or restart the app.       |
| Esri skills (Option B) | Manually.                                                                   | Run `npx skills@latest update -g` in a terminal.                                      |
| Matt Pocock's skills   | Automatically, after you complete Step 6.                                   | In **Customize > Installed**, check the plugin for updates, or restart the app.       |
| Val's skills           | Manually. Updates are pull-based, so nothing changes until you ask for it. | Run `npx skills@latest update -g` in a terminal.                                      |

> **Windows note:** If `npx` returns an error, use `npx.cmd` instead.

[Back to Quick links](#quick-links)

## Troubleshooting

| What you see                                                | What to try                                                                                                                                                           |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The Esri MCP server is not listed.                          | Confirm the plugin is installed **and** turned on in **Customize > Installed**. Adding the marketplace alone does not install it. Then restart the app.                |
| The MCP server is listed but disconnected.                  | Turn it off and on again in **Customize > Installed**. Check that your network or VPN allows HTTPS access to `https://developers-mcp.arcgis.com/mcp`.                 |
| The server is connected but Copilot does not use its tools. | Ask Copilot to test `search_esri_developer_docs` with a simple query, such as `ArcGIS API key authentication`. If you chose **Ask every time**, approve the tool call. |
| Skills are missing.                                         | Start a new session after installing. If they are still missing, restart the app.                                                                                     |
| Every skill appears twice.                                  | You have both a plugin and an `npx skills` install of the same collection, or a project copy left from an earlier workshop. Keep one and remove the other.            |
| Copilot's changes do not appear in your training folder.    | Make sure the session uses **Current checkout**, not **New worktree**. If you also use VS Code, make sure it has the same folder open.                                |
| `npx` returns an error on Windows.                          | Use `npx.cmd` instead of `npx`.                                                                                                                                       |

Still stuck? Ask Copilot for help with this prompt from Esri, and include any error message you see:

```text
Help troubleshoot my ArcGIS agentic developer toolkit setup. Check the MCP configuration, connection errors, tool permissions, and installed skills where you have access. Otherwise, guide me through the checks. Ask before changing configuration, and rerun verification after the fix.
```

[Back to Quick links](#quick-links)

Next: [Exercise 0B — GitHub Copilot app](../exercise-00-development-environment/exercise-00b-copilot-app-setup.md)
