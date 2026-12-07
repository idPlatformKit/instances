# Installation secrets

Written by `make secrets-init` in the IdPlatformKit Orchestrator, SOPS-encrypted
with this installation's age key (recipient `age1uarl4uz77ypscrcq7ay690rf882thp9hwwjw6fwk6ugr9sgh2amsygj58c`). Only values are
encrypted. Argo CD's `installation-secrets` Application syncs this folder;
sops-secrets-operator decrypts it in the cluster. Don't edit by hand: run
`make secrets-init` again.
