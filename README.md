# Connect Google Health to Claude

A step-by-step guide to using Claude with your own Google Health (Fitbit) data. Ask about your sleep, steps and heart rate, or send a meal photo to get a calorie breakdown and add it to your food log.

## What you can do

| Ask Claude | What happens |
|---|---|
| "How did I sleep this week?" | Claude reads your sleep data and explains it |
| "How many calories are in this meal?" with a photo | Claude estimates calories, protein, carbs and fat for each item |
| "Add it to my lunch" | Claude saves each item to your Fitbit food log |
| "I drank 500 ml of water" | Claude adds it to your water log |

[See how meal logging works](#log-meals-with-claude).

## How it works

You will run a small private program, called an MCP server, on Cloudflare. It passes requests between Claude and Google Health.

```mermaid
flowchart LR
    A[Claude] -->|address with secret key| B[Your program on Cloudflare]
    B -->|read data or save a meal| C[Google Health API]
    C -->|health data| B
    B --> A
```

The program is the open-source project [fitbit-googlehealth-mcp](https://github.com/Novrax/fitbit-googlehealth-mcp). This guide adds a small patch that makes setup simpler and asks Google for fewer permissions.

New to the terms? See the [glossary](GLOSSARY.md).

## What you need

- A Windows PC with [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/) 22.19 or newer
- The Google account that holds your health data
- A free [Cloudflare](https://dash.cloudflare.com/sign-up) account
- A Claude account that can add custom connectors

Use a personal computer and personal accounts, not work ones. Run all commands in PowerShell.

## Step 1: Download the code

```powershell
git clone https://github.com/ezhilasaikalai-cmd/google-health-to-claude.git
git clone https://github.com/Novrax/fitbit-googlehealth-mcp.git
cd fitbit-googlehealth-mcp
git checkout d0e2fba
git apply ../google-health-to-claude/setup.patch
```

`git checkout` selects the exact version this guide was written for. `git apply` adds the changes in [setup.patch](setup.patch):

| Change | Why |
|---|---|
| Exact library versions | Everyone gets the same main libraries, including security updates |
| Fewer Google permissions | Removes write access to activity, health metrics and sleep |
| Tokens go straight to Cloudflare | You never copy them, and they are not shown in full |
| New `setup:secrets` command | Creates your secret key and stores all the secrets in one go |
| Both Anthropic address ranges | Lets Claude reach the program from either one |

## Step 2: Install and test

```powershell
npm install --ignore-scripts
npm test
```

`--ignore-scripts` stops downloaded packages from running their own code during installation. All tests should pass.

## Step 3: Set up Google Cloud

1. [Create a project](https://console.cloud.google.com/projectcreate).
2. [Turn on the Google Health API](https://console.cloud.google.com/apis/api/health.googleapis.com).
3. Open [Audience](https://console.cloud.google.com/auth/audience) and choose **External**.
4. On the same page, add your own Google address under **Test users**. Only listed people can sign in.
5. Open [Data access](https://console.cloud.google.com/auth/scopes) and add these Google Health permissions:
   - **Read:** activity and fitness, health metrics and measurements, sleep, nutrition, profile, settings
   - **Write:** nutrition, which lets Claude log meals and water
6. Open [Credentials](https://console.cloud.google.com/apis/credentials) and create an **OAuth client ID** of type **Desktop app**. Keep the client ID and client secret for the next step.

## Step 4: Save your Google details

```powershell
Copy-Item .env.example .env
notepad .env
```

Fill in these two lines, without quotes or spaces, then save:

```ini
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
```

Git ignores this file, so it is not uploaded by accident.

## Step 5: Set up Cloudflare

1. In the [Cloudflare dashboard](https://dash.cloudflare.com/), open **Workers & Pages** and register your free `workers.dev` name. It becomes part of your web address.
2. Sign in from PowerShell and create two storage areas:

   ```powershell
   npx wrangler login
   npx wrangler kv namespace create TOKENS
   npx wrangler kv namespace create CACHE
   ```

   `TOKENS` holds your Google tokens. `CACHE` keeps recent answers for a while, so Google is asked less often. If Wrangler offers to add them to your configuration file, answer no.
3. Create the settings file:

   ```powershell
   Copy-Item wrangler.toml.example wrangler.toml
   notepad wrangler.toml
   ```

4. Change these values, then save:

   | Setting | Value |
   |---|---|
   | `id` under `TOKENS` | The ID printed for `TOKENS` |
   | `id` under `CACHE` | The ID printed for `CACHE` |
   | `TIMEZONE` | Your own, such as `Europe/Stockholm`, so "today" is correct |

`ALLOWED_CIDRS` lists the addresses allowed to connect. Compare it with [Anthropic's published outbound addresses](https://platform.claude.com/docs/en/api/ip-addresses) in case they have changed.

## Step 6: Sign in to Google

```powershell
npm run setup:google
```

Your browser opens. Choose your account, continue past the "unverified app" warning and tick every permission. The warning is expected, because this is your own private app.

The script then stores your tokens in Cloudflare.

## Step 7: Create your secret key

```powershell
npm run setup:secrets
```

This stores your Google details and a new random key in Cloudflare, then copies the key to your clipboard. Save it in a password manager now, because you need it in step 9.

## Step 8: Put the program online

```powershell
npm run deploy
```

Wrangler prints your web address. Open it with `/health` at the end to check that the program is running:

```text
https://fitbit-googlehealth-mcp.YOUR-NAME.workers.dev/health
```

## Step 9: Connect Claude

1. On [claude.ai](https://claude.ai), open **Settings → Connectors → Add custom connector**.
2. Name it `Google Health`.
3. Enter your address with the secret key at the end:

   ```text
   https://fitbit-googlehealth-mcp.YOUR-NAME.workers.dev/mcp/YOUR-SECRET-KEY
   ```

4. Leave the sign-in fields empty. The key in the address does that job.
5. Set the tools starting with `log_`, `save_` or `delete_` to ask for approval.
6. In a new chat, ask: "Show my sleep and steps for the last 7 days."

## Log meals with Claude

You don't need to search for each food in the Fitbit app. Describe your meal or attach a photo, and Claude does the rest.

1. **Ask for the breakdown.** Attach a photo and write: "Break down the calories in this breakfast. Don't log it yet."
2. **Check the estimate.** Claude lists each item, for example:

   | Item | Calories | Protein | Carbs | Fat |
   |---|---|---|---|---|
   | 2 boiled eggs | 140 | 12 g | 1 g | 10 g |
   | 1 slice of buttered toast | 115 | 3 g | 14 g | 5 g |
   | 1 banana | 105 | 1 g | 27 g | 0 g |
   | **Total** | **360** | **16 g** | **42 g** | **15 g** |

3. **Correct it if needed.** For example: "It was one egg, not two."
4. **Save it.** Write: "Log this as breakfast." Approve the request, and each item is added to your food log.

More things to try:

- **Save a regular meal:** "Save this as a preset called My breakfast." Next time, write: "Log My breakfast."
- **Review your day:** "What have I eaten today, and how many calories is it?"
- **Undo a mistake:** "Delete the banana from today's food log."

The numbers are Claude's estimates, not measurements. Photos can hide oil, sauces and portion size, so give weights or label values when you have them. The photo itself is not sent to your program, only the food names and numbers.

This setup can write food and water only. Logging weight, exercise or sleep will not work, because the patch leaves those permissions out.

## Looking after it

While your Google app is in **Testing**, the sign-in expires after 7 days. To renew it, run this in the `fitbit-googlehealth-mcp` folder:

```powershell
npm run setup:google
```

The address in Claude stays the same.

| Message | What to do |
|---|---|
| Refresh token expired, or `invalid_grant` | Run `npm run setup:google` |
| `401 secret_mismatch` | Run `npm run setup:secrets`, then add the connector again with the new key |
| `403 ip_not_allowed` | Update `ALLOWED_CIDRS` in `wrangler.toml`, then run `npm run deploy` |
| 403 from Google | Run `npm run setup:google` and tick every permission |

## Keep it safe

- Never share your full connector address. It contains your secret key.
- Never share `.env`, your client secret or your tokens, including in screenshots.
- Check each entry before Claude saves or deletes it, because it changes your real health log.
- This is an unofficial personal project, not a security-audited product. `npm audit` still reports known issues, including one in `zod`, a library the running program uses.

## Skills used

MCP servers · AI meal logging from photos · OAuth 2.0 with PKCE · Google Cloud · Cloudflare Workers and KV · TypeScript · Secret management · Least-privilege access · IP allowlisting

## Credits

- [Novrax/fitbit-googlehealth-mcp](https://github.com/Novrax/fitbit-googlehealth-mcp): the program this guide sets up
- [tachibanayu24/fitbit-googlehealth-mcp](https://github.com/tachibanayu24/fitbit-googlehealth-mcp): the original Fitbit version
- Setup, patch and guide made with help from Claude Code

Not affiliated with Google, Fitbit, Cloudflare or Anthropic. Available under the [MIT License](LICENSE).
