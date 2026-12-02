# Allim for AI Assistants

Connect Allim to your AI assistant and manage your shopping lists by just asking. Allim reminds you to buy things when you're near the store that sells them. With the connector, your assistant can put items on the right store, turn meal plans into lists, and check off what you bought. Every change shows up in the Allim app on iPhone and Android right away.

Works with **Claude**, **ChatGPT**, **Grok** and **Muse**.

## What you can ask

- "Add eggs, oat milk and dish soap to my lists."
- "What's on my Costco list?"
- "Plan three easy dinners this week and add what I need to Trader Joe's."
- "Add my pesto recipe to my Whole Foods list."
- "I got everything at Target except the paper towels."
- "Clear the checked items from my Walmart list."

## Before you start

You need an Allim account. Download Allim from the [App Store](https://apps.apple.com/us/app/allim-smart-shopping-list/id6758680783) or Google Play, sign up, and add at least one store.

## Connect your assistant

Use this server address:

```
https://mcp-tcn5kjzjdq-uc.a.run.app/mcp
```

### Claude
1. Go to **Customize → Connectors → + Add → Add custom connector** (or find **Allim** in the connector directory once it's listed).
2. Paste the address above. Leave the advanced OAuth fields empty.
3. Click **Connect**, sign in with your Allim account, and choose **Allow**.

### ChatGPT
1. Turn on **Developer mode** in ChatGPT's settings (available on paid plans).
2. Add a new connector with the address above, using OAuth.
3. Sign in with your Allim account and choose **Allow**.

### Grok and Muse
Add a custom connector (MCP server) with the address above, then sign in with your Allim account and choose **Allow**.

## Signing in

The Allim sign-in page opens in your browser. Sign in with the same email and password, or Google account, that you use in the app. The page shows which assistant is asking and what it will be able to do. Choose **Allow** to connect, or **Cancel** to stop.

Email accounts need a verified email address, as in the app. If you forgot your password, choose **Forgot password?** on the sign-in page.

## What the assistant can do

| Action | What it does |
|---|---|
| List stores | See your stores, how many items each still needs, and who they're shared with |
| Get items | Read the items on a store's list |
| Add items | Add items to a store (duplicates are skipped; checked-off items are put back) |
| Check off items | Mark items as bought, or uncheck them |
| Update item | Rename an item or change its quantity, category, or out-of-stock flag |
| Remove items | Delete items (checked-off ones stay in the store's history) |
| Clear checked items | Remove all checked-off items from a store |
| Add store | Add a new store (free accounts can have up to 5) |
| Recipes | List and save recipes, and add a recipe's ingredients to a store |

The assistant **cannot** see your location, notifications, messages, friends, password, or payment details.

Stores someone shared with you as **view-only** can be read but not changed. Changes to shared stores are visible to everyone the store is shared with.

## Disconnecting

Remove the Allim connector in your assistant's settings at any time. To end a connection immediately on our side, email us. Deleting your Allim account ends all of its connections.

## Troubleshooting

- **"No Allim account uses this email":** sign in with the email you used to create your Allim account, or create one in the app first.
- **"Please verify your email":** open the verification email Allim sent when you signed up, then try again.
- **The assistant says a store is view-only:** the store was shared with you as view-only. Ask its owner for edit access.
- **"The free Allim plan allows 5 stores":** add the items to an existing store, or upgrade to Premium in the app.
- **The assistant stopped working after a long break:** connections expire after 90 days without use. Reconnect from your assistant's settings.

## Privacy and support

- [Privacy Policy](https://github.com/kor3a/allim-privacy-policy/blob/main/index.md#ai-assistant-connectors)
- Support: jjamesubongdev@gmail.com

---
© 2026 Tiger YJ Inc. Allim is not affiliated with Anthropic, OpenAI, xAI, or Meta.
