---
name: writer-non-oas-endpoint
description: >-
  Writes a docs.payu.in reference page for a PayU API that has no OpenAPI spec.
  Follows the Non-OAS endpoint rules and template: title, slug, Cards, environment,
  sample request and response tabs, parameter tables, and error accordions. Use
  when the user asks for a Non-OAS endpoint page, a postservice.php page, or a
  reference page that is not generated from an OpenAPI file. Use
  writer-non-oas-endpoint.
---

# Non-OAS API endpoint page

## Purpose

Create one reference page for an API that is not described by an OpenAPI file. The page matches the Non-OAS rules exactly.

## Read first

Read both files in this folder before drafting. Do not paraphrase them.

- [rules.md](rules.md) — structure and formatting. This file wins when it disagrees with the template.
- [template.md](template.md) — the page skeleton. Delete unused variant blocks. Do not leave `{{placeholders}}` or HTML comments in the published page.

Known mismatches, already decided by the rules file:

- Tab title is `Parameters and Description`, not `Parameter and Description`.
- The callout says "Parameters marked with `<RequiredStar />` are mandatory."
- The Environment table has a header row: `**Environment**` and `**URL**`.

## Inputs required

A JIRA requirement, pasted or fetched, that names:

- The action the endpoint performs (for the title and overview)
- HTTP method and path
- Test URL and production URL
- Request parameters, which are mandatory, types, and the hash formula when a hash is sent
- At least one success response body
- Error scenarios, or an explicit statement that errors are not in this ticket

If any of those are missing, stop and ask. Do not invent a parameter, a URL, a hash formula, or an error.

## Agentic workflow

1. State the skill in the first line: `Reading this as writer-non-oas-endpoint — say if that's wrong.`
2. Read `rules.md` and `template.md` in this turn.
3. Context check. Missing method, path, URLs, or parameters: stop.
4. Derive the title and slug from the rules. Title is action language and does not contain the word "API". Slug is lowercase keywords joined by hyphens, with no underscores. Example: "Check the Mandate Status" → `check-mandate-status`.
5. Write the page at `reference/<slug>.md` unless the ticket names a different path under `reference/`.
6. Fill the template from the ticket only. Remove the single-method block or the multi-method block, whichever does not apply. Remove object subsections the ticket does not have.
7. Request samples, in order: cURL, Java, Python, PHP, JavaScript, C#, Ruby. Use `curl`, `java`, `python`, `php`, `javascript`, `csharp`, `ruby`. Form bodies use cURL `--form`. JSON bodies use `--data-raw` and `Content-Type: application/json`. Values are realistic placeholders, not live keys and not `YOUR_VALUE_HERE`.
8. Mandatory request parameters use `<RequiredStar param="name" />`. Optional request parameters and every response parameter use backticks. Response tables do not use `RequiredStar` or the mandatory callout.
9. Hash description includes the formula from the ticket. If the ticket does not give the formula, stop and ask. Do not substitute the payment-hash string.
10. If the ticket has no error scenarios, ask. Do not write an Errors section from guesswork.
11. Set `updatedAt` to the current UTC time in ISO 8601 (`YYYY-MM-DDTHH:MM:SS.000Z`). Keep `hidden: true` in the frontmatter when the existing page has it, and on every page under `reference/Partner Integration/partner-payment-integration-apis/`. Do not add `title`, `excerpt`, `deprecated`, or `metadata` unless the ticket asks for them.
12. Do not add a Related pages, See also, or Next steps section unless the ticket requires it.
13. Do not add this page, or any Writer OS file, to a navigation file until the user confirms the page. Writer OS toolkit files stay outside `docs/`, `recipes/`, and `reference/`.
14. Show the page path, the slug, and the URL `https://docs.payu.in/reference/<slug>`. Ask the user to confirm the title and the mandatory parameter list. Stop. Do not commit or open a pull request unless the user asks in this conversation.

## Output

One reference page. No decisioning headings inside it. Internal notes, if you keep any, go in `writer-os/work/<slug>/` and are not added to `_order.yaml`.

## Anti-patterns

- The word "API" in the page title.
- A slug with underscores or with articles and prepositions left in (`a`, `an`, `the`, `of`, `for`, `in`, `and`, `or`).
- An endpoint card that shows a full URL. The card is the path only.
- Emojis inside Cards.
- A hyperlink in the Environment table. URLs stay in backticks.
- `RequiredStar` on a response parameter.
- An error accordion that is missing the JSON, the Reason, or the Recommended Fix.
- Code samples copied from another endpoint because this ticket did not include one.

## Handoff

**User (Publisher)** — decision: confirm the title, the slug, and the mandatory parameter list before the page is added to `reference/_order.yaml` or opened as a pull request.

## Frameworks applied

WR-1, WR-2, WR-4. The Non-OAS rules file is the page contract for this skill.
