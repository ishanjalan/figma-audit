# 0001. Deprecate and archive figma-audit

- Status: Accepted
- Date: 2026-12-29

## Context

figma-audit ran proactive checks on Figma files: a weekly org audit, an hourly handover
watcher, and a webhook-driven single-file audit. It is no longer in use. Designers run the
Handover plugin on demand instead. The last five weekly audit runs had failed.

## Decision

Disable all GitHub Actions workflows and archive the repository. The Handover plugin is the
only supported tool.

## Options considered

- Disable only the weekly audit: leaves the hourly watcher running for a tool nobody uses.
- Fix the failures and keep it: maintenance with no users.
- Delete the repository: loses history and cannot be easily undone.

## Consequences

- No automatic audits, Figma comments or Google Chat notifications.
- The repository is read-only. To revive it, unarchive it, re-enable the workflows and
  renew the Figma tokens.
- `handover-rules` is now used by the Handover plugin only.
- The GitHub Pages site, any Figma webhook, the Pipedream or Cloudflare relay, and stored
  tokens are outside this change and need separate cleanup.
