---
name: connect-vault
description: Guide a user through connecting or reconnecting CIFER Vault in Cursor, choosing rooms, and checking permissions. Use for setup and connection troubleshooting.
---

Guide the user one step at a time. Skip steps they have already completed. Never ask for passwords, verification codes, private keys, or OAuth callback URLs.

1. Check connectivity by calling CIFER Vault's `list_rooms` tool if available. Report each approved room, its permissions (`can_add_files`, `can_manage_files`), and its expiry time. If no rooms are returned, say so. Keep files closed during setup.
2. If authorization is required, tell the user to open Cursor's **MCP** settings and click **Connect** (or **Needs login**) next to **cifer-vault**. If the server is missing, verify the plugin is enabled or point them to `https://ai-vault.cifer.network/integrations/#cursor`. Do not edit credentials or create duplicate MCP entries.
3. Keep the browser approval tab open. Existing users sign in to `https://app.vault.cifer.network` (new browsers may require email confirmation inside Vault — keep links and codes private). New users create an account, verify their email, and create an organisation and first room.
4. On the approval screen, ask the user to confirm the requesting app and choose only the intended rooms and duration. Access starts read-only for 8 hours and includes original downloads. Leave **Allow adding new files** off for read-only access. Enable **Manage files** only when they want folder creation, renaming, moving, text edits, or Trash/restore. Confirm in Vault when ready.
5. Once connected, verify by calling `list_rooms` again and report success only after the tool call succeeds.
