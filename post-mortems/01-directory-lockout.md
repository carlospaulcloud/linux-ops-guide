# Incident 01: Directory Lockout After Setting `chmod 400`

- **Symptom:** Attempting to `cd` into or inspect files inside a temporary workspace (`/tmp/work_dir`) returned `Permission denied` even though my user owned the folder.
- **Investigation:** Ran `ls -ld /tmp/work_dir` and saw `dr--------` (`400`).
- **Root Cause:** Applied file-style read-only permissions (`400`) to a directory. On Linux, directories require the **execute (`x`)** bit to traverse or enter them; read (`r`) alone only allows listing filenames without accessing contents.
- **Fix:** Restored owner read/write/execute permissions with `chmod 700 /tmp/work_dir` (or `755` for shared directories).
  - *Verified:* `ls -ld /tmp/work_dir` returned `drwx------`, and `cd /tmp/work_dir && ls -la` succeeded.
- **Prevention:** Reserve `400`/`600` strictly for sensitive files (like SSH keys) and default to `700` (private) or `755` (shared) for directories.