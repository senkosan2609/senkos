# Privacy Policy — SenkOS

**Last updated:** 26 December 2026  
**Operator:** senkoneko  
**Contact:** senkosan2609@gmail.com

## 1. Overview

SenkOS is a private Discord bot used on a single server with the permission of the server owner. It handles automated moderation and anti-raid protection, milestone role assignment, and conversational AI replies. It is not a public multi-server bot.

## 2. What Data Is Used

### Server Members Intent
- Discord user IDs, usernames, server nicknames, join and leave dates, avatar hashes (for anti-raid checks), and milestone role eligibility.
- Used to catch recurring raiders on join or avatar change, flag suspicious new accounts for moderators, assign 3-year and 5-year roles, and manage retention when members leave.

### Presence Intent
- For 10 minutes after joining, SenkOS checks a new member's client platform (`Web`, `Mobile`, or `Desktop`) to help flag likely raid accounts for moderator review.
- Kept strictly in memory and never saved to disk.
- Games, streaming, Spotify, custom statuses, online history, and established members' presence are not tracked.

### Message Content Intent
- Messages sent or edited in designated channels for spam, honeypot, mass-mention, and duplicate-message protection.
- Message edit and delete history for moderator review.
- Mentions, replies, and recent channel messages so the bot can reply in context.
- Short conversation summaries, details users share in chat, and rolling community topic summaries.
- Deleted messages are removed from the conversational memory queue so they are not included in future summaries.

## 3. How Data Is Used

Data is used only to:
- Protect the server from raids, spam, phishing, and abuse.
- Provide moderation logs for staff.
- Assign community tenure roles.
- Generate contextual replies inside the server.

SenkOS does not sell or trade user data, share it with advertisers or data brokers, track users across servers, or use Discord data to train AI or machine learning models.

## 4. Third-Party Services

Relevant message text and context are sent over HTTPS/TLS to **Google's GenAI API** for real-time replies, safety checks, and summaries only. No other third-party analytics, advertising, or tracking services receive Discord data from SenkOS.

## 5. Storage & Retention

Data is stored in a private, self-hosted database managed by the operator. Credentials are kept private, access is restricted to the operator and authorised staff, and API traffic uses HTTPS/TLS.

| Data | Location | Retention |
| --- | --- | --- |
| Post-join presence status | Memory only | 10 minutes (never saved) |
| Community topic summaries | Private database | 7 days (rolling) |
| Message edit & delete logs | Private database | 30 days |
| Departed member records | Private database | 30 days after leaving (cancelled on rejoin) |
| Operational logs | Private storage | 30 days |
| Database backups | Private storage | 14 days (rolling) |
| Conversation context & history | Private database | 365 days |
| Safety & moderation records | Private database | Kept as needed to prevent recurring raids |

## 6. Data Requests & Opt-Out

You can manage your privacy directly in Discord using the `/privacy` command:
- `/privacy view` — View this policy and your current opt-out status.
- `/privacy optout` — Pause AI replies, conversational memory, and post-join presence checks for your account.
- `/privacy optin` — Re-enable AI replies and conversational memory.
- `/privacy delete` — Immediately delete your stored conversational context and history.

You can also email **senkosan2609@gmail.com** or contact **senkoneko** / a server admin with your Discord User ID. Valid requests are handled within 30 days. Essential moderation and anti-raid records may be kept where needed for server safety.

## 7. Age Requirement

SenkOS follows Discord's Terms of Service and is not intended for anyone under Discord's minimum age (13+, or higher where required by law). If data from an underage user is reported, it will be removed promptly.

## 8. Updates

This policy may be updated over time. Changes will be reflected by updating the date at the top of this page.
