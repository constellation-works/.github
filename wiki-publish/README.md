# wiki-publish

Copies a repository's `docs/wiki/` to its wiki. It shows the difference and
pushes nothing unless `publish` is `true`.

## Using it

The calling workflow must:

- **name this action by a full commit**, never by a branch or tag;
- **give `contents: write` to this one job only**, and nothing to any other;
- start by hand, and check the repository out first without keeping
  credentials.

```yaml
name: wiki-publish

on:
  workflow_dispatch:
    inputs:
      publish:
        description: "Push to the wiki (unticked: show the difference only)"
        type: boolean
        default: false

permissions: {}

concurrency:
  group: wiki-publish

jobs:
  wiki:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    permissions:
      contents: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: constellation-works/.github/wiki-publish@<full commit id>
        with:
          adopted: <full id of the newest wiki commit>
          publish: ${{ inputs.publish }}
```

The wiki must already have a first page: GitHub creates the wiki's repository
only then.

## What the page needs

`docs/wiki/` holds `Home.md` and any other pages as plain, visible files, with
no folders or links. `Home.md` has a line naming a published release of the
same repository:

```markdown
This guide follows [Project v1.2.3](https://github.com/OWNER/REPO/releases/tag/v1.2.3).
```

The run is refused when that release is a draft, a prerelease or missing. The
line cannot show that the rest of the page is released: keep text about the next
version out of `docs/wiki/` until that release is out.

## What stops a run

- The wiki holds a commit after `adopted` that this action did not make. Copy
  the edit into `docs/wiki/` and move `adopted` to that commit in a reviewed
  change.
- The wiki no longer contains `adopted`.
- `publish` is `true` on a ref other than `agent-main`.

The push is a plain one: it is rejected, never forced, when the wiki moved in
the meantime.
