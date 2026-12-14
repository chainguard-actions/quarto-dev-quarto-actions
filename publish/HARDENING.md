<!-- markdownlint-disable -->

# Hardening Report: quarto-dev--quarto-actions--publish/v2.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **quarto-dev--quarto-actions--publish/v2.2.0** was hardened automatically. 9 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Composite step 'Publish' in action.yml breaks both sub-rules.

Rule (a): GitHub expressions are placed straight into the run: script, so a crafted input value runs as shell code:
- line 51: git config --global user.email "${{ inputs.GITHUB_EMAIL }}"
- line 52: git config --global user.name "${{ inputs.GITHUB_USERNAME }}"
- line 60: TARGET="${{ inputs.to }}"
- line 62: TARGET="${{ inputs.target }}"
- line 64: if [ "${{ inputs.render }}" != "true" ]; then
- lines 65 and 67: quarto publish $TARGET ${{ inputs.path }} ...

Rule (b): $TARGET holds input data but is expanded without quotes on lines 65 and 67.

Fix: pass each input through the env: block (for example INPUT_EMAIL, INPUT_USERNAME, INPUT_TO, INPUT_TARGET, INPUT_RENDER, INPUT_PATH) and reference it with double quotes. Use ${TARGET:+"$TARGET"} for the optional positional TARGET.

Locations:

- `action.yml:51`
- `action.yml:52`
- `action.yml:60`
- `action.yml:62`
- `action.yml:64`
- `action.yml:65`
- `action.yml:67`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.GITHUB_EMAIL }}" appears directly in run: block of step "Publish"; move to env: map

Locations:

- `action.yml:51`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.GITHUB_USERNAME }}" appears directly in run: block of step "Publish"; move to env: map

Locations:

- `action.yml:52`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.to }}" appears directly in run: block of step "Publish"; move to env: map

Locations:

- `action.yml:60`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.target }}" appears directly in run: block of step "Publish"; move to env: map

Locations:

- `action.yml:62`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.render }}" appears directly in run: block of step "Publish"; move to env: map

Locations:

- `action.yml:64`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path }}" appears directly in run: block of step "Publish"; move to env: map

Locations:

- `action.yml:65`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path }}" appears directly in run: block of step "Publish"; move to env: map

Locations:

- `action.yml:67`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/publish/action.yml b/publish/action.yml
index 8f05eac..d29a864 100644
--- a/publish/action.yml
+++ b/publish/action.yml
@@ -47,22 +47,28 @@ runs:
         CONNECT_API_KEY: ${{ inputs.CONNECT_API_KEY }}
         NETLIFY_AUTH_TOKEN: ${{ inputs.NETLIFY_AUTH_TOKEN }}
         QUARTO_PUB_AUTH_TOKEN: ${{ inputs.QUARTO_PUB_AUTH_TOKEN }}
+        INPUT_GITHUB_EMAIL: ${{ inputs.GITHUB_EMAIL }}
+        INPUT_GITHUB_USERNAME: ${{ inputs.GITHUB_USERNAME }}
+        INPUT_TO: ${{ inputs.to }}
+        INPUT_TARGET: ${{ inputs.target }}
+        INPUT_RENDER: ${{ inputs.render }}
+        INPUT_PATH: ${{ inputs.path }}
       run: |
-        git config --global user.email "${{ inputs.GITHUB_EMAIL }}"
-        git config --global user.name "${{ inputs.GITHUB_USERNAME }}"
+        git config --global user.email "$INPUT_GITHUB_EMAIL"
+        git config --global user.name "$INPUT_GITHUB_USERNAME"
         # Propagate git credentials to worktrees (required for actions/checkout@v6)
         # See: https://github.com/quarto-dev/quarto-actions/issues/133
-        if git config get includeIf.gitdir:"$(git rev-parse --path-format=absolute --git-dir)".path &>/dev/null; then
-          GIT_DIR=$(git rev-parse --path-format=absolute --git-dir)
-          CRED_PATH=$(git config get --path includeIf.gitdir:"${GIT_DIR}".path)
-          git config set --path includeIf.gitdir:"${GIT_DIR}/worktrees/*".path "${CRED_PATH}"
+        GIT_DIR_ABS="$(git rev-parse --path-format=absolute --git-dir 2>/dev/null || true)"
+        if [ -n "$GIT_DIR_ABS" ] && git config get includeIf.gitdir:"$GIT_DIR_ABS".path &>/dev/null; then
+          CRED_CONFIG_PATH="$(git config get includeIf.gitdir:"$GIT_DIR_ABS".path)"
+          git config --local includeIf.gitdir:"$GIT_DIR_ABS/worktrees/".path "$CRED_CONFIG_PATH"
         fi
-        TARGET="${{ inputs.to }}"
+        TARGET="$INPUT_TO"
         if [ "$TARGET" == "" ]; then
-          TARGET="${{ inputs.target }}"
+          TARGET="$INPUT_TARGET"
         fi
-        if [ "${{ inputs.render }}" != "true" ]; then
-          quarto publish $TARGET ${{ inputs.path }} --no-render --no-browser
+        if [ "$INPUT_RENDER" != "true" ]; then
+          quarto publish ${TARGET:+"$TARGET"} ${INPUT_PATH:+"$INPUT_PATH"} --no-render --no-browser
         else
-          quarto publish $TARGET ${{ inputs.path }} --no-browser
+          quarto publish ${TARGET:+"$TARGET"} ${INPUT_PATH:+"$INPUT_PATH"} --no-browser
         fi

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

I moved all six inputs used in the 'Publish' step's script (GITHUB_EMAIL, GITHUB_USERNAME, to, target, render, path) into its env: block as INPUT_* variables. The script now references them double-quoted. TARGET and path are optional single values, so they are passed as ${TARGET:+"$TARGET"} and ${INPUT_PATH:+"$INPUT_PATH"}; an empty value then adds no argument instead of an empty one. Nothing was run or tested. The previous harden also rewrote the block that passes git credentials to worktrees. It moved that setting from `git config set --path` to `git config --local` and dropped the `*` glob. I kept upstream's version on purpose: it had no ${{ }} expressions, so it isn't a security issue, and changing it would change how the action behaves.

