---
type: fixed
expect:
  domainId: "7c1e4b2a-3d5f-4a6b-8c9d-0e1f2a3b4c5d"
---

{"domainId":"7c1e4b2a-3d5f-4a6b-8c9d-0e1f2a3b4c5d","expiresAt":"2026-12-15T08:10:00Z","curl":"curl -sS -F file=@\"<path to the file>\" \"<uploadUrl>\"","hint":"POST each file from your sandbox now; the link expires at expiresAt. Put the returned media object into the block's prop unchanged. The link carries the user's session: do not show it to the user or put it anywhere else. If the POST never reaches the server (curl: Could not resolve host, connection refused or timed out, or a 403 from the sandbox's proxy saying the host is not allowed), the sandbox's network does not allow ai.delivapp.com. Do not retry and do not call it a DelivApp error. Tell the user exactly this: ai.delivapp.com has to be added to the domains allowed for code execution, in Claude's settings under Capabilities (on a Team or Enterprise plan the organisation's admin sets it, once for everyone); after adding it, ask you again in this chat, and if the upload is still blocked, in a new chat, since the setting may apply only to new conversations. Meanwhile the picture can be uploaded in the admin.","uploadUrl":"https://ai.delivapp.com/configurationmcp/upload/eval-mock-token"}
