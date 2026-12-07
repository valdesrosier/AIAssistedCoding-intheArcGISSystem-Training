# Visual Studio Code setup

[Back to the pre-work overview](../README.md)

## Step 2: Install the VS Code extensions

Open the **Extensions** panel, search for each extension by name, and install it from the verified publisher shown below.

![The Extensions icon highlighted in the VS Code activity bar](assets/vscode-extensions-panel.png)

| Extension               | Publisher | Why you need it                                                                            |
| ----------------------- | --------- | ------------------------------------------------------------------------------------------ |
| **GitHub Copilot Chat** | GitHub    | Provides the AI assistant in VS Code. It might already be included in the current version. |
| **Live Preview**        | Microsoft | Renders HTML and CSS in a live-refreshing preview for the Hub cards section.               |
| **ESLint**              | Microsoft | Flags JavaScript and TypeScript mistakes in the Maps SDK and Experience Builder sections.  |

## Step 3: Sign in to GitHub Copilot

After your [IST request from Step 2](01-github-copilot-vscode-and-git.md#step-2-request-github-copilot-access) is approved, connect Copilot inside VS Code.

> [!NOTE]
> You may need to sign out of your GitHub account within VSCode and back in if you do not see the option to open the chat or it doesn't automatically open.

### Windows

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

### macOS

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

## Step 4: Fork & Clone the Training GitHub Repository

1. Open up the training repo @ [SE-Led-Training-AIAssistedCoding](https://github.com/valdesrosier/SE-Led-Training-AIAssistedCoding).

2. In the top, right, select **Fork** and "Create a new fork" to create a copy of the repo in your GitHub account.
   ![The Copilot sign-in dialog with Continue with GitHub selected](assets/fork-repo.jpg)
3. Select "Create Fork" to create a copy of the repo in your GitHub account. If the checkbox next to "Copy the <BRANCH_NAME>" is checked, be sure to un-check it. We want the default branch to be copied, not the branch you are currently on.

   ![The Copilot sign-in dialog with Continue with GitHub selected](assets/fork-repo2.jpg)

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

   ![The Copilot sign-in dialog with Continue with GitHub selected](assets/fork-repo3.jpg)

8. Back in your Powershell (or Terminal on macOS) window, run the following command to clone your forked repo to your local machine. Replace `<YOUR_GITHUB_USERNAME>` with your GitHub username.

   ```powershell
   git clone https://github.com/<YOUR_GITHUB_USERNAME>/SE-Led-Training-AIAssistedCoding.git
   ```

9. You should see a new folder called `SE-Led-Training-AIAssistedCoding` in your `C:\dev` (on Mac, `~/dev`) folder. You can now open this folder in VS Code.

Next: [Install Node.js](03-development-tools.md)
