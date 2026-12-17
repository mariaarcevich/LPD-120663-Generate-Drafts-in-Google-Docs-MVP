# Generate Drafts in Google Docs · MVP (LPD-120663)

Clickable prototype of the MVP of the **Generate Drafts in Google Docs** agent, part of the initiative LPD-120660 (AI-assisted content lifecycle for marketing teams).

From one task or subtask of a project in Liferay CMS, the AI writes one Google Doc per subtask that needs text. Each doc is laid out like the target content structure (a section per content, a row per field), saved in `My Drive › Project › Task`, and linked to its subtask, so teams and agencies can collaborate in Google Docs. The text comes back to Liferay later through the unstructured to structured content agent.

Flows (bottom-left picker):
- **Draft a Task in Google Docs**: Landing Page. The AI links the Google account first.
- **Google Account Linked, No Structure**: Email Sequence. There is no Email structure, so the doc uses Title and Body.

Live: https://mariaarcevich.github.io/LPD-120663-Generate-Drafts-in-Google-Docs-MVP/
