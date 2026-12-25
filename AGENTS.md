# Installer distribution

For routine searches, use the narrower allowlist in `.codexignore`. From the repository root, list files with `rg --files --hidden --no-ignore-vcs --ignore-file .codexignore`. This prevents the Git exception for `install.sh` from overriding the search filter.

Verify the generated `install.sh` with `bash -n` and `cmp` against the release build. Keep the embedded archive out of prompts and logs.
