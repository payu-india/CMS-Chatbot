---
id: non-oas-endpoint
skill: writer-non-oas-endpoint
title: Non-OAS API endpoint page
---

# When to use

A JIRA ticket asks for a reference page for an API that has no OpenAPI file. Start an agent with this prompt. You confirm the title and the mandatory parameters before the page is published.

# Fill in

- `{{issue_key}}` — JIRA key, such as DOC-123
- `{{ticket_body}}` — the requirement, including method, path, test URL, production URL, parameters, and samples

# Prompt

```text
Using writer-non-oas-endpoint:

Create the Non-OAS API endpoint page for {{issue_key}}.

{{ticket_body}}

Read .cursor/skills/writer-non-oas-endpoint/rules.md and template.md before you write.
Follow rules.md when it disagrees with the template.
Do not invent parameters, URLs, hash formulas, or errors.
Do not commit unless I ask.
Reply with the file path, the slug, and the mandatory parameter list.
```
