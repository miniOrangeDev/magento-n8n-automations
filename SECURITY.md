# Security

- Never commit API keys, MCP tokens, Slack webhook URLs or Jira tokens. All workflows read secrets from n8n credentials.
- Protect webhook triggers with authentication (Basic Auth is preconfigured).
- Report vulnerabilities privately to miniOrange support rather than in a public issue.
