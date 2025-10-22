# Examples

Real-world examples of using hugging-repo.

## Gradio Space (Auto-detected)

```yaml
name: Deploy Gradio App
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
          # space_sdk will auto-detect as 'gradio'
```

## Docker Space

```yaml
name: Deploy Docker Space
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
          # space_sdk will auto-detect as 'docker' if Dockerfile exists
```

## Streamlit Space

```yaml
name: Deploy Streamlit App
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
          space_sdk: 'streamlit'
```

## Model Repository

```yaml
name: Deploy Model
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
          hf_repo: 'my-awesome-model'
          repo_type: 'model'
```

## Dataset Repository

```yaml
name: Deploy Dataset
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
          hf_repo: 'my-dataset'
          repo_type: 'dataset'
```

## Private Repository

```yaml
name: Deploy Private Space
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
          private: true
```

## Deploy on Release

```yaml
name: Deploy on Release
on:
  release:
    types: [published]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: sachnun/hugging-repo@v1
        with:
          hf_token: ${{ secrets.HF_TOKEN }}
```

## Manual Trigger

```yaml
name: Manual Deploy
on:
  workflow_dispatch:
    inputs:
      environment:
        description: 'Environment to deploy'
        required: true
        default: 'production'

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: sachnun/hugging-repo@v1
        with:
          hf_token: ${{ secrets.HF_TOKEN }}
          hf_repo: 'my-${{ github.event.inputs.environment }}-space'
```
