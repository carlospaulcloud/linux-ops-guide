# Incident 02: Local TCP Listener Failure (`Could not connect`)

- **Symptom:** Tested a local TCP client against port `60000` on `localhost`, and it immediately returned `Could not connect`.
- **Investigation:** Reviewed the `nc` commands I ran right before the test. Running `nc 60000` threw `missing port number`, and `nc -p 60000` printed the `usage:` help text instead of staying open.
- **Root Cause:** Left out the `-l` (listen) flag. Without `-l`, `nc` runs in client mode and expects a target host and port. Both commands failed and exited right away, so nothing was actually listening on port `60000` when the client tried to connect.
- **Fix:** Checked the `usage:` output, then started `nc` in listen mode with `nc -l -p 60000` in one terminal (or in the background with `&`).
  - *Verified:* The listener stayed open waiting for a connection, and the client connected to port `60000` on the first try.
- **Prevention:** Before troubleshooting the client or firewall, confirm the listener actually stayed running—and check `nc -h` first since netcat flags vary slightly across Linux systems.