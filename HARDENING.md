<!-- markdownlint-disable -->

# Hardening Report: endtest-technologies--github-run-tests-action/v1.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **endtest-technologies--github-run-tests-action/v1.10** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub Actions expression is placed straight into a run: script in the 'endtest_functional_tests' composite step. Offending line: `bash "${{ github.action_path }}/test.sh" \`. The runner substitutes the expression into the script text before the shell parses it. Fix: use the runner-provided env var instead, e.g. `bash "$GITHUB_ACTION_PATH/test.sh"`.

Locations:

- `action.yml:102`

### github-env-injection (severity: high)

The 'endtest_functional_tests' step runs test.sh. Its write_output() function writes multi-line values to $GITHUB_OUTPUT between heredoc delimiters, but the delimiter is predictable: `local delimiter="ENDTEST_${name}_$$_${RANDOM}"`. A process ID and $RANDOM are not a cryptographically secure source. The values written come from untrusted data: the Endtest API response fetched from the URL in inputs.api_request, for example test_suite_name, configuration, detailed_logs, screenshots_and_video and test_executions. A value containing a line equal to the delimiter would end the block early, and every line after it would become an extra output entry. Fix: build the delimiter from /dev/urandom, e.g. `delimiter="ENDTEST_$(od -An -N16 -tx1 /dev/urandom | tr -d ' \n')"`. Alternatively, strip newlines from single-line values with `printf '%s' ... | tr -d '\n\r'`.

Locations:

- `test.sh:47`
- `action.yml:101`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 3989309..09d191f 100644
--- a/action.yml
+++ b/action.yml
@@ -3,7 +3,6 @@ description: "Trigger one or more Endtest test executions and wait for their res
 branding:
   icon: play-circle
   color: white
-
 inputs:
   app_id:
     description: "The Endtest App ID for your account. You can get it from https://app.endtest.io/settings."
@@ -25,7 +24,6 @@ inputs:
     description: "Whether to fail the GitHub Actions step when Endtest reports failed assertions or errors."
     required: false
     default: "false"
-
 outputs:
   test_suite_name:
     description: "One test suite name, or a JSON array of names when multiple executions were triggered"
@@ -78,10 +76,26 @@ outputs:
   test_executions:
     description: "The complete Endtest API response normalized to a JSON array"
     value: ${{ steps.endtest_functional_tests.outputs.test_executions }}
-
 runs:
   using: "composite"
   steps:
     - name: Ensure jq is available
       run: |
         if ! command -v jq >/dev/null 2>&1; then
@@ -89,7 +103,6 @@ runs:
           sudo apt-get install -y jq
         fi
       shell: bash
-
     - id: endtest_functional_tests
       env:
         ENDTEST_APP_ID: ${{ inputs.app_id }}
@@ -99,7 +112,7 @@ runs:
         ENDTEST_RESULTS_FORMAT: ${{ inputs.results_format }}
         ENDTEST_FAIL_BUILD: ${{ inputs.fail_build }}
       run: |
-        bash "${{ github.action_path }}/test.sh" \
+        bash "$GITHUB_ACTION_PATH/test.sh" \
           "$ENDTEST_APP_ID" \
           "$ENDTEST_APP_CODE" \
           "$ENDTEST_API_REQUEST" \

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, prior-fix

**Notes:**

action.yml: the step now calls test.sh through "$GITHUB_ACTION_PATH" instead of putting the github.action_path expression straight into the script. This is the same change the previous harden made, applied again. test.sh: write_output() builds its delimiter from 16 random bytes read from /dev/urandom, in place of the guessable PID and $RANDOM. Multi-line values are still written whole. The declaration and assignment are on separate lines so the od/tr exit status is not hidden by 'local' (errexit with pipefail sees it). Nothing was run to test these changes.

