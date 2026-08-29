# MBH0/scoop-bucket

Scoop bucket for [`MBH0`](https://github.com/MBH0) tools.

## Install

```powershell
scoop bucket add MBH0 https://github.com/MBH0/scoop-bucket
scoop install bett-ai-harness
```

## Currently published manifests

| Manifest | Description |
| --- | --- |
| `bett-ai-harness.json` | Multi-agent orchestration for Engram persistent memory (OpenCode + Claude Code). |

## How manifests are maintained

Manifests are generated automatically by [`goreleaser`](https://goreleaser.com) when the upstream project releases a new tag. Do **not** edit them by hand — your changes will be overwritten on the next release.

## Pre-release caveat

Windows binary distribution for `bett-ai-harness` is held until publicly trusted RSA Authenticode signing is provisioned (managed OIDC with Azure Artifact Signing preferred). Until that gate is satisfied, Windows users must fall back to `go install` from the upstream repository:

```powershell
go install github.com/MBH0/bett-code/cmd/bett-harness@latest
```

The bucket will start publishing manifests automatically once Authenticode is in place.
