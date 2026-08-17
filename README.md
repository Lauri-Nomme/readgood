# readgood

A small, self-contained CLI to work with your Goodreads reading progress.

- `readgood list` — list books on your *currently-reading* shelf with the
  recorded completion percentage
- `readgood set TITLE-FRAGMENT PERCENT` — update the completion percentage of a
  currently-reading book

Single Python 3 file, standard library only — no pip install, no dependencies.

## Why this works

Goodreads shut down its public API and now gates everything behind a login.
This CLI talks to the same private endpoints the Goodreads web app uses:

- the homepage renders a *Currently Reading* widget that includes the progress
  percentage for each book — that's where `list` gets `%`
- the shelf page (`/review/list/{user-id}?shelf=currently-reading`) provides the
  full list of currently-reading books with titles and book ids
- updating progress is a `POST /user_status.json` with
  `user_status[book_id]`, `user_status[body]` and `user_status[percent]`

Because these are private endpoints you must authenticate with your own
browser session: the `Cookie` header and the `x-csrf-token` header.

## Setup

You need two things from a logged-in Goodreads session:

1. **the cookie string** — the full value of the `Cookie:` header
2. **the CSRF token** — the `x-csrf-token` header value

The easiest way to grab both: open Goodreads in Chrome, open DevTools → Network,
load any page, right-click the request → *Copy as cURL*. You'll see a `-b
'...cookie...'` argument and an `-x-csrf-token: ...` header. (If you have a
captured request like the one that inspired this tool, use `-b` and
`x-csrf-token` from there.)

Then either create a config file:

```bash
readgood config --write        # creates ~/.config/readgood/config.json
# edit it and paste in your cookie / csrf_token values
```

or set environment variables

```bash
export GOODREADS_COOKIE='ccsid=...; at-main=...; ...'
export GOODREADS_CSRF_TOKEN='...'
```

`user_id` is optional — it is auto-detected from your homepage. Set it yourself
if you like (go to *My Books*; your id is in the URL as `/review/list/12345`).

## Usage

```bash
readgood config            # show what's configured (cookie is masked)
readgood list              # shelf table with %
readgood list --json       # machine-readable output
readgood set 'rust high performance' 16
readgood set 'Percentage of the book' 25   # author fragments work too
readgood set 63291820 60   # a numeric fragment matches a book id
```

`set` matches the fragment case-insensitively against the titles (and authors)
of your currently-reading books. Several matches → it lists them and bails;
pass `-y` to just update the first match.

## Notes & caveats

- Goodreads serves an AWS WAF JavaScript challenge that the CLI cannot solve
  (no JS engine). If you hit `blocked by Goodreads WAF challenge`, wait a few
  minutes and re-run, or re-capture the cookie string from a freshly loaded
  page — your browser may have a `aws-waf-token` challenge cookie worth
  including.
- Away from those challenges, everything here goes through normal authenticated
  requests, so it behaves like the site.
- A percentage is only shown for books whose progress you have actually
  updated; books without an update show `-`.
- Keep your cookie string private: it is a full session credential. Do not
  commit it to git.