# Platform Capability Matrix

**caniuse.com for AI coding platforms** — a community-maintained database of what each AI platform generates correctly, what it gets wrong, and how to fix it.

**Live at:** [aismiths.cloud/platforms](https://aismiths.cloud/platforms)

---

## Platforms Covered

| Platform | Auth | Payments | Database | Deployment | Security |
|----------|------|----------|----------|------------|----------|
| [Bolt.new](platforms/bolt-new.yaml) | ⚠ | ✗ | ✗ | ✓ | ✗ |
| [Loveable](platforms/loveable.yaml) | ⚠ | ⚠ | ✗ | ✓ | ⚠ |
| [Replit](platforms/replit.yaml) | ⚠ | ✗ | ✗ | ✗ | ⚠ |

**Legend:** ✓ Works · ⚠ Partial/inconsistent · ✗ Broken by default

---

## How it works

- Each platform has a YAML file in `platforms/` documenting its capabilities
- Each capability category has a spec in `capabilities/` defining what "pass" means
- Every broken item links to the [rescue guide](https://aismiths.cloud/guides) that explains the fix
- The matrix is rendered at [aismiths.cloud/platforms](https://aismiths.cloud/platforms)

## Contributing

Found a bug that isn't documented? Platform shipped an update that changes a rating? PRs welcome.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the data format and review process.

**What makes a good contribution:**
- You've personally reproduced the issue
- You're documenting the *default* output — what the platform generates without explicit prompting to fix security issues
- You link to the relevant rescue guide (or open an issue requesting one)

## Data format

Each platform file follows this schema:

```yaml
name: Platform Name
slug: platform-slug
url: https://platform.url
description: "One-line description"
last_verified: YYYY-MM-DD

capabilities:
  auth:
    feature_name:
      status: pass | warn | fail
      notes: "What specifically happens — be concrete"
      guide: guide-slug   # optional, links to aismiths.cloud/guides/[slug]
```

Status meanings:
- `pass` — Works correctly in the default generated output
- `warn` — Works sometimes, or requires knowing what to ask for, or breaks in production
- `fail` — Broken in the default output — needs a fix before launch

## License

Data is licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — share and adapt freely with attribution.

---

*Maintained by the [Smith community](https://aismiths.cloud) — the AI project rescue marketplace.*
