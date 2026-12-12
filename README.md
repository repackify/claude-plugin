# Repackify for Claude

Find industrial packaging, check Repackify market prices, and prepare quote requests in Claude. The Buy Packaging skill helps you specify what you need, compare listings and estimates, and review a request before submission.

Public listings and national and state benchmarks are available without signing in. Connect a Repackify account to submit requests or work with the orders, quotes, and listings your role permits. The connector uses Repackify OAuth for account tools.

- [Setup guide](https://www.repackify.com/resources/using-repackify/connect-claude)
- [Support](https://www.repackify.com/contact)
- [Privacy](https://www.repackify.com/privacy-policy)
- [License](LICENSE)

Customers and Repackify teammates use the same connection. Sign in with your own account and refresh the tools after changing accounts. Claude only sees the actions your role allows. Review the details before confirming a change.

## Add in Claude as a connector

In Claude's connector settings, choose **Add custom connector** and enter `https://actions.repackify.com/api/mcp`.

- **Authentication:** choose **Sign in when needed**. Claude preselects **No sign-in** because browsing works without an account; left there, Claude never offers sign-in and the account tools stay closed. The first time you ask for something on your account, Claude asks you to sign in to Repackify.
- **Request headers:** leave empty. The connector needs none.

## Install in Claude Code

```text
/plugin marketplace add repackify/claude-plugin
/plugin install repackify@repackify
```
