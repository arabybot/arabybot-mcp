# ArabyBot: WhatsApp Business skills for AI assistants

Two skills that help an assistant with WhatsApp Business, in Arabic and English. They come from [ArabyBot](https://arabybot.com/?lang=en), a business messaging platform from Cairo and a Meta Business Partner.

| Skill | What it is for |
| --- | --- |
| [write-whatsapp-template](skills/write-whatsapp-template/SKILL.md) | A message template that follows Meta's rules: the right category, variables, samples and buttons. It also explains why a template was refused. Works with any WhatsApp Business API provider |
| [send-whatsapp-from-your-code](skills/send-whatsapp-from-your-code/SKILL.md) | Order messages, reminders and one-time codes from Node.js, Python, PHP or n8n, without sending twice. For developers who use the ArabyBot API |

## Try it

- "Write a WhatsApp template in Egyptian Arabic that confirms a cash-on-delivery order, with a button to confirm and one to cancel."
- "Meta moved my shipping template to marketing. Here is the text: what is wrong with it?"
- "Add WhatsApp verification codes to the sign-up form of this Node.js app."

## What the plugin runs and sends

- It installs no program, runs no script and connects to no server. It is text that the assistant reads.
- It collects nothing and keeps nothing.
- Writing templates needs no account. The code from the second skill runs on your own server and needs an ArabyBot account and a key, which stays in your server's environment and never goes into the chat.

ArabyBot is a paid service: [plans and prices](https://arabybot.com/pricing?lang=en) · [privacy policy](https://arabybot.com/privacy?lang=en) · [terms](https://arabybot.com/terms?lang=en) · [developer documentation](https://arabybot.com/developers?lang=en). Meta decides on every template, and charges for template messages by the recipient's country.

## Install

In Claude Code:

```
/plugin marketplace add arabybot/arabybot-mcp
/plugin install arabybot@arabybot-skills
```

In Gemini CLI: `gemini extensions install https://github.com/arabybot/arabybot-mcp`

In other apps, copy the folders inside [skills](skills) to the skills folder of the app. For OpenCode that is `~/.config/opencode/skills/`.

## Managing an ArabyBot account from an assistant

That is a separate connector, which the ArabyBot team opens on an account on request. Its address, its limits and how to connect are in [CONNECTOR.md](CONNECTOR.md). This plugin does not include it and does not need it.

## Help

Write to support@arabybot.com or open an [issue](https://github.com/arabybot/arabybot-mcp/issues). For a security problem, see [SECURITY.md](SECURITY.md).

---

## بالعربي

مهارتين لأي مساعد ذكي بيقرا Agent Skills، ومن غير أي ربط أو تسجيل:

- **كتابة قالب واتساب** ماشي على قواعد ميتا: النوع الصح، والمتغيرات، والأمثلة، والأزرار. وبتقولك القالب اترفض ليه.
- **إرسال واتساب من الكود بتاعك**: رسايل الطلبات والتذكير وأكواد التأكيد، من غير ما الرسالة تتبعت مرتين. ودي للمبرمجين اللي عندهم حساب عربي بوت.

موصل إدارة الحساب منفصل عنهم، وبيتفتح بطلب من فريق عربي بوت. الشرح: https://arabybot.com/claude-chatgpt

## License

The documentation and skills in this repository are under the [MIT License](LICENSE). The ArabyBot service itself is governed by its [terms](https://arabybot.com/terms?lang=en).
