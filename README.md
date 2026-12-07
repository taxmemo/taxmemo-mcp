# TaxMemo MCP connector

Research and interpretation of mainland China tax law inside Claude, ChatGPT and Gemini. Every answer cites the official documents it relies on, with document number, issue date and in-force status.

**Connector URL:** `https://taxmemo.ai/mcp`

- Transport: Streamable HTTP
- Auth: OAuth 2.1 with dynamic client registration (PKCE S256). Sign in with your TaxMemo account.
- Website: https://taxmemo.ai
- Setup guide with screenshots: https://taxmemo.ai/connectors.html

## Tools

| Tool | What it does |
|---|---|
| `ask_china_tax` | Answers a China tax question (VAT, CIT, IIT, stamp duty, land VAT, tax administration, invoicing and more) with cited official sources and their in-force status. |
| `search_china_tax_cases` | Finds Chinese court decisions on a tax issue and summarizes how courts ruled. Can exclude cases already returned to find more. |
| `lookup_tax_treaty` | Returns China's tax treaty withholding rates (dividends, interest, royalties) and key provisions for a given jurisdiction. |
| `account_status` | Shows your plan and remaining allowance. |

TaxMemo covers mainland China tax law only. It does not cover U.S. or other countries' domestic tax law.

## Add it to your assistant

### Claude
1. Open **Settings → Connectors → Add custom connector**.
2. Name: `TaxMemo`. URL: `https://taxmemo.ai/mcp`.
3. Click **Connect**, sign in to TaxMemo and allow access.
4. In a chat, enable TaxMemo from the tools menu and ask a China tax question.

### ChatGPT
1. Open **Settings → Apps & Connectors** and add a custom connector (developer mode may need to be on for your plan).
2. Connector URL: `https://taxmemo.ai/mcp`, authentication OAuth.
3. Sign in to TaxMemo and allow access, then select TaxMemo in a chat.

### Gemini
1. Open **Settings → Connected Apps** (or **Personal Intelligence**) **→ Custom apps → Add a custom app**.
2. URL: `https://taxmemo.ai/mcp`.
3. Sign in to TaxMemo and click **Allow**.
4. Type `@TaxMemo` in a prompt to use it.

Gemini Enterprise workspaces: your admin adds the connector for the organization.

Menu names change from time to time; the current steps are kept at https://taxmemo.ai/connectors.html.

## Example prompts

- "Is a non-resident enterprise's gain on transferring equity in a Chinese company subject to withholding tax? Cite the rules."
- "What VAT rate applies to software services provided by a general taxpayer, and is there a refund policy?"
- "Find court decisions on whether late-payment surcharges can exceed the tax owed."
- "What is the dividend withholding rate under the China–Singapore treaty?"

## Account and usage

- A free TaxMemo account is required. Each question asked through the connector uses your account allowance, the same as asking on taxmemo.ai.
- Plans and allowances: https://taxmemo.ai/#pricing
- Disconnect any time from your assistant's connector settings; you can also sign out of connected apps from your TaxMemo account page.

## Disclaimer

TaxMemo provides research and interpretation of published law for information purposes. It is not legal or tax advice. Confirm important positions with a qualified adviser and the local tax authority.

## Contact

support@taxmemo.ai · https://x.com/TaxMemoAI

© Galvea LLC
