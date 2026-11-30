# Biofoundry Workbench

**Plan an experiment, reuse what your team already knows, and leave the evidence in a lab notebook.**

**English** · [한국어](README.ko.md) · [Download for Windows](https://github.com/sblabkribb/biofoundry-workbench/releases/latest) · [Watch the chapter videos](https://sblabkribb.github.io/biofoundry-workbench/)

## Start here

Install the Windows x64 app and open a vault. Choose **Open existing folder** to use an existing labnoteO vault, or **Create a new vault** to follow along in a test folder. You can create notes and select references as soon as the vault opens.

### Connect your AI account

Workbench v0.1.5 can use your ChatGPT or Google account in chat without entering a model API key in the app.

1. Open **Settings › Integrations › External agents**. Turn on the agent you want and choose **Install** if the app offers it. The Codex and Claude Code integrations require Node.js 22 or later.
2. Set up the agent using the instructions below, then choose **Test connection** in Workbench.
3. In the chat composer, open **Workbench (built-in)** and select your agent. Use the adjacent model menu to choose among the models that agent makes available.

| Agent in Workbench | How to connect |
| --- | --- |
| **Codex (ChatGPT)** | Install the Codex CLI if needed, run `codex login` in a terminal, and sign in with your ChatGPT account. Usage follows your account's Codex limits. [Codex CLI guide](https://developers.openai.com/codex/cli/) |
| **Antigravity (Gemini)** | Install Google's Antigravity CLI and run `agy acp --login` in a terminal to sign in with Google. Restart Workbench if it cannot find a newly installed CLI. [Google sign-in guide](https://antigravity.google/docs/ide/extensions/acp/#authentication) |
| **Claude Code** | Set the Windows environment variable `ANTHROPIC_API_KEY` before launching Workbench. Anthropic restricts Claude subscription sign-in to approved integrations. |

To use a provider API key with **Workbench (built-in)**, add it in **Settings › Integrations › AI provider**.

## Walkthrough · Hand off a plate-reader review

You are picking up a plate-reader review from a colleague. Create an experiment for the handoff, fill in its Workflow and Unit Operation, then bring the sample, previous decisions, and sources into the same project. The Workbench notebook scenes use an example vault and synthetic records.

The BF Workflow, PartBank, and RAPID chapters show the official services inside Workbench. English captions guide you through the controls shown on each site.

https://github.com/user-attachments/assets/ddb31d77-fb4a-4948-9f29-a07b45768989

[Full walkthrough MP4](docs/media/walkthrough/en/walkthrough.mp4) · [Watch online by chapter](https://sblabkribb.github.io/biofoundry-workbench/)

[Start a project](#1-start-a-project-and-experiment) · [Build the Workflow](#2-build-the-workflow-and-unit-operation) · [Find a PartBank record](#3-find-the-partbank-reference) · [Use a lab sample](#4-use-the-lab-sample-in-a-note) · [Reuse another chat](#5-reuse-another-workflow-chat) · [Attach selected text](#6-attach-selections-from-a-note-and-chat) · [Bring in a browser result](#7-bring-a-browser-result-into-chat) · [Check BioModel Portal](#8-check-biomodel-portal) · [Cite a RAPID run](#9-cite-an-existing-rapid-run)

### 1. Start a project and experiment

Choose **New project** in the sidebar and name it after the work. Expand the project and choose **New experiment**. Workbench opens the experiment's README note in the right panel. Use **New chat in this project** when you want a conversation that belongs to that project.

https://github.com/user-attachments/assets/19e38783-6c9d-4161-a3f1-965105342d4e

[MP4](docs/media/walkthrough/en/01-project.mp4)

### 2. Build the Workflow and Unit Operation

In the experiment note, choose **Add workflow**, pick a catalog entry, and give it a name. Open that Workflow and choose **Add UO** to create a Unit Operation for a specific step. For the walkthrough, the step is reviewing a saved instrument report.

To bring your team's templates in, use **Settings › Integrations › Research services › bfworkflow**. Choose the server or desktop app and save its API key. From **Ctrl+P**, run **Sync catalogs from bfworkflow** and review the changes. Use **Create notes from a bfworkflow design** and **Use the notes saved in bfworkflow** to bring existing notes into the experiment. [Open bfworkflow](https://workflow.kbiofoundry.kr/)

**Look up a Unit Operation in the browser.** Open a **New browser tab** in the right panel and choose the **bfworkflow** shortcut. On the dashboard, choose **Unit Operations** and search for its name or ID. The video uses `Liquid Handling`. [Open BF Workflow](https://workflow.kbiofoundry.kr/)

https://github.com/user-attachments/assets/dc31d642-4a68-4ba2-b018-ee8f15256757

[MP4](docs/media/walkthrough/en/02-workflow.mp4)

### 3. Find the PartBank reference

**Register the sample in the vault.** Set your **partbank server** or **partbank desktop app** address and API key under **Settings › Integrations › Research services › partbank**, then set **Connection to search**. Open **Samples › partbank**, search for the record, and choose **Import as sample**. PartBank issues keys under **Profile › API Keys**. [Open PartBank](https://partbank.kbiofoundry.kr/)

**Bring a source into the chat.** Open a **New browser tab** and choose **PartBank**. The video highlights the **Registry Overview** heading and uses **Attach selected text** in the browser toolbar. For a specific record, open it and select its KID. When Workbench recognizes the KID, **Insert into note › Insert as sample reference (PartBank)** keeps the reference in the notebook. [Open PartBank](https://partbank.kbiofoundry.kr/registry/overview)

https://github.com/user-attachments/assets/975ef636-3b8d-41df-99e6-df0d936e95af

[MP4](docs/media/walkthrough/en/03-partbank.mp4)

### 4. Use the lab sample in a note

With the Workflow note open, accept the **Insert** prompt after registering the sample. To reuse it later, right-click the sample in **Samples** and select **Insert reference**. Workbench records the sample ID and alias in the note.

https://github.com/user-attachments/assets/ffae2c6d-017a-441d-b62d-a2d88718eacd

[MP4](docs/media/walkthrough/en/04-sample.mp4)

### 5. Reuse another Workflow chat

Open a new project chat and type **@** or select **+**. Choose the earlier conversation from **Conversations**. You can also attach the relevant Workflow or Unit Operation. Check the chips above the composer before sending your question.

https://github.com/user-attachments/assets/9e0eb2d7-a8df-44d7-aa96-7add3b46dd3b

[MP4](docs/media/walkthrough/en/05-reuse.mp4)

### 6. Attach selections from a note and chat

Highlight the specific paragraph in the note and choose **Attach selected text**. Repeat with a passage in a chat message. Workbench puts each selected passage in the composer so you can ask about those details together.

https://github.com/user-attachments/assets/7ca46dc1-24e8-4381-a6ed-a65bce5a4ff0

[MP4](docs/media/walkthrough/en/06-selection.mp4)

### 7. Bring a browser result into chat

Open the saved report in a Workbench browser tab. Select the relevant passage and use **Attach selected text**, or use **Ctrl+Shift+S** to pick an element or area. Choose **Insert into note** if you want to save the selected result with its source link.

https://github.com/user-attachments/assets/c288282c-1e8b-4484-90af-9b604a84bb3c

[MP4](docs/media/walkthrough/en/07-browser.mp4)

### 8. Check BioModel Portal

Open **Settings › Integrations › External MCP servers › BioModel Portal**. Use **Save token** with your KBF sign-in token and select **Test connection**. The check reports the server and tool count for your account. Browse the model catalog after signing in to the portal. [Open BioModel Portal](https://biomodel.kbiofoundry.kr/)

https://github.com/user-attachments/assets/fedc8b44-da8d-46f0-930a-9898092172b1

[MP4](docs/media/walkthrough/en/08-biomodel.mp4)

### 9. Cite an existing RAPID run

Open **RAPID** in a Workbench browser tab and select **Monitor** to see the run selector and status fields. In your own review, open the run you want to cite and select its ID. When Workbench recognizes it, **Insert into note › Insert RAPID run** saves the ID and source. To connect the RAPID MCP server, use **Settings › Integrations › External MCP servers › RAPID** and select **Test connection** after saving your key. [Open RAPID](https://rapid.kbiofoundry.kr/)

https://github.com/user-attachments/assets/eaecd4bd-a301-40f3-ac19-72a0f40a7f33

[MP4](docs/media/walkthrough/en/09-rapid.mp4)

## Everyday controls

| When you want to… | In Workbench |
| --- | --- |
| Change how you connect to AI | [Connect your AI account](#connect-your-ai-account). |
| Keep a note visible beside chat | Leave it in the right tab panel or use the tab's pop-out button to open a separate window. |
| Review an agent's proposed edit | Read the approval card before applying the edit. Complete any requested form in chat. |
| Show the desktop pet | Use **Settings › Assistant › Show assistant**. In v0.1.5 the pet uses the active chat's AI connection and model. |
| Apply an update | Workbench downloads a release in the background. Click **Update** in the status bar when it is ready. |

## Credits

Built on [labnoteO Desktop](https://github.com/sblabkribb/labnoteo-desktop). [Notices](NOTICE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
