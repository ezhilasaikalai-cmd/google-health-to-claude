# Glossary

Simple meanings for the terms in the [setup guide](README.md).

## Technical terms

| Term | Simple meaning | In this project |
|---|---|---|
| Access token | A short-lived pass that lets a program in | Reads your health data for about an hour |
| API | A way for programs to ask each other for things | The Google Health API supplies your data |
| CIDR range | A short way to write a group of internet addresses | Lists the Anthropic addresses allowed in |
| Client ID | A public name for an app | Tells Google which app is asking |
| Client secret | A password for an app | Helps prove to Google that the app is yours |
| Cloudflare Worker | A small program that runs on Cloudflare's computers | Runs your connector |
| Connector | An add-on that gives Claude access to another service | "Google Health" in Claude's settings |
| Environment file (`.env`) | A private file for settings and passwords | Holds the Google client ID and secret |
| Git | A tool that downloads code and tracks its versions | Downloads the project |
| IP address | A number that identifies a computer on the internet | Used to check where requests come from |
| KV namespace | Simple online storage: a name and its value | `TOKENS` and `CACHE` |
| Library | Ready-made code that a program reuses | Hono handles web requests |
| Macros | Protein, carbs and fat, the main nutrients in food | Estimated for each meal item |
| MCP | Model Context Protocol, a shared way for AI apps to use tools | How Claude talks to your program |
| MCP server | A program that offers tools through MCP | Your connector, with 33 tools |
| Node.js | Software that runs JavaScript programs on a computer | Runs the setup scripts |
| npm | The tool that installs libraries for Node.js | Installs the project's libraries |
| Patch | A file that lists changes to make to code | `setup.patch` |
| Preset | A saved meal you can log again by name | "My breakfast" |
| Refresh token | A longer-lasting pass that gets new access tokens | Lasts 7 days while the Google app is in Testing |
| Scope | One specific permission | "Read sleep" is one scope |
| Shared secret | A long random key known to both sides | The last part of the connector's address |
| Terminal (PowerShell) | A window for typing commands | Where you run every command |
| Wrangler | Cloudflare's command tool | Creates the storage and puts the program online |

## Processes

| Process | What happens |
|---|---|
| Allowlisting | Only addresses on an approved list may connect |
| Auditing libraries | Checking reused code against a list of known security problems |
| Caching | Keeping a recent answer for a while instead of asking again |
| Cloning | Copying a project from the internet to a computer |
| Deploying | Putting a program online so it can be used |
| Least privilege | Giving a program only the permissions it needs |
| OAuth sign-in | Letting an app use your data without giving it your password |
| PKCE | An extra check that stops someone else from using a stolen sign-in code |
| Secret management | Keeping passwords and keys out of the code and off the screen |
| Serverless hosting | Running a program online without looking after a server |
| Token refresh | Swapping the refresh token for a new access token |
| Version pinning | Fixing an exact version so nothing changes unexpectedly |
