---
name: shopify-app-creator
description: Create a new Shopify app with custom API scopes and get an OAuth access token. Works for any Shopify store.
user_invocable: true
---

# Shopify App Creator

Create a Shopify app on the Dev Dashboard, install it on a store, and obtain an OAuth access token with the required API scopes.

## Prerequisites
- User must be logged into Shopify in the browser
- Browser MCP tools must be available

## Input
Ask the user for:
1. **App name** — descriptive name (e.g., "SMS Marketing Agent")
2. **Target store** — which store to install on (Cloud Comfort, Urban Home, Stampops, or custom)
3. **Required scopes** — what API access is needed (offer presets or custom list)

### Known Stores
- Cloud Comfort: `a57c5a-2.myshopify.com` (org: 101513659)
- Urban Home: `c47799-19.myshopify.com`
- Stampops: `stampops-il.myshopify.com`

### Scope Presets
- **Product upload**: `read_products,write_products`
- **SMS marketing**: `read_customers,read_orders,read_checkouts,write_price_rules,write_discounts,read_products`
- **Orders**: `read_orders,read_products`
- **Full access**: `read_customers,write_customers,read_orders,write_orders,read_products,write_products,read_checkouts,write_price_rules,write_discounts`

## Steps

### Step 1: Create App on Dev Dashboard
1. Navigate to `https://dev.shopify.com/dashboard/101513659/apps`
2. Click **"Create app"**
3. On the right side "Start from Dev Dashboard", type the app name
4. Click **"Create"**

### Step 2: Configure Version
On the "Create version" page:
1. **App URL**: Leave as `https://example.com`
2. **Embed app in Shopify admin**: **UNCHECK** this checkbox
3. **Scopes**: Type the comma-separated scopes in the Scopes textarea
4. **Optional scopes**: Leave empty
5. **Redirect URLs**: Type `http://localhost`
6. Click **"Release"** → confirm in dialog → click **"Release"** again

### Step 3: Get Credentials
1. Click **"Settings"** in the left sidebar
2. Copy the **Client ID** (visible in plain text)
3. Click the **eye icon** next to Secret to reveal it
4. Copy the **Client Secret** (`shpss_...`)

### Step 4: Install App on Store
1. Go back to the app Overview page
2. Click **"Install app"** (top right, under Installs)
3. Select the target store from the list
4. On the install screen, review permissions → Click **"Install"**
5. You'll be redirected to `example.com` — this is expected

### Step 5: OAuth Authorization
1. Construct the authorize URL:
   ```
   https://{store}.myshopify.com/admin/oauth/authorize?client_id={CLIENT_ID}&redirect_uri=http://localhost
   ```
2. Navigate to this URL in the browser
3. Shopify will redirect to `http://localhost?code={AUTH_CODE}&hmac=...&shop=...`
4. **Extract the `code` parameter from the URL** — this is the authorization code
5. **Act fast** — this code expires in minutes!

### Step 6: Exchange Code for Access Token
Run via curl or the Python utility:
```bash
curl -s -X POST "https://{store}.myshopify.com/admin/oauth/access_token" \
  -H "Content-Type: application/json" \
  -d '{"client_id": "{CLIENT_ID}", "client_secret": "{CLIENT_SECRET}", "code": "{AUTH_CODE}"}'
```

Or use the Python utility:
```bash
python shared/shopify_oauth.py {store_url} {client_id} {client_secret} {code}
```

Response: `{"access_token": "shpat_...", "scope": "read_customers,..."}`

### Step 7: Verify & Save
1. Run scope verification to confirm all requested scopes work
2. Save the access token to the appropriate `.env` file
3. Report the results to the user

## Important Notes
- The authorization code is **short-lived** (few minutes) — exchange it immediately
- The redirect URL `http://localhost` must match exactly what was entered in step 2
- The access token (`shpat_...`) is **permanent** until the app is uninstalled or token is rotated
- Keep tokens secure — never expose publicly
- Since Jan 2026, legacy custom apps can no longer be created — must use Dev Dashboard + OAuth flow
