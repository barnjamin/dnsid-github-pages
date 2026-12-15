# DNSid on GitHub Pages

Publish one self-managed agent's operational JWKS at `/.well-known/jwks.json`.
GitHub Pages serves `docs/` from main on each push. Keep `.nojekyll` so GitHub includes the dot directory.
This repository hosts the public key for a pending registration. In a new copy, remove `docs/CNAME` and
`docs/.well-known/jwks.json` before enabling Pages. Do not reuse either file.

## Current deployment: pages.dnsid-example.com

Partners reports `VERIFIED`, not `READY`, for production agent
`ag-bf6baceb4e08f369f43d92fc`. GitHub serves the [operational JWKS](https://pages.dnsid-example.com/.well-known/jwks.json)
over HTTPS and it matches this checkout. Keep the CNAME pointing to
`barnjamin.github.io`. Do not rerun `dnsid init` for this agent.

**Blocked on entity signing.** Partners treats this agent as self-managed.
`dnsid record publish` requires an authorized signer for the [entity key](https://dnsid.dnsid-example.com/.well-known/dnsid-ek.json)
of `dnsid-example.com`. Partners hosts that key's public document. We found no
matching local private key. The agent's operational key cannot sign the TXT record.
`_dnsid.pages.dnsid-example.com` is absent, so `dnsid log issue` returns
`409 TLOG_PUBLICATION_REQUIRED` despite the CLI suggesting issuance next.

Next, confirm whether Partners can sign for this existing registration while
Pages hosts the JWKS. Once an authorized signing path is available, resume at
[record publication](#record-publication). Keep the existing agent configuration
under `~/.dnsid/pages.dnsid-example.com/` outside this repository.

For a separate deployment, the proposed change to `dnsid-ai/server` is a TXT-only
mode that preserves the Pages CNAME and checks the hosted key before activation.
Its `registry/publish.go` currently publishes an address record too. Changing that
server would not complete this Partners registration.

## Setup

1. Enable Pages from `main`, `/docs`. Verify the agent hostname or its immediate
   parent domain in the repository owner's GitHub Pages settings. Wait for GitHub to confirm
   ownership before pointing DNS at Pages. This protects the hostname from takeover.
2. Add the agent hostname's CNAME to `OWNER.github.io`. Wait until both the
   authoritative nameservers and a public resolver return that target. Asking Pages
   to validate earlier can cache a negative DNS response.
3. Set the custom domain in Pages, pull the generated CNAME commit and wait for
   GitHub to issue the certificate. Enable HTTPS enforcement.
4. Confirm your Partners organization, governance domain, production entitlement and cost.
   Confirm you can sign with the governance domain's entity key before registering.
   Set DNSID_API_KEY locally from your secret manager. Never commit credentials or
   put your DNSid configuration directory inside this checkout.
5. Run from the repository root with the DNSid CLI and jq installed. Register only
   when HTTPS serves this site's index with a valid certificate:

```sh
export DNSID_SERVER=https://partners.dnsid.ai
domain=agent.example.com  # replace first
curl -fsS "https://$domain/" | cmp - docs/index.html &&
  dnsid init --env production --domain "$domain" &&
  sh stage-jwks "$HOME/.dnsid/$domain"/jwks-*.json
```

After staging succeeds, review and publish the new public key:

```sh
git add docs/.well-known/jwks.json
git diff --cached
git commit -m "Publish agent public key"
git push
```

Use the exact JWKS path printed by init if multiple files exist. For owner custody,
pass the approved entity key to init with --entity-key and publish its public
JWKS at the separate URL printed by the CLI. Keep private keys backed up locally.

## Verification and issuance

Wait for Pages to deploy. Compare the public response before starting verification:

```sh
curl -fsS "https://$domain/.well-known/jwks.json" | cmp - docs/.well-known/jwks.json &&
  dnsid verify --domain "$domain"
dnsid status --domain "$domain"
```

## Record publication

For self-managed Partners registrations, wait for `VERIFIED`. If resuming in a new
shell, set `DNSID_SERVER`, `DNSID_API_KEY` and `domain` for the existing agent.
With an authorized entity key configured, run:

```sh
dnsid record publish --domain "$domain"
```

Install the exact returned TXT at `_dnsid.<agent hostname>` if requested. Check
`dig +short TXT "_dnsid.$domain"` and wait for the signed record to resolve before
submitting ISSUANCE:

```sh
dnsid log issue --domain "$domain"
dnsid status --domain "$domain"
```

Once `READY`, run `dnsid record verify --domain "$domain"` with the approved log trust settings.

Partners determines the entity key, status and log references. Do not substitute
a static ACTIVE document. Optional public files such as docs/AGENTS.md can be
served here if the registered record points to them. Everything committed is public.

## Lifecycle

Use the same local CLI configuration for rotation, retirement or revocation.
Run `dnsid rotate --domain "$domain"` and follow its publication instructions.
If it pauses for self-managed publication, stage the requested new public JWKS,
commit and push as above, check the live file and resume the same rotation. Do not
replace the local private key manually. Allow for Pages cache delays.

Use `dnsid retire --domain "$domain"` or
`dnsid revoke --domain "$domain" --reason owner_request` only for intentional
permanent changes. Check registry status and follow its DNS instructions.
Deleting Pages does not revoke an identity. Remove the DNS CNAME before detaching the site.
