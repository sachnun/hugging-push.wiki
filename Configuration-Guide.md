# Configuration Guide

All available configuration options for hugging-repo.

## Input Parameters

### `hf_token` (required)

Your Hugging Face API token with write access.

```yaml
with:
  hf_token: ${{ secrets.HF_TOKEN }}
```

### `hf_repo` (optional)

The Hugging Face repository ID. Can be:
- Short name: `"my-repo"` (will use your HF username)
- Full path: `"username/my-repo"`

**Default**: Same as GitHub repository name

```yaml
with:
  hf_repo: 'my-awesome-space'
```

### `repo_type` (optional)

Type of Hugging Face repository.

**Options**: `space`, `model`, `dataset`
**Default**: `space`

```yaml
with:
  repo_type: 'model'
```

### `space_sdk` (optional)

SDK type for Hugging Face Spaces (only used when `repo_type: space`).

**Options**: `gradio`, `streamlit`, `static`, `docker`
**Default**: Auto-detected (see below)

**Auto-detection logic**:
- If `Dockerfile` exists → `docker`
- Otherwise → `gradio`

```yaml
with:
  space_sdk: 'streamlit'
```

### `private` (optional)

Create repository as private (only applies when creating new repo).

**Options**: `true`, `false`
**Default**: `false`

```yaml
with:
  private: true
```

## Complete Example

```yaml
- uses: sachnun/hugging-repo@v1
  with:
    hf_token: ${{ secrets.HF_TOKEN }}
    hf_repo: 'username/my-space'
    repo_type: 'space'
    space_sdk: 'gradio'
    private: false
```
