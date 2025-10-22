# Architecture

Technical details about how hugging-repo works.

## Overview

Hugging Repo is implemented entirely in pure Bash with no Python dependencies. It consists of two main components:

### 1. action.yml

GitHub Action composite definition that:
- Checks out the current repository
- Executes `push.sh` with configured parameters
- Defines inputs: `hf_repo`, `hf_token`, `repo_type`, `space_sdk`, `private`

### 2. push.sh

Core Bash script (186 lines) that performs the sync operation.

## Workflow Diagram

```
┌─────────────────────┐
│  GitHub Workflow    │
│   Triggered         │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  actions/checkout   │
│  (Composite step)   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│    push.sh          │
│  Execution starts   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Parse Arguments    │
│  Validate params    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Auto-detect SDK?   │
│  (if needed)        │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Get HF Username    │
│  (if no namespace)  │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Create HF Repo     │
│  via API            │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Git Init & Config  │
│  Remove old .git    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Force Push to HF   │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Sync Complete      │
└─────────────────────┘
```

## Key Implementation Details

### Repository URL Construction

If `hf_repo` doesn't contain "/", the script:
1. Calls HF API `whoami-v2` endpoint
2. Gets the authenticated username
3. Constructs full `namespace/repo` format

```bash
if [[ ! "$HF_REPO" =~ "/" ]]; then
    USERNAME=$(curl -s -X GET "https://huggingface.co/api/whoami-v2" \
        -H "Authorization: Bearer $HF_TOKEN" | jq -r '.name')
    HF_REPO="$USERNAME/$HF_REPO"
fi
```

### Auto-detection Logic

For spaces without explicit `space_sdk`:

```bash
if [ "$REPO_TYPE" = "space" ] && [ -z "$SPACE_SDK" ]; then
    if [ -f "$DIRECTORY/Dockerfile" ]; then
        SPACE_SDK="docker"
    else
        SPACE_SDK="gradio"
    fi
fi
```

### Repository Creation

Uses Hugging Face `/api/repos/create` endpoint:

```bash
# For spaces
{
  "type": "space",
  "sdk": "gradio",
  "private": false
}

# For models/datasets
{
  "type": "model",  # or "dataset"
  "private": false
}
```

HTTP codes `200` (created) and `409` (already exists) are both considered successful.

### Git Workflow

```bash
# Remove existing .git
rm -rf .git

# Initialize fresh repo
git init
git checkout -b main

# Add and commit
git add .
git commit -m "Synced repo using 'sync_with_huggingface' Github Action"

# Force push
git push --force space main
```

### Error Handling

Uses `set -e` to exit on any error. Key validations:
- Required parameters: `HF_TOKEN`, `GITHUB_REPO`
- Directory existence check
- API response validation

## Directory Structure

The action expects GitHub Actions checkout pattern:

```
work/
└── repo-name/
    └── repo-name/
        ├── app.py
        ├── requirements.txt
        └── ...
```

This is automatically created by `actions/checkout@v2`.

## Dependencies

- **curl** - For Hugging Face API calls
- **jq** - For JSON processing (building payloads, parsing responses)
- **git** - For repository operations

All dependencies are pre-installed on GitHub Actions runners.

## API Endpoints Used

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/whoami-v2` | GET | Get authenticated username |
| `/api/repos/create` | POST | Create HF repository |
| Git push to `huggingface.co/spaces/` | - | Sync content |

## Security Considerations

- Token is passed via environment variable (not logged)
- Uses HTTPS for all API calls
- Token embedded in git remote URL (standard practice)
- Force push ensures content matches exactly

## Performance

- Minimal overhead (pure Bash)
- Single API call for username resolution (cached if namespace provided)
- Single API call for repo creation
- Git operations are standard and efficient
