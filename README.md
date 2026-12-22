# Generate Drafts in Google Docs · MVP (LPD-120663)

> **Concept prototype, subject to change.** This is a design exploration, not a product commitment: features, names and flows may change or never ship. All data shown is fictitious.

Clickable prototype of the MVP of the **Generate Drafts in Google Docs** agent, part of the initiative LPD-120660 (AI-assisted content lifecycle for marketing teams).

The person can ask for it directly in the chat ("Write the drafts for the Landing Page task in Google Drive"), and the AI goes straight to Google Drive. Otherwise it all starts from **Assist with this Task** (or **Assist with this Subtask**) on one task or subtask, and the person chooses in the chat where the drafts go: a space or Google Drive. Structures only apply in a space. In Google Drive there are none: the AI picks the Google file that fits what each subtask asks (a Google Doc for copy, a Google Sheet for many short items such as ads or posts, Google Slides for a presentation). It links the person's Google account the first time, then creates the files in `My Drive › Project › Task`, and comments on the task and its subtasks with the links (posted as the person, labelled AI Generated): that comment is the only link between the files and the task, they are not added to Assets. The text comes back to Liferay later through the unstructured to structured content agent.

Every question in the chat is a decision card: the suggested options first and, last, a field to type another answer.

Flows (bottom-left picker):
- **Assist with a Task in Google Drive**: Landing Page. Paula chooses Google Drive and links her account.
- **Google Account Already Linked**: Landing Page, no sign-in step.
- **Ask in the Chat**: the prompt asks for Google Drive, so the AI doesn't ask where.
- **A Task That Needs a Presentation**: Campaign Kickoff. A Google Slides presentation for the stakeholders and a Google Doc for the creative brief.

Live: https://mariaarcevich.github.io/LPD-120663-Generate-Drafts-in-Google-Docs-MVP/
