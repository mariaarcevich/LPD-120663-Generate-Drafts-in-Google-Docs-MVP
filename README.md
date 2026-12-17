# Generate Drafts in Google Docs · MVP (LPD-120663)

Clickable prototype of the MVP of the **Generate Drafts in Google Docs** agent, part of the initiative LPD-120660 (AI-assisted content lifecycle for marketing teams).

The person can ask for it directly in the chat ("Write the drafts for the Landing Page task in Google Drive"), and the AI goes straight to Google Drive. Otherwise it all starts from **Complete Task** on one task or subtask, and the person chooses in the chat where the drafts go: a space or Google Drive. In Google Drive, the AI links the person's Google account the first time, then writes one Google Doc per content, laid out like its content structure (a row per field), in `My Drive › Project › Task`, linked to its subtask and to the project. Same rules as in a space: a content without a structure → Basic Content or leave it out. The text comes back to Liferay later through the unstructured to structured content agent.

Flows (bottom-left picker):
- **Complete a Task in Google Drive**: Landing Page. Paula chooses Google Drive and links her account.
- **Google Account Already Linked**: Landing Page, no sign-in step.
- **Ask in the Chat**: the prompt asks for Google Drive, so the AI doesn't ask where.
- **A Content Without a Structure**: Email Sequence. The AI asks Basic Content or leave it out.

Live: https://mariaarcevich.github.io/LPD-120663-Generate-Drafts-in-Google-Docs-MVP/
