# Generate Drafts in Google Docs · MVP (LPD-120663)

Clickable prototype of the MVP of the **Generate Drafts in Google Docs** agent, part of the initiative LPD-120660 (AI-assisted content lifecycle for marketing teams).

The agent works on its own (**Draft in Google Docs** in a task's actions menu) or together with Generate Drafts in Liferay: after **Complete Task**, the person chooses a space or Google Drive. In Google Drive, the AI links the person's Google account the first time, then writes one Google Doc per content, laid out like its content structure (a row per field), in `My Drive › Project › Task`, linked to its subtask and to the project. Same rules as in a space: a content without a structure → Basic Content or leave it out. The text comes back to Liferay later through the unstructured to structured content agent.

Flows (bottom-left picker):
- **From Complete Task**: Landing Page. Paula chooses Google Drive and links her account.
- **Draft in Google Docs**: the agent on its own, straight to Google Drive.
- **A Content Without a Structure**: Email Sequence. The AI asks Basic Content or leave it out.

Live: https://mariaarcevich.github.io/LPD-120663-Generate-Drafts-in-Google-Docs-MVP/
