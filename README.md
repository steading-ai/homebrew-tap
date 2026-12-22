# Steading's Homebrew tap

Homebrew formulae for [Steading](https://github.com/steading-ai/wiki) components.

```bash
brew install steading-ai/tap/mill
```

| Formula | Component | Verified on |
|---------|-----------|-------------|
| `mill` | [mill](https://github.com/steading-ai/mill), the workflow runner over skift's work graph | Linux x86_64 |

## Where a formula comes from

Nobody writes a formula here by hand. [`bump.yml`](.github/workflows/bump.yml) runs every six hours and can be dispatched for a tag. It picks the component's newest plain `vX.Y.Z` release and downloads its archives. It checks each one against the release, which GitHub keeps immutable, and against the attestation the component's release workflow made for it at that tag, on a GitHub-hosted runner. Only then does it render the formula with [`scripts/render-mill`](scripts/render-mill), install and test it, and open a pull request, which it squash-merges once [`check.yml`](.github/workflows/check.yml) and [`actions-lock.yml`](.github/workflows/actions-lock.yml) pass on it. If one fails, the pull request stays open for a person. A release that does not verify never reaches a formula.

The component's release never writes to this repository: the tap pulls, as [pkgs.stead.ing](https://github.com/steading-ai/pkgs.stead.ing) does for rpms.

[`check.yml`](.github/workflows/check.yml) installs and tests every formula on each pull request and push, with [`scripts/check-mill`](scripts/check-mill).

## The bump GitHub App

`bump.yml` pushes its branch, opens its pull request and merges it as a GitHub App, because the checks on a pull request opened with a workflow's own `GITHUB_TOKEN` [wait for a person's approval](https://docs.github.com/en/actions/concepts/security/github_token#when-github_token-triggers-workflow-runs). The App bypasses nothing: its pull requests meet the same rules as anyone's.

The App is installed on this repository alone, with read and write access to Contents and Pull requests and no webhook. The workflow reads its client ID from a variable and its private key from a secret:

```bash
gh variable set TAP_BUMP_CLIENT_ID --repo steading-ai/homebrew-tap --body <client id>
gh secret set TAP_BUMP_PRIVATE_KEY --repo steading-ai/homebrew-tap < <private key file>
```

## macOS

The formulae install mill's darwin archives, but no macOS runner checks them, so a macOS install is unverified. [mill's ADR-019](https://github.com/steading-ai/mill/blob/main/docs/adrs/019-releases.md) records why.
