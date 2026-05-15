# herprotocol-legal

Public-facing legal documents for the HerProtocol iOS app.

| Document | URL when published |
|---|---|
| Privacy Policy | `privacy.md` |
| Terms of Service | `terms.md` |

## Hosting

These files are designed to be served from a public GitHub repository so they have stable URLs we can register with Oura's developer portal and Apple's App Store Connect.

Once pushed to GitHub at, e.g., `github.com/<your-username>/herprotocol-legal`, you have two URL options:

1. **GitHub-rendered Markdown** (zero setup, ugly URL):
   - `https://github.com/<your-username>/herprotocol-legal/blob/main/privacy.md`
   - `https://github.com/<your-username>/herprotocol-legal/blob/main/terms.md`

2. **GitHub Pages** (one-time setup, clean URL — recommended):
   - Enable Pages in the repo settings → Pages → Source: Deploy from a branch → main / root
   - URLs become:
     - `https://<your-username>.github.io/herprotocol-legal/privacy`
     - `https://<your-username>.github.io/herprotocol-legal/terms`

Use the GitHub Pages URLs in the Oura developer portal and (later) in Apple App Store Connect.

## Maintenance

When content needs updating:

1. Edit the markdown file.
2. Bump the **Version** and **Effective** date at the top of the file.
3. Commit + push. GitHub Pages re-deploys automatically (within a minute or two).

Older versions remain visible via git history.

## Status

These are **MVP v0.1** drafts authored for the developer-testing tier (under the 10-user cap that Oura grants automatically). They were not authored by a lawyer.

**Before opening the app to more than 10 users**, replace these with policies reviewed by a lawyer who is familiar with:

- US wellness / health-app regulations (App Store + state laws like CCPA/CPRA)
- HealthKit and biometric-data handling
- OAuth-based third-party data flows (Oura API)
- The jurisdictions you plan to launch in (initially US; later potentially China, EU)

The current drafts are intentionally honest about the app's actual data flow (on-device only, no accounts, no third-party trackers) so they should be straightforward for a lawyer to review and tighten rather than rewrite.
