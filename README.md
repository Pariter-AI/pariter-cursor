# Pariter for Cursor

Pariter is a rules guard for apps built with coding agents. Your agent writes the app's rulebook: each business rule in plain words, such as who can see whose data, who can change what and how money is counted, linked to the line of code that enforces it, or flagged when nothing does. The rulebook lives in your repo as `RULES.md` and `.pariter/rules.json`.

## Install

Install this plugin from the Cursor Marketplace, or add the server yourself:

```json
{ "mcpServers": { "pariter": { "url": "https://pariter.ai/api/connector" } } }
```

Then ask your agent to "set up Pariter for this repo". It signs you in, writes the rulebook, connects GitHub and proves one alert.

## What your agent can do

- Show where setup stands for each repo and the next step.
- Write the rulebook from your code and list the rules nothing enforces.
- Self-check a change against the rulebook before you commit it.
- Connect one GitHub repo through Pariter's read-only GitHub App.
- Prove one alert on a throwaway test branch.
- List every push in the last 30 days that broke a rule.

Pariter never writes to your repo, never deploys your app and never calls your live site.

Free: the rulebook, the self-check and one setup proof alert per account.

## Links

- Docs: https://pariter.ai/docs
- Privacy: https://pariter.ai/privacy
- Terms: https://pariter.ai/terms
- Support: hello@pariter.ai

## License

MIT
