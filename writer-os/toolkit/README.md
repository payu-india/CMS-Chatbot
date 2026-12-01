# Writer OS toolkit — Non-OAS API endpoint page

Use this when a JIRA ticket asks for a reference page and there is no OpenAPI file.

The toolkit files are not docs pages. They are not listed in `_order.yaml` or `_readme.yaml`.

| File | What it is |
|---|---|
| `.cursor/skills/writer-non-oas-endpoint/SKILL.md` | When the agent runs this page type |
| `.cursor/skills/writer-non-oas-endpoint/rules.md` | The page rules, copied as given |
| `.cursor/skills/writer-non-oas-endpoint/template.md` | The page skeleton, copied as given |
| `writer-os/prompts/non-oas-endpoint.md` | The prompt to paste into an agent |

Start an agent with:

```text
Run prompt non-oas-endpoint.
Issue: DOC-123
```

The rules file wins where the template differs: the tab title is `Parameters and Description`, the callout says "are mandatory", and the Environment table has an Environment / URL header row.
