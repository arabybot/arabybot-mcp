# ArabyBot connector for Claude and ChatGPT (MCP)

Run your [ArabyBot](https://arabybot.com/?lang=en) account from an AI assistant. Ask in the chat for what you usually do in the ArabyBot dashboard — a new WhatsApp template, a broadcast, a conversation flow, comment replies, a product in the store, or following up orders — and it runs in your own account, as you.

ArabyBot hosts the server. This repository holds its documentation, its registry entry and two [WhatsApp skills](#skills).

| | |
| --- | --- |
| **Address** | `https://app.arabybot.com/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with dynamic client registration and PKCE. You sign in on ArabyBot's own page; no key or password is pasted into the assistant. |
| **Official MCP registry** | `com.arabybot/arabybot` |
| **Access** | Opened on an ArabyBot account on request from the ArabyBot team. |
| **Documentation** | https://arabybot.com/claude-chatgpt?lang=en |

## Connect

1. **Ask for it to be opened.** Message the ArabyBot team at support@arabybot.com to open the connector on your account.
2. **Add the connector** in your assistant, with the address `https://app.arabybot.com/mcp`:
   - **Claude:** Settings → Connectors → *Add custom connector*.
   - **ChatGPT:** Settings → Apps → add an app with the same address.
   - **Claude Code:**
     ```bash
     claude mcp add --transport http arabybot https://app.arabybot.com/mcp
     ```
   - **Other MCP clients** that support remote servers with OAuth:
     ```json
     { "mcpServers": { "arabybot": { "type": "http", "url": "https://app.arabybot.com/mcp" } } }
     ```
3. **Sign in and allow.** The usual ArabyBot sign-in page opens, with the same WhatsApp verification. Then press *Allow*.

## What you can ask for

- **WhatsApp:** create, edit and sync message templates; send a template in a chat; broadcasts and their schedule.
- **Conversation flows:** build a flow on WhatsApp, Messenger or Instagram from a description of its steps, plus keywords and welcome messages.
- **Comments:** the reply rules for Facebook, Instagram and TikTok comments.
- **AI:** the AI agents, where they answer, and the knowledge base they answer from.
- **The store:** products, orders and their status, order confirmation, store notifications and abandoned carts.
- **Ads:** your Facebook and Instagram campaigns and their results.
- **The account:** the team, the settings, and reading the inbox and the reports.

Every tool says whether it only reads (`readOnlyHint`) or changes something, so your assistant can ask you before a change.

## What stays in your hands

Paying and changing the plan, connecting a Facebook page, an Instagram account, a WhatsApp number, a TikTok account or a store, uploading files, the password, and deleting the account or the store are done in the ArabyBot dashboard or app. The connector gives you the link to the right page.

## Security and data

- **Your account only.** Every call acts as you, on your account. Your plan, your role on the team and your balance are checked on every call.
- **Asked twice.** Anything that reaches many people, goes public, costs balance or cannot be undone first answers with what will happen, and runs only after your yes.
- **Limits.** 60 calls a minute per connection. A connection unused for 90 days ends by itself.
- **What reaches ArabyBot.** The tool calls only, not your whole conversation with the assistant.
- **Disconnect** from the «Claude and ChatGPT» page of your ArabyBot account. It stops from the very next call.

[Privacy policy](https://arabybot.com/privacy?lang=en) · [Terms](https://arabybot.com/terms?lang=en) · [Developer APIs](https://arabybot.com/developers?lang=en)

## Skills

Two skills for any AI app that reads [Agent Skills](https://agentskills.io/). They need no connection to ArabyBot, and the first works with any WhatsApp Business API provider.

| Skill | What it is for |
| --- | --- |
| [write-whatsapp-template](skills/write-whatsapp-template/SKILL.md) | A template Meta approves the first time: category, variables, samples and buttons, in Arabic or English |
| [send-whatsapp-from-your-code](skills/send-whatsapp-from-your-code/SKILL.md) | Order messages, reminders and one-time codes from Node.js, Python, PHP or n8n, without sending twice |

In Claude Code:

```
/plugin marketplace add arabybot/arabybot-mcp
/plugin install arabybot@arabybot-skills
```

In Gemini CLI: `gemini extensions install https://github.com/arabybot/arabybot-mcp`

In OpenCode: copy the folders inside [skills](skills) to `~/.config/opencode/skills/`

In other apps: `npx skills add arabybot/arabybot-mcp`

## Support

support@arabybot.com

---

## بالعربي

موصل عربي بوت بيخليك تدير حسابك من كلود أو شات جي بي تي: قوالب واتساب، والإذاعات، ومسارات المحادثة، والردود على التعليقات، والمتجر والطلبات، والوكلاء الأذكياء. بتكتب طلبك في المحادثة بلغتك، وهو بينفذه في حسابك.

- العنوان: `https://app.arabybot.com/mcp`
- بيتفتح على حسابك بطلب من فريق عربي بوت.
- الشرح كامل: https://arabybot.com/claude-chatgpt

## License

The documentation and skills in this repository are under the [MIT License](LICENSE). The ArabyBot service itself is governed by its [terms](https://arabybot.com/terms?lang=en).
