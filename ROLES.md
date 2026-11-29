# Role Division — threathunt (3 members)

## Member 1 — Drivers & Ports + Documentation Lead (YOU)
**Owns the "explanation" sections of the project.**

### Code responsibilities
- `src/threathunt.sh` → Drivers module:
  - `drivers_pci()` — PCI devices without a driver
  - `drivers_modules()` — kernel module load failures
  - `drivers_firmware()` — missing firmware
- `src/threathunt.sh` → Intrusion ports:
  - `intrusion_ports()` — listening ports classification
  - `is_known_port()` / `BENIGN_PROCS` list
- Tuning thresholds: `KNOWN_PORTS`, `BENIGN_PROCS`

### Documentation / explanation responsibilities (the bulk of the write-up)
- Report chapters: Problem statement, Driver subsystem overview, Port & intrusion analysis
- Explain how PCI driver binding, kernel modules, and firmware work
- Explain the port-classification logic (known vs. benign vs. suspicious) and the
  severity levels (info / warn / crit)
- Viva/demo script for the driver + port sections
- README sections on requirements and install (you own these)

### Deliverables
- `docs/drivers.md` (explanation of driver checks)
- `docs/ports.md` (explanation of port classification + alerting)
- Viva talking points

---

## Member 2 — Health & Terminal UI
**Owns the system-health checks and the terminal dashboard.**

### Code responsibilities
- `src/threathunt.sh` → Health module:
  - `health_disk()`, `health_memory()`, `health_cpu()`, `health_network()`,
    `health_services()`, `health_uptime()`
- Terminal dashboard:
  - `dashboard_stats()`, `plain_dashboard()`, `plain_gauge_run()` (Pac-Man bar)
  - Color scheme (`RED/GREEN/YELLOW/...`)
- `plain_main_menu()` and plain-text fallback flow

### Documentation
- Report chapter: System health monitoring, dashboard design
- UI/UX explanation (color coding, severity, progress bar)

### Deliverables
- `docs/health.md`
- `docs/ui.md`

---

## Member 3 — Intrusion Core, Testing & Packaging
**Owns the rest of intrusion checks, sandbox, and repo hygiene.**

### Code responsibilities
- `src/threathunt.sh` → Intrusion (non-port) module:
  - `intrusion_failed_logins()`, `intrusion_outbound()`, `intrusion_users()`,
    `intrusion_processes()`, `intrusion_accounts()`, `intrusion_last_logins()`
- Findings system:
  - `add_finding()`, `remove_finding()`, `FINDINGS*` arrays
  - `plain_show_findings_and_act()`, `gui_findings_menu()`
- Scripts:
  - `scripts/threathunt_test_env.sh`
  - `scripts/threathunt_test_env_full.sh`
  - `scripts/threathunt_demo.sh`
  - `scripts/threathunt_sandbox_setup.sh`
  - `config/threathunt-sandbox.nspawn`

### Documentation
- Report chapter: Intrusion detection logic, testing methodology, sandbox setup
- Test plan + results, threat simulation walkthrough

### Deliverables
- `docs/intrusion.md`
- `docs/testing.md`
- `docs/sandbox.md`

---

## Shared (all members)
- `README.md` (each owns their section)
- Viva demo (Member 1 leads drivers/ports, Member 2 leads health/UI, Member 3 leads intrusion/testing)
- Git workflow: branch per feature, PRs, `main` is stable

## Suggested Git branches
- `feature/drivers-ports` (Member 1)
- `feature/health-ui` (Member 2)
- `feature/intrusion-testing` (Member 3)
```