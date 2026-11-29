# Role Division — threathunt (3 members)

This document defines who owns what. Each member owns their **code**, **documentation**,
and **viva explanation** for their section. Cross-cutting changes (shared functions,
README, color scheme) require a PR reviewed by at least one other member.

---

## Shreyansh — Drivers & Ports + Documentation Lead (Shreyansh)

### Scope: "Is the hardware and network surface healthy and expected?"

### Code ownership
| Function | File | Purpose |
|---|---|---|
| `drivers_pci()` | `src/threathunt.sh` | Detect PCI devices with no driver bound |
| `drivers_modules()` | `src/threathunt.sh` | Parse dmesg for module load failures |
| `drivers_firmware()` | `src/threathunt.sh` | Find missing firmware files |
| `is_known_port()` | `src/threathunt.sh` | Port allow-list check |
| `intrusion_ports()` | `src/threathunt.sh` | Classify listening ports (known / benign / suspicious) |
| `KNOWN_PORTS`, `BENIGN_PROCS` | `src/threathunt.sh` | Tunable allow-lists |

### What you explain in the viva/report
- How PCI driver binding works (`lspci -k`, "Kernel driver in use")
- How kernel modules fail to load (dmesg patterns)
- Firmware loading flow and distro firmware packages
- Port classification logic: known ports → common; benign processes (spotify,
  kdeconnect, etc.) → OK; unknown process → suspicious/critical
- Severity levels: `info` (green), `warn` (yellow), `crit` (red) and the alert
  threshold (≥5 findings or any `crit`)

### Deliverables
- `docs/drivers.md` — driver subsystem overview + check explanations
- `docs/ports.md` — port classification, benign-process list, alerting logic
- Viva talking points for the driver + port demo

### Acceptance criteria
- `threathunt drivers --all` runs without errors on EndeavourOS/Arch
- `threathunt intrusion --all` shows ports classified correctly (known apps = OK)
- You can explain every threshold and allow-list entry

---

## Adarsh — Health & Terminal UI
### Scope: "Is the machine itself healthy, and is the UI usable?"

### Code ownership
| Function | File | Purpose |
|---|---|---|
| `health_disk()`, `health_memory()`, `health_cpu()` | `src/threathunt.sh` | Resource usage checks |
| `health_network()`, `health_services()`, `health_uptime()` | `src/threathunt.sh` | Reachability & services |
| `dashboard_stats()`, `plain_dashboard()` | `src/threathunt.sh` | Live terminal dashboard |
| `plain_gauge_run()` | `src/threathunt.sh` | Pac-Man progress bar |
| `plain_main_menu()` | `src/threathunt.sh` | Plain-text menu loop |
| Color variables (`RED/GREEN/...`) | `src/threathunt.sh` | Severity coloring |

### What you explain in the viva/report
- How disk/memory/CPU thresholds were chosen (80% disk, 85% memory)
- How the terminal dashboard auto-refreshes (`read -t 2`)
- How the Pac-Man progress bar is rendered (carriage-return redraw)
- Color coding convention (green = OK, yellow = warn, red = fail/crit, cyan = info)

### Deliverables
- `docs/health.md` — health checks + thresholds
- `docs/ui.md` — dashboard, progress bar, color scheme
- Screenshots/GIF of the terminal UI for the report

### Acceptance criteria
- `threathunt health --all` runs without errors
- Dashboard refreshes every ~2s and responds to `M`/`R`/`Q`
- Progress bar animates during a full scan

---

## Dhanvee — Intrusion Core, Testing & Packaging
### Scope: "Are there signs of compromise or misuse?"

### Code ownership
| Function | File | Purpose |
|---|---|---|
| `intrusion_failed_logins()` | `src/threathunt.sh` | Brute-force detection |
| `intrusion_outbound()` | `src/threathunt.sh` | Established connections |
| `intrusion_users()` | `src/threathunt.sh` | Logged-in sessions |
| `intrusion_processes()` | `src/threathunt.sh` | Executables in /tmp or /dev/shm |
| `intrusion_accounts()` | `src/threathunt.sh` | UID-0 clones, empty passwords, shells |
| `intrusion_last_logins()` | `src/threathunt.sh` | Login history |
| `add_finding()` / `remove_finding()` | `src/threathunt.sh` | Findings store |
| `plain_show_findings_and_act()` | `src/threathunt.sh` | Findings picker + fix runner |
| `scripts/threathunt_test_env.sh` | scripts/ | Basic threat simulator |
| `scripts/threathunt_test_env_full.sh` | scripts/ | Extended threat simulator |
| `scripts/threathunt_demo.sh` | scripts/ | One-command showcase |
| `scripts/threathunt_sandbox_setup.sh` | scripts/ | Container setup |
| `config/threathunt-sandbox.nspawn` | config/ | nspawn config |

### What you explain in the viva/report
- Failed-login parsing and the 5-attempt threshold
- Process execution from suspicious locations (readlink on /proc/PID/exe)
- Account/privilege checks (UID 0, empty passwords, login shells)
- Findings workflow: detect → classify → suggest fix → confirm → run → re-verify
- Sandbox/container testing methodology

### Deliverables
- `docs/intrusion.md` — intrusion checks
- `docs/testing.md` — test plan + results
- `docs/sandbox.md` — container setup walkthrough
- Threat simulation demo script

### Acceptance criteria
- `threathunt intrusion --all` runs without errors
- Findings picker works (show / run / dismiss)
- Sandbox demo runs end-to-end (`threathunt_demo.sh`)

---

## Shared (all members)
- `README.md` — each owns their section
- Git workflow: branch per feature, PRs, `main` is stable
- Viva demo: Member 1 leads drivers/ports, Member 2 leads health/UI, Member 3 leads intrusion/testing

## Suggested Git branches
- `feature/drivers-ports` (Member 1)
- `feature/health-ui` (Member 2)
- `feature/intrusion-testing` (Member 3)

## File ownership summary
| File | Owner |
|---|---|
| `src/threathunt.sh` (drivers + ports sections) | Member 1 |
| `src/threathunt.sh` (health + UI sections) | Member 2 |
| `src/threathunt.sh` (intrusion + findings sections) | Member 3 |
| `scripts/*` | Member 3 |
| `config/*` | Member 3 |
| `README.md` | Shared |
| `ROLES.md` | Shared |
| `docs/*` | Per section owner |
```
