# GitHub, Copilot access, VSCode, and Git

[Back to the pre-work overview](../README.md)

## Step 1: Create your GitHub account

> [!IMPORTANT]
> Do this first. Everything else connects through your GitHub account.

Your GitHub account is how you will sign in to GitHub Copilot. You only need a free **personal** account. If you already have one, you can use it.

### Esri staff

1. Go to [GitHub sign-up](https://github.com/signup) and create a free account with your **Esri email address**.
2. Verify your email when GitHub sends the confirmation.
3. In your GitHub profile, set your **company/workplace to "Esri."** This links your personal account to Esri's organization so your Copilot access connects through SSO (single sign-on).

> [!NOTE]
> Use a personal GitHub account, not a separate Esri-issued account, and associate it with Esri as your workplace. Esri's SSO grants your enterprise Copilot seat through that account. You can use the same account for personal projects and work access.

### Everyone else

1. Go to [GitHub sign-up](https://github.com/signup) and create a free account, or sign in to the account you already have.
2. Verify your email when GitHub sends the confirmation.

If your organization provides GitHub Copilot, use the GitHub account it has assigned a Copilot seat to.

### Quick check

You can log in at [github.com](https://github.com) and see your profile. You are ready to get Copilot access in Step 2.

## Step 2: Get GitHub Copilot access

### Esri staff

> [!IMPORTANT]
> Submit this request before installing anything. It is often approved the same day, but allow up to **2-3 business days**.

1. Open the [IST GitHub Copilot request form](https://esri.service-now.com/sp?id=sc_cat_item&sys_id=ae174b1f1b0131d03db90f66624bcb4d&table=sc_cat_item&searchTerm=github%20copilot).
2. Submit the request with your Esri credentials.
3. Watch for a confirmation that access has been granted.

### Everyone else

You need a GitHub Copilot plan on your GitHub account. Use one of these options:

- **Your organization's plan:** If your organization has **Copilot Business** or **Copilot Enterprise**, ask your GitHub administrator to assign you a seat. Approval time depends on your organization.
- **Your own plan:** Subscribe to **Copilot Pro** or **Copilot Pro+** from [Plans for GitHub Copilot](https://docs.github.com/en/copilot/get-started/plans).

> [!NOTE]
> **Copilot Free** works with VS Code and the GitHub Copilot app, but it has a limited monthly allowance and uses automatic model selection only. You may run out of allowance during the workshop, and you can't choose the frontier models the exercises recommend.

### Before you continue

You do not need to wait for approval before continuing. You will need Copilot access when you [sign in to Copilot in VS Code or the GitHub Copilot app](02-coding-interface-and-repository.md#step-1-choose-your-coding-interface).

## Step 3: Install Visual Studio Code

Visual Studio Code (VS Code) is a free editor for writing code and working with Copilot.

> [!NOTE]
> If you plan to use the **GitHub Copilot app** instead of VS Code, VS Code is optional but recommended. It is a convenient way to browse and edit the files Copilot creates, and Step 4 sets it as Git's default editor. You will choose your coding interface in [Guide 02](02-coding-interface-and-repository.md).

1. Go to the [VS Code download page](https://code.visualstudio.com/download) and download the installer for your operating system.

> [!NOTE]
> **macOS:** Download the **Universal** build, unzip it, and drag `Visual Studio Code.app` into `/Applications`. On the first launch, right-click the application and select **Open** if macOS displays an unidentified-developer prompt.

2. Run the installer.
   On Windows, select these options on the **Select Additional Tasks** screen:
   - **Add to PATH**
   - **Add "Open with Code" to the context menu** (recommended)
3. Launch VS Code to confirm that it opens.

## Step 4: Install or Verify you have Git installed

1. Open a powershell terminal (or Terminal on macOS) and run the following command to check if Git is installed:

   ```shell
   git --version
   ```

> [!NOTE]
> **macOS:** Running `git --version` for the first time may prompt you to install the Xcode Command Line Tools, which include Git. Accept the prompt, or run `brew install git` if you use Homebrew.

You should see a version number. If you do not, follow the instructions below.

### Installing Git

Git tracks changes to code and communicates with GitHub.

1. Go to the [Git downloads page](https://git-scm.com/downloads) and download the installer.
2. Accept the defaults, with one change: when prompted to select Git's editor, choose **Use Visual Studio Code as Git's default editor**.
3. Open a new powershell (or Terminal on macOS) and verify the installation:

   ```shell
   git --version
   ```

Next: [Set up your coding interface and clone the training repository](02-coding-interface-and-repository.md)
