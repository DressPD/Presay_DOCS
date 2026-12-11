# Connect Presay in ChatGPT

Use Presay from ChatGPT: ask it to run a study, read a report, or manage your audiences and drafts. You add Presay to ChatGPT once, as a custom MCP server (ChatGPT calls it a **plugin**), and sign in with your own Presay account. A study ChatGPT starts counts toward **your** study allowance, exactly like one you start on the website.

**In short:** open ChatGPT Plugins → add a custom MCP server with Presay's address → connect → sign in to Presay → ask ChatGPT to list your audiences.

## Before you start

1. **A ChatGPT account.** Personal plans can add a custom MCP server, including Free (this guide was written on a Free account). In **Business, Enterprise and Edu** workspaces an admin may have to allow custom MCP servers first, and the menu names can differ.
2. **A Presay account.** It is free: [create one](/getting-started/account.md) if you do not have it yet.
3. **Presay's address**, which is the only thing you need to paste:

   ```
   https://mcp.presay.hyver.app/mcp
   ```

## Connect Presay

1. **Add a custom MCP server.** Open [chatgpt.com/plugins](https://chatgpt.com/plugins), choose **Add**, then **Add custom MCP server**.

   ![ChatGPT Plugins page, Add menu with Create plugin, Upload plugin archive and Add custom MCP server](../assets/chatgpt/chatgpt-1-add-menu.png)

2. **Fill in the form.** Name it **Presay**, paste the address above, leave **Authentication** on **OAuth**, tick **I understand and want to continue** and choose **Create as a plugin**. Leave **Advanced OAuth settings** alone: ChatGPT finds Presay's sign-in addresses and permissions by itself.

   ![ChatGPT Add custom MCP server dialog filled in with the Presay name and server URL](../assets/chatgpt/chatgpt-2-add-server.png)

3. **Connect.** ChatGPT shows a short notice. Choose **Connect Presay**.

   ![ChatGPT Connect Presay dialog](../assets/chatgpt/chatgpt-3-connect.png)

4. **Sign in to Presay.** A Presay page opens. Check that it names **ChatGPT** and says you will be sent back to `chatgpt.com`, type your Presay email and password, and choose **Sign in and allow**. Keep **Allow everything listed above** to let ChatGPT run studies, or choose **Read-only** to let it only look at your studies, reports and audiences.

   ![Presay sign-in page asking to connect ChatGPT, with Allow everything and Read-only options](../assets/chatgpt/chatgpt-4-signin.png)

5. **Try it.** Start a chat with **Presay** selected (the plugin's page has a **Try in chat** button) and ask: **"List my Presay audiences and my last three studies."**

## How to tell it worked

- **In ChatGPT:** **Settings, Plugins** lists **Presay**, and its page shows your account under **Connected accounts** with a **Connected on** date.
- **In Presay:** **Settings, AI agents** lists the assistants that have access to your account, each with a **Disconnect** button.
- **In the chat:** ChatGPT answers with your own audiences and studies instead of asking you to connect.

## Good to know

- **Your allowance.** Studies started from ChatGPT use your weekly and daily allowance. See [Study Allowance](/account/limits.md).
- **A study takes a minute or two.** ChatGPT starts it, checks on it until it completes, then reads the report.
- **Read-only access** lets ChatGPT see your studies, reports and audiences but not start studies or change anything.
- **Simulated respondents.** ChatGPT relays a directional signal from synthetic personas, not measured demand.
- **Access lasts up to 90 days.** After that, or after you disconnect, ChatGPT asks you to sign in again.

## Troubleshooting

- **"This sign-in page expired."** The Presay sign-in page stays valid for 15 minutes. Start again: open **Plugins**, open Presay and choose **Continue connecting app** (or **Connect**).
- **The Connect button is greyed out.** ChatGPT is still waiting for the earlier attempt. Open Presay's page under **Plugins** and choose **Continue connecting app**.
- **"Only public clients … are supported" or "This app is not set up correctly."** This was a Presay problem with ChatGPT's default setup, fixed on 11 December 2026. If you still see it, open **Advanced OAuth settings** in the form from step 2 and set **Registration method** to **Dynamic Client Registration (DCR)**, then connect again.
- **There is no "Add custom MCP server" in the menu.** Your plan or workspace does not allow it yet. In a Business, Enterprise or Edu workspace, ask your admin to allow custom MCP servers. ChatGPT's menus change; look for **Plugins** and an **Add** menu.
- **Sign-in says the password is wrong.** After several wrong passwords the sign-in pauses for 15 minutes. Wait, or reset your password on the website.
- **ChatGPT answers without using Presay.** Select **Presay** in the chat (the plugin chip in the message box), or start from the plugin's **Try in chat** button.

To remove Presay, choose **Disconnect** in Presay under **Settings, AI agents**, and **Uninstall** (or **Delete app**) on the plugin's page in ChatGPT. The assistant loses access immediately.

## For developers

- **Server address:** `https://mcp.presay.hyver.app/mcp`, transport **Streamable HTTP**.
- **Sign-in:** OAuth 2.1 with PKCE (S256). Sign-in endpoints and scopes are discovered from `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`.
- **Client registration:** ChatGPT's default is its **client ID metadata document**, `https://chatgpt.com/oauth/client.json`. It prefers `private_key_jwt` but also lists `none`; Presay treats ChatGPT as a **public client** and relies on PKCE. **Dynamic client registration** works too.
- **Scopes:** `presay:read`, `presay:write`, `presay:studies:create`. `offline_access` is accepted and a refresh token is always issued.
- **Callback:** `https://chatgpt.com/connector_platform_oauth_redirect`.

For every assistant and the full tool list, see [Connect an Assistant (MCP)](/ai/mcp.md).
