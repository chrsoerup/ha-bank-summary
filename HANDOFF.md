# Handoff — ha-bank-summary (2026-12-21)

Repo: ~/github/ha-bank-summary, public at github.com/chrsoerup/ha-bank-summary. Add-on **0.2.0**
is deployed and confirmed running on the Home Assistant Green.

Setup, linking steps and troubleshooting live in `bank_summary/DOCS.md`. History is in git.

## Live facts

| Item | Value |
|---|---|
| ASPSP | Arbejdernes Landsbank, DK (Enable Banking production app, restricted) |
| Private key | `bank_summary/secrets/enablebanking_private_key.pem` (WSL only, gitignored) |
| HA Green | `https://homeassistant.tailaf1ceb.ts.net/` via Tailscale Serve |
| Add-on slug | `2a94ed89_bank_summary` (hostname `2a94ed89-bank-summary`) |
| Persistent folder | `/addon_configs/2a94ed89_bank_summary/` (`/config` in the container) |
| Consent valid until | **2027-03-21** (renewed 2026-12-21) |

## Verified

- Consent renewal through the add-on (Ingress → Connect), 2026-12-21: sync ran without error and
  the correct account stayed linked. This confirms the `account_uid` auto-remap on re-consent.

## Next consent renewal

Due before **2027-03-21**. `binary_sensor.bank_consent_expiring` turns on 14 days before.
Steps: Ingress page → "Connect / re-authorise bank account" → MitID → press Sync now.

## Open items

- **Tune merchant grouping on real data.** Patterns were only tested on made-up Danish bank texts.
  Skim the Categorise page; if a group looks wrong, send the example text shown under it.
- **Per-transaction override** does not exist; every categorisation is a merchant-wide rule.
  Likely future ask.
- Optional: taller category chart at phone width; `ruff format` the older files.

## Working with the user

- Think about what he'll *notice missing*, not just the literal spec.
- HA UI work: one action at a time, name the exact tab/button, say what success looks like.
  Don't assume knowledge of HA's file layout.
- Getting files onto the Green: Samba is blocked and SSH was never reachable. Use the add-on's
  PEM form, or the File editor add-on for HA YAML.
- The add-on Log tab does not always refresh live; reload before concluding "nothing happened".
