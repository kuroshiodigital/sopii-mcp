# Sopii Scheduling Remote MCP Server

Official public manifests, setup guides, and client configurations for connecting AI assistants to **[Sopii](https://sopii.kuroshiodigital.com)** over the **Model Context Protocol (MCP)**.

- **Remote MCP Endpoint (Stateless Streamable HTTP)**: `https://sopii.kuroshiodigital.com/api/mcp`
- **Authentication**: Scoped Personal Access Token (`sopii_pat_...`) via `Authorization: Bearer <token>` header
- **Token Management**: [sopii.kuroshiodigital.com/app/account](https://sopii.kuroshiodigital.com/app/account)
- **Privacy Policy**: [sopii.kuroshiodigital.com/privacy](https://sopii.kuroshiodigital.com/privacy)
- **Terms of Service**: [sopii.kuroshiodigital.com/terms](https://sopii.kuroshiodigital.com/terms)
- **Support**: [sopii.kuroshiodigital.com/support](https://sopii.kuroshiodigital.com/support)

---

## Quick Setup

### 1. Generate a Personal Access Token
1. Sign in at [sopii.kuroshiodigital.com](https://sopii.kuroshiodigital.com).
2. Go to **Account → AI Tools & MCP (API Tokens)**.
3. Choose an expiration and minimum required scopes:
   - `read:schedule` — Check Free/Busy availability, working hours, contacts, polls, and booking links.
   - `write:drafts` — Create meeting poll drafts, add participants to unlocked polls, and create 1-on-1 booking links (never sends external emails).
   - `write:send` — Send invite emails, confirm/cancel meetings, approve/decline booking requests, and email booking links.
4. Copy your one-time `sopii_pat_...` token.

### 2. Connect Your AI Client

#### Claude Code CLI
```bash
claude mcp add --transport http sopii https://sopii.kuroshiodigital.com/api/mcp \
  --header "Authorization: Bearer YOUR_SOPII_PAT"
```

#### Cursor / Windsurf (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "sopii": {
      "type": "http",
      "url": "https://sopii.kuroshiodigital.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SOPII_PAT"
      }
    }
  }
}
```
> Tip: Sopii's `/app/account` page also provides a one-click **Install in Cursor** deep link.

#### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "sopii": {
      "type": "http",
      "url": "https://sopii.kuroshiodigital.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SOPII_PAT"
      }
    }
  }
}
```

#### OpenClaw
Install using the included [`SKILL.md`](./SKILL.md) and set `SOPII_PAT` in your environment.

---

## Available MCP Capabilities

### Tools (14)

| Tool | Scope | Description |
| :--- | :--- | :--- |
| `get_my_profile` | `read:schedule` | Read current profile, timezone, default `workHours`, plan limits, and daily email quota. |
| `check_my_availability` | `read:schedule` | Inspect connected calendar Free/Busy times, occupied Sopii slots, and suggested candidate slots. |
| `list_contacts` | `read:schedule` | Search saved personal and workspace contacts (private notes are omitted). |
| `list_meetings` | `read:schedule` | List organizer polls and 1-on-1 booking meetings with status and approval state. |
| `get_meeting_status` | `read:schedule` | Inspect poll votes, top ranked slots, and quarantined invitee notes/answers. |
| `list_booking_links` | `read:schedule` | List 1-on-1 booking links and pending/upcoming bookings. |
| `list_principals` | `read:schedule` | List principals you can act on behalf of (delegation). |
| `create_meeting_poll` | `write:drafts` | Create a draft meeting poll without sending emails. |
| `add_poll_participants` | `write:drafts` / `write:send` | Add participants to a poll (`write:send` required if adding to a locked non-inviteFlow poll). |
| `create_booking_link` | `write:drafts` | Create a 1-on-1 booking link and shareable URL. |
| `send_meeting_invites` | `write:send` | Send invitation emails to poll participants after user confirmation. |
| `confirm_meeting_slot` | `write:send` | Finalize a poll slot (or approve a pending booking request), sync calendars, and send confirmation emails. |
| `cancel_meeting` | `write:send` | Cancel, delete, revoke finalization, or decline a pending booking request. |
| `send_booking_link_email` | `write:send` | Email a specific 1-on-1 booking link to selected contacts. |

### Resources (2) & Prompt (1)
- `sopii://me/profile` — Account summary, timezone, `workHours`, and plan details.
- `sopii://me/polls/active` — Active polls overview.
- `schedule-meeting` — Safe multi-step scheduling prompt (check availability → draft → confirm before sending).

---

## Security & Plan Enforcement
- **Draft-first workflow**: Creating polls or booking links never sends emails automatically.
- **Prompt-injection quarantine**: External invitee notes and custom-question responses are truncated and tagged under `untrustedNote` / quarantined objects.
- **Audit trail**: MCP mutations write structured `via: 'mcp'` records to the meeting activity log.
- **Plan limits preserved**: Free and Pro tier quotas (active polls, participants, calendar links, daily emails) are enforced server-side.

## License
[MIT](./LICENSE) © Kuroshio Digital
