# Setup uv with GitLab Package Registry

**GitHub Action to configure [uv](https://github.com/astral-sh/uv) to install
packages from GitLab Package Registry.**

This action sets up HTTP authentication and configures uv's index settings to
work with GitLab's PyPI-compatible package registry.

## Features

- ✅ **Simple setup** - One action call configures everything
- ✅ **Flexible** - Works with gitlab.com or self-hosted GitLab
- ✅ **Secure** - Uses `.netrc` for HTTP basic auth
- ✅ **Multiple registries** - Run multiple times for different registries
- ✅ **uv native** - Uses uv's index configuration (not pip)

## Quick Start

```yaml
- uses: astral-sh/setup-uv@v7 # Install uv first

- uses: EWS-Consulting-Private/setup-uv-gitlab-registry-action@v1
  with:
    token: ${{ vars.GITLAB_API_READ_TOKEN }}
    project-id: '75984310' # Your GitLab project ID

- run: uv pip install your-private-package
```

## Inputs

### Required

| Input        | Description                                              |
| ------------ | -------------------------------------------------------- |
| `token`      | GitLab Personal/Project Access Token with `read_api`    |
| `project-id` | GitLab project ID containing the package registry        |

### Optional

| Input            | Description                                          | Default              |
| ---------------- | ---------------------------------------------------- | -------------------- |
| `upload-token`   | GitLab token with write access (for publishing)     | `''` (not set)       |
| `gitlab-url`     | GitLab instance URL                                  | `https://gitlab.com` |
| `index-name`     | Name for the package index in uv.toml               | `gitlab`             |
| `set-as-default` | Set this index as the default for uv                 | `false`              |
| `explicit`       | Only use when explicitly specified                   | `false`              |
| `install-uv`     | Install uv if not already present                    | `false`              |

## Usage Examples

### Basic Usage (gitlab.com)

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: astral-sh/setup-uv@v7
        with:
          enable-cache: true
      
      - uses: EWS-Consulting-Private/setup-uv-gitlab-registry-action@v1
        with:
          token: ${{ vars.GITLAB_API_READ_TOKEN }}
          project-id: '75984310'
      
      - run: uv sync
      - run: uv run pytest
```

### Self-Hosted GitLab

```yaml
- uses: EWS-Consulting-Private/setup-uv-gitlab-registry-action@v1
  with:
    token: ${{ secrets.GITLAB_TOKEN }}
    project-id: '12345'
    gitlab-url: 'https://gitlab.company.com'
    index-name: 'company-gitlab'
```

### Multiple Registries

```yaml
- uses: EWS-Consulting-Private/setup-uv-gitlab-registry-action@v1
  with:
    token: ${{ vars.PUBLIC_GITLAB_TOKEN }}
    project-id: '75984310'
    index-name: 'gitlab-public'

- uses: EWS-Consulting-Private/setup-uv-gitlab-registry-action@v1
  with:
    token: ${{ secrets.INTERNAL_GITLAB_TOKEN }}
    project-id: '12345'
    gitlab-url: 'https://gitlab.internal.com'
    index-name: 'gitlab-internal'
```

### Set as Default Index

```yaml
- uses: EWS-Consulting-Private/setup-uv-gitlab-registry-action@v1
  with:
    token: ${{ vars.GITLAB_API_READ_TOKEN }}
    project-id: '75984310'
    set-as-default: true  # Use this registry by default
```

### Install uv Automatically

```yaml
- uses: EWS-Consulting-Private/setup-uv-gitlab-registry-action@v1
  with:
    token: ${{ vars.GITLAB_API_READ_TOKEN }}
    project-id: '75984310'
    install-uv: true  # Install uv if not present
```

### Publishing Packages (with upload-token)

```yaml
- uses: EWS-Consulting-Private/setup-uv-gitlab-registry-action@v1
  with:
    token: ${{ vars.GITLAB_API_READ_TOKEN }}  # For installing dependencies
    upload-token: ${{ secrets.GITLAB_API_TOKEN }}  # For publishing packages
    project-id: '75984310'

- run: uv build
- run: uvx twine upload --repository gitlab dist/*
```

**Note:** The `upload-token` requires a token with `api` or `write_repository` scope (not just `read_api`). This configures `~/.pypirc` for twine.
    token: ${{ vars.GITLAB_API_READ_TOKEN }}
    project-id: '75984310'
    install-uv: true  # Install uv if not present
```

## How It Works

This action performs two configuration steps:

### 1. HTTP Authentication (`.netrc`)

Creates/appends to `~/.netrc` with GitLab credentials:

```text
machine gitlab.com
login __token__
password <your-token>
```

This allows uv to authenticate when downloading packages.

### 2. Index Configuration (`uv.toml`)

Creates/appends to `~/.config/uv/uv.toml`:

```toml
[[index]]
name = "gitlab"
url = "https://gitlab.com/api/v4/projects/75984310/packages/pypi/simple"
default = false
explicit = false
authenticate = "always"
ignore-error-codes = [403]
```

This tells uv where to find your private packages.

## GitLab Token Setup

### Option 1: Project Access Token (Recommended)

1. Go to your GitLab project → Settings → Access Tokens
2. Create token with `read_api` scope
3. Add to GitHub as repository/organization variable: `GITLAB_API_READ_TOKEN`

### Option 2: Personal Access Token

1. Go to GitLab → Preferences → Access Tokens
2. Create token with `read_api` scope
3. Add to GitHub secrets

### Finding Your Project ID

Your GitLab project ID is shown at the top of your project page, or in the URL:

```text
https://gitlab.com/your-group/your-project/-/packages
                                         ^^^^^^^^^^^^
                                         Project ID shown here
```

Or via API:

```bash
curl "https://gitlab.com/api/v4/projects/your-group%2Fyour-project"
```

## Troubleshooting

### Packages not found

**Problem:** `uv pip install` can't find your package

**Solution:** Check that:

1. Token has `read_api` scope
2. Project ID is correct (check GitLab project settings)
3. Package exists in registry (`GitLab Project → Packages → Package Registry`)

### Authentication fails

**Problem:** 401 Unauthorized errors

**Solution:**

1. Verify token hasn't expired (Project Access Tokens expire!)
2. Check token has correct scopes
3. Ensure `.netrc` has correct permissions (should be 600)

### Multiple indices conflict

**Problem:** Packages installed from wrong registry

**Solution:** Use explicit package sources in `pyproject.toml`:

```toml
[tool.uv.sources]
my-private-package = { index = "gitlab" }
```

## Complete Workflow Example

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ["3.12", "3.13"]
    
    steps:
      - uses: actions/checkout@v4
      
      - uses: astral-sh/setup-uv@v7
        with:
          enable-cache: true
      
      - run: uv python install ${{ matrix.python-version }}
      
      - uses: EWS-Consulting-Private/setup-uv-gitlab-registry-action@v1
        with:
          token: ${{ vars.GITLAB_API_READ_TOKEN }}
          project-id: '75984310'
      
      - name: Install dependencies
        run: uv sync --frozen
      
      - name: Run tests
        run: uv run pytest
```

## Related Actions

- [astral-sh/setup-uv](https://github.com/astral-sh/setup-uv) - Install uv
- [actions/checkout](https://github.com/actions/checkout) - Checkout code

## License

MIT

## Contributing

Contributions welcome! Please open an issue or PR.

## Changelog

### v1.0.0 (2025-11-16)

- Initial release
- Support for GitLab.com and self-hosted GitLab
- Multiple registry support
- Optional uv installation
