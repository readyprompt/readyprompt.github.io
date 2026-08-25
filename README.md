# readyprompt.github.io → pokepeek.com

Hugo source for the pokepeek build log. Built and deployed by GitHub Actions.

## One-time setup

**1. Add anticforth as a submodule** (use the HTTPS URL so the default Actions
token can fetch it):

    git submodule add https://github.com/readyprompt/anticforth.git anticforth
    git commit -m "Add anticforth submodule"

**2. Verify the domain before pointing DNS at it.**
GitHub → Settings → Pages → Add a domain → `pokepeek.com`. Add the
`_github-pages-challenge-readyprompt` TXT record at GoDaddy. This prevents
domain takeover if the repo is ever deleted or renamed.

**3. DNS at GoDaddy.** Delete the parked A record and turn off Domain
Forwarding first, then add:

| Type  | Host | Value                  |
|-------|------|------------------------|
| A     | @    | 185.199.108.153        |
| A     | @    | 185.199.109.153        |
| A     | @    | 185.199.110.153        |
| A     | @    | 185.199.111.153        |
| AAAA  | @    | 2606:50c0:8000::153    |
| AAAA  | @    | 2606:50c0:8001::153    |
| AAAA  | @    | 2606:50c0:8002::153    |
| AAAA  | @    | 2606:50c0:8003::153    |
| CNAME | www  | readyprompt.github.io  |

Drop TTL to 600 while testing. Confirm with `dig pokepeek.com +short` before
touching GitHub, or cert provisioning can fail and need a remove/re-add.

**4. Repo → Settings → Pages → Source: GitHub Actions.**
Do *not* set the custom domain in that UI — it writes `CNAME` to the repo root,
which Hugo won't publish. `static/CNAME` is already in place and Hugo copies it
into the build output.

**5. Tick Enforce HTTPS** once DNS resolves. The Let's Encrypt cert can take up
to 24 hours to become available.

## Local development

    git submodule update --init --recursive
    hugo server -D

Requires Hugo **extended**. Match the version pinned in
`.github/workflows/deploy.yml` so local and CI builds agree.

## Writing a post

Front matter drives the index ordering and the part grouping:

    ---
    title: "The inner interpreter"
    num: 7
    part: "Part II — The hand-encoded kernel"
    date: 2026-09-14
    summary: "One line for the index."
    ---

## Code listings

Never paste source into a post. Reference it by line range and the listing
tracks the repo:

    {{< code file="src/f411/kernel.S" lines="120-148" lang="armasm" title="NEXT" >}}

`file` is a path inside anticforth. `lines` is optional (whole file if
omitted). `lang` is a Chroma lexer — `armasm`, `gas`, `forth`, `c`. The
caption links back to those exact lines on GitHub.

The build fails loudly if the file or the line range doesn't exist, so a
refactor that breaks a listing breaks the build instead of silently
publishing stale code.

## Keeping listings current

`.github/workflows/notify-site.yml` in **anticforth** fires a
`repository_dispatch` at this repo on every push to main. This build then does
`git submodule update --remote --merge` so it picks up the branch tip rather
than the recorded pointer. Result: push to anticforth, the blog rebuilds with
current code.

That workflow needs a fine-grained PAT with **Contents: read and write** on
this repo, stored as the `SITE_DISPATCH_TOKEN` secret in anticforth.
