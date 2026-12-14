<!-- markdownlint-disable -->

# Hardening Report: quarto-dev--quarto-actions--setup/v2.2.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **quarto-dev--quarto-actions--setup/v2.2.0** was hardened automatically. 15 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Download Quarto' step puts expressions straight into the run: script, for example `if [ ${{ runner.os }} != "Windows" ]`, `if [ "${{inputs.version}}" == "release" ]`, `wget https://github.com/quarto-dev/quarto-cli/releases/download/v${{inputs.version}}/quarto-${{inputs.version}}-${{env.BUNDLE_EXT}}` and `echo "installer=$(ls quarto*${{ env.BUNDLE_EXT }})"`. A crafted inputs.version or BUNDLE_EXT value would run as shell code. Fix: pass these values in through env: and use them as quoted shell variables. Rule (b): `$version` is unquoted in the wget URL.

Locations:

- `action.yml:51`
- `action.yml:53`
- `action.yml:65`
- `action.yml:68`

### script-injection (severity: high)

Rule (a): the 'Install Quarto' step puts expressions straight into the run: script: `[ ${{ runner.os }} != "Windows" ] && installer=${{ steps.download-quarto.outputs.installer }}`, `if [ "${{inputs.version}}" == "release" ]` and `powershell -File $GITHUB_ACTION_PATH/install-quarto-windows.ps1 ${{ inputs.version }}`. Rule (b): `./$installer`, `rm $installer`, `$GITHUB_ACTION_PATH` and `case $RUNNER_OS in` are unquoted.

Locations:

- `action.yml:79`
- `action.yml:89`
- `action.yml:93`
- `action.yml:100`

### script-injection (severity: high)

Rule (b): the 'Choose which binary to use' step expands inherited env vars without quotes: `case $RUNNER_OS in` and `case $RUNNER_ARCH in`. In a composite action the calling workflow can set these, so they should be quoted.

Locations:

- `action.yml:22`
- `action.yml:24`

### script-injection (severity: high)

Rule (b): the 'Install TinyTeX' step expands inherited env vars without quotes in command substitution: `echo "$(dirname $(find $APPDATA/TinyTeX -name tlmgr.bat))"`. `case $RUNNER_OS in` is also unquoted.

Locations:

- `action.yml:110`
- `action.yml:118`

### github-env-injection (severity: high)

The 'Download Quarto' step writes untrusted values to $GITHUB_OUTPUT without stripping newlines first: `echo "version=${{inputs.version}}" >> $GITHUB_OUTPUT` (taken straight from an input), `echo "version=${version}" >> $GITHUB_OUTPUT` (taken from remote JSON), and `echo "installer=$(ls quarto*${{ env.BUNDLE_EXT }})" >> $GITHUB_OUTPUT` (built from env.BUNDLE_EXT). None of these go through `printf '%s' ... | tr -d '\n\r'`.

Locations:

- `action.yml:57`
- `action.yml:62`
- `action.yml:66`
- `action.yml:68`

### github-env-injection (severity: high)

The 'Install TinyTeX' step writes values built from inherited process env vars to $GITHUB_PATH without stripping newlines: `echo "$HOME/bin" >> $GITHUB_PATH` and `echo "$(dirname $(find $APPDATA/TinyTeX -name tlmgr.bat))" >> $GITHUB_PATH`. The calling workflow can set HOME and APPDATA, and the find output can contain more than one line. Each line written to $GITHUB_PATH becomes a separate PATH entry.

Locations:

- `action.yml:112`
- `action.yml:115`
- `action.yml:118`

### static-inline-injection (severity: high)

shell injection: expression "${{inputs.version}}" appears directly in run: block of step "Download Quarto"; move to env: map

Locations:

- `action.yml:53`

### static-inline-injection (severity: high)

shell injection: expression "${{inputs.version}}" appears directly in run: block of step "Download Quarto"; move to env: map

Locations:

- `action.yml:58`

### static-inline-injection (severity: high)

shell injection: expression "${{inputs.version}}" appears directly in run: block of step "Download Quarto"; move to env: map

Locations:

- `action.yml:58`

### static-inline-injection (severity: high)

shell injection: expression "${{inputs.version}}" appears directly in run: block of step "Download Quarto"; move to env: map

Locations:

- `action.yml:65`

### static-inline-injection (severity: high)

shell injection: expression "${{inputs.version}}" appears directly in run: block of step "Download Quarto"; move to env: map

Locations:

- `action.yml:65`

### static-inline-injection (severity: high)

shell injection: expression "${{inputs.version}}" appears directly in run: block of step "Download Quarto"; move to env: map

Locations:

- `action.yml:66`

### static-inline-injection (severity: high)

shell injection: expression "${{inputs.version}}" appears directly in run: block of step "Install Quarto"; move to env: map

Locations:

- `action.yml:89`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Install Quarto"; move to env: map

Locations:

- `action.yml:93`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/setup/action.yml b/setup/action.yml
index c66e9dd..b9faf79 100644
--- a/setup/action.yml
+++ b/setup/action.yml
@@ -16,25 +16,25 @@ outputs:
 runs:
   using: 'composite'
   steps: 
     - name: 'Choose which binary to use'
       run: |
         # Select correct bundle for OS type
-        case $RUNNER_OS in 
+        case "$RUNNER_OS" in 
           "Linux")
-              case $RUNNER_ARCH in
+              case "$RUNNER_ARCH" in
                 ARM64|ARM)
-                  echo "BUNDLE_EXT=linux-arm64.deb" >> $GITHUB_ENV
+                  echo "BUNDLE_EXT=linux-arm64.deb" >> "$GITHUB_ENV"
                   ;;
                 *)
-                  echo "BUNDLE_EXT=linux-amd64.deb" >> $GITHUB_ENV
+                  echo "BUNDLE_EXT=linux-amd64.deb" >> "$GITHUB_ENV"
                   ;;
               esac
               ;;
            "macOS")
-              echo "BUNDLE_EXT=macos.pkg" >> $GITHUB_ENV
+              echo "BUNDLE_EXT=macos.pkg" >> "$GITHUB_ENV"
               ;;
            "Windows")
-              echo "BUNDLE_EXT=win.msi" >> $GITHUB_ENV
+              echo "BUNDLE_EXT=win.msi" >> "$GITHUB_ENV"
               ;;
             *)
               echo "$RUNNER_OS not supported"
@@ -47,25 +47,33 @@ runs:
       id: download-quarto 
       env: 
         GITHUB_TOKEN: ${{ github.token }}
+        RUNNER_OS_NAME: ${{ runner.os }}
+        INPUT_VERSION: ${{ inputs.version }}
+        QUARTO_BUNDLE_EXT: ${{ env.BUNDLE_EXT }}
       run: |
-        if [ ${{ runner.os }} != "Windows" ]; then
+        if [ "$RUNNER_OS_NAME" != "Windows" ]; then
           # On Windows scoop will be used so no need to download the release
-          if [ "${{inputs.version}}" == "release" ]; then
+          if [ "$INPUT_VERSION" == "release" ]; then
             # download the latest stable release
             version=$(curl https://quarto.org/docs/download/_download.json | jq -r '.version')
-            wget https://github.com/quarto-dev/quarto-cli/releases/download/v$version/quarto-$version-${{env.BUNDLE_EXT}}
-            echo "version=${version}" >> $GITHUB_OUTPUT
-          elif [ "${{inputs.version}}" == "LATEST" -o "${{inputs.version}}" == "pre-release" ]; then
+            wget "https://github.com/quarto-dev/quarto-cli/releases/download/v${version}/quarto-${version}-${QUARTO_BUNDLE_EXT}"
+            safe_version=$(printf '%s' "$version" | tr -d '\n\r')
+            echo "version=${safe_version}" >> "$GITHUB_OUTPUT"
+          elif [ "$INPUT_VERSION" == "LATEST" -o "$INPUT_VERSION" == "pre-release" ]; then
             # get latest pre release version 
             version=$(curl https://quarto.org/docs/download/_prerelease.json | jq -r '.version')
-            wget https://github.com/quarto-dev/quarto-cli/releases/download/v$version/quarto-$version-${{env.BUNDLE_EXT}}
-            echo "version=${version}" >> $GITHUB_OUTPUT
+            wget "https://github.com/quarto-dev/quarto-cli/releases/download/v${version}/quarto-${version}-${QUARTO_BUNDLE_EXT}"
+            safe_version=$(printf '%s' "$version" | tr -d '\n\r')
+            echo "version=${safe_version}" >> "$GITHUB_OUTPUT"
           else
             # download a specific release
-            wget https://github.com/quarto-dev/quarto-cli/releases/download/v${{inputs.version}}/quarto-${{inputs.version}}-${{env.BUNDLE_EXT}}
-            echo "version=${{inputs.version}}" >> $GITHUB_OUTPUT
+            wget "https://github.com/quarto-dev/quarto-cli/releases/download/v${INPUT_VERSION}/quarto-${INPUT_VERSION}-${QUARTO_BUNDLE_EXT}"
+            safe_version=$(printf '%s' "$INPUT_VERSION" | tr -d '\n\r')
+            echo "version=${safe_version}" >> "$GITHUB_OUTPUT"
           fi
-          echo "installer=$(ls quarto*${{ env.BUNDLE_EXT }})" >> $GITHUB_OUTPUT
+          raw_installer="$(ls quarto*"${QUARTO_BUNDLE_EXT}")" || true
+          safe_installer=$(printf '%s' "$raw_installer" | tr -d '\n\r')
+          echo "installer=${safe_installer}" >> "$GITHUB_OUTPUT"
         else
           : # do nothing for now (https://github.com/quarto-dev/quarto-a
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

I fixed all the findings in action.yml, which is the only file I changed. This re-applies the previous harden's patch and extends it to the 'Install Quarto' and 'Install TinyTeX' steps. Nothing was run or tested.

- **Expressions moved out of scripts:** every value that was pasted straight into a run: script (runner.os, inputs.version, env.BUNDLE_EXT and the download step's installer output) is now passed in through the step's env: block and used as a quoted shell variable. The version passed to the Windows install script stays a single quoted argument.
- **Quoting:** the remaining environment variables and paths ($RUNNER_OS, $RUNNER_ARCH, $installer, $GITHUB_ACTION_PATH, $GITHUB_ENV, $GITHUB_OUTPUT, $APPDATA, $HOME) are now quoted, including the wget download URLs.
- **Writes to $GITHUB_OUTPUT:** the version and installer values have newlines stripped before they are written. The installer lookup ends in `|| true`, because upstream ran it inside echo, where a failure did not stop the step.
- **Writes to $GITHUB_PATH:** the TinyTeX directory has newlines stripped before it is written. One small behaviour change on macOS and Windows: only the first tlmgr found is used (`find | head -n1`). If more than one turned up, upstream would have added a PATH entry for each. Upstream's tolerance of a failed lookup is kept with `|| true`.

