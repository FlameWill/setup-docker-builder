# FlameWill Docker builder

`docker/setup-buildx-action`, with a Docker layer cache on [FlameWill](https://flamewill.com) runners. Everywhere else it is exactly
`docker/setup-buildx-action`.

```yaml
steps:
  - uses: flamewill/setup-docker-builder@v1
  - uses: docker/build-push-action@v7
    with:
      push: true
      tags: ghcr.io/you/api:latest
```

Building more than one image? Give each its own `cache-key` (`with: cache-key: api`).

## What you get

- Unchanged layers are simply there: a build needs no `cache-from` or `cache-to`, and spends no time importing or exporting a cache.
- Only builds on the default branch save the cache, so a pull request or another branch reads it but can never put a layer into it that
  a release build would reuse.
- The `cache-from` and `cache-to` outputs stay, always empty, so workflows written for the earlier version keep working.

The other inputs are `docker/setup-buildx-action`'s
(`version`, `driver-opts`, `buildkitd-flags`, `buildkitd-config`, `buildkitd-config-inline`, `platforms`, `name`, `cleanup`).
