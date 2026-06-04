# HackingTool — Session Analysis Notes

A working set of notes on how this codebase is built, what it can do, two real
bugs found in the install/update engine, and proposed fixes. Saved for later
reference and as a starting point for follow-up work.

---

## 1. What the repo is

HackingTool is a **menu-driven catalog / installer / launcher** (~4,500 lines of
Python 3.10+, single runtime dependency `rich`) that wraps ~185 external
open-source security tools across 20 categories. It does **not** reimplement
exploits — each tool is described declaratively (install/run commands as shell
strings) and executed by shelling out.

- Entry point: `hackingtool.py` (`main()` → `interact_menu()`)
- Engine: `core.py` — `HackingTool` + `HackingToolsCollection` base classes
- Categories: `tools/*.py` (one module per category)
- OS abstraction: `os_detect.py` (distro + package-manager auto-detection)
- Config / paths: `constants.py`, `config.py`

For authorized security testing only (pentests, CTFs, research, defensive
auditing of systems you own or have written permission to test).

## 2. Capabilities (by category, real bundled tools)

- **Information Gathering / OSINT** — nmap, Masscan, RustScan (port scanning);
  Subfinder, Amass (subdomains); httpx (live host probing); theHarvester,
  SpiderFoot, Holehe, Maigret (people/email/username OSINT); TruffleHog,
  Gitleaks (leaked-secret scanning).
- **Web Attack** — Nuclei, Nikto, OWASP ZAP (vuln scanners); ffuf, gobuster,
  feroxbuster, dirsearch (content discovery); Katana (crawler); Arjun (hidden
  params); wafw00f (WAF detect); testssl.sh (TLS); mitmproxy, Caido (intercept).
- **SQL Injection / XSS** — classic web-bug probing.
- **Active Directory** — BloodHound (attack-path mapping), Impacket, NetExec,
  Responder, Kerbrute, Certipy.
- **Cloud Security** — Prowler, ScoutSuite (misconfig audit), Trivy (container/
  K8s CVEs), Pacu (AWS attack sim).
- **Mobile Security** — MobSF (static/dynamic app analysis), Frida, Objection.
- **Post-Exploitation / C2** — LinPEAS/WinPEAS (privesc), Sliver/Havoc/Mythic
  (C2), Chisel/Ligolo-ng (tunneling/pivot), Evil-WinRM/pwncat (shells).
- **Forensics** — Wireshark, Volatility 3, Autopsy, Binwalk, pspy.
- **Wireless** — Airgeddon, Wifite, Bettercap, hcxdumptool.
- **Payload Creation / Exploit Frameworks / DDOS / RAT / Anonymity /
  Wordlists / Steganography / Reverse Engineering** — see README.

## 3. Tool lifecycle (how the engine works)

A tool is just class attributes; the base class infers everything by
pattern-matching the *shape* of the command strings at runtime.

| Stage | `go install` tool (Subfinder) | `git clone` tool (RED HAWK) |
|---|---|---|
| Detect (`is_installed`) | `which subfinder` (PATH) | `isdir("RED_HAWK")` (CWD) |
| Install | `go install …@latest` → `~/go/bin` | `git clone …` → `./RED_HAWK` |
| Run | `subfinder -h` | `cd RED_HAWK;php rhawk.php` (subshell) |
| Update | re-run `go install …@latest` | `git -C RED_HAWK pull` |
| Folder | dir of resolved binary | `abspath("RED_HAWK")` |

- `install()` / `run()` / `update()` live in `core.py`; `update()` re-derives the
  method (git/pip/go/gem) from `INSTALL_COMMANDS` — no per-tool update code.
- **Install-All (option 97)** is just a sequential `for` loop over the same
  `install()` across a category's not-installed tools (`core.py:468`).

## 4. Two real fragilities found

### F1 — CWD-dependence (clones land in the launch directory)
`main()` calls `get_tools_dir()` to *ensure* `~/.hackingtool/tools/` exists but
**never `os.chdir()`s into it** (no `chdir` anywhere in the codebase). So
`git clone` tools download into the process CWD, and the relative
`os.path.isdir(dirname)` detection only stays correct if you don't move.

### F2 — No return-code checking (false "success")
`install()` / `run()` / `update()` use `os.system`, whose exit status is
discarded, and `after_install()` prints "✔ Successfully installed!"
unconditionally. A failed install still reports success; the only honest signal
is the live ✔/✘ on the next render — which itself can be wrong for go/gem tools
whose bin dir is off `PATH`. The batch loop's `try/except` only catches Python
exceptions, not failed shell commands, so Install-All over-reports success.

## 5. Proposed fixes (not yet applied)

- **B.1 (one line):** `os.chdir(get_tools_dir())` at startup in `hackingtool.py`
  before `interact_menu()`. Makes clone target + detection + `git -C` updates all
  consistent. Safe — `get_tools_dir()` already returns an absolute, created path.
- **B.2:** switch `os.system` → `subprocess.run(...)`, check `.returncode`, make
  `after_install(ok=True)` report failure honestly, and have the batch loop tally
  real failures ("23 ok, 3 failed: X, Y, Z"). Keep `ok=True` default on the hook
  to avoid breaking any subclass overrides (grep first).
- **B.3 (optional):** turn existing `REQUIRES_GO/RUBY/JAVA/DOCKER` metadata into a
  real pre-flight check in `install()` so the batch doesn't fire doomed installs.

None of these touch the ~185 tool definitions.

## 6. Live demo notes (in the web sandbox)

Installed `nmap` + `nikto` and ran against `scanme.nmap.org` (the host the Nmap
Project provides for legal scan practice):

- `nmap -sV -T4 --top-ports 100` → host up, ports mostly "filtered", 80/443 open
  returning `HTTP/1.1 426 Upgrade Required`.
- `curl -I` → `403 Forbidden` with header `x-deny-reason: host_not_allowed`.
- `nikto -h` → 6544 checks, "No banner retrieved", flagged missing
  `X-Frame-Options` and the uncommon `x-deny-reason` header.

**Lesson:** all three results reflect the **sandbox's outbound filtering proxy**,
not scanme itself. A scan always measures the target *as seen through everything
in between* (proxies/WAFs/firewalls). The `x-deny-reason: host_not_allowed`
header is the tell that a middle-box, not the host, is answering. To see clean
output, run from an unfiltered network against your own systems (or scanme).

## 7. Possible next steps

- Implement B.1 + B.2 (+ B.3) and open a PR.
- Demo a *clean* scan by standing up a local web server and scanning `localhost`
  (no egress proxy in the way).
