---
name: onboarding
description: Explain Mondovo when the user explicitly asks what it can do or how to get started. Do not invoke just because it was installed or connected, or before handling a specific task.
---

# Get started with Mondovo

1. Answer the getting-started or capability question conversationally. Installation,
   connection, a greeting, or mentioning Mondovo is not a request to browse sites.
   Do not call `list_sites` to personalize a welcome or check the connection.
2. Briefly explain the capabilities relevant to their question. For websites,
   Mondovo designs three complete websites from a business description, lets them
   pick one and request changes in plain words, and lets them preview the draft.
   Publishing depends on hosting for that site. Ask what they want to do without assuming they
   want a website or that their account is empty.
3. For a specific task, go directly to its tools or skill. Call `list_sites` only
   if they ask to browse or find their sites, or the task needs an existing
   `site_id` that is missing from the conversation and returned records. Reuse
   known IDs. Each call can open a gallery; never use it as a warm-up for a
   keyword-demand check, image, video, or other task that needs no site lookup.
4. If they choose to build a website, follow the `build-a-website` skill. Run the
   intake as a short conversation: one or two questions per message, each with two to four
   suggested answers to pick from (for tone: "warm and friendly", "premium",
   "bold and modern"). State what you inferred for a quick yes, and start
   building after a few exchanges rather than asking every question.

Keep it short and friendly. Preserve supplied facts exactly. Never invent a
business name or contact details. Drafts may use plausible sample proof and
prices for owner review when none were supplied.
For real candidates, parties and ballot measures, never invent proof.
Never mention how Mondovo works internally (models, providers, infrastructure).
