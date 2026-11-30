# ThreatHunter

**A single terminal command that unifies system health, driver, and intrusion-sign
checks — with guided, confirmation-gated fixes.**

> One machine, half a dozen unrelated tools. ThreatHunter closes the loop:
> detect → triage → fix, on one host, with no agents to deploy.

---

## Propositions

1. **Unified view** — health, drivers, and intrusion signs in one command, one
   dashboard, one findings list.
2. **Read-only by default** — nothing changes the system unless you pick it from a
   menu and confirm. sudo-gated fixes always prompt for confirmation.
3. **Zero hard dependencies** — plain-text mode needs no TUI library; whiptail/
   dialog is an optional upgrade. Works on any Linux.
4. **Noise reduction** — de-duplicated findings, a benign-process allowlist for
   known background apps, and severity tagging (info/warn/crit) with an ALERT
   banner for critical issues.
5. **Honest scope** — a single-host security dashboard inspired by SOC triage
   workflows, not a full SIEM. Continuous monitoring, correlation, and alerting are
   listed as future work.

---

## Features

- **Health**: disk, memory, CPU load, network reachability, key services, uptime
- **Drivers**: PCI devices without a driver, kernel module load failures, missing firmware
- **Intrusion signs**: failed logins, listening ports, outbound connections,
  logged-in users, processes in `/tmp` or `/dev/shm`, account/privilege audit,
  recent login history, PATH checks
- **Terminal dashboard** with a Pac-Man-style progress bar and color-coded findings
- **Findings picker**: select a flagged issue to view or run its suggested fix
- **Plain-text fallback menu** when no whiptail/dialog is installed
- **Logging** to `~/.threathunt.log`

---

## Usage

```bash
threathunt                 # live terminal dashboard
threathunt --all           # run everything, non-interactive, print summary
threathunt health|drivers|intrusion [--all]
threathunt --no-gui        # force plain text menu
threathunt --install       # copy to /usr/local/bin/threathunt
```

Dashboard keys: `M` menu · `R` run full scan · `Q` quit.
In menus: type a number + Enter. Findings: `1` show fix, `2` run fix, `3` dismiss.

---

## Where to store the script (run natively)

| Location | Scope | Notes |
|---|---|---|
| `/usr/local/bin/threathunt` | System-wide (all users) | Recommended. Requires sudo. |
| `~/.local/bin/threathunt` | Current user only | No sudo needed. |
| `/opt/threathunt/threathunt.sh` | Custom location | Run via full path or symlink. |

### Install (system-wide)
```bash
sudo cp src/threathunt.sh /usr/local/bin/threathunt
sudo chmod +x /usr/local/bin/threathunt
threathunt --all          # verify it works
```

### Install (user-local, no sudo)
```bash
mkdir -p ~/.local/bin
cp src/threathunt.sh ~/.local/bin/threathunt
chmod +x ~/.local/bin/threathunt
export PATH="$HOME/.local/bin:$PATH"
threathunt --all
```

### Run without installing
```bash
chmod +x src/threathunt.sh
./src/threathunt.sh
```

---

## Requirements

- bash, coreutils, procps, iproute2, util-linux, systemd
- Optional (GUI): `whiptail` or `dialog`
- Optional: `pciutils`, `inetutils`, `curl`, `lsof`

---

## Repository layout

```
ThreatHunter/
├── README.md
├── ROLES.md
├── src/
│   └── threathunt.sh
├── scripts/
│   ├── threathunt_test_env.sh
│   ├── threathunt_test_env_full.sh
│   ├── threathunt_demo.sh
│   └── threathunt_sandbox_setup.sh
├── config/
│   └── threathunt-sandbox.nspawn
└── docs/
    └── (viva prep, per-member docs)
```

---

## Demo / Sandbox

```bash
sudo ./scripts/threathunt_demo.sh              # full automated demo
sudo ./scripts/threathunt_demo.sh --interactive # boot container for manual demo
sudo ./scripts/threathunt_demo.sh --sync        # sync latest script into container
```

`threathunt_sandbox_setup.sh` creates an isolated Debian container (systemd-nspawn).
`threathunt_test_env.sh` / `threathunt_test_env_full.sh` simulate threats and
`--cleanup` removes them. **Use only in a VM or container.**

---

## License

MIT
```