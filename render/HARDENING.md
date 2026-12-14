<!-- markdownlint-disable -->

# Hardening Report: quarto-dev--quarto-actions--render/v2.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **quarto-dev--quarto-actions--render/v2.2.0** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Render' composite step puts GitHub Actions expressions straight into the run: script. The offending lines are `if [ "${{ inputs.to }}" == "" ]; then`, `quarto render ${{ inputs.path }}` and `quarto render ${{ inputs.path }} --to ${{ inputs.to }}`. Whoever calls the action controls these inputs, so a value containing shell metacharacters runs as a command. They are also unquoted. Fix: pass them through env: (for example INPUT_TO and INPUT_PATH) and use them double-quoted. Use "$INPUT_PATH" for the path, and for the optional 'to' input use the guarded form ${INPUT_TO:+--to "$INPUT_TO"} or the quoted equivalent.

Locations:

- `action.yml:34`
- `action.yml:35`
- `action.yml:37`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.to }}" appears directly in run: block of step "Render"; move to env: map

Locations:

- `action.yml:34`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path }}" appears directly in run: block of step "Render"; move to env: map

Locations:

- `action.yml:35`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.path }}" appears directly in run: block of step "Render"; move to env: map

Locations:

- `action.yml:37`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.to }}" appears directly in run: block of step "Render"; move to env: map

Locations:

- `action.yml:37`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/render/action.yml b/render/action.yml
index 6fef6ff..3a72e48 100644
--- a/render/action.yml
+++ b/render/action.yml
@@ -30,11 +30,13 @@ runs:
     - name: 'Render'
       env:
         QUARTO_PRINT_STACK: true
+        INPUT_TO: ${{ inputs.to }}
+        INPUT_PATH: ${{ inputs.path }}
       run: |
-        if [ "${{ inputs.to }}" == "" ]; then
-          quarto render ${{ inputs.path }}
+        if [ "$INPUT_TO" == "" ]; then
+          quarto render ${INPUT_PATH:+"$INPUT_PATH"}
         else
-          quarto render ${{ inputs.path }} --to ${{ inputs.to }}
+          quarto render ${INPUT_PATH:+"$INPUT_PATH"} --to "$INPUT_TO"
         fi
         if [ -f "_book" ]; then
           echo "QUARTO_OUTPUT=_book" >> $GITHUB_ENV

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

Moved inputs.to and inputs.path into the Render step's env as INPUT_TO and INPUT_PATH and quoted them in the script. path is optional and passed as ${INPUT_PATH:+"$INPUT_PATH"}, so an empty value adds no argument. --to is passed as "$INPUT_TO" inside the existing empty-check branch. This is the same change the previous harden made.

