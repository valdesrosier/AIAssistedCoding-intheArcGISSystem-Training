# Exercise 0B — GitHub Copilot app

[Back to the pre-work overview](../README.md)

> 💡 **Tip:** Press `Ctrl+Shift+V` to view this file as a formatted preview (or `Cmd+Shift+V` on macOS).

**What you'll practice:** finding your way around the GitHub Copilot app, starting a session in your training repository, choosing a mode and tool permissions, reviewing Copilot's changes, checking your skills and the Esri MCP server, and running commands.

Complete this walkthrough if you chose the GitHub Copilot app path in [Guide 06: Set up your AI tools in the GitHub Copilot app](../docs/06-ai-tools-setup-copilot-app.md). Return to it whenever you need help finding a tool or reviewing Copilot's work.

> [!TIP]
> You can complete the whole workshop in the Copilot app. If you also set up **VS Code**, you can keep it open on the same folder to browse files. Sections 1 and 2 of [Exercise 0A — VS Code and GitHub Copilot Chat](exercise-00a-vscode-setup.md) show you how.

## Quick links

- [Quick recovery reference](#quick-recovery-reference)
- [1. Find your way around the Copilot app](#1-find-your-way-around-the-copilot-app)
- [2. Start a session in your training repository](#2-start-a-session-in-your-training-repository)
- [3. Write and send a prompt](#3-write-and-send-a-prompt)
- [4. Have Copilot write a project-level instruction for you](#4-have-copilot-write-a-project-level-instruction-for-you)
- [5. Check your skills and the Esri MCP server](#5-check-your-skills-and-the-esri-mcp-server)
- [6. Run commands and preview your work](#6-run-commands-and-preview-your-work)
- [How the exercises map to the Copilot app](#how-the-exercises-map-to-the-copilot-app)

## Quick recovery reference

| When you need to...           | Do this                                                                                        |
| ----------------------------- | ---------------------------------------------------------------------------------------------- |
| Start over with Copilot       | Click **+** next to **Sessions** and start a new session.                                      |
| Return to an earlier session  | Select the session in the sidebar. Sessions are grouped by repository.                         |
| Run a skill                   | Type `/` in the prompt box and choose the skill.                                               |
| Attach a file                 | Type `@` in the prompt box and choose the file.                                                |
| Change the mode or model      | Use the dropdowns below the prompt box.                                                        |
| Change tool permissions       | Click the mode below the prompt box, hover over **Tool permissions**, and choose a level.      |
| Approve a proposed action     | Read the tool request, then approve it only if it matches the task.                            |
| Review Copilot edits          | Open the **Changes** panel and inspect the diff.                                               |
| Check installed skills or MCP | Select **Customize** in the sidebar, then **Installed**, **Skills**, or **MCP**.               |
| Ask a question without a task | Use **Chats** in the sidebar. A chat does not change your files.                               |
| Find keyboard shortcuts       | Select **Help > Keyboard Shortcuts**.                                                          |

> [!NOTE]
> **Review actions before approving them**
>
> With **Ask every time** tool permissions, Copilot asks before it runs a terminal command, edits a file, or uses an MCP tool. Read the request and its summary.
>
> - Approve it when the action matches the task and you understand it.
> - Deny it when it is unexpected or unclear, then ask Copilot to explain.
> - Never paste passwords, access tokens, private keys, or other secrets into the prompt box.
>
> You remain in control. Copilot can propose actions, but you decide what runs.

> [!NOTE]
> **Review file changes**
>
> When Copilot edits files, open the **Changes** panel and select a file to inspect its diff:
>
> - Green lines were added.
> - Red lines were removed.
> - If you do not want a change, tell Copilot in the prompt box, for example: `Undo your last change to index.html.`
>
> With **Current checkout**, Copilot's edits are saved directly to your training repository folder. If you have VS Code open on that folder, you see them there too. Review the diff, then test the result in the browser or with the command given in the exercise.

<!--
SCREENSHOT TODO: Reviewing a diff in the Copilot app
File: docs/assets/copilot-app-changes-panel.png
Capture: Show the Changes panel in the GitHub Copilot app with a changed file selected and visible green additions and red removals.
Alt text: The Changes panel in the GitHub Copilot app showing a file diff with green additions and red removals.
-->

[Back to Quick links](#quick-links)

## 1. Find your way around the Copilot app

The Copilot app has four main areas:

| Number | Area            | What you use it for                                                                    |
| ------ | --------------- | -------------------------------------------------------------------------------------- |
| 1      | **Sidebar**     | Switch between **Sessions** and **Chats**, and open **Customize** and settings.        |
| 2      | **Session**     | Read Copilot's responses, tool requests, and progress in the center area.              |
| 3      | **Prompt box**  | Type prompts, and choose the environment, workspace, mode, and model below it.         |
| 4      | **Side panels** | Open **Changes** to review diffs, a terminal to run commands, or a browser to preview. |

<!--
SCREENSHOT TODO: Copilot app overview
File: docs/assets/copilot-app-overview.png
Capture: Show the GitHub Copilot app with the sidebar, an open session, the prompt box with the dropdowns below it, and the Changes panel open. Number the four areas to match the table.
Alt text: The GitHub Copilot app with the sidebar, session, prompt box, and side panels labeled.
-->

- A **session** is an agent task in a repository. Copilot can read files, edit them, and run commands in a session.
- A **chat** is a conversation without a repository. Use it to ask questions or brainstorm. It does not change your files.

### Try it

1. In the sidebar, find **Sessions** and confirm your training repository is listed. If it is not, complete [Step 2: Add the training repository](../docs/06-ai-tools-setup-copilot-app.md#step-2-add-the-training-repository) in Guide 06.
2. Select **Customize** in the sidebar and look at the **Installed** list. You will come back here in section 5.
3. Select **Help > Keyboard Shortcuts** and note the shortcut for a new session.

[Back to Quick links](#quick-links)

## 2. Start a session in your training repository

At the start of each exercise:

1. In the sidebar, click **+** next to **Sessions**.
2. Under **Start session in**, select your training repository.
3. Below the prompt box, set these options:

   | Option          | Choose                                  | Why                                                                                                      |
   | --------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------- |
   | **Environment** | **This computer**                       | The exercises use files, Node.js, and local web servers on your computer.                                |
   | **Workspace**   | **Current checkout**                    | Copilot edits your training repository folder directly. **New worktree** creates a separate copy.        |
   | **Mode**        | **Interactive**                         | You and Copilot work together. Use **Plan** when you want Copilot to plan before it changes files.       |
   | **Model**       | A frontier Claude or OpenAI model       | We recommend the latest frontier models from Anthropic (Claude) and OpenAI.                              |

4. Click the mode, hover over **Tool permissions**, and select **Ask every time**. This lets you review each action while you learn.

> [!WARNING]
> Do not use **Autopilot** mode or **Approve all** tool permissions in the workshop. They let Copilot run commands and edit files without asking you.

<!--
SCREENSHOT TODO: New session options in the Copilot app
File: docs/assets/copilot-app-new-session.png
Capture: Show a new session with the training repository selected under Start session in, and the Environment, Workspace, mode, and model dropdowns below the prompt box set to This computer, Current checkout, Interactive, and a frontier Claude or OpenAI model.
Alt text: A new session in the GitHub Copilot app with This computer, Current checkout, Interactive, and a frontier Claude or OpenAI model selected.
-->

[Back to Quick links](#quick-links)

## 3. Write and send a prompt

Useful prompts include four things:

1. **Goal:** what you want to create or change.
2. **Context:** which file, page, error, or exercise matters.
3. **Constraints:** what it must preserve or avoid.
4. **Check:** how you will know the result works.

In the prompt box, you can also:

- Type `@` to attach a file, such as `@README.md`.
- Type `/` to run a skill or command.
- Type `#` to reference a GitHub issue.

### Try it in a session

Copy this prompt into the prompt box and send it:

```text
I am new to the GitHub Copilot app and this workshop. Inspect this project
and give me a brief orientation: explain what each top-level folder is for,
identify the three project-building exercises, and tell me which file I
should open first.

Do not edit files or run terminal commands. End by asking which exercise I
plan to complete.
```

Copilot should summarize this repository without changing it. The **Changes** panel should stay empty.

When it asks which exercise you plan to complete, reply in normal language, then ask a follow-up such as:

```text
I plan to complete Exercise 1. What are the first two steps?
```

This follow-up stays in the same session, so Copilot can use the context it already gathered.

<!--
SCREENSHOT TODO: Orientation prompt in the Copilot app
File: docs/assets/copilot-app-sample-prompt.png
Capture: Show the orientation prompt sent in a session and the start of Copilot's response.
Alt text: The orientation prompt and Copilot's response in a GitHub Copilot app session.
-->

[Back to Quick links](#quick-links)

## 4. Have Copilot write a project-level instruction for you

A project-level instruction tells Copilot how to respond every time in this repository. Copilot saves it in the `.github/copilot-instructions.md` file, which Copilot uses in both the app and VS Code.

If you are new to programming, try:

```text
Create a project-wide instruction that makes sure each response you give me uses simple terms suitable for a beginner.
```

If you are more experienced with development, try:

```text
Create a project-wide Copilot instruction that makes ASD-STE100 Simplified Technical English the default for all technical writing in this repo. Apply it to docs, instructions, explanations, user-facing text, and comments, but don’t alter code, commands, API names, file paths, product names, or established ArcGIS terminology just to satisfy STE. Put it in the standard repo-wide Copilot instructions file and don’t change anything else.
```

Approve the file edit when Copilot asks, then open the **Changes** panel to review the new `.github/copilot-instructions.md` file.

> [!TIP]
> The app also has its own instruction settings. Open the app settings and select **Sessions** for instructions that apply to every session, or select your repository under **Repositories** for instructions that apply only to it. The `.github/copilot-instructions.md` file is the better choice for the workshop, because VS Code uses it too.

[Back to Quick links](#quick-links)

## 5. Check your skills and the Esri MCP server

During pre-work, you installed the ArcGIS agentic developer toolkit, Matt Pocock's skills, and Val's skills. Here's how to find and use them in the app.

- **Skills** are step-by-step instructions Copilot can follow. Type `/` in the prompt box to see them. Copilot can also pick a skill on its own when your prompt matches what the skill is for.
- **The Esri MCP server for developer documentation** gives Copilot tools to search and read official ArcGIS documentation. Copilot uses it when you ask about ArcGIS, and you can ask for it by name.

### Try it

1. Select **Customize** in the sidebar, then **Installed**. Confirm that **arcgis-sdks-and-apis-plugin** and Matt Pocock's skills plugin are listed and turned on.
2. Select **Skills** and confirm that `arcgis-html-css` and `exb-widget` from Val's skills are listed.
3. Start a new session (see [section 2](#2-start-a-session-in-your-training-repository)). Type `/` in the prompt box and find `/grill-with-docs` and `/setup-matt-pocock-skills`. Press `Esc` to close the list.
4. Copy this prompt into the prompt box and send it:

   ```text
   Use the Esri MCP server for developer documentation to explain, in plain
   language, the difference between an API key and OAuth 2.0 user
   authentication in ArcGIS. Include links to the pages you used.

   Do not edit files or run terminal commands.
   ```

5. When Copilot asks to use an MCP tool such as `search_esri_developer_docs`, review the request and approve it.

Copilot should answer with links to pages on `developers.arcgis.com`. That tells you the Esri MCP server is working.

> [!TIP]
> If the skills or the MCP tools are missing, follow [Step 7: Start a session and verify your setup](../docs/06-ai-tools-setup-copilot-app.md#step-7-start-a-session-and-verify-your-setup) and the [Troubleshooting](../docs/06-ai-tools-setup-copilot-app.md#troubleshooting) table in Guide 06.

<!--
SCREENSHOT TODO: Skills list in the Copilot app
File: docs/assets/copilot-app-skills-list.png
Capture: Show the prompt box with / typed and the list of skills open, including grill-with-docs and setup-matt-pocock-skills.
Alt text: The skills list in the GitHub Copilot app opened by typing a forward slash.
-->

[Back to Quick links](#quick-links)

## 6. Run commands and preview your work

The app has its own terminal and browser panels, so you can run commands and preview pages next to your session. If you also use VS Code, you can use its integrated terminal and the Live Preview extension instead. Both work on the same files when your session uses **Current checkout**.

| Task                                        | In the Copilot app                                                       | In VS Code                                                             |
| ------------------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| Run a command such as `npm install`         | Open a terminal from the session's side panel.                           | Select **Terminal > New Terminal**.                                    |
| Preview a web page                          | Ask Copilot to start a local web server, then open the URL in the browser panel. | Open the HTML file and run **Live Preview: Show Preview**.     |
| Ask Copilot to run a command                | Ask in the prompt box, then review and approve the command.              | Ask in Copilot Chat, then select **Allow** or **Skip**.                |

### Try it

Open a terminal in the app or in VS Code, then run:

```bash
git status
node --version
npm --version
```

You should see your current branch, Node.js `v24.19.0`, and npm `11.17.0`.

> **Windows note:** If `npm --version` returns an error, try: `npm.cmd --version`

To get the latest version of the training from the original repository, follow [Updating your repository from the original](exercise-00a-vscode-setup.md#updating-your-repository-from-the-original) in Exercise 0A.

<!--
SCREENSHOT TODO: Terminal panel in the Copilot app
File: docs/assets/copilot-app-terminal-panel.png
Capture: Show the terminal panel in the GitHub Copilot app next to a session, with the output of git status, node --version, and npm --version.
Alt text: The terminal panel in the GitHub Copilot app showing git status and the Node.js and npm versions.
-->

[Back to Quick links](#quick-links)

## How the exercises map to the Copilot app

Each exercise has **In VS Code** and **In the GitHub Copilot app** instructions wherever the two differ. If you see a VS Code term elsewhere, such as in a tip or a teammate's notes, use this table to do the same thing in the app:

| In VS Code, you...                       | In the GitHub Copilot app, do this                                                                          |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Open a **New Chat**                      | Start a new session in your training repository with **Current checkout** (see section 2).                  |
| Use **Agent** mode                       | Use **Interactive** mode. Use **Plan** mode when you want Copilot to plan before it changes files.          |
| Pick a model                             | Use the model dropdown below the prompt box.                                                                |
| Run a skill such as `/grill-with-docs`   | Type `/` in the prompt box and choose the skill.                                                            |
| Attach a file                            | Type `@` in the prompt box and choose the file.                                                             |
| Select **Allow** or **Skip**             | Approve or deny the tool request.                                                                           |
| Expand **Files changed**                 | Open the **Changes** panel.                                                                                 |
| Open the terminal or Live Preview        | Use the app's terminal or browser panel (see section 6).                                                    |

For more detail, see GitHub's [Working with agent sessions in the GitHub Copilot app](https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions).

[Back to Quick links](#quick-links)
