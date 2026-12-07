# Set up your coding interface and clone the training repository

[Back to the pre-work overview](../README.md)

In this guide, you will choose where you work with GitHub Copilot during the workshop, sign in to Copilot there, and clone your own copy of the training repository. You can work in **Visual Studio Code** with Copilot Chat or in the **GitHub Copilot app**. Both use the same GitHub account and the same Copilot access.

> [!NOTE]
> This guide does not install Node.js or any other development tools. You will install Node.js in [Guide 03](03-development-tools.md).

## Quick links

- [Step 1: Choose your coding interface](#step-1-choose-your-coding-interface)
- [Step 2: Set up Visual Studio Code](#step-2-set-up-visual-studio-code)
- [Step 3: Set up the GitHub Copilot app](#step-3-set-up-the-github-copilot-app)
- [Step 4: Fork and clone the training repository](#step-4-fork-and-clone-the-training-repository)
- [Step 5: Open the training repository](#step-5-open-the-training-repository)

## Step 1: Choose your coding interface

Pick the interface you want to use in the exercises. Every exercise has instructions for both.

| Interface                          | What it is                                                                                                                  | Choose it if...                                                               |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **VS Code with Copilot Chat**      | A code editor with Copilot in a chat panel. You view files, chat with Copilot, run terminal commands, and preview pages in one window. | You already use VS Code or want to see and edit the code yourself as you go. |
| **GitHub Copilot app**             | A desktop app for running Copilot agent sessions. Each session has panels for reviewing changes, running terminal commands, and previewing pages. | You want to focus on directing Copilot and reviewing its changes.             |

> [!TIP]
> You can use both. Skills and MCP servers install globally, so VS Code and the Copilot app see the same ones. Many people direct Copilot in the app and keep VS Code open on the same folder to browse files.

Complete the step for the interface you chose: [Step 2](#step-2-set-up-visual-studio-code) for VS Code or [Step 3](#step-3-set-up-the-github-copilot-app) for the Copilot app. If you want both, complete both steps. Everyone completes Steps 4 and 5.

[Back to Quick links](#quick-links)

## Step 2: Set up Visual Studio Code

Skip this step if you are using only the GitHub Copilot app.

### Install the VS Code extensions

Open the **Extensions** panel, search for each extension by name, and install it from the verified publisher shown below.

![The Extensions icon highlighted in the VS Code activity bar](assets/vscode-extensions-panel.png)

| Extension               | Publisher | Why you need it                                                                            |
| ----------------------- | --------- | ------------------------------------------------------------------------------------------ |
| **GitHub Copilot Chat** | GitHub    | Provides the AI assistant in VS Code. It might already be included in the current version. |
| **Live Preview**        | Microsoft | Renders HTML and CSS in a live-refreshing preview for the Hub cards section.               |
| **ESLint**              | Microsoft | Flags JavaScript and TypeScript mistakes in the Maps SDK and Experience Builder sections.  |

### Sign in to GitHub Copilot in VS Code

After you have [Copilot access from Guide 01, Step 2](01-github-copilot-vscode-and-git.md#step-2-get-github-copilot-access), connect Copilot inside VS Code.

> [!NOTE]
> You may need to sign out of your GitHub account within VSCode and back in if you do not see the option to open the chat or it doesn't automatically open.

#### Windows

1. Select the **Sign In** button at the top of the VS Code window.

   ![The Sign In button in the Windows version of VS Code](assets/vscode-windows-sign-in.png)

2. Choose GitHub and follow the browser prompts.

   ![The Copilot sign-in dialog with Continue with GitHub selected](assets/copilot-continue-with-github.png)

3. Confirm that Chat opens on the right side of the VS Code window. If it does not, select the Chat icon on the top bar.

   > [!NOTE]
   > If you do not see the option to open the chat or it doesn't automatically open, log out of your GitHub account and back in, then the chat should be available.

   ![The Chat icon in the VS Code title bar](assets/vscode-chat-icon.png)

4. Under the input box in the Chat panel, click **Auto** and note the available models. You should see a list of models similar to the following:

   ![The list of available models in the Copilot Chat panel](assets/copilot-list-of-models.png)

5. Select any of the models, then type `Hello` and confirm that Copilot replies.

#### macOS

1. Select **View > Chat** to open the Chat pane.

   ![The Chat command in the VS Code View menu on macOS](assets/vscode-macos-open-chat.png)

2. At the bottom of the Chat pane, select **Models**, then select **Sign in to use Copilot**.

   ![The Sign in to use Copilot option in the Models menu](assets/vscode-macos-select-copilot-model.png)

3. Select **Continue with GitHub** in the sign-in window.

   ![The Continue with GitHub button in the Copilot sign-in window on macOS](assets/vscode-macos-continue-with-github.png)

4. Sign in to GitHub and follow the browser prompts.

5. Confirm that Chat opens on the right side of the VS Code window. If it does not, select the Chat icon on the top bar.

   > [!NOTE]
   > If you do not see the option to open the chat or it doesn't automatically open, log out of your GitHub account and back in, then the chat should be available.

   ![The Chat icon in the VS Code title bar](assets/vscode-chat-icon.png)

6. Under the input box in the Chat panel, click **Auto** and note the available models. You should see a list of models similar to the following:

   ![The list of available models in the Copilot Chat panel](assets/copilot-list-of-models.png)

7. Select any of the models, then type `Hello` and confirm that Copilot replies.

[Back to Quick links](#quick-links)

## Step 3: Set up the GitHub Copilot app

Skip this step if you are using only VS Code.

After you have [Copilot access from Guide 01, Step 2](01-github-copilot-vscode-and-git.md#step-2-get-github-copilot-access), install the app and sign in.

1. Go to the [GitHub Copilot app download page](https://github.com/features/ai/github-app).
2. Download the installer for your operating system and run it.
3. Open the GitHub Copilot app.
4. Click **Sign in to GitHub** and complete the sign-in in your browser. Use the same GitHub account that has Copilot access.
5. If the app asks you to select repositories, you can skip this for now. You will add the training repository in [Step 5](#step-5-open-the-training-repository).
6. Choose a theme.

For more detail, see GitHub's [quickstart for the GitHub Copilot app](https://docs.github.com/copilot/get-started/quickstart-copilot-app).

<!--
SCREENSHOT TODO: Copilot app first run
File: docs/assets/copilot-app-sign-in.png
Capture: Show the GitHub Copilot app welcome screen with the Sign in to GitHub button.
Alt text: The GitHub Copilot app welcome screen with the Sign in to GitHub button.
-->

[Back to Quick links](#quick-links)

## Step 4: Fork and clone the training repository

1. Open up the training repo @ [SE-Led-Training-AIAssistedCoding](https://github.com/valdesrosier/SE-Led-Training-AIAssistedCoding).

2. In the top, right, select **Fork** and "Create a new fork" to create a copy of the repo in your GitHub account.
   ![The Fork button on the training repository page in GitHub](assets/fork-repo.jpg)
3. Select "Create Fork" to create a copy of the repo in your GitHub account. If the checkbox next to "Copy the <BRANCH_NAME>" is checked, be sure to un-check it. We want the default branch to be copied, not the branch you are currently on.

   ![The Create a new fork page in GitHub](assets/fork-repo2.jpg)

4. You will be taken to your forked repo. Leave this browser tab open.

5. Create a folder on your `C:` drive (for Mac users, `~/dev` is a good choice) for this project and any future development. For example, `C:\dev` (on Mac, `~/dev`).

6. Open a new Powershell window (or Terminal on macOS) and navigate to the folder you created in the previous step. For example, if you created a folder called `dev` on your `C:` drive, run the following command:

   ```powershell
   cd C:\dev

   # On macOS, use:
   # cd ~/dev
   ```

   ![Powershell CD](assets/powershell-cd.jpg)

7. Back on in your browser, Click the green **Code** button and then click the copy button next to the HTTPS URL.

   ![The Code button and HTTPS clone URL on your forked repository](assets/fork-repo3.jpg)

8. Back in your Powershell (or Terminal on macOS) window, run the following command to clone your forked repo to your local machine. Replace `<YOUR_GITHUB_USERNAME>` with your GitHub username.

   ```powershell
   git clone https://github.com/<YOUR_GITHUB_USERNAME>/SE-Led-Training-AIAssistedCoding.git
   ```

9. You should see a new folder called `SE-Led-Training-AIAssistedCoding` in your `C:\dev` (on Mac, `~/dev`) folder.

[Back to Quick links](#quick-links)

## Step 5: Open the training repository

Open your clone in the interface you chose. If you set up both, open it in both so that they work on the same folder.

### In VS Code

1. Select **File > Open Folder**.
2. Browse to your training repository folder (for example, `C:\dev\SE-Led-Training-AIAssistedCoding`) and select it.
3. If VS Code asks whether you trust the authors of the files in this folder, select **Yes, I trust the authors**.

### In the GitHub Copilot app

1. In the left sidebar, click **+** next to **Sessions**.
2. Choose **Open local folder**.
3. Browse to your training repository folder (for example, `C:\dev\SE-Led-Training-AIAssistedCoding`) and select it.

> [!NOTE]
> You can also choose **Add GitHub repository** or **Clone repository**, but those options can create a second copy of the repository. Using **Open local folder** keeps everything in the clone you already set up.

[Back to Quick links](#quick-links)

Next: [Install Node.js](03-development-tools.md)
