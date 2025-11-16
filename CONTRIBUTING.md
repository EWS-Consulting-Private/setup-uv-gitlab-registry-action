# Contributing to setup-uv-gitlab-registry-action

Thank you for your interest in contributing!

## Development Setup

```bash
# Clone the repository
git clone https://github.com/EWS-Consulting-Public/setup-uv-gitlab-registry-action.git
cd setup-uv-gitlab-registry-action

# Test locally (requires act or GitHub Actions)
act -j test-basic
```

## Testing Changes

The action is tested using GitHub Actions workflows in `.github/workflows/test.yml`.

To test locally:

1. Make changes to `action.yml`
2. Run test workflow with [act](https://github.com/nektos/act)
3. Or push to a branch and let GitHub Actions run tests

## Submitting Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test thoroughly
5. Commit your changes (`git commit -m 'feat: add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

## Code Style

- YAML files: 2-space indentation
- Bash scripts: Follow ShellCheck recommendations
- Comments: Explain why, not what

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New features
- `fix:` - Bug fixes
- `docs:` - Documentation changes
- `test:` - Test updates
- `refactor:` - Code refactoring

## Release Process

Releases are created using Git tags:

```bash
git tag -a v1.1.0 -m "Release v1.1.0"
git push origin v1.1.0
```

## Questions?

Open an issue for questions or discussions.
