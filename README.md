# DNSid on GitHub Pages

Publish one self-managed agent's operational JWKS at `/.well-known/jwks.json`.
GitHub Pages serves `docs/` from main on each push. Keep `.nojekyll` so GitHub includes the dot directory.
This template contains no identity or example signing key.

## Setup

1. Enable Pages from main, /docs. Verify ownership of your domain in GitHub.
   Set the Pages custom domain to a dedicated agent hostname **before** adding
   its CNAME to `OWNER.github.io`. Enable HTTPS when the certificate is ready.
   Pull the GitHub-created CNAME commit. Leave the parent domain and existing sites alone.
2. Confirm your Partners organization, governance domain, production entitlement and cost.
   Set DNSID_API_KEY locally from your secret manager. Never commit credentials or
   put your DNSid configuration directory inside this checkout.
3. With the DNSid CLI and jq installed, run from the repository root:

```sh
export DNSID_SERVER=https://partners.dnsid.ai
domain=agent.example.com  # replace first
dnsid init --env production --domain "$domain"
sh stage-jwks "$HOME/.dnsid/$domain"/jwks-*.json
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
curl -fsS "https://$domain/.well-known/jwks.json" | cmp - docs/.well-known/jwks.json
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
