# Intelligence Registry

The package index for [intelligence](https://github.com/ainova-systems/intelligence) — the CLI that builds, versions and distributes AI agent intelligence.

```bash
npm install -g @ainova-systems/intelligence
intelligence package add @ainova-systems/core
```

`intelligence init` seeds this registry into a new project's manifest, so a fresh project already trusts it and the command above just works. An existing project adds it once:

```bash
intelligence registry add https://github.com/ainova-systems/intelligence-registry.git
```

## Packages

| Package | Contents |
|---|---|
| `@ainova-systems/sync` | The engine's own content — the authoring rule, both engine agents and the `intelligence-*` meta-skills. Installed by `init`, pinned to the CLI's engine |
| `@ainova-systems/core` | Engineering discipline for AI-first development — context engineering, artifact-derived status, review and diagnosis loops |
| `@ainova-systems/spec` | Spec-driven delivery — specifications, decision records, sliced execution |

## How resolution works

A project's `registries:` block is a **trust list**, and it is the only way a name resolves. Registries are consulted in the order listed; the first to declare a name serves it. A name that no trusted registry declares is refused — there is no fallback that turns `@org/name` into a GitHub URL, because that is how a stranger's repository ends up installed under a name you thought you knew. Installing without a registry is always an explicit source: `github:org/repo` or `git+<url>`.

Versions are not listed here. They are each source repository's `x.y.z` Git tags, resolved against the range in your manifest and pinned in `intelligence.lock` by URL, path, tag and commit SHA.

## Running your own registry

A registry is just a git repository with an `index.yaml` at its root, in this format:

```yaml
packages:
  "@acme/backend":
    url: "https://github.com/acme/intelligence.git"
    path: "packs/backend"      # omit when the repository *is* the package
```

Add it once per project — `intelligence registry add <repo-url>` — and every package name declared in that registry can resolve through it. Access control is your Git host's: a private registry is a private repository, and the CLI reaches it with the credentials Git already has.
