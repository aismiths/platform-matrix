# Contributing to the Platform Matrix

The matrix is only valuable if it's accurate. Contributions that fix wrong data, add new platforms, or document newly discovered issues are the highest-value PRs.

## Before you open a PR

1. **Reproduce the issue yourself.** Test with a fresh project using the platform's default generation — not a heavily prompted one.
2. **Check if it's already documented.** Search the relevant platform YAML before adding a duplicate finding.
3. **Link to a rescue guide.** If one exists, add the `guide:` field. If you need a guide that doesn't exist, [open an issue in rescue-guides](https://github.com/aismiths/rescue-guides/issues/new).

## Updating an existing entry

1. Fork this repo
2. Edit the relevant `platforms/[platform-slug].yaml` file
3. Update `last_verified` to today's date
4. Open a PR with: what you changed, how you verified it, and the platform version/date you tested

## Adding a new platform

1. Copy `platforms/bolt-new.yaml` as a starting point
2. Work through each capability category — `pass`, `warn`, or `fail` with concrete notes
3. Add the platform to the table in `README.md`
4. Open a PR — include a brief description of the platform and why it's worth covering

## Adding a new capability check

If a platform has a notable behaviour that isn't covered by any existing check:

1. Check if it fits an existing capability category (auth, payments, database, deployment, security)
2. Add the check key to the relevant `capabilities/[category].yaml` with `name`, `description`, `pass_criteria`, and `common_failures`
3. Add the new check to the platform YAML files for any platforms you've tested it on
4. Leave it out of platforms you haven't tested — unknown is better than wrong

## Review process

PRs are reviewed weekly. Response time: 3–5 business days.

Merge criteria:
- Data is reproducible (include how you tested)
- Notes are concrete ("OAuth callback route missing exchangeCodeForSession" not "OAuth is broken")
- `last_verified` is updated
- No new platform added without at least 3 capability categories covered

## Questions?

Open an issue with the `question` label or email guides@aismiths.cloud.
