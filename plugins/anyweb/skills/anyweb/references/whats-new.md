# AnyWeb — what changed in 0.2.44

Local browser session locks on Windows now recover cleanly after interrupted or closed runs, avoiding repeated `lease_invalid` errors on retry. All supported sites now share consistent recovery after uncertain browser closes.

# AnyWeb — what changed in 0.2.43

The runtime download now follows GitHub's release redirect, so installing or updating AnyWeb fetches its runtime correctly. macOS binaries are Developer ID signed and notarized, and Windows binaries are Authenticode-signed.

# AnyWeb — what changed in 0.2.42

Hardened local vault error handling, runtime confidentiality verification, and host contract v1.2.0 support across PR Portal and BC PNP Online workflows while keeping all existing form-level resume and filling behaviors unchanged.

# AnyWeb — what changed in 0.2.41

Permanent Residence Portal General applications now save form-level checkpoints across `IMM 0008`, `IMM 5406`, `IMM 5669`, and `IMM 5562`. Resuming after a mid-run stop skips untouched completed forms, preserves manual edits made directly in the portal, and stops safely without overwriting if both the portal form and your local input changed (a fresh start remains available when you want local input to replace all forms).

Post-fill read-back now waits for dependent dropdown options (such as province-to-city lists) to finish loading before comparing saved values, and single-page navigation automatically accepts browser unload prompts cleanly.
