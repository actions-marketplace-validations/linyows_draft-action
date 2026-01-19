# Draft Action

GitHub Action for [draft](https://github.com/linyows/draft) - A markdown template generator.

Automatically generate and update index files for ADR, Design Docs, and other document templates.

## Usage

```yaml
name: Update Docs Index

on:
  push:
    branches: [main]
    paths:
      - 'docs/**'

jobs:
  index:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: linyows/draft-action@v1
        with:
          templates: |
            adr
            design
```

## Inputs

| Name | Description | Required | Default |
|------|-------------|----------|---------|
| `templates` | Templates to generate index for (newline-separated) | Yes | - |
| `version` | Draft version to use | No | `latest` |
| `commit` | Whether to commit and push changes | No | `true` |
| `commit_message` | Custom commit message | No | `Update docs index by draft [skip ci]` |
| `add_pattern` | Git add pattern for changed files | No | `docs/*/README.md` |

## Outputs

| Name | Description |
|------|-------------|
| `changed` | Whether any changes were made (`true` or empty) |

## Examples

### Basic usage

```yaml
- uses: linyows/draft-action@v1
  with:
    templates: |
      adr
      design
```

### With custom commit message

```yaml
- uses: linyows/draft-action@v1
  with:
    templates: |
      adr
    commit_message: 'docs: update ADR index'
```

### Without auto-commit

```yaml
- uses: linyows/draft-action@v1
  id: draft
  with:
    templates: |
      adr
    commit: 'false'

- name: Create Pull Request
  if: steps.draft.outputs.changed == 'true'
  uses: peter-evans/create-pull-request@v5
  with:
    title: 'docs: update index'
    branch: update-docs-index
```

### Specific version

```yaml
- uses: linyows/draft-action@v1
  with:
    templates: |
      adr
    version: 'v0.1.0'
```

## License

MIT
