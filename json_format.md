# Winter LSP DB format (`lspdb.json`)

This repo contains Winter's vendored LSP server database (`lspdb.json`). Winter reads the installed copy at:

```text
<data>/lsp/lspdb.json
```

(Usually `~/.local/share/winter/lsp/lspdb.json`.)

The DB is **strict JSON**:

- UTF-8
- double-quoted keys and strings
- no comments
- no trailing commas

Use `example_lsp.json` as a starting point.

## Top-level shape

```json
{
  "version": 1,
  "meta": {
    "generated": 1796227855
  },
  "servers": { },
  "packages": { }
}
```

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `version` | integer | yes | Schema version. Current Winter expects `1`. |
| `meta` | object | no | Informational metadata (ignored by Winter runtime). |
| `servers` | object | yes | Server definitions, keyed by server name (e.g. `lua_ls`). |
| `packages` | object | no | Install recipes, keyed by package name (e.g. `lua-language-server`). |

## Server entry (`servers.<server_name>`)

A server entry tells Winter how to start a language server and when to attach it.

```json
"make_ls": {
  "cmd": ["make-ls"],
  "filetypes": ["make"],
  "root_markers": [["Makefile", "makefile", "GNUmakefile"], [".git"]],
  "package": "make-ls"
}
```

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `cmd` | string[] | yes | Command argv. `cmd[0]` is the executable; Winter prefers `<data>/lsp/bin/<cmd0>`, then falls back to `PATH`. `${pid}` in any arg is replaced with Winter's process id. |
| `filetypes` | string[] | yes | Winter filetypes this server attaches to. Makefiles are detected as `make`. |
| `root_markers` | array | no | Project-root markers. Each item is a group: a string or an array of strings. Groups are tried in order (nearest directory first). Names inside a group are alternatives. `*` globs are supported (e.g. `*.sln`). |
| `workspace_required` | bool | no | If `true`, start only when a root marker is found. If `false`/absent, Winter falls back to the current working directory / file directory. |
| `settings` | object | no | LSP `settings` sent during initialization/configuration. |
| `init_options` | object | no | LSP `initializationOptions`. |
| `root_dir` | string | no | User-config override (normally not stored in the DB). If set, it wins over marker search. |
| `root_dir_fn` | bool | no | Metadata only (`:lsp info` shows that root markers are approximate). |
| `package` | string | no | Key in `packages`. Omit for manually installed servers. |

### Manual server (no Winter-managed install)

If the binary is built/installed by hand, keep only the server entry and omit `package`:

```json
"my_manual_ls": {
  "cmd": ["my-manual-ls", "--stdio"],
  "filetypes": ["my-lang"],
  "root_markers": [["myproject.json"], [".git"]]
}
```

Put the executable on `PATH` or in `~/.local/share/winter/lsp/bin/`. Winter auto-enable only registers servers whose managed package is installed, so a manual server usually needs config:

```lua
winter.lsp.setup('my_manual_ls', {
  cmd = { 'my-manual-ls', '--stdio' },
})
```

## Package entry (`packages.<package_name>`)

A package entry tells Winter how to install/update a server.

Common fields:

| Field | Type | Required | Meaning |
| --- | --- | --- | --- |
| `name` | string | recommended | Package name (should match the object key). |
| `purl` | string | yes | Package URL. Must include `@version` (Winter rejects recipes with no version). |
| `type` | string | yes | Install backend. |
| `version` | string | yes | Version used for receipts/updates. Keep consistent with the purl version. |
| `source` | object | depends | Backend-specific source metadata. |
| `bin` | object | yes (for installs) | Executables to expose as `<data>/lsp/bin/<name>`. |
| `server` | string | recommended | Server name this package belongs to. |
| `homepage` | string | no | Project/homepage URL. |
| `languages` | string[] | no | Human-readable language labels. |

### Supported install backends (current Winter)

Winter's installer currently supports these `type` values:

- `npm`
- `pypi`
- `cargo`
- `golang`
- `github`

Other types present in some databases (e.g. `gem`, `nuget`, `luarocks`, `openvsx`, `generic`) are not installable by current Winter unless support is added.

## Backend: `golang` (`go install`)

```json
"make-ls": {
  "name": "make-ls",
  "purl": "pkg:golang/github.com/owenrumney/make-ls@v0.1.27#cmd/make-ls",
  "type": "golang",
  "version": "v0.1.27",
  "source": {
    "id": "pkg:golang/github.com/owenrumney/make-ls@v0.1.27#cmd/make-ls"
  },
  "bin": {
    "make-ls": "golang:make-ls"
  }
}
```

- Install command shape: `GOBIN="$PWD/bin" go install '<module[/subpath]@version>'`
- The command subpath comes from the purl fragment: `#cmd/make-ls`.
- `bin` values must use the `golang:` prefix and point at the executable name in `bin/`.
- The Go module version/tag must be valid for `go install` (usually `v...`).

Fork note: if a fork's `go.mod` still declares the upstream module path, `go install github.com/<fork>/...@tag` can fail with a module-path mismatch. In that case use a GitHub release asset, a build recipe, or manual install.

## Backend: `github` release asset (download binary)

```json
"make-ls": {
  "name": "make-ls",
  "purl": "pkg:github/Jlesster/make-ls@v0.1.27-fork.1",
  "type": "github",
  "version": "v0.1.27-fork.1",
  "source": {
    "id": "pkg:github/Jlesster/make-ls@v0.1.27-fork.1",
    "asset": [
      {
        "target": "linux_x64",
        "file": "make-ls_linux_amd64.tar.gz"
      }
    ]
  },
  "bin": {
    "make-ls": "make-ls"
  }
}
```

- Download URL is built as:
  `https://github.com/<purl-name>/releases/download/<purl-version>/<file>`
- `asset` may be an object or an array.
- `target` may be a string or array of strings.
- `file` must be a single string (not an array). It may include a destination as `file:dest` (e.g. `archive.tar.gz:libexec`).
- Supported archive/file forms: `.tar.gz`, `.tgz`, `.tar.xz`, `.tar.bz2`, `.zip`, `.vsix`, `.gz`, or a bare executable.
- `bin` maps the installed command name to the extracted path (or `runner:path`). For raw binaries you can use `{{source.asset.file}}`.
- Templates supported in asset/bin strings: `{{version}}`, `{{source.asset.<field>}}`; filters `| strip_prefix "..."` and `| strip_suffix "..."`.

Target selection (best match wins):

- Linux x64 (glibc): `linux_x64_gnu`, `linux_x64`, `linux`, `unix`
- Linux x64 (musl): `linux_x64_musl`, `linux_x64`, `linux`, `unix`
- macOS arm64: `darwin_arm64`, `darwin`, `unix`
- macOS x64: `darwin_x64`, `darwin`, `unix`

Release checklist for this backend:

- Release tag matches the purl version exactly.
- Asset filename matches `file` exactly.
- Asset is public (no auth required).
- Update both `purl` and `version` when cutting a new release.

## Backend: `github` build from source

```json
"make-ls": {
  "name": "make-ls",
  "purl": "pkg:github/Jlesster/make-ls@v0.1.27-fork.1",
  "type": "github",
  "version": "v0.1.27-fork.1",
  "source": {
    "id": "pkg:github/Jlesster/make-ls@v0.1.27-fork.1",
    "build": {
      "run": "mkdir -p bin\ngo build -o bin/make-ls ./cmd/make-ls"
    }
  },
  "bin": {
    "make-ls": "bin/make-ls"
  }
}
```

- Winter clones/fetches the `purl` version (`git init` + `git fetch --depth 1` + checkout) and runs `source.build.run`.
- `source.build.requires` (optional array) adds required tools to the preflight check.
- `bin` values are paths (or `runner:path`) relative to the package directory.

## Other backends (quick reference)

### npm

- `bin` values use `npm:<exe>` (linked from `node_modules/.bin/`).
- Optional `source.extra_packages`.

### pypi

- `bin` values use `pypi:<exe>` (linked from `venv/bin/`).
- Optional purl `?extra=...` and `source.extra_packages`.

### cargo

- `bin` values use `cargo:<exe>` (linked from `bin/`).
- Purl qualifiers supported: `locked`, `features`, `repository_url`, `rev`.

## Validation checklist

Before committing:

1. JSON parses (no trailing commas/comments).
2. `version` is `1`.
3. Every server has a non-empty `cmd` string array and a `filetypes` string array.
4. Every `servers.<name>.package` points to an existing `packages` key (or omit `package` for manual installs).
5. Every installable package has `type`, `purl` (with `@version`), `version`, and a valid `bin` mapping for its backend.
6. For `github` assets, the release tag and asset filename match the recipe exactly.

Quick local check:

```sh
python -m json.tool lspdb.json >/dev/null
python -m json.tool example_lsp.json >/dev/null
```

## Commit / refresh workflow

1. Edit `lspdb.json` (or copy from `example_lsp.json`).
2. Validate JSON locally.
3. Commit and push.
4. In Winter, run `:lsp refresh`.

Notes:

- A failed refresh should leave the existing installed DB in place.
- If the DB is hosted on a public GitHub URL, unauthenticated downloads can see raw-content/CDN lag briefly after a push.
- For `github` release-asset recipes, bump both `purl` version and `version` for every new release.
