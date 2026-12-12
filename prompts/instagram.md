# Instagram, analytics, and WhatsApp

Paste one block after `whoami` succeeds. The pages these match:

- https://hubneura.com/engines/instagram-mcp
- https://hubneura.com/engines/instagram-analytics
- https://hubneura.com/engines/whatsapp-mcp

## Publish or schedule Instagram

```text
Call whoami, then social_accounts. List the Instagram rows only. If the tool returns none, say the account is not connected. Do not invent a username.

Call social_posts with platform instagram and status scheduled. For each row give the uid, when, and the text the tool returned.

I want this caption on Instagram tomorrow at 10:00 in my timezone. Call social_post with platform instagram, the account_id from social_accounts, when set to that time, and the caption. Do not pass confirm_code. Show me the preview and stop.
```

Approve in your next message, then:

```text
I approve the preview you just showed. Call social_post again with the same platform, account_id, caption, when, and media_url, plus the confirm_code. Do not change the caption.
```

## Read Instagram analytics

```text
Call instagram_analytics with days 14. Repeat in_plain_words. Do not add a number that is not in the result.

If a list is empty, or when_online.available is false, say Instagram did not return that section. Do not fill the gap with an estimate. Do not name individual followers. The tool does not return their names.
```

## WhatsApp inbox and one message

```text
Call list_conversations. List only the threads the tool returned.

Call list_templates. Give the name, language, and review status. Do not submit anything.

Call delivery_summary with days 7. Repeat in_plain_words. Do not add phone numbers.

Draft a reply, then call send_message with channel whatsapp. Do not pass confirm_code. Show me the preview and stop.
```

`list_templates` does not send a template. A WhatsApp template is still sent from the workspace. Instagram and Facebook DMs use `send_message` with `channel` set, and Meta still enforces the 24-hour window.
