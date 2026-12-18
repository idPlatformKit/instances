# Installation secrets

Written by `make secrets-init` in the IdPlatformKit Orchestrator, SOPS-encrypted
with this installation's age key (recipient `age13tykgxtkzs4llw0rz23gsmhd4c6846dxw08wfjrs2kz2avn77vusacs0lh`). Only values are
encrypted. Argo CD's `installation-secrets` Application syncs this folder;
sops-secrets-operator decrypts it in the cluster. Don't edit by hand: run
`make secrets-init` again.
