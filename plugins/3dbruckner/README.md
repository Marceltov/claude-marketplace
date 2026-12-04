# 3dbruckner

Skills for 3D Bruckner's order flow, used with the claude.ai connectors **NoticeBox**, **Rechnungen 3D Bruckner** (Invoice Ninja) and **MailFlow**. No MCP server of its own.

```bash
/plugin marketplace add Marceltov/claude-marketplace
/plugin install 3dbruckner@marceltov
```

| Skill | Step |
| --- | --- |
| `angebot-erstellen` | A request in NoticeBox: its file links, then, with the slicer's grams and time, the case to `angebot` and the bridge's draft quote filled |
| `angebot-mail` | The quote's email from Invoice Ninja's template plus one paragraph for the order, ready to paste; follow-ups as MailFlow drafts |
| `auftrag-angenommen` | An accepted quote: approved if it came by email (after a yes), the request closed as `angenommen`, print-bridge's invoice draft checked |
| `mail-beantworten` | 3D Bruckner's MailFlow inbox: what needs an answer, the order's context, answers as MailFlow drafts |
| `druck-fertig` | A finished print: the invoice draft checked against what was printed, its email drafted from "Dein Druck ist fertig" |

The rules all four share (right company, admin links only, nothing reaches a customer without a yes) are in [`references/rules.md`](references/rules.md).
