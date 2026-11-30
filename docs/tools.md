# Tools and Functions Used in threathunt.sh

## Core utilities
| Tool | Function |
|---|---|
| bash | Script interpreter; runs all logic |
| awk | Parses command output (df, free, ss, /proc/loadavg, /etc/passwd) |
| grep | Filters lines (dmesg errors, auth logs, patterns) |
| sort | Sorts/deduplicates output (disk usage, ports, IPs) |
| mktemp | Creates temporary working directory |
| readlink | Resolves /proc/PID/exe to real executable path |
| df | Disk usage per mount point |
| cat | Reads files (logs, /etc/shadow) |
| find | Searches hidden dirs under /home |

## Health module
| Tool | Function |
|---|---|
| free | Reads total/used memory (MB) |
| nproc | Counts CPU cores |
| uptime | Shows system uptime |
| ping | Tests network reachability (8.8.8.8) |
| curl | Fallback network check via HTTPS |
| systemctl | Checks service status (sshd, cron) |
| journalctl | Reads systemd journal (auth logs, services) |

## Driver module
| Tool | Function |
|---|---|
| lspci | Lists PCI devices and bound drivers |
| dmesg | Kernel ring buffer (module errors, firmware failures) |
| modprobe | Suggested fix for reloading modules |

## Intrusion module
| Tool | Function |
|---|---|
| ss | Lists listening ports and established connections |
| netstat | Fallback for ss |
| who | Shows currently logged-in users |
| ps | Lists all PIDs for process inspection |
| last | Shows recent login records |
| lastlog | Fallback for login history |
| journalctl | Reads auth logs for failed logins |

## Terminal UI
| Tool | Function |
|---|---|
| whiptail | TUI dialogs (menus, gauge, textbox, msgbox) |
| dialog | Alternative TUI backend (auto-detected) |

## Fix commands (suggested / run-on-demand)
| Tool | Function |
|---|---|
| du | Finds large directories for disk cleanup |
| iptables | Blocks IPs with repeated failed logins |
| lsof | Identifies process using a port |
| ufw | Firewall rule to deny a port |
| userdel | Removes suspicious UID-0 accounts |
| passwd | Locks accounts with empty passwords |
| pkill / kill | Terminates suspicious processes |
| less / cat | Views the log file |

## Sandbox / test environment only
| Tool | Function |
|---|---|
| nc (netcat) | Creates a rogue listening port (4444) for testing |
| python3 | Alternative rogue listener (socket bind) |
| debootstrap | Creates a Debian container for the sandbox |
| systemd-nspawn | Boots/runs the isolated container |
| machinectl | Manages (terminate/poweroff) containers |

## Install / packaging
| Tool | Function |
|---|---|
| cp | Copies script to /usr/local/bin |
| chmod | Makes the script executable |
| sudo | Elevates privileges for root-only checks and fixes |
```