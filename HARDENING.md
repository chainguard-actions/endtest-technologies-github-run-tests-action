<!-- markdownlint-disable -->

# Hardening Report: endtest-technologies--github-run-tests-action/v1.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **endtest-technologies--github-run-tests-action/v1.7** was hardened automatically. 7 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): a GitHub expression is placed straight into the run: script. Offending line: `run: sudo chmod +x ${{ github.action_path }}/test.sh`. It is also unquoted. Move the value into env: (for example ACTION_PATH: ${{ github.action_path }}) or use $GITHUB_ACTION_PATH, and double-quote it: "$GITHUB_ACTION_PATH/test.sh".

Locations:

- `action.yml:64`

### script-injection (severity: high)

Rule (a): attacker-controllable expressions are placed straight into the run: script. Offending line: `run: ${{ github.action_path }}/test.sh ${{ inputs.app_id }} ${{ inputs.app_code }} "${{ inputs.api_request }}" ${{ inputs.number_of_loops }}`. inputs.app_id, inputs.app_code and inputs.number_of_loops are unquoted. inputs.api_request sits inside double quotes, but that does not stop $(...) or backticks, and a " in the value can break out of the quotes. Pass every value through env: variables and expand each one double-quoted, for example "$GITHUB_ACTION_PATH/test.sh" "$APP_ID" "$APP_CODE" "$API_REQUEST" "$NUMBER_OF_LOOPS".

Locations:

- `action.yml:67`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.app_id }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:67`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.app_code }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:67`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.api_request }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:67`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.number_of_loops }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:67`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 66ece26..2d77dce 100644
--- a/action.yml
+++ b/action.yml
@@ -16,7 +16,6 @@ inputs:
   number_of_loops:
     description: 'The number of times the API request for fetching the results will be sent once every 30 seconds.'
     required: true
-
 outputs:
   test_suite_name:
     description: "The name of the test suite"
@@ -49,19 +48,27 @@ outputs:
     description: "The URLs for the screenshts and video recordings of the test execution"
     value: ${{ steps.endtest_functional_tests.outputs.screenshots_and_video }}
   hash:
-   description: "The unique hash for the test execution"
-   value: ${{ steps.endtest_functional_tests.outputs.hash }}
+    description: "The unique hash for the test execution"
+    value: ${{ steps.endtest_functional_tests.outputs.hash }}
   results:
-   description: "The link to the Results page for the test execution"
-   value: ${{ steps.endtest_functional_tests.outputs.results }}
-
+    description: "The link to the Results page for the test execution"
+    value: ${{ steps.endtest_functional_tests.outputs.results }}
 runs:
   using: "composite"
   steps:
     - run: sudo apt-get install jq
-      shell: bash 
-    - run: sudo chmod +x ${{ github.action_path }}/test.sh
-      shell: bash 
+      shell: bash
+    - env:
+        ACTION_PATH: ${{ github.action_path }}
+      run: sudo chmod +x "$ACTION_PATH/test.sh"
+      shell: bash
     - id: endtest_functional_tests
-      run: ${{ github.action_path }}/test.sh ${{ inputs.app_id }} ${{ inputs.app_code }} "${{ inputs.api_request }}" ${{ inputs.number_of_loops }} 
+      env:
+        ACTION_PATH: ${{ github.action_path }}
+        APP_ID: ${{ inputs.app_id }}
+        APP_CODE: ${{ inputs.app_code }}
+        API_REQUEST: ${{ inputs.api_request }}
+        NUMBER_OF_LOOPS: ${{ inputs.number_of_loops }}
+      run: |
+        "$ACTION_PATH/test.sh" "$APP_ID" "$APP_CODE" "$API_REQUEST" "$NUMBER_OF_LOOPS"
       shell: bash

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, prior-fix

**Notes:**

I fixed all the findings in action.yml. test.sh is unchanged.
- The chmod step and the test.sh call now use the runner's built-in $GITHUB_ACTION_PATH variable, double-quoted, instead of pasting the action path into the script.
- inputs.app_id, app_code, api_request and number_of_loops now go into the step's env: block. The script receives them as "$APP_ID" "$APP_CODE" "$API_REQUEST" "$NUMBER_OF_LOOPS", each double-quoted, so test.sh still gets the same four arguments in the same order. Each is a single value, so quoting them changes nothing for normal input.
- I re-applied the previous harden: the same env-var move, plus fixing the indentation of the hash and results outputs and removing trailing spaces. The one difference is that I used $GITHUB_ACTION_PATH directly rather than copying the path into a separate ACTION_PATH variable. It holds the same value.

Not verified: I haven't run the action or any analysis pass after these edits.

