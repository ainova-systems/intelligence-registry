# Intelligence Registry

The package index for [intelligence](https://github.com/ainova-systems/intelligence-sync) — the CLI that builds, versions and distributes AI agent intelligence.

```bash
npm install -g @ainova-systems/intelligence
intelligence add @ainova-systems/core
```

`@ainova-systems/*` resolves through the copy of this index bundled with the CLI, so nothing here needs to be configured to install those packages. Bind the scope explicitly to always read the newest index straight from this repository:

```bash
intelligence registry add @ainova-systems https://github.com/ainova-systems/intelligence-registry.git
```

## Packages

| Package | Contents |
|---|---|
| `@ainova-systems/core` | Engineering discipline for AI-first development — context engineering, artifact-derived status, review and diagnosis loops |
| `@ainova-systems/spec` | Spec-driven delivery — specifications, decision records, sliced execution |

## Running your own registry

A registry is just a git repository with an `index.yaml` at its root, in this format:

```yaml
packages:
  "@acme/backend":
    url: "https://github.com/acme/intelligence.git"
    path: "packs/backend"      # omit when the repository *is* the package
```

Bind it once per organization — `intelligence registry add @acme <repo-url>` — and every `intelligence add @acme/<name>` resolves through it. Access control is your git host's: a private registry is a private repository, and the CLI reaches it with the credentials git already has. Package versions come from each source repository's `x.y.z` tags.
