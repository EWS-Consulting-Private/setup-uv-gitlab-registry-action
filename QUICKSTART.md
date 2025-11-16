# Quick Start Guide

## 1. Get Your GitLab Project ID

Visit your GitLab project page. The project ID is shown at the top, or you can find it in the URL.

## 2. Create a GitLab Token

**Option A: Project Access Token (Recommended)**

1. Go to your GitLab project → Settings → Access Tokens
2. Create a token with `read_api` scope
3. Copy the token

**Option B: Personal Access Token**

1. GitLab → Preferences → Access Tokens
2. Create token with `read_api` scope
3. Copy the token

## 3. Add Token to GitHub

**As Repository Variable (for public workflows):**

1. GitHub repo → Settings → Secrets and variables → Actions
2. Click "New repository variable"
3. Name: `GITLAB_API_READ_TOKEN`
4. Value: (paste your token)

**As Repository Secret (for sensitive workflows):**

1. GitHub repo → Settings → Secrets and variables → Actions
2. Click "New repository secret"
3. Name: `GITLAB_API_TOKEN`
4. Value: (paste your token)

## 4. Use in Workflow

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: astral-sh/setup-uv@v7
      
      - uses: EWS-Consulting-Public/setup-uv-gitlab-registry-action@v1
        with:
          token: ${{ vars.GITLAB_API_READ_TOKEN }}
          project-id: 'YOUR_PROJECT_ID'  # Replace with your project ID
      
      - run: uv sync
      - run: uv run pytest
```

## 5. Test It

Push your workflow and check the Actions tab in GitHub!

## Troubleshooting

**Problem:** "Token is empty" error

**Solution:** Make sure you created the GitHub variable/secret with the correct name

---

**Problem:** Packages not found

**Solution:**

1. Verify project ID is correct
2. Check token has `read_api` scope
3. Ensure packages exist in GitLab Package Registry

---

**Problem:** 401 Unauthorized

**Solution:** Token might have expired (Project Access Tokens expire). Create a new one.

## Next Steps

- See [README.md](README.md) for full documentation
- Check [examples/](examples/) for more workflow examples
- Read [CONTRIBUTING.md](CONTRIBUTING.md) to contribute
