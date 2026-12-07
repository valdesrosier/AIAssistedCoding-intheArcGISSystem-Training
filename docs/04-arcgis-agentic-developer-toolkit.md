# The ArcGIS agentic developer toolkit and agent skills

[Back to the pre-work overview](../README.md)

Read this guide before you set up your AI tools. It explains what you are about to install, how the pieces fit together, and which skills to reach for during the workshop. There is nothing to install on this page.

## Quick links

- [What is the ArcGIS agentic developer toolkit?](#what-is-the-arcgis-agentic-developer-toolkit)
- [The Ask, Plan, Code workflow](#the-ask-plan-code-workflow)
- [The three skill collections we use](#the-three-skill-collections-we-use)
- [How Val's skills differ from Esri's skills](#how-vals-skills-differ-from-esris-skills)
- [Which skill should I use?](#which-skill-should-i-use)
- [Choose your setup path](#choose-your-setup-path)

## What is the ArcGIS agentic developer toolkit?

The [ArcGIS agentic developer toolkit](https://developers.arcgis.com/documentation/glossary/arcgis-agentic-developer-toolkit/) is Esri's official set of resources for AI-assisted ArcGIS development. It has two parts:

| Part                                               | What it is                                                                                                                       | What it does for you                                                                                                                                              |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Esri MCP server for developer documentation**    | An Esri-hosted MCP server at `https://developers-mcp.arcgis.com/mcp`.                                                            | Lets Copilot search and read the official documentation on [developers.arcgis.com](https://developers.arcgis.com) instead of guessing from what it remembers. |
| **Esri developer agent skills**                    | Reusable instructions published by Esri in [Esri/esri-developer-agent-skills](https://github.com/Esri/esri-developer-agent-skills). | Teach Copilot how to gather ArcGIS app requirements, choose an authentication pattern, and build with each ArcGIS SDK and API.                                     |

Esri also packages both parts into a single installable **plugin** called `arcgis-sdks-and-apis-plugin`. You will install it in the setup guide for your chosen tool.

> [!NOTE]
> The skills and the MCP server are designed to work together. The skills tell Copilot _how_ to approach an ArcGIS task; the MCP server gives Copilot the _current, official_ documentation to back it up.

[Back to Quick links](#quick-links)

## The Ask, Plan, Code workflow

Esri recommends three types of prompts when you work with the toolkit. You will use all three during the exercises.

| Type     | Use it to                                                                                                     | Workshop example                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Ask**  | Explore ArcGIS capabilities, compare options, and look things up before you build.                            | `What ArcGIS options do I have to show a chart that updates when I hover over a county?`                 |
| **Plan** | Define the scope, requirements, constraints, and how you will verify the result **before** any code is written. | Run `/grill-with-docs` so Copilot interviews you and writes the design down.                             |
| **Code** | Implement the approved plan, follow the project's conventions, and verify the result.                          | Run `/implement` (or tell Copilot to build the approved design), then review the changes it made.        |

In the exercises, Matt Pocock's `/grill-with-docs` skill drives the **Plan** step, Esri's skills and MCP server back up the **Ask** and **Plan** steps with official documentation, and `/implement` handles the **Code** step.

> [!TIP]
> Esri publishes many example prompts for each workflow type on the [ArcGIS agentic developer toolkit prompts page](https://developers.arcgis.com/ai/arcgis-agentic-developer-toolkit/prompts/). They are a great place to start after the workshop.

[Back to Quick links](#quick-links)

## The three skill collections we use

You will install three collections of skills. Each one has a different job.

| Collection                                                                         | Who publishes it          | What it is for                                                                                                                                                                   | How you install it                          | How it updates                                      |
| ---------------------------------------------------------------------------------- | ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- | --------------------------------------------------- |
| [Esri developer agent skills](https://github.com/Esri/esri-developer-agent-skills) | Esri                      | Official ArcGIS development guidance: requirements, authentication, and building with the ArcGIS SDKs and APIs. Includes the Esri MCP server for developer documentation.        | Plugin (global)                             | Automatically, with plugin updates                  |
| [Matt Pocock's skills](https://github.com/mattpocock/skills)                       | Matt Pocock               | General engineering workflow: design interviews (`/grill-with-docs`), specs, tickets, implementation, debugging, and handoffs. Works for any language or product.                 | Plugin (global)                             | Automatically, with plugin updates                  |
| [Val's skills](https://github.com/valdesrosier/skills)                             | Val                       | ArcGIS topics that Esri's skills do not cover yet, such as Arcade, Hub and popup HTML/CSS, Experience Builder widgets, and Custom Data Feeds.                                   | `npx skills` command (global)               | When you re-run the update command                  |

> [!NOTE]
> **What does "global" mean?** A **global** install puts the skills in your user profile, so they are available in every folder you open, including the Experience Builder folder in Exercise 3. A **project** install puts the skills inside one repository, so you have to install them again for each new project. This workshop uses global installs so you only set things up once.

### Esri developer agent skills

These are the skills you will lean on most for ArcGIS development. The two core skills apply to every ArcGIS project:

| Skill                                     | What it does                                                                                       |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `gather-arcgis-application-requirements`  | Helps Copilot ask the right questions about your ArcGIS app before it plans or writes code.        |
| `follow-arcgis-authentication-patterns`   | Helps Copilot choose and implement the right sign-in approach, such as OAuth or API keys.         |

The rest of the skills are named after the technology they cover. The ones we use in the workshop are:

| Skill                                        | Used in                    |
| -------------------------------------------- | -------------------------- |
| `build-with-arcgis-maps-sdk-for-javascript`  | Exercise 2                 |
| `build-with-calcite-design-system`           | Exercise 2                 |
| `build-with-arcgis-api-for-python`           | Extra Python exercise      |

Esri also publishes skills for ArcGIS REST JS, MapLibre, OpenLayers, CesiumJS, .NET, Flutter, Kotlin, Swift, Unity, and Unreal Engine. See the [Esri developer agent skills repository](https://github.com/Esri/esri-developer-agent-skills) for the full list.

### Matt Pocock's skills

These skills guide _how_ you work with an AI agent, no matter what you are building. The ones we use most are:

| Skill                         | What it does                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `/setup-matt-pocock-skills`   | One-time setup for each repository: issue tracker, triage labels, and where to save design docs.                  |
| `/grill-with-docs`            | Interviews you about what you want to build and writes down the design (`GLOSSARY.md` and decision records).      |
| `/implement`                  | Builds the design you agreed on.                                                                                   |
| `/to-spec` and `/to-tickets`  | Turn a settled design into a written spec, then into small, ordered tickets for bigger builds.                     |
| `/diagnosing-bugs`            | Runs a disciplined debugging loop instead of a plain "fix this."                                                  |
| `/handoff`                    | Writes a short handoff document so you can continue in a fresh chat without losing context.                       |

### Val's skills

Val's skills are a personal collection. The ArcGIS skills are:

| Skill                         | What it does                                                                                                                                   |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `arcgis-html-css`             | Writes paste-ready HTML and CSS for ArcGIS Hub text cards and Map Viewer popups, which strip or change ordinary web markup.                  |
| `arcade`                      | Writes Arcade expressions for the correct profile (popup, label, field calculation, attribute rule) and target version.                       |
| `exb-widget`                  | Builds Experience Builder Developer Edition custom widgets, matched to your exact Experience Builder version.                                  |
| `arcgis-custom-data-feeds`    | Builds ArcGIS Enterprise Custom Data Feeds providers that expose an external system as a feature service.                                     |
| `arcpy`                       | Writes ArcPy scripts and Python toolboxes (`.pyt`) for ArcGIS Pro.                                                                            |
| `python-notebook`             | Adds hosted ArcGIS Notebook runtime guidance and a safety check before destructive data operations. Supplements Esri's Python skill.          |
| `js-sdk`                      | Matches Maps SDK for JavaScript code to your target ArcGIS Online or Enterprise version and helps with 3.x, 4.x, and 5.x migrations. Supplements Esri's JavaScript skill. |
| `arcgis-docs-lookup`          | Looks up ArcGIS documentation beyond developers.arcgis.com, such as ArcGIS Pro and ArcGIS Enterprise docs, scoped to your version.            |

The collection also includes general skills such as `chronicle-protocol` (session checkpoints) and `demo-director` (demo planning).

[Back to Quick links](#quick-links)

## How Val's skills differ from Esri's skills

Both collections cover ArcGIS, but they are built for different jobs. **Esri's skills come first.** Val's skills fill gaps that Esri's skills and MCP server do not cover yet.

| Area                                 | Esri developer agent skills                                                                                               | Val's skills                                                                                                                                                                          |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Who maintains them**               | Esri, as part of the official ArcGIS agentic developer toolkit.                                                           | Val, as a personal collection. Not an official Esri product.                                                                                                                          |
| **Documentation source**             | The Esri MCP server for developer documentation, which covers developers.arcgis.com.                                     | developers.arcgis.com **plus** sources the MCP server does not cover, such as ArcGIS Pro, ArcGIS Enterprise, and Arcade documentation.                                              |
| **Maps SDK for JavaScript**          | `build-with-arcgis-maps-sdk-for-javascript` is the primary skill.                                                         | `js-sdk` is supplementary. It matches your code to a target ArcGIS Online or Enterprise version and helps with migrations between major versions.                                  |
| **ArcGIS API for Python**            | `build-with-arcgis-api-for-python` is the primary skill.                                                                  | `python-notebook` is supplementary. It adds hosted notebook runtime guidance and a guard before destructive operations, such as truncating or deleting hosted data.               |
| **Authentication and requirements**  | `follow-arcgis-authentication-patterns` and `gather-arcgis-application-requirements`.                                     | Not covered. Use Esri's skills.                                                                                                                                                       |
| **Experience Builder widgets**       | Not covered by the developer skills. Esri publishes a separate `arcgis-exb-widget-dev` skill in [Esri/arcgis-experience-builder-sdk-resources](https://github.com/Esri/arcgis-experience-builder-sdk-resources). | `exb-widget` covers custom widgets for Developer Edition and checks your exact Experience Builder version.                                                                         |
| **Arcade, Hub and popup HTML/CSS, Custom Data Feeds, ArcPy** | Not covered.                                                                                      | Covered by `arcade`, `arcgis-html-css`, `arcgis-custom-data-feeds`, and `arcpy`.                                                                                                     |
| **Updates**                          | Automatic through the plugin.                                                                                             | Pull-based. You run an update command when you want the latest version.                                                                                                              |

> [!IMPORTANT]
> When both collections apply to the same task, follow Esri's skill and treat Val's skill as extra guidance. The exercise prompts are written this way. For example, Exercise 2 asks Copilot to use `build-with-arcgis-maps-sdk-for-javascript` first and `js-sdk` only for extra checks.

[Back to Quick links](#quick-links)

## Which skill should I use?

You usually do not need to name a skill. Copilot reads each skill's description and loads the right one when your prompt matches. Naming a skill in your prompt is still helpful when you want to be sure it is used, which is why the exercise prompts do it.

| When you want to...                                                  | Reach for                                                                                                   |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Design something before building it                                  | `/grill-with-docs` (Matt Pocock) with `gather-arcgis-application-requirements` (Esri)                       |
| Look up official ArcGIS developer documentation                      | The Esri MCP server for developer documentation                                                             |
| Look up ArcGIS Pro, ArcGIS Enterprise, or Arcade documentation       | `arcgis-docs-lookup` (Val)                                                                                  |
| Add sign-in to an app                                                | `follow-arcgis-authentication-patterns` (Esri)                                                              |
| Build a Maps SDK for JavaScript app                                  | `build-with-arcgis-maps-sdk-for-javascript` (Esri), with `js-sdk` (Val) as a supplement                     |
| Write ArcGIS API for Python or a hosted notebook                     | `build-with-arcgis-api-for-python` (Esri), with `python-notebook` (Val) as a supplement                     |
| Build a Hub card or popup with HTML and CSS                          | `arcgis-html-css` (Val)                                                                                     |
| Build an Experience Builder custom widget                            | `exb-widget` (Val)                                                                                          |
| Fix a bug                                                            | `/diagnosing-bugs` (Matt Pocock)                                                                            |

[Back to Quick links](#quick-links)

## Choose your setup path

You can run Copilot in two places. Pick the one you chose in [Guide 02](02-coding-interface-and-repository.md#step-1-choose-your-coding-interface). You can set up both if you like. Every exercise has instructions for both paths.

| Path                                                                                  | Choose it if...                                                                                                   |
| ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [Guide 05: Set up your AI tools in Visual Studio Code](05-ai-tools-setup-vscode.md)   | You want Copilot Chat inside the editor where you view and preview your files.                                   |
| [Guide 06: Set up your AI tools in the GitHub Copilot app](06-ai-tools-setup-copilot-app.md) | You want a dedicated desktop app for agent sessions, with panels for changes, terminal commands, and previews. |

> [!NOTE]
> Plugins, skills, and MCP servers you install globally are shared between Copilot CLI, the GitHub Copilot app, and VS Code on the same computer. If you set up both paths, you do not need to install everything twice. Each guide tells you how to check.

Next: [Set up your AI tools in Visual Studio Code](05-ai-tools-setup-vscode.md) or [Set up your AI tools in the GitHub Copilot app](06-ai-tools-setup-copilot-app.md)
