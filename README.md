# aws-oidc

OIDC credential helper for AWS CLI using PKCE. Zero external dependencies beyond Python 3.

Authenticates via browser login to [Authentik](https://authentik.eds.umd.edu/), exchanges the ID token for temporary AWS credentials via STS `AssumeRoleWithWebIdentity`, and outputs them in `credential_process` format.

## Install

```sh
brew tap eitumd/tap
brew install aws-oidc
```

## Setup

Add a profile to `~/.aws/config`:

```ini
[profile myprofile]
credential_process = aws-oidc arn:aws:iam::123456789012:role/MyRole
region = us-east-1
```

Then use it normally:

```sh
aws --profile myprofile sts get-caller-identity
```

## How it works

1. Checks for a cached/refreshable token in `~/.aws/oidc-cache/`
2. If needed, opens a browser for OIDC login (PKCE, no client secret)
3. Exchanges the ID token for temporary AWS credentials via STS
4. Outputs JSON in the format expected by `credential_process`

## Releasing

Tag and push:

```sh
git tag v0.1.0
git push origin v0.1.0
```

CI creates a GitHub Release and updates the Homebrew formula automatically.
