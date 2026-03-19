# Publishing Proposals to WordPress

## Prerequisites

- WordPress site with the **Proposal** custom post type registered (with `show_in_rest => true`)
- An Application Password generated from WordPress Admin > Users > Your Profile > Application Passwords
- Environment variables configured

## Environment Variables

Create a `.env` file in your project root (never commit this):

```
WP_SITE_URL=https://doasromans.com
WP_USERNAME=livio
WP_APP_PASSWORD=xxxx-xxxx-xxxx-xxxx-xxxx-xxxx
WP_POST_TYPE=proposal
```

## Publishing Script

```bash
#!/usr/bin/env bash
# publish.sh — Publishes a Gutenberg HTML file as a password-protected Proposal
#
# Usage: ./publish.sh <html-file> <title> [password]
#
# If no password is provided, one is generated automatically.

set -euo pipefail

HTML_FILE="${1:?Usage: publish.sh <html-file> <title> [password]}"
TITLE="${2:?Usage: publish.sh <html-file> <title> [password]}"
PASSWORD="${3:-$(LC_ALL=C tr -dc 'a-z' < /dev/urandom | fold -w 4 | head -n 3 | paste -sd '-')}-$(shuf -i 1000-9999 -n 1)"

# Load env
if [ -f .env ]; then
  export $(grep -v '^#' .env | xargs)
elif [ -f config/.env ]; then
  export $(grep -v '^#' config/.env | xargs)
else
  echo "ERROR: No .env file found" >&2
  exit 1
fi

# Validate
: "${WP_SITE_URL:?WP_SITE_URL not set}"
: "${WP_USERNAME:?WP_USERNAME not set}"
: "${WP_APP_PASSWORD:?WP_APP_PASSWORD not set}"
: "${WP_POST_TYPE:=proposal}"

CONTENT=$(cat "$HTML_FILE")
ENDPOINT="${WP_SITE_URL}/wp-json/wp/v2/${WP_POST_TYPE}"

# Build JSON payload
if command -v jq &> /dev/null; then
  PAYLOAD=$(jq -n \
    --arg title "$TITLE" \
    --arg content "$CONTENT" \
    --arg password "$PASSWORD" \
    --arg status "publish" \
    '{title: $title, content: $content, password: $password, status: $status}')
elif command -v python3 &> /dev/null; then
  PAYLOAD=$(python3 -c "
import json, sys
print(json.dumps({
    'title': sys.argv[1],
    'content': sys.argv[2],
    'password': sys.argv[3],
    'status': 'publish'
}))" "$TITLE" "$CONTENT" "$PASSWORD")
else
  echo "ERROR: Need jq or python3 for JSON encoding" >&2
  exit 1
fi

# Publish
RESPONSE=$(curl -s -w "\n%{http_code}" \
  -X POST "$ENDPOINT" \
  -H "Content-Type: application/json" \
  -u "${WP_USERNAME}:${WP_APP_PASSWORD}" \
  -d "$PAYLOAD")

HTTP_CODE=$(echo "$RESPONSE" | tail -1)
BODY=$(echo "$RESPONSE" | sed '$d')

case "$HTTP_CODE" in
  201)
    POST_URL=$(echo "$BODY" | python3 -c "import json,sys; print(json.load(sys.stdin)['link'])" 2>/dev/null || echo "$BODY" | jq -r '.link' 2>/dev/null || echo "[check WordPress]")
    echo ""
    echo "Published successfully!"
    echo "URL: $POST_URL"
    echo "Password: $PASSWORD"
    echo ""
    ;;
  401)
    echo "ERROR: Authentication failed. Check WP_USERNAME and WP_APP_PASSWORD." >&2
    exit 1
    ;;
  403)
    echo "ERROR: Forbidden. Check user permissions for the '${WP_POST_TYPE}' post type." >&2
    exit 1
    ;;
  404)
    echo "ERROR: Endpoint not found. Verify WP_POST_TYPE='${WP_POST_TYPE}' is registered with show_in_rest." >&2
    exit 1
    ;;
  *)
    echo "ERROR: Unexpected response (HTTP $HTTP_CODE):" >&2
    echo "$BODY" >&2
    exit 1
    ;;
esac
```

## Custom Post Type Registration

If the Proposal CPT isn't already registered, add this to your theme's `functions.php` or a custom plugin:

```php
add_action('init', function () {
    register_post_type('proposal', [
        'labels' => [
            'name' => 'Proposals',
            'singular_name' => 'Proposal',
        ],
        'public' => true,
        'show_in_rest' => true,
        'rest_base' => 'proposal',
        'supports' => ['title', 'editor', 'custom-fields'],
        'has_archive' => false,
        'exclude_from_search' => true,
        'publicly_queryable' => true,
        'capability_type' => 'post',
    ]);
});
```

Flush permalinks after adding (Settings > Permalinks > Save).

## Workflow

1. Generate the proposal HTML using the skill
2. Review with the user
3. Run `./publish.sh output/client-proposal.html "Proposal: Client Name — Engagement Title"`
4. Share the URL and password with the client

## Fetching & Updating Existing Proposals

Use `scripts/fetch-proposal.sh` to search, retrieve, and update proposals via the REST API.

### Commands

```bash
# Search by keyword
./scripts/fetch-proposal.sh search "miami"

# Fetch full content by post ID (saves to docs/proposals/)
./scripts/fetch-proposal.sh get 42

# Update an existing post with new HTML content
./scripts/fetch-proposal.sh update 42 "docs/proposals/miami-foundation-static-site.html"

# List all proposals (most recent first)
./scripts/fetch-proposal.sh list
```

### Retrieval Workflow

1. Search locally in `docs/proposals/` first — faster and avoids API issues
2. If not found locally, use `fetch-proposal.sh search "<term>"` to find it in WordPress
3. Use `fetch-proposal.sh get <id>` to download the Gutenberg HTML
4. Edit locally, then push back with `fetch-proposal.sh update <id> "<file>"`

## SiteGround Captcha / Firewall

SiteGround hosting may block REST API requests from unfamiliar IPs with a captcha challenge page (returns HTML instead of JSON). If this happens:

**Option 1 — Whitelist the IP:**
1. Log into SiteGround Site Tools
2. Go to Security > Blocked IPs
3. Add your current IP to the whitelist (the script will print the blocked IP when it detects a captcha)

**Option 2 — Temporarily lower security:**
1. SiteGround Site Tools > Security > Site Security
2. Set security level to "Low" during API operations
3. Restore to previous level when done

**Option 3 — WP-CLI over SSH:**
Bypass the REST API entirely by publishing via WP-CLI on the remote host:
```bash
./scripts/publish-proposal-wpcli.sh <html-file> "Proposal: Client Name — Engagement Title" [password]
```
This pipes the HTML content over SSH and uses `wp post create` directly on the server. It reads SSH connection details from `watch_sync.config` (same config used by `watch-sync.sh`). Requires WP-CLI installed on the remote host (available at `/usr/local/bin/wp` on the doAsRomans SiteGround host).

**Option 4 — Manual publish via browser (last resort):**
When all automated methods fail, open the WordPress admin directly:
```bash
open "https://doasromans.com/wp-admin/post-new.php?post_type=proposals"
```
Then paste the title, switch to Code Editor, paste the Gutenberg HTML, set password protection, and publish.

**Option 5 — Use local files:**
If the proposal exists in `docs/proposals/`, edit it locally and re-publish when API access is restored. The local file is the working copy.

The fetch script detects captcha responses automatically and prints a clear error message with instructions.
