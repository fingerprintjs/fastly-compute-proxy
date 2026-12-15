---
'fastly-compute-proxy': patch
---

**Security:** Upgrade `@fastly/js-compute` from 3.43 to 4.4 to address a vulnerability reported by Fastly in versions below 4.4.0. The built WASM artifact is now AOT-compiled by default. Existing deployments are strongly recommended to update to this version.
