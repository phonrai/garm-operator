# GitHub Repository Platform — ABSOLUTE RULES

This repository is hosted on **GitHub**. You MUST use the `gh` CLI for all PR and issue operations.

---

## Branch Naming Convention

All feature branches MUST follow this format:

```
feat/<description-with-dashes>
```

**Examples**: `feat/restructure-single-module`, `feat/s3-storage-layer`, `feat/mcp-server-tools`

## Pull Requests

Create PRs via `gh pr create`:

```bash
gh pr create \
  --base main \
  --head "feat/<description>" \
  --title "<type>: <short description>" \
  --body "$(cat <<'EOF'
## Summary
- <bullet points describing the changes>
EOF
)"
```

**IMPORTANT**: After creating a PR, you MUST ALWAYS report the full PR URL back to the user.
