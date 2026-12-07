# AI-Assisted Coding with the ArcGIS System

## Pre-work: install and setup guide

Complete the required steps in this guide **before** the workshop. It takes about **45-60 minutes**, most of which is downloading and installing in the background. If you get stuck, reach out to Val and Adam before the workshop.

This workshop uses the [ArcGIS agentic developer toolkit](https://developers.arcgis.com/ai/arcgis-agentic-developer-toolkit/) from Esri. It connects GitHub Copilot to official ArcGIS documentation through the **Esri MCP server for developer documentation** and gives Copilot ArcGIS-specific instructions through **Esri developer agent skills**.

> [!IMPORTANT]
> Get GitHub Copilot access first. **Esri staff** request it through IST; approval usually clears the same day, but can take **2-3 business days**. **Everyone else** needs a Copilot plan on their GitHub account, from their organization or their own subscription. See [Guide 01, Step 2](docs/01-github-copilot-vscode-and-git.md#step-2-get-github-copilot-access). Start this before installing anything, then complete the remaining setup while it processes.

> [!TIP]
> Refer to the [Vocab Level Set](VOCAB-GUIDE.md) whenever you encounter an unfamiliar term during pre-work or the workshop.

## Setup guides

> [!NOTE]
> These steps are written for Windows. Platform-specific macOS instructions appear where the setup differs.

### Required guides

Complete the guides in order:

1. [Set up GitHub, Copilot access, Visual Studio Code, and Git](docs/01-github-copilot-vscode-and-git.md)
2. [Choose your coding interface and clone the training repository](docs/02-coding-interface-and-repository.md) - Work in **VS Code** with Copilot Chat or in the **GitHub Copilot app**. You can use both.
3. [Install the development tools](docs/03-development-tools.md)
4. [Learn about the ArcGIS agentic developer toolkit and agent skills](docs/04-arcgis-agentic-developer-toolkit.md)
5. Set up your AI tools. Choose the path for the interface you picked in Guide 02, or complete both:
   - [Guide 05: Set up your AI tools in Visual Studio Code](docs/05-ai-tools-setup-vscode.md) - Use Copilot Chat inside VS Code.
   - [Guide 06: Set up your AI tools in the GitHub Copilot app](docs/06-ai-tools-setup-copilot-app.md) - Use the GitHub Copilot desktop app for agent sessions.
6. Practice in your development environment. Complete the walkthrough for the path you chose:
   - [Exercise 0A: VS Code and GitHub Copilot Chat](exercise-00-development-environment/exercise-00a-vscode-setup.md) - For VS Code path participants.
   - [Exercise 0B: GitHub Copilot app](exercise-00-development-environment/exercise-00b-copilot-app-setup.md) - For GitHub Copilot app path participants.

Every exercise has instructions for both VS Code and the GitHub Copilot app.

> [!TIP]
> **Which model should I use?** We recommend trying the frontier models from Anthropic (Claude) and OpenAI (GPT). Model names change often, so choose the latest one available in your model picker. Feel free to compare how different models handle the same prompt.

> [!NOTE]
> Both paths install the same tools: the Esri MCP server for developer documentation, the Esri developer agent skills, Matt Pocock's skills, and Val's skills. They install **globally**, so you only set them up once per computer, not once per exercise.

### Optional guides

- [Guide 07: Set up Experience Builder Developer Edition](docs/07-experience-builder.md) - For the training, complete this setup only if you want to follow the Experience Builder widget development exercise hands-on. You can watch that section without installing Developer Edition.

> [!NOTE]
> If you have an account in the Esri Federal ArcGIS Online organization, you can skip Guide 08 and use the Client ID provided in Exercise 2. If you don't, complete [Guide 08](docs/08-create-arcgis-online-oauth-application.md) to create your own Client ID. If you don't have an ArcGIS Online account, sign up for a free [ArcGIS Online trial](https://www.esri.com/en-us/arcgis/products/arcgis-online/trial).

- [Guide 08: Create an OAuth application in ArcGIS Online](docs/08-create-arcgis-online-oauth-application.md) - Required if you don't have an Esri Federal ArcGIS Online account.

## Fall 2026 training archive

The previous version of this training, which installed skills into each project, is saved in [fall-2026-archive-training](fall-2026-archive-training/README.md). Use it if you want to reference the original guides and exercises. New participants should follow the guides above.
