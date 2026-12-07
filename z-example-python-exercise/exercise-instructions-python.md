# Extra Example Exercise — Python Notebook: Public Feature Layer Alert Email

> 💡 **Tip:** Press `Ctrl+Shift+V` to view this file as a formatted preview (or `Cmd+Shift+V` on Mac).

**What you'll build:** an ArcGIS Notebook that an administrator can run to regularly get email notifications of new items and specifically flag new public facing items.

We'll design it first using `/grill-with-docs`, then build it.

> [!IMPORTANT]
> **Review Copilot's changes after each response.**
>
> - **In VS Code:** expand the **Files changed** section in the chat. You can click on any file to see a diff of what was added or removed. If you don't like the changes, click **Undo**. If you are fine with the changes, click the blue **Keep** button.
> - **In the GitHub Copilot app:** open the **Changes** panel and select a file to see its diff. If you don't like a change, ask Copilot to undo it in the prompt box.

![Command approval from copilot](../docs/assets/copilot-edits-keep-undo-buttons.jpg)

---

## Step 1 — Open your training repository

### In VS Code

1. In VS Code: **File → Open Folder** and open the folder location of your cloned respository from the pre-work.

2. Open a terminal inside VS Code: **Terminal → New Terminal** (or `` Ctrl+` ``).

3. Ensure you are in the root of the cloned repo in the terminal. You should see a prompt like this:

   Windows:

   ```
   PS C:\dev\SE-Led-Training-AIAssistedCoding>
   ```

   Mac:

   ```
   $ ~/dev/SE-Led-Training-AIAssistedCoding
   ```

   If you don't see that, use the `cd` command to navigate to the root of the cloned repo.

   Windows:

   ```
   cd C:\dev\SE-Led-Training-AIAssistedCoding
   ```

   Mac:

   ```
   cd ~/dev/SE-Led-Training-AIAssistedCoding
   ```

### In the GitHub Copilot app

1. In the left sidebar, find **Sessions** and confirm that your training repository is listed.

2. If it is not listed, click **+** next to **Sessions**, choose **Open local folder**, and select your cloned repository folder (for example, `C:\dev\SE-Led-Training-AIAssistedCoding`).

You will start a session in your training repository in Step 3.

---

## Step 2 — Confirm your AI tools are ready

You installed the ArcGIS agentic developer toolkit, Matt Pocock's skills, and Val's skills **globally** during pre-work, so there is nothing to install in this project.

### In VS Code

1. Open **Copilot Chat** using the chat box to the right of the search bar at the top of the VS Code window.

2. Type a forward slash (`/`) in the chat input box. You should see skills such as `/grill-with-docs` and `/setup-matt-pocock-skills` in the list. Press `Esc` to close the list.

3. If the skills are missing, or you want to confirm the Esri MCP server is connected, follow **Step 6: Verify your setup** in [Guide 05: Set up your AI tools in Visual Studio Code](../docs/05-ai-tools-setup-vscode.md#step-6-verify-your-setup).

### In the GitHub Copilot app

1. In the left sidebar, select **Customize**, then **Installed**. Confirm that **arcgis-sdks-and-apis-plugin** and **mattpocock-skills** are listed and turned on.

2. Select **Skills** and confirm that `python-notebook` from Val's skills is listed.

3. If anything is missing, or you want to confirm the Esri MCP server is connected, follow **Step 7: Start a session and verify your setup** in [Guide 06: Set up your AI tools in the GitHub Copilot app](../docs/06-ai-tools-setup-copilot-app.md#step-7-start-a-session-and-verify-your-setup).

---

## Step 3 — Setup your skills and start the design interview

### In VS Code

1. In **Copilot Chat**, select **New Chat** (`+`).

2. Ensure you are on "Agent" mode and select either **GPT-5.6 Sol** or **Claude Opus 5** for the model.

### In the GitHub Copilot app

1. In the left sidebar, click **+** next to **Sessions**. Under **Start session in**, select your training repository.

2. Below the prompt box, set these options:
   - **Environment:** **This computer**
   - **Workspace:** **Current checkout**
   - **Mode:** **Interactive**
   - **Model:** **GPT-5.6 Sol** or **Claude Opus 5**
   - **Tool permissions:** **Ask every time** (click the mode and hover over **Tool permissions**)

### Run the setup skill

1. When it's ready, start by typing a forward slash (`/`) to see the list of available skills. Select `/setup-matt-pocock-skills` from the list by arrowing up or down to highlight it and then press tab. In VS Code, you'll notice that the slash and text turns into a blue pill shape. This is normal for invoking a skill. You are able to type more context after the skill name, but for now just hit `Enter` to run the skill.
   - You may be prompted at various times during the skill to allow access to your local files or to run `git` commands. Click **Allow** in VS Code, or approve the request in the Copilot app.

   > [!NOTE]
   > **What `/setup-matt-pocock-skills` does:** This is a one-time setup command for Matt's skills. It wires them into your project's workflow — it asks which **issue tracker** you use (GitHub, GitLab, or local files), what **labels** you apply when triaging tickets, and where to **save the docs** the skills create (like `GLOSSARY.md` and ADRs). It's what lets later skills publish tickets and save their paper trail in a consistent place. The skills themselves are installed globally, but you run this setup once per project. If you already ran it in this repository for another exercise, you can skip this step.

2. During the setup skill, if asked on the following (you can reply in the chat with natural language):
   - **Issue tracker:** choose GitHub
   - **Labels:** choose to keep the defaults
   - **Domain Docs :** choose to create AGENTS.md

   - When done, you should see something similar to this in the chat panel:
     ![Setup Matt Pocock Skills Done](../docs/assets/mp-setup-skills-done.jpg)

---

## Step 4 — The prompt

> **About:** `/grill-with-docs` interviews you and writes down the design (it does **not** write the code yet). Answer its questions, ask follow up and clarifyication questions as needed. Once the design is settled, you'll tell it to build.

1. Start by typing a forward slash (`/`) to see the list of available skills. Select `/grill-with-docs` from the list by arrowing up or down to highlight it and then press tab, but do not press enter yet.

2. Paste the prompt below after the skill name.

```
I want to build an ArcGIS Notebook for an organization administrator in ArcGIS Online that monitors newly created hosted feature services.

Before grilling me on design decisions, use the build-with-arcgis-api-for-python skill and the Esri MCP server for developer documentation to look up anything you are not sure about for the overall design and approach. Use the python-notebook skill for ArcGIS Notebook runtime details and safe handling of hosted data.

It should do two things in one run:

1. Search our ArcGIS organization and build a table showing the **10 most recently created hosted feature services**. Include useful information such as the title, owner, creation date, sharing level, and number of views.

2. Stub out code that will send **ONE email** to the users in an administrator group if any of those items are publicly shared.

   * The email should identify the items and their owners.
   * **IMPORTANT:** Put this email code in its own notebook cell add a test option that prints the email instead of sending so I can see what it will send before toggling it on to active.

Only hosted feature services should be included. Files, tiles, imagery, and other item types should be excluded.

Keep the implementation straightforward.

Ask me about anything that's ambiguous before we settle the design.

Write all code and files for this project only inside the `exercise-01-python/` folder in this repo. Create it if it doesn't exist. Don't add or modify files anywhere else in the repo.
```

3. Press `Enter` to run the skill.

## Step 5 — What happens next

1. Answer each question in the chat. You can answer however you like, as long it's clear to the model which question you are answering. You can also ask follow up questions to clarify anything you don't understand. The skill will write down the design as you go.
   - Example: "q1: agreed, q2: explain in less technical terms, q3-6: agreed, q7: yes but add ..."

   > [!NOTE]
   > Copilot may ask your approval to run commands during the course of a response. Be sure to review the **command summary** to see what commands it wants to run.
   >
   > - **In VS Code:** the command summary is beneath the code preview. If you approve, click **Allow**. If you don't, click **Skip** and ask the model to clarify or change its approach.
   > - **In the GitHub Copilot app:** approve the tool request if it matches the task. If it doesn't, deny it and ask the model to clarify or change its approach.

   ![Command approval from copilot](../docs/assets/copilot-chat-run-command-approval.jpg)

2. When the design is settled, copilot may begin implementing on its own. If not you can use the `/implement` skill to tell it to start building the notebook and any other files needed for the project.

3. Upload the `.ipynb` to ArcGIS Online and schedule it on the notebook's **Tasks** tab.

- Work through any iterations / changes with copilot.

## OPTIONAL - Step 6 - Re-run with a different model

Using the same skill, and same prompt, re-run Step 4. But this time, choose the other model: **Claude Opus 5** or **GPT-5.6 Sol**. Note the differences in the design and implementation.

### Questions to consider

- Which went _faster_?
- Which produced a more _complete_ design?
- Which produced a more _correct_ implementation?
- In your opinion, which model is the best for this type of work?
