# Hugging Repo Wiki

Welcome to the **hugging-repo** wiki! This GitHub Action syncs your repository to Hugging Face (spaces, models, or datasets) using pure Bash - no Python dependencies required.

## Quick Links

- [Getting Started](Getting-Started)
- [Configuration Guide](Configuration-Guide)
- [Troubleshooting](Troubleshooting)
- [Examples](Examples)
- [Architecture](Architecture)

## What is Hugging Repo?

Hugging Repo is a lightweight GitHub Action that automatically syncs your GitHub repository to Hugging Face. It supports:

- **Hugging Face Spaces** (Gradio, Streamlit, Docker, Static)
- **Model Repositories**
- **Dataset Repositories**

## Key Features

- Pure Bash implementation (no Python dependencies)
- Auto-detection of Space SDK type
- Support for private repositories
- Automatic namespace resolution
- Force push to ensure content matches

## Quick Start

```yaml
- uses: sachnun/hugging-repo@v1
  with:
    hf_token: ${{ secrets.HF_TOKEN }}
```

[Continue to Getting Started →](Getting-Started)
