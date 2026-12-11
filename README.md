# Easel feedback endpoint

The serverless function behind Easel's feedback. The app, or the website's
support page, POSTs a bug report or feature request here, and the function
files it as a GitHub issue in the app's private repository. Users need no
GitHub account, and the app carries no secret: the GitHub token lives only in
this function's environment on Vercel.

It is the same function as Vale!'s
([vale-feedback](https://github.com/Vale-Live-Transcripts/vale-feedback)) and
TrackPrint's, with Easel's repository, website origins and issue footer.

## Who calls it

At one fixed address:

**`https://easel-feedback.vercel.app/api/feedback`**

- the app, from its Send Feedback form (a feedback client in
  `Easel-Carousels-Stories/easel`; **not built yet**, the app is in
  development),
- the website's support page (`support.html` in
  `Easel-Carousels-Stories/easel-webpage`), from a browser.

Installed builds cannot be updated, so once a build that calls it ships,
**the address and the contract below must not change.** Keep the Vercel
project and its domain. If the domain ever has to move, the app's endpoint
constant changes in a release first, and the builds before it stop sending
feedback.

## Contract

Request, `POST` with `Content-Type: application/json`:

```json
{ "type": "bug", "title": "Export skips the last slide", "body": "What happened…", "version": "1.0.0 (1) on iOS" }
```

| Key | Type | Meaning |
|---|---|---|
| `type` | string | `"feature"` is labelled `enhancement`; anything else is labelled `bug` |
| `title` | string | Issue title, trimmed, cut to 200 characters. Required |
| `body` | string | Issue body, trimmed, cut to 10,000 characters. Required |
| `version` | string | Written into the footer as `_Easel v<version>_` on one line, cut to 100 characters; `?` when absent. The website sends `? via website` |

Any other key is ignored, and so is a key whose value is not a string. An
`@name` in the title or body gets a zero-width space after the `@`, so a report
cannot notify anyone on GitHub; an `@` inside a word, as in an email address,
is left alone.

A browser request from an allowed origin (see `ALLOWED_ORIGINS` below) gets
CORS headers, and its `OPTIONS` preflight gets a `204`. Every other origin,
and the app, which sends none, get neither, so their preflight falls through
to the `405` below.

Responses:

| Status | Body | When |
|---|---|---|
| 200 | `{ "ok": true, "url": "<issue html_url>" }` | Issue filed |
| 400 | `{ "error": "Title and body are required" }` | Blank, missing or non-string title or body, or no JSON body at all |
| 405 | `{ "error": "Method not allowed" }` | Not a POST |
| 429 | `{ "error": "Too many reports. Please try again later." }` | More than 5 reports from one address in 10 minutes |
| 502 | `{ "error": "Failed to create issue" }` | GitHub refused the issue, or could not be reached |

The app and the website treat any non-2xx as "could not send".

## Configuration

Set in the Vercel project under Settings ▸ Environment Variables (Production).
Environment variable changes take effect on the next deployment.

| Variable | Value |
|---|---|
| `GITHUB_TOKEN` | Fine-grained token, resource owner `Easel-Carousels-Stories`, access to the `easel` repository only, permission **Issues: Read and write** |
| `FEEDBACK_REPO` | `Easel-Carousels-Stories/easel`, the `owner/name` of the repository issues go to (also the default) |
| `ALLOWED_ORIGINS` | `https://easel-carousels-stories.github.io`, comma-separated. Optional: when unset, the function allows the website's GitHub Pages origin and its planned custom domain, `https://easel.mateoarenas.dev` |

When the website moves to `easel.mateoarenas.dev`, add that origin here (or
leave the variable unset) before the move, or the support page's form stops
working.

The target repository needs the `bug` and `enhancement` labels (GitHub's
defaults).

## Deploying

A Vercel project named `easel-feedback` deploys `main` of this repository.
Vercel serves `api/feedback.js` as `/api/feedback`; there is no build step and
no dependencies. If Vercel gives the project another domain than
`easel-feedback.vercel.app`, change the address above, the app's endpoint
constant and the support page's `ENDPOINT` together, before any build ships.

The function has no authentication: anyone who knows the address can file an
issue. Its own rate limit counts per warm instance, so it stops a burst from
one address but not a flood spread over instances. Add the real limit in the
Vercel project under Firewall ▸ Rules: a rate-limit rule on path
`/api/feedback`, for example 10 requests per 10 minutes per IP, with action
Deny (429).

## Checking it

There are no dependencies to install. To check a change locally, run
`node --check api/feedback.js`, then call the handler with a fake `req` and
`res` and replace `globalThis.fetch` with a stub that stands in for GitHub;
never point a local check at the real repository. After a deployment, one
report from the support page (and, once it exists, the app) should appear as
an issue; close it.
