# FoxReach plugin for Claude

Run your FoxReach cold email outreach from Claude. Ask how your campaigns are performing, read and answer replies, add leads, set up sequences and templates, check the health of your sending accounts, and pause or resume campaigns, all in plain language.

FoxReach is a cold email outreach platform for sales teams, founders and agencies. You need a FoxReach account to use this plugin: [www.foxreach.io](https://www.foxreach.io).

## What's in the plugin

- **FoxReach connector**: the remote MCP server at `https://api.foxreach.io/mcp`. The first time a FoxReach tool runs, Claude asks you to sign in with your FoxReach account (OAuth). The connector works with the leads, campaigns, accounts and inbox in your FoxReach workspaces: your personal workspace by default, or any other workspace you are a member of.
- **FoxReach outreach skill**: guidance for Claude on common jobs (campaign results, reply triage, adding leads, campaign setup, inbox health) and ground rules: confirm before any change, never send a reply you have not seen, and state the credit cost before spending lead finder, verification or AI credits.

## What it sends and where

The plugin runs no local code, hooks or scripts. Claude talks only to `https://api.foxreach.io/mcp`, operated by FoxReach. Requests carry the tool arguments Claude chooses (for example a campaign id or the text of a reply you approved) and your FoxReach sign-in token. Results come back from your FoxReach workspace. Tools that send email to your leads, start a campaign, delete or overwrite records, or spend lead finder, verification or AI credits are marked destructive, so Claude asks you before they run.

## Where Lead Finder data comes from, and how to be removed

The connector's Lead Finder tools (`search_people`, `reveal_leads` and related tools) return business contact details of named people.

- **Source.** Lead Finder searches a licensed B2B database run by Icypeas (VLOUM SAS, Paris, France), which acts as an independent controller for it. Icypeas compiles it from public professional profiles, company websites, directories and third-party data providers, and generates or verifies work email addresses from company domains. Details: [Icypeas personal information notice](https://www.icypeas.com/legal/personal-information-notice).
- **Legal basis.** Icypeas relies on legitimate interests (GDPR Article 6(1)(f)) for its database. Contacts that a FoxReach customer reveals or imports are held on that customer's behalf: the customer is the controller and needs its own lawful basis, usually legitimate interests for business-to-business outreach.
- **How to be removed.** Anyone can opt out at [icypeas.com/opt-out](https://www.icypeas.com/opt-out) or by emailing dpo@icypeas.com, which removes them from Lead Finder results. Or email support@foxreach.io: we forward the request to Icypeas and add the address to the block list of every FoxReach workspace that holds it, so no FoxReach campaign emails it. Any campaign email can also be answered with an unsubscribe request (see below).

## Opt-outs and anti-spam rules

Every contact can opt out, and FoxReach enforces it on the server, whatever Claude is asked to do:

- **Unsubscribe replies.** When a recipient replies asking to be removed ("unsubscribe", "remove me", and similar), FoxReach detects it and treats it as an opt-out. Claude can also mark a reply as an opt-out with `update_inbox_thread` (category `unsubscribe`).
- **One-click unsubscribe.** Campaigns can carry the standard one-click unsubscribe headers (RFC 8058), so the recipient's mail client shows an Unsubscribe button. FoxReach turns them on for every campaign once a workspace sends 5,000 or more emails in 24 hours, as the Gmail and Yahoo bulk sender rules require.
- **What an opt-out does.** The lead is marked unsubscribed, every queued email to them is cancelled in every campaign, and the address goes on the workspace block list, so deleting and re-importing the contact does not make it mailable again. Unsubscribed and blocked contacts are skipped at send time, on import and when leads are added to a campaign. No connector tool changes a lead back from unsubscribed.
- **Bounces.** A hard bounce also cancels every queued email to that address.

The outreach skill also tells Claude to put a plain opt-out line in every cold email it writes when the sequence does not have one, to say who is sending, to never answer an opt-out reply with more outreach, and to never remove an opt-out from the block list unless the user asks for that specific entry.

You remain responsible for following the anti-spam and privacy laws that apply to you and your recipients (for example CAN-SPAM, GDPR and PECR, CASL), including a valid physical address where the law requires one.

How FoxReach handles your data: [Privacy Policy](https://www.foxreach.io/privacy). Terms: [Terms of Service](https://www.foxreach.io/terms).

## Install

In Claude Code:

```
/plugin marketplace add foxreach/claude-marketplace
/plugin install foxreach@foxreach-marketplace
```

In Claude (claude.ai or Claude Desktop), you can add the same connector without the skill: open Settings > Connectors, add a custom connector with the URL `https://api.foxreach.io/mcp`, and sign in with your FoxReach account.

## Feedback and errors

- **Feedback.** Claude can offer to tell the FoxReach product team about a bug or an idea. It shows you the text and sends it only after you agree.
- **Errors.** When a tool call fails, FoxReach counts the tool's name, the kind of error and your workspace, so the most common failures get fixed first. What you or Claude sent is not recorded in that count.

## Support

Email support@foxreach.io or use [www.foxreach.io/contact](https://www.foxreach.io/contact). Documentation: [www.foxreach.io/docs](https://www.foxreach.io/docs).

## License

MIT. See [LICENSE](LICENSE).
