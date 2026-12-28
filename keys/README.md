# Signing Public Keys

This directory **contains only public verification keys (`.pub`)**, used as hardcoded trust anchors in the car and for reference:

- `appstore_official.pub`: ECDSA P-256 verification key for the official PlaidBox repo and store self-upgrade (`appstore.core`)
- `geek_community.pub`: ECDSA P-256 verification key for the high-privilege community repo (`geek-community`)

> **Security warning**: the matching `.key` private keys must be kept offline, or stored separately in `/data/state/keys/` (`chmod 600`) on a self-hosted server. **Never commit them to any Git repository.**
>
> To generate a key pair for a new repo:
> ```bash
> python3 sdk/tesla_app_sdk.py keygen -o /secure/offline/keys --name myrepo
> ```
