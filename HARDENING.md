<!-- markdownlint-disable -->

# Hardening Report: peter-evans--autopep8/v2.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **peter-evans--autopep8/v2.0.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image points to a mutable tag instead of a SHA digest: `image: 'docker://peterevans/autopep8:2.0.0'`. Whoever controls that tag can change the image that runs. Pin it as docker://peterevans/autopep8@sha256:<digest> # 2.0.0.

Locations:

- `action.yml:14`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8ca2b56..25d3814 100644
--- a/action.yml
+++ b/action.yml
@@ -11,7 +11,7 @@ outputs:
     description: 'The exit code output by autopep8'
 runs:
   using: 'docker'
-  image: 'docker://peterevans/autopep8:2.0.0'
+  image: 'docker://peterevans/autopep8:2.0.0@sha256:6c914552981db6fc3fdbd72f69c005a8ad06034462f45b52e60fdb33359e1ee2'
   args:
     - ${{ inputs.args }}
 branding:

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image to docker://peterevans/autopep8:2.0.0@sha256:6c914552981db6fc3fdbd72f69c005a8ad06034462f45b52e60fdb33359e1ee2, keeping the docker:// scheme and the tag inline. This is the same change the previous harden made. Docker args were left as upstream had them.

