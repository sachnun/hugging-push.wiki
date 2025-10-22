# Troubleshooting

Common issues and solutions.

## Authentication Errors

### Error: "Failed to get username from Hugging Face"

**Cause**: Invalid or expired Hugging Face token.

**Solution**:
1. Verify your token at https://huggingface.co/settings/tokens
2. Ensure the token has "Write" permission
3. Update the `HF_TOKEN` secret in GitHub

---

## Repository Errors

### Error: "Error creating repository"

**Cause**: API permission issues or invalid repository configuration.

**Solution**:
- Check that your HF token has write access
- Verify `repo_type` is one of: `space`, `model`, `dataset`
- If using spaces, ensure `space_sdk` is valid: `gradio`, `streamlit`, `static`, `docker`

---

## Directory Errors

### Error: "Directory work/... does not exist"

**Cause**: Checkout step is missing or using wrong directory.

**Solution**: The action includes `actions/checkout@v2` by default, but if you're using a custom checkout, ensure it's before the hugging-repo action:

```yaml
steps:
  - uses: actions/checkout@v3  # Must be before hugging-repo
  - uses: sachnun/hugging-repo@v1
    with:
      hf_token: ${{ secrets.HF_TOKEN }}
```

---

## Auto-detection Issues

### Wrong SDK detected for my Space

**Cause**: Auto-detection looks for `Dockerfile` to determine if it's a Docker space.

**Solution**: Explicitly set `space_sdk`:

```yaml
with:
  space_sdk: 'gradio'  # or 'streamlit', 'static', 'docker'
```

---

## Git Errors

### Error: "fatal: not a git repository"

**Cause**: The action removes and reinitializes git in the working directory.

**Solution**: This is expected behavior. The action creates a fresh git repository and force pushes to Hugging Face.

---

## General Debugging

Enable debug logging in your workflow:

```yaml
env:
  ACTIONS_STEP_DEBUG: true
```

Or check the action logs for detailed output:
- Repo ID
- GitHub repository name
- Auto-detected SDK (if applicable)
- Repository URL
- Upload status

---

## Still Having Issues?

- Check the [action logs](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/using-workflow-run-logs) for detailed error messages
- Open an issue: https://github.com/sachnun/hugging-repo/issues
- Verify your setup against the [examples](Examples)
