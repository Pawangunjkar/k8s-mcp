# Changelog

## [Unreleased]

### Security
- **HTTP mode no longer listens on every network interface without a password.** The default address is
  `127.0.0.1`; any other address needs `MCP_AUTH_TOKEN` (or an explicit `MCP_ALLOW_UNAUTHENTICATED=true`).
  Docker and Cloud Run users must set one of them. Localhost mode also rejects foreign `Host` headers.
- **`MCP_READ_ONLY=true`** registers only tools that cannot change anything remotely.
- All tools carry MCP annotations (`readOnlyHint`, `destructiveHint`).
- Locked libraries with published security fixes were updated (checked with `deps-mcp`).
- These now return a preview until called with `confirm=true`: `k8s_scale`, `k8s_restart`, `k8s_apply`.

### Fixed
- **`k8s_apply` bypassed the image guard.** Deployment manifests whose containers or init containers use `latest`
  or no tag are rejected, matching `k8s_trigger_deployment_rollout`.
- **`k8s_events` returned an arbitrary 30 events.** Events are sorted by time (lastTimestamp / eventTime), so the
  newest 30 are returned, now with timestamps and counts.
- **`k8s_list_secret_names` downloaded secret values.** It uses a metadata-only (`PartialObjectMetadataList`)
  request, so secret data never leaves the API server; very old clusters fall back to a normal list.

### Added
- `tests/test_k8s_bugfixes.py`: 8 regression tests.
