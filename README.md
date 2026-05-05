# Sheets Finance Model

Pulls the latest actuals into the model, compares against forecast, and calls out which line items are drifting — and why.

## Prerequisites
- A Google account with access to the finance model spreadsheet (you'll authorize Google Sheets via OAuth)
- A Slack workspace where you can install the agent's bot and invite it to one or more channels

<table>
  <tr>
    <td><strong>CHANNELS</strong></td>
    <td><code>slack</code> · <code>cron</code> — Monday 8am PT</td>
  </tr>
  <tr>
    <td><strong>CONNECTORS</strong></td>
    <td><code>google-sheets</code></td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <br />
      <a href="https://valet.dev/deploy?from=github.com/valet-agents/sheets-finance-model">
        <img src="https://raw.githubusercontent.com/valet-agents/sheets-finance-model/main/.github/deploy-button.svg" alt="Deploy Agent →" height="40" />
      </a>
      <br /><br />
    </td>
  </tr>
</table>
