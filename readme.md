# mise `go:` tools with a package path get `no-result` behind a proxy-only `GOPROXY`

Discussion: [renovatebot/renovate#47821](https://github.com/renovatebot/renovate/discussions/47821)

## Current behavior

mise's go backend takes package paths,
such as `github.com/ogen-go/ogen/cmd/ogen`.
Renovate asks the Go proxy for the versions of that path,
and the proxy answers 404,
because a package path isn't a module path.
With a `GOPROXY` that has no `direct` entry,
both tools in [`mise.toml`](mise.toml) end with:

```
Failed to look up go package github.com/ogen-go/ogen/cmd/ogen: no-result
Failed to look up go package golang.org/x/vuln/cmd/govulncheck: no-result
```

With the default `GOPROXY` (`https://proxy.golang.org,direct`),
the direct lookup can find them,
but `github.com/ogen-go/ogen/cmd/ogen` still fails when no GitHub token is set.

## Expected behavior

Renovate finds each tool's versions in the module that provides it,
as `go install` does,
and proposes `ogen` 1.20.0 → 1.27.0 and `govulncheck` 1.1.0 → 1.10.0.

## Reproduce

The hosted Mend Renovate app uses the default `GOPROXY`,
so run Renovate locally from a clone of this repository:

```sh
GOPROXY=https://proxy.golang.org LOG_LEVEL=debug \
  npx renovate --platform=local --dry-run=lookup
```
