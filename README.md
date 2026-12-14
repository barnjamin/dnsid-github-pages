# DNSid on GitHub Pages

Publish one self-managed agent's operational JWKS at `/.well-known/jwks.json`.
GitHub Pages serves `docs/` from main on each push. Keep `.nojekyll` so GitHub includes the dot directory.
This repository serves a live identity. In a new copy, remove `docs/CNAME` and
`docs/.well-known/jwks.json` before enabling Pages. Do not reuse either file.

## Setup

1. Enable Pages from `main`, `/docs`. Verify the agent hostname's immediate parent
   domain in the repository owner's GitHub Pages settings. Wait for GitHub to confirm
   ownership before pointing DNS at Pages. This protects the hostname from takeover.
2. Add the agent hostname's CNAME to `OWNER.github.io`. Wait until both the
   authoritative nameservers and a public resolver return that target. Asking Pages
   to validate earlier can cache a negative DNS response.
3. Set the custom domain in Pages, pull the generated CNAME commit and wait for
   GitHub to issue the certificate. Enable HTTPS enforcement.
4. Confirm your Partners organization, governance domain, production entitlement and cost.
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

Wait for VERIFIED, then run:

```sh
dnsid log issue --domain "$domain"
dnsid record publish --domain "$domain"
```

Install the exact returned TXT at _dnsid.<agent hostname> if the CLI requests it.
After propagation run `dnsid record verify --domain "$domain"` with the approved log trust settings.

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
