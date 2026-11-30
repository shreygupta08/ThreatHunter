# Viva / Presentation Prep — ThreatHunter

## 2-Minute Pitch (Member 1 — Drivers & Ports)

> "ThreatHunter is a single terminal command that unifies three things a sysadmin
> normally checks separately: system health, driver state, and intrusion signs.
> My part focuses on the **driver** and **port** surfaces. For drivers, I detect
> PCI devices with no bound driver, kernel module load failures in dmesg, and
> missing firmware. For ports, I classify every listening socket into three
> buckets — known/common, benign background apps like Spotify or KDE Connect,
> and suspicious (unknown process or unknown port) — and tag each with a severity
> (info/warn/crit). Critical findings trigger an ALERT banner. Everything is
> de-duplicated, color-coded, and logged."

---

## Likely Viva Questions — Drivers

**Q: How do you detect a PCI device with no driver?**
A: `lspci -k` prints each device followed by "Kernel driver in use: <name>" if
bound. I parse that output with awk: track the current slot/description, set a
flag when "Kernel driver in use" appears, and on a blank line emit the device if
no flag was set.

**Q: Why check dmesg for module failures?**
A: `dmesg` captures kernel messages including "failed to load", "firmware: failed
to load", "Unknown symbol", "module verification failed". I grep for those
patterns and tail the last 10 so the output stays readable.

**Q: How do you find missing firmware?**
A: Grep dmesg for "firmware: failed to load <file>", extract the filename, sort
-uniquely. The fix suggestion points to the distro's firmware package
(`linux-firmware`).

**Q: What's a limitation of the driver checks?**
A: They're read-only snapshots — they don't predict future failures, and
firmware detection depends on the kernel having attempted to load it (so a device
that was never probed won't show up). Also distro-specific (apt vs pacman).

---

## Likely Viva Questions — Ports

**Q: How do you classify a port?**
A: Three buckets:
1. **Known/common** — port is in `KNOWN_PORTS` (22, 80, 443, 53, 5353, 1900, 1716, …) → OK.
2. **Benign app** — process name is in `BENIGN_PROCS` (spotify, kdeconnectd,
   opencode, systemd, NetworkManager, avahi-daemon, cupsd) → OK, marked as known app.
3. **Suspicious** — unknown port AND unknown process → flagged red (crit) if no
   owning process found, yellow (warn) otherwise.

**Q: Why de-duplicate?**
A: `ss` lists the same socket on both IPv4 and IPv6, which would double-report.
I track a `seen="|port|proc|"` string and skip repeats.

**Q: What's the alert threshold?**
A: If any finding is `crit`, or there are ≥5 findings total, an ALERT banner is
printed in red. This prevents alert fatigue from routine noise (e.g., Spotify).

**Q: How is the findings list stored?**
A: Five parallel arrays: `FINDINGS`, `FINDING_FIXES`, `FINDING_SUDO`,
`FINDING_LEVELS`, `FINDING_RUNCMDS`. `add_finding()` de-duplicates by description
and appends a runnable command separately from the human-readable fix text.

---

## Likely Viva Questions — General (be ready)

**Q: What makes this different from Lynis/rkhunter?**
A: Those are report-only hardening auditors. ThreatHunter adds a live terminal
dashboard, a Pac-Man progress bar, severity triage, and confirmation-gated
remediation in the same tool — plus it spans health + drivers + intrusion in one
command.

**Q: How does the progress bar work?**
A: A named FIFO (mkfifo) feeds whiptail's `--gauge`. A single read-write fd
(`3<>`) caused a deadlock (whiptail never saw EOF); the fix uses a separate
write-only fd (`exec 3>"$fifo"`) with whiptail reading from the fifo path.

**Q: How do you test it?**
A: A threat-simulation harness (`threathunt_test_env.sh`) plants real conditions
(UID-0 clone, /tmp process, rogue port, empty password) in a disposable
systemd-nspawn container, then `--cleanup` removes them. Plus regression tests
that revert each fix to prove the test catches the bug.

**Q: Is it a real SOC?**
A: No — honestly scoped as a single-host security dashboard inspired by SOC
triage workflows. A real SOC needs continuous monitoring, correlation across
hosts, alerting, and retention. Those are listed as future work.

**Q: Why Bash?**
A: Zero hard dependencies, runs on any Linux, and the target is a single machine
where Python/Node may not be installed. ShellCheck-clean.

---

## Demo Script (showcase order)

1. `threathunt` → show live dashboard (stats, last scan)
2. Press `R` → Pac-Man progress bar animates
3. Findings list appears → pick finding `4` (UID-0 clone) → option `2` → auto-deleted
4. Re-scan (`R`) → UID-0 finding gone, "CLEAN" message
5. `threathunt_test_env.sh --cleanup` → clean state
6. `threathunt intrusion --all` → 0 findings

## Files you own
- `src/threathunt.sh` — drivers + ports sections
- `docs/drivers.md`, `docs/ports.md` (to be written)
- `ROLES.md` (Member 1 section)
- Viva talking points (this file)
```