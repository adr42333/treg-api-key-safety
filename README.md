# Is treg.to safe? What the October breach, Snyk's four warnings, and the auto-spend defaults mean for your API keys

The scanners say clean: nine security engines, including Google Safe Browsing, Cloudflare Security DNS, URLhaus and Spamhaus, return no flags. WebSafely scores treg.to at 16/100 ("likely safe") and Digiscam at 0/100. The operating record says otherwise. On 23 October 2026 treg confirmed an attacker had server-side command execution on its production web service, and on 16 November Snyk rated the agent skill MEDIUM with four findings.

Both records are accurate, and which one decides your answer depends on what you plan to plug in. Below is the evidence laid out side by side, the incident timeline with the steps treg says every user must take personally, the four Snyk warnings translated into actions, and the billing mechanics that decide how much money an agent can move before anyone asks you.

## The short version, if you only read one section

treg.to is usable today for read-only catalog calls and for teams that bring their own provider keys with spending caps set at the provider. It is a poor fit for production pipelines that store regulated data or for anyone who cannot rotate keys on demand. Three things separate a controlled trial from an expensive lesson: your own key rather than the shared balance, automatic top-up left off, and per-call cost caps set before the first paid request.

> **Best fit:** agents querying public data endpoints, with a team key you control.
> **Workable:** a small prepaid balance for testing, with automatic top-up disabled.
> **Wait:** production workloads, EU personal data, anything where a two-hour outage is a business problem.

👉 [Open a treg account and check the live per-tool rate before your first call](https://go.treg.to/frvps)

## The safety scoreboard: five sources, five different verdicts

Automated scanners and auditors disagree about treg.to, and the disagreement itself is informative. Here is every verdict I could verify, with its date and its limits.

| Source | Verdict | Date | How much weight it carries |
| --- | --- | --- | --- |
| Digiscam engine checks | 0/100, no red flags, 9 of 9 responding engines clean | Undated report | Useful for malware and phishing checks; says nothing about platform security |
| Digiscam AI deep-dive | 41/100 "Suspicious", single reason: unknown domain age | Same report | Low. One heuristic, no evidence |
| WebSafely | Scam score 16/100 ("Low Risk"), but Threat Detection rated **Medium** with "some security vendors have flagged treg.to" | 14 Nov 2026 | Mixed. The same page contradicts its own engine data |
| Snyk skill audit | **MEDIUM**, four findings (W009, W011, W012, W013) | 16 Nov 2026 | High for agent behaviour, silent on infrastructure |
| treg's own incident report | Confirmed unauthorized production access, credentials rotated | 23–25 Oct 2026 | Highest. First-party admission with a timeline |

Two details the scoreboard hides. First, Quad9 and VirusTotal returned "no data" rather than "clean", so the nine-engine sweep is narrower than the headline suggests. Second, the domain was registered on 13 August 2026 through Porkbun, which makes it roughly four months old. Digiscam's AI flagged exactly that and nothing else. Newness is a real risk factor for a platform holding your keys, though it is not evidence of wrongdoing.

The pattern to take away: nothing in the automated layer suggests treg.to is a fraud operation, and nothing in the audit layer suggests it is a hardened one.

## What happened on 23 October, hour by hour

treg published its own report two days after the event and updated it on 25 October. The company describes the intrusion as part of a series of attacks on platform companies aimed at stealing AI inference provider keys. The entry point was a vulnerability in a server-side feature, which has been disabled for all users and will not return in its original form.

| Time (UTC) | Event |
| --- | --- |
| ~01:30 | Server-side command execution confirmed on the production web service; attacker may have obtained server credentials |
| Before 02:24 | Vulnerable feature disabled for every user |
| 02:24–02:35 | Session-signing secret and admin token rotated, invalidating **every** treg access token and login session |
| 03:20–10:30 | Provider-by-provider rotation: database, email, payments, support, OAuth applications, object storage, and treg's own AI and data provider keys |
| ~08:50 | An account registered that day and its team banned after probing the platform with similar methods |

That 02:24–02:35 window is why so many people went looking for "is treg.to safe" in the following weeks: agent calls started returning `401` en masse, with no change on the user's side.

### Were you exposed?

treg takes the conservative position and asks users to treat three things as compromised: **the API keys you added to treg yourself** (OpenRouter, an AI provider, anything you pasted in), **accounts you connected through treg**, and **your treg access tokens**. The last group has already been reset for you. The first group has not, and cannot be.

If you never added a key and only ever called treg's shared routes, your exposure is limited to connected accounts and the token reset. Even then, treg's own FAQ makes a point worth repeating: calls made directly with a stolen key never pass through treg, so a clean Activity page proves nothing about a key that leaked.

### The five steps treg asks of every user

1. **Rotate every key you added to treg**, in that provider's own dashboard, whether or not you see suspicious activity. treg cannot invalidate them on your behalf.
2. **Review provider usage for the whole of October**, not just after the 23rd, and set spending limits on the new keys.
3. **Reconnect** any account treg marks as needing reconnection.
4. **Sign in again and copy a new token** into your agent configuration. Old tokens are dead.
5. **If you connected Instagram**, remove treg's access inside Instagram itself.

Slack, LinkedIn, Facebook and Meta Ads connections were revoked by treg directly and now show as needing reconnection. Instagram was the exception, and it is the one detail most summaries of this incident skip.

### The Instagram step nobody expects

treg's testing showed that an exposed Instagram connection could no longer publish posts or send messages, but **could still read account data** until access is removed on Instagram's side. Removing treg in the treg dashboard is not enough, because the authorization lives with Instagram.

Path: Instagram app → profile → ☰ → Website permissions → Apps and websites → Active → treg → Remove. On the web: More → Settings → Website permissions → Apps and websites → Active → Remove.

Then verify in the **Removed** tab, not the Expired tab. treg's report notes that business tools can retain access past the usual 90-day expiry, so an app sitting in Expired may still hold a live grant.

### Compensation and what is still missing

If a key stored in treg was used without authorization and cost you money, the report directs you to jason@treg.to with the provider name, the approximate time of the unauthorized use, and what the provider dashboard shows. The offer explicitly covers any unauthorized use during October, including before the 23rd. treg also says it is reconciling balances and billing records and will restore unauthorized charges it finds.

The database credentials were rotated, and treg states that database logs show no attacker queries. A full postmortem with root cause is promised once the audit concludes. Until it lands, treat the incident as contained but not fully explained.

## Snyk's four findings, translated into actions

Snyk audited the treg skill on 16 November 2026 and returned MEDIUM. These are findings about what the agent is instructed to do, not about treg's servers, and each one maps to a setting you can change.

| ID | What Snyk found | What to do |
| --- | --- | --- |
| W011 | **Indirect prompt injection.** The required workflow lets the agent read text written by outsiders: Reddit posts via `scrapecreators.reddit.subreddit.posts`, web extraction, SERP results, social profiles. The bundled example also reads a team Intercom inbox that customers can write into | Keep the inbox-reading tool out of any session that can also move money or write data. Treat every scraped result as untrusted input |
| W012 | **Unverifiable installer.** The skill runs `curl -fsSL https://treg.to/install.sh \| sh` on request, fetching and executing remote code with no integrity check | Read the script first, or skip it and install the pinned PyPI package `tools-registry==0.19.1` |
| W009 | **Agent can spend without asking.** Lines 213–217 tell it to call paid tools at list price with no confirmation; line 250 exposes `treg topup` including automatic top-up; lines 264–265 top up when a call returns `insufficient_balance` | Disable automatic top-up, keep the balance small, set per-call caps. Snyk explicitly does not count spending limits as a control, so this one needs a human habit, not a flag |
| W013 | **Writes into the agent's skills folder**, and scans `.env` files for keys to upload. Rated low risk: no sudo, no system services, gated on a human asking | Run the agent in a profile without production `.env` files |

W009 is the one to internalize. Snyk rated it medium rather than high only because funding the balance requires a server-side login or team token. The per-call debit itself has no confirmation prompt by design. If you would not hand a contractor a company card with no limit, do not hand an agent an auto-top-up.

## What treg can see, and what it keeps

Any relay sees what it relays. treg says so rather than denying it, and the architecture is consistent with that claim.

Provider credentials are Fernet-encrypted in the registry database, with the key held in the server environment. When your agent calls a tool, the request goes to `treg.to/call/` with your token, the server decrypts the matching credential, injects it, and forwards the call upstream. treg's own headers, `x-treg-token` and `x-treg-org`, are stripped first, so neither your token nor the provider key reaches the caller. On your machine, `treg login` writes only an identity token to `~/.treg/config.json` at permission 0600 inside a 0700 directory, or reads `TREG_TOKEN`.

Retention is where the details matter:

- **Successful calls** keep no content beyond status, size and timing.
- **Failed calls** keep a redacted, truncated copy of the request and response, purged after 14 days.
- **Provider responses are archived as versioned history** by design, which treg describes as the foundation of a future data product.
- **Unmetered-path request bodies** are kept only when `Content-Length` is declared and 64 KiB or smaller; larger or chunked uploads keep only the query parameters.

The third bullet is the one to weigh. If your calls return data you would not want retained and versioned, treg is the wrong layer to put in front of them.

Telemetry is separate and narrower: against treg.to, the CLI sends PostHog anonymous command usage (command name, exit code, duration, CLI version, OS, a random local installation ID), with no arguments, credentials, content or identifiers. `TREG_TELEMETRY=0` or `DO_NOT_TRACK=1` turns it off, and self-hosted registries send nothing by default.

## How billing actually works (there are no plans)

treg has no subscription tiers, no seats and no monthly minimum. The official pricing page describes a prepaid balance, metered per call at the provider's own rate with no markup, and the first $1.00 free. That means a plan comparison table would be fiction, so here is the structure instead.

| Path | Who pays | Metered? | What to check before using it |
| --- | --- | --- | --- |
| Anonymous public routes | Nobody | No | Free routes need no provider key and no provider account |
| Shared-key catalog calls | Team prepaid balance | Yes, at the provider's rate, no markup | The rate appears on the tool page and in the catalog API before you call |
| Calls on your team's own provider key | You, at the provider | No | Your key takes precedence over the shared key |
| Your own registered tools and connected accounts | You | No | One exception is noted below for X connections |
| An endpoint with no published price | — | Rejected | treg refuses the call rather than serving it free |

Entry rates on the official page run from fractions of a cent: People & contact data from $0.0001 per success across 334 tools, open web and SEO data from under $0.0001 per result across 243 tools, Instagram from $0.0007 per success across 187. Per-call billing units vary by tool (per call, per returned row, per successful answer, per target), so the rate on the tool page is the only number worth trusting for a specific job.

Three cost behaviours are worth knowing before you fund anything:

**Misses are not uniformly free.** On per-success tools a miss costs nothing. On per-call tools every call bills regardless of what comes back. Third-party breakdowns also note that a `4xx` caused by your own bad input can bill on a per-call endpoint, while credential and quota errors never do.

**Repeat answers are discounted, not free.** After a team's first call on a question, an answer served from treg's response archive bills at a tenth of the price, and a team can opt out of the archive entirely.

**Top-up bonuses are promotional credit.** The open-source code defaults to a $10 minimum and $2,000 maximum per top-up, with 5% to 15% bonus credit on top-ups of $50 or more, and that bonus is never refunded. The hosted service's own thresholds are not published, so confirm the amount on the billing page rather than assuming the code defaults apply.

One more routing detail from third-party write-ups: routed calls carry a default $1 per-call ceiling via `X-Treg-Route-Max-Cost`, and overflow relays can serve a call at the relay's real price, flagged in a response header. The ceiling caps a single call, not a loop.

👉 [Start with the free $1.00 credit and keep the balance small while you test](https://go.treg.to/frvps)

## Three usage patterns, three different risk levels

**Read-only calls on free public routes.** No key, no balance, no credentials to leak. The residual risk is content: a scraped page or a Reddit thread can carry injected instructions, and Snyk's W011 is exactly that scenario. Keep these calls in a session that cannot spend money or write to connected accounts.

**Your own low-value key.** This is the configuration that survives incidents. Your key never leaves the provider's dashboard and treg's servers in plaintext, the proxy never hands it to the caller, and if another breach happens you rotate it at the source. Set a spending limit at the provider, since per-call caps on treg's side are not counted as a control. Check that provider's own usage dashboard too: direct calls with a stolen key never appear in treg.

**Team prepaid balance running production work.** Highest exposure on every axis. An agent can debit the balance without asking, there is no published uptime commitment, third-party reviews report no SOC 2 and no DPA, and treg.to going down is your integration going down, with no documented peer path from agent to provider. The repository is around two months old, pre-1.0, with 57 open issues and a SECURITY.md stating fixes land on main. That is a normal early-access profile, and it is not a production profile.

If the third pattern describes your need, the honest options are self-hosting the open-source registry or waiting for the postmortem and a SOC 2 report.

## Questions people actually ask

**My agent suddenly returns `401`. What broke?**
Nothing on your side. All treg access tokens were invalidated during the 02:24–02:35 rotation on 23 October. Sign in, copy the new token, and update the agent configuration. If you run the DeepSeek Harness plugin, note that its MCP tools are registered at boot based on `TREG_TOKEN`, so exporting the new token mid-session requires a restart.

**Is the money in my balance safe?**
treg says it is reconciling balances and billing records and will contact users and restore amounts where it finds unauthorized spending. Keep your receipts and, if something looks wrong, email jason@treg.to with provider name, timing and dashboard evidence. The compensation commitment covers October usage, including before the 23rd.

**Does self-hosting avoid the problem?**
It removes your dependence on treg's hosted service, which is the largest single risk. The base PyPI package is CLI only; running the registry requires `pip install "tools-registry[server]"` on Python 3.12 or 3.13. The licence allows self-hosting for your own team.

**Can I resell it or embed it in my product?**
Not without written authorization. The licence is Apache-2.0 plus additional terms forbidding use "to provide a hosted, managed, or embedded service to third parties". That is why GitHub's API reports `NOASSERTION` while `package.json` says Apache-2.0. Calling the hosted API from your own product is stated to be allowed; reselling the software is a different question, and the licence file, not the package field, is the answer.

**Can I run EU candidate data through it?**
Third-party reviews report no DPA, and many endpoints are backed by third-party scrapers rather than first-party APIs. Check each upstream vendor's terms before sending personal data through any of them, and treat the absence of a DPA as a blocker for regulated data.

**How many endpoints does it actually have?**
The official numbers disagree with each other: the README says 3,000+ endpoints across 60+ providers, the shipped skill file says 3,300+ across 74, and `package.json` says 2,896 tools. Third-party counts put it above 4,000 across 116 providers. Plan for somewhere in the 2,900 to 4,000+ range and verify the specific tool you need exists before designing around the headline.

**What if treg.to is down?**
Calls stop. There is no documented path for the agent to reach the provider directly, which is the architectural cost of credential injection.

## The rule I would use

Pick by what you are handing over, not by what the scanners say:

- Testing a data source with no key and no balance → fine, keep the session read-only.
- An agent calling public data with your own capped key → fine, rotate on any future disclosure, watch the provider dashboard.
- A team balance, an auto-top-up and a production dependency → self-host or wait for the postmortem, the SOC 2 report and an uptime commitment.

Two checks before you fund anything: confirm the per-tool rate on the tool page rather than assuming a category "from" price applies to your call, and confirm whether automatic top-up is on in your team settings. Those two settings decide whether a prompt injection costs you a support ticket or a credit card statement.

👉 [Check the current treg pricing and per-tool rates here](https://go.treg.to/frvps)
