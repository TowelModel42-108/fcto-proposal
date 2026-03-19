---
name: fcto-proposal
description: "Generate, retrieve, and update Fractional CTO proposals in Gutenberg block format for WordPress publishing. Use this skill whenever the user asks to create a proposal, write a CTO proposal, draft a client proposal, generate a Gutenberg proposal, find an existing proposal, edit a published proposal, or mentions creating any kind of consulting engagement document. Also trigger when the user says 'new proposal', 'proposal for [client]', 'draft an engagement', 'write up the proposal', 'find the proposal', 'update the proposal', or references their FCTO proposal template. This skill handles the full workflow: retrieval, intake, refinement, Gutenberg HTML generation, destination selection, and publishing/updating."
user_invocable: true
---

# Fractional CTO Proposal Generator

## Project Root

All file paths are relative to: `/Users/livio/opus/doAsRomans`

## Template & References

Before generating any proposal, read the following files for structure, voice, block markup rules, and service tiers:

- **Skill definition & rules:** `docs/fcto-proposal-skill/SKILL.md`
- **Gutenberg block syntax:** `docs/fcto-proposal-skill/references/gutenberg-blocks.md`
- **HTML template & patterns:** `docs/fcto-proposal-skill/templates/proposal-structure.md`
- **Publishing setup:** `docs/fcto-proposal-skill/references/publishing.md`

Follow those files exactly. They are the source of truth for proposal content, structure, and formatting.

## Workflow

The proposal process has six stages. Move through them conversationally. Not every proposal starts at Stage 1 — if the user references an existing proposal, start at Stage 0 (Retrieval).

### Stage 0: Retrieval (when editing an existing proposal)

When the user asks to find, edit, or update an existing proposal:

1. **Search locally first.** Check `docs/proposals/` for matching HTML files using glob patterns (e.g., `docs/proposals/*miami*`, `docs/proposals/*client-slug*`).

2. **If not found locally, search the WordPress API.** Run the fetch script:
   ```bash
   /Users/livio/opus/doAsRomans/scripts/fetch-proposal.sh search "<search-term>"
   ```
   This returns matching post IDs, titles, links, and statuses as JSON.

3. **Fetch the full proposal content** by ID:
   ```bash
   /Users/livio/opus/doAsRomans/scripts/fetch-proposal.sh get <post-id>
   ```
   This saves the Gutenberg HTML to `docs/proposals/{slug}-proposal.html` and prints the file path.

4. **Read the local file** and present a summary to the user: title, sections found, issued/expires dates.

5. Proceed to editing. The user may ask for specific changes (skip to Stage 3 with edits) or a full rewrite (go through Stages 1-3).

**Important:** After editing, the proposal must be pushed back to WordPress via Stage 5 (update path), not re-published as a new post.

### Stage 1: Intake

Gather essentials per `docs/fcto-proposal-skill/SKILL.md` Stage 1.

### Stage 2: Refinement

Ask targeted follow-ups per `docs/fcto-proposal-skill/SKILL.md` Stage 2. Two to three rounds maximum.

### Stage 3: Generation

Produce the proposal as a single Gutenberg HTML file using the template in `docs/fcto-proposal-skill/templates/proposal-structure.md` and block rules in `docs/fcto-proposal-skill/references/gutenberg-blocks.md`.

Save the output to: `docs/proposals/{client-slug}-proposal.html`

After generating, offer:
- "Want me to adjust anything before we finalize?"
- "Ready to publish?"

### Stage 4: Destination Selection

Read `config/publish-destinations.json` and present available destinations. Ask the user where to publish. Wait for their choice.

### Stage 5: Publishing / Updating

**For new proposals (`wordpress-rest` type destinations):**

Generate a **two-word camelCase password** that is thematically relevant to the proposal or client. Examples: `tongueGames` for a language app, `greenRoots` for a sustainability org. The password should be memorable, easy to type, and loosely related to the engagement — not a direct use of the client's name or company name.

Run the publish script with the generated password:
```bash
/Users/livio/opus/doAsRomans/scripts/publish-proposal.sh "<html-file>" "Proposal: <Client Name> — <Engagement Tagline>" "<camelCasePassword>"
```

**Important:** Always confirm with the user before executing the publish. Show them the title and destination.

**If the publish script fails** (SiteGround captcha, network error, any non-201 response):

**Fallback 1 — WP-CLI over SSH:**
```bash
/Users/livio/opus/doAsRomans/scripts/publish-proposal-wpcli.sh "<html-file>" "Proposal: <Client Name> — <Engagement Tagline>" "<camelCasePassword>"
```
This publishes directly via WP-CLI on the remote host over SSH, bypassing the REST API and SiteGround firewall entirely. Requires the SSH config from `watch_sync.config`.

**Fallback 2 — Manual browser publish (last resort):**
1. Open the WordPress admin new-post screen in the browser:
   ```bash
   open "https://doasromans.com/wp-admin/post-new.php?post_type=proposals"
   ```
2. Tell the user the browser is open and instruct them to:
   - Paste the proposal title
   - Switch to the Code Editor (three-dot menu > Code editor) and paste the full Gutenberg HTML from the generated file
   - Set the visibility to **Password Protected** with the generated password
   - Click **Publish**
3. Provide the generated HTML file path and password so the user can complete the publish manually.

After publishing (via script or manual), provide:
- The proposal URL
- The password to share with the client

**For updating existing proposals:**

If the proposal was retrieved in Stage 0, you already have its post ID. Run the update script:
```bash
/Users/livio/opus/doAsRomans/scripts/fetch-proposal.sh update <post-id> "<html-file>"
```

This pushes the updated content to the existing WordPress post, preserving its URL, password, and post ID.

**Important:** Always confirm with the user before executing the update. Show them which post will be updated (title, URL) and summarize what changed.

After updating, provide:
- The proposal URL (unchanged)
- Confirmation of what was updated
