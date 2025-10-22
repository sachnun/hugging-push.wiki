# Getting Started

This guide will help you set up hugging-repo in your GitHub repository.

## Prerequisites

- A GitHub repository
- A Hugging Face account
- A Hugging Face API token with write access

## Step 1: Get Your Hugging Face Token

1. Go to https://huggingface.co/settings/tokens
2. Click "New token"
3. Give it a name (e.g., "GitHub Actions")
4. Select "Write" permission
5. Click "Generate token"
6. Copy the token

## Step 2: Add Token to GitHub Secrets

1. Go to your GitHub repository
2. Click **Settings** → **Secrets and variables** → **Actions**
3. Click **New repository secret**
4. Name: `HF_TOKEN`
5. Value: Paste your Hugging Face token
6. Click **Add secret**

## Step 3: Create Workflow File

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Hugging Face

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: sachnun/hugging-repo@v1
        with:
          hf_token: ${{ secrets.HF_TOKEN }}
```

## Step 4: Push and Deploy

Commit and push your workflow file. The action will automatically sync your repository to Hugging Face!

## Next Steps

- [Configuration Guide](Configuration-Guide) - Learn about all available options
- [Examples](Examples) - See real-world examples
