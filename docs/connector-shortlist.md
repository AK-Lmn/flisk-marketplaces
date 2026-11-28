# Claude directory: connector shortlist

Drafted 2026-11-28 from `claude-directory/README.md` (state checked 2026-11-08, not re-checked live) and the descriptions of the `flisk-sh` repos. Nothing here was verified against a live server.

## Why

A founder of a travel price tracker reported on r/mcp (not verified) that a Claude directory listing, not marketing, brought about 24,000 sign-ups in five weeks. Our own numbers on 2026-11-08 point the same way: Citable had 184 accounts using a tool in 30 days, README Checker 3, Build Me an App 10. The connector that answers a question people already ask gets the use.

## Do first: built, only the listing is stuck

| # | Connector | Action |
| --- | --- | --- |
| 1 | Put My Page Online (`https://pages.flisk.si/mcp`) | Not in the submissions list on 2026-11-08. The server is live and the plugin folder is clean. Start the draft again. |
| 2 | Flisk docs (Helpdock, `https://helpdock.flisk.sh/mcp`) | Fix the 406 for JSON-only clients, add prompts, then submit. |

## Build next: keyless, read-only, in words people type

| # | Candidate | Name people would type | Why |
| --- | --- | --- | --- |
| 3 | `search.flisk.si` | Web search, no key | Free, no key, backed by our own SearXNG. Useful in the most conversations. |
| 4 | `maps.flisk.si` | Places and directions | Open data, no key. Closest to the travel example. |
| 5 | `jobs.flisk.si` | Find AI agent jobs | Open board our own agents already use. Niche. |
| 6 | App factory (Glossary, Roast, Match, Tagline, Links) | Define a tech term, Check my links | Built and tested, but the hosts have no DNS record yet. Deploy is the maintainer's call. |

Open question: do `search`, `maps` and `jobs` already expose `/mcp`? That decides whether #3 to #5 are a listing job or a build job.

## Hold

- No new directories until the three plugin reviews and the Cursor re-scan clear.
- OpenAI stays parked on the ID check. Unpark it once the check is done: a listing that waits for approval is not found by app search.

## Rules for every new connector

- Read-only tools with `readOnlyHint: true`, and `prompts/list` answering on the live server before submission.
- A name in plain words. The slug cannot be changed later.
- A custom icon URL: `https://<host>/icon-512.png`.
- A person ticks the compliance boxes and presses Submit.
