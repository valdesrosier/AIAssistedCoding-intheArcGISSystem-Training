# Exercise 1 — ArcGIS Hub: Glass Cards (HTML / CSS)

> 💡 **Tip:** Press `Ctrl+Shift+V` to view this file as a formatted preview (or `Cmd+Shift+V` on Mac).
> New to these tools? Keep [Exercise 0A — VS Code and GitHub Copilot Chat](../exercise-00-development-environment/exercise-00a-vscode-setup.md) or [Exercise 0B — GitHub Copilot app](../exercise-00-development-environment/exercise-00b-copilot-app-setup.md) open for reference.

**What you'll build:** a set of modern "glassmorphism" cards in HTML and CSS that you can drop into an ArcGIS Hub site — frosted, semi-transparent panels that sit over a background image or map. Be creative with this as you give your prompt design information and answer the assistant's questions.

We'll design it first using `/grill-with-docs`, then build it.

> [!TIP]
> This follows Esri's **Ask, Plan, Code** workflow. `/grill-with-docs` covers Ask and Plan: Copilot looks things up and interviews you until the design is settled. `/implement` covers Code. Learn more in [The Ask, Plan, Code workflow](../docs/04-arcgis-agentic-developer-toolkit.md#the-ask-plan-code-workflow).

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

You will start a session in your training repository in Step 3. Each session has a terminal panel that opens in the root of the repository.

---

## Step 2 — Confirm your AI tools are ready

You installed the ArcGIS agentic developer toolkit, Matt Pocock's skills, and Val's skills **globally** during pre-work, so there is nothing to install in this project.

### In VS Code

1. Open **Copilot Chat** using the chat box to the right of the search bar at the top of the VS Code window.

2. Type a forward slash (`/`) in the chat input box. You should see skills such as `/grill-with-docs` and `/setup-matt-pocock-skills` in the list. Press `Esc` to close the list.

3. If the skills are missing, or you want to confirm the Esri MCP server is connected, follow **Step 6: Verify your setup** in [Guide 05: Set up your AI tools in Visual Studio Code](../docs/05-ai-tools-setup-vscode.md#step-6-verify-your-setup).

### In the GitHub Copilot app

1. In the left sidebar, select **Customize**, then **Installed**. Confirm that **arcgis-sdks-and-apis-plugin** and **mattpocock-skills** are listed and turned on.

2. Select **Skills** and confirm that `arcgis-html-css` and `exb-widget` from Val's skills are listed.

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
> **What `/setup-matt-pocock-skills` does:** This is a one-time setup command for Matt's skills. It wires them into your project's workflow — it asks which **issue tracker** you use (GitHub, GitLab, or local files), what **labels** you apply when triaging tickets, and where to **save the docs** the skills create (like `GLOSSARY.md` and ADRs). It's what lets later skills publish tickets and save their paper trail in a consistent place. The skills themselves are installed globally, but you run this setup once per project — we're running it here in the cloned repo, and exercise 2 reuses it. Exercise 3 runs it again because it uses a different folder.

2. During the setup skill, if asked on the following (you can reply in the chat with natural language):
   - **Issue tracker:** choose GitHub
   - **Labels:** choose to keep the defaults
   - **Domain Docs :** choose to create AGENTS.md

   - When done, you should see something similar to this in the chat panel:
     ![Setup Matt Pocock Skills Done](../docs/assets/mp-setup-skills-done.jpg)

---

## Step 4 — The prompt

### In VS Code

1. Open a new chat in the GitHub Copilot panel by selecting the `+` button at the top of the window. Ensure your model is set to either **GPT-5.6 Sol** or **Claude Opus 5**.

### In the GitHub Copilot app

1. Start a new session in your training repository by clicking **+** next to **Sessions**. Use the same options as Step 3, with the model set to either **GPT-5.6 Sol** or **Claude Opus 5**.

### Run the design interview

1. Start by typing a forward slash (`/`) to see the list of available skills. Select `/grill-with-docs` from the list by arrowing up or down to highlight it and then press tab, but do not press enter yet.

2. Paste the following prompt after the skill name.

```
I want to build a set of "glass" cards in plain HTML and CSS that I can add to an ArcGIS Hub site. The look I'm going for is glassmorphism: frosted, semi-transparent panels with a soft blur, a thin light border, and a gentle shadow, sitting on top of a background image.

Before grilling me on design decisions, use the arcgis-html-css skill for what ArcGIS Hub allows in its HTML and CSS. Use the Esri MCP server for developer documentation, and the arcgis-docs-lookup skill if needed, to look up anything you are not sure about for the overall design and approach.

Each card should have:
- a title
- a short description
- an icon or small image
- a button or link

I'd like a few cards laid out in a responsive row that stacks on
smaller screens. Keep the code simple and self-contained so I can paste it into a Hub embed, and make it easy to swap the colors, text, and background later.

Ask me about anything ambiguous — like how many cards, the color theme, and whether the cards should link out or open something — before we settle the design.

Write all code and files for this project only inside the `exercise-01-htmlcss/` folder in this repo. Create it if it doesn't exist. Don't add or modify files anywhere else in the repo.
```

3. Press `Enter` to run the skill.

## Step 5 — What happens next

1. Answer each question in the chat. You can answer however you like, as long it's clear to the model which question you are answering. You can also ask follow up questions to clarify anything you don't understand. The skill will write down the design as you go.
   - Example: "q1: agreed, q2: explain in less technical terms, q3-6: agreed, q7: yes but add ..."

> [!NOTE]
> Copilot may ask your approval to run commands during the course of a response. Be sure to review the **command summary** to see what commands it wants to run. For this workflow - default to approving as needed - this will happen often.
>
> - **In VS Code:** the command summary is beneath the code preview. If you approve, click **Allow**. If you don't, click **Skip** and ask the model to clarify or change its approach.
> - **In the GitHub Copilot app:** approve the tool request if it matches the task. If it doesn't, deny it and ask the model to clarify or change its approach.

![Command approval from copilot](../docs/assets/copilot-chat-run-command-approval.jpg)

2. When the design is settled, copilot may begin implementing on its own. If not you can use the `/implement` skill to tell it to start building the cards and any other files needed for the project.

3. Preview it in VS Code or the GitHub Copilot app (steps below).

4. Work through any iterations / changes with the assistant.

### Previewing your cards in VS Code

Use the **Live Preview** extension — it shows your page in a pane inside VS Code and refreshes as the file changes.

1. If you don't have it yet: open Extensions (`Ctrl+Shift+X` / `Cmd+Shift+X` for Mac), search **Live Preview** (by Microsoft), and install it.

2. In the sidebar, click once on the `index.html` that was created to open it in the code editor.

3. Press `Ctrl+Shift+P` (or `Cmd+Shift+P` for Mac) and start typing `Live Preview` select either **Live Preview: Show Preview (Internal Browser)** or **Live Preview: Show Preview (External Browser)**.

   ![Live Preview options](../docs/assets/live-preview-options.jpg)

4. A browser pane opens either inside VS Code or in your default web browser at a `localhost` address and updates every time you save.

> [!NOTE]
> Other preview option: you can also double-click the HTML file in File Explorer to open it in your browser. That's fine for static cards, but Live Preview is the smoother option and avoids browser security blocks if your cards ever pull live data.

> [!IMPORTANT]
> After copilot has finished responding, to view changes you will need to ensure you select the Keep button in your chat.

![Command approval from copilot](../docs/assets/copilot-edits-keep-undo-buttons.jpg)

### Previewing your cards in the GitHub Copilot app

Ask Copilot to serve the page, then open it in the browser panel.

1. In your session, send this prompt:

   ```text
   Start a local web server for the exercise-01-htmlcss folder using Node.js, for example with npx serve. Keep it running and tell me the URL for index.html.
   ```

2. Review and approve the command. Copilot replies with a `localhost` address, such as `http://localhost:3000`.

3. Open the browser panel in your session and enter that address. You can also open it in your default web browser.

4. When Copilot changes the files, refresh the browser panel to see the update.

> [!NOTE]
> Other preview option: you can also double-click the HTML file in File Explorer (or Finder on macOS) to open it in your browser. That's fine for static cards, but a local web server avoids browser security blocks if your cards ever pull live data.

## Step 6 — Enhance the Cards

Be creative, prompt the agent about cooler additions, for example:

- Cards that **flip or expand** on hover to reveal more,
- A **live stat** on each card pulled from a feature layer,
- Matching the card colors to your Hub site's theme automatically.

Feel free to also test with other models to see how they vary in output.

## Step 7 — OPTIONAL — Add it to an ArcGIS Hub site

- Paste it into an ArcGIS Hub site Text HTML/CSS.
