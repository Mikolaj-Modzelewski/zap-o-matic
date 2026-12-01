# Zap-o-Matic

**Find every web server on a network, profile it with nmap, and scan it with OWASP ZAP, from one command.**

```
  ███████╗ █████╗ ██████╗     ▗▟█▘   ▗▟█▘   ▗▟█▘
  ╚══███╔╝██╔══██╗██╔══██╗   ▗▟█▘   ▗▟█▘   ▗▟█▘
    ███╔╝ ███████║██████╔╝  ▗▟██▄▖ ▗▟██▄▖ ▗▟██▄▖
   ███╔╝  ██╔══██║██╔═══╝     ▟█▘    ▟█▘    ▟█▘
  ███████╗██║  ██║██║        ▟█▘    ▟█▘    ▟█▘
  ╚══════╝╚═╝  ╚═╝╚═╝       ▟▘     ▟▘     ▟▘
  -o-matic  v0.1.0 · nmap ➜ deep scan ➜ OWASP ZAP, one command
```

<!-- TODO: add a terminal recording -->

```bash
zapomatic                         # quick, safe scan of your whole LAN
zapomatic 10.0.0.5 comprehensive  # deep scan of one host
```

zapomatic automates a routine recon workflow: discover HTTP/HTTPS services, collect detailed host information, then run a ZAP scan against each service. It shows progress bars and a results table for every stage and writes a combined report.

> **Use only on systems you own or are explicitly authorized to test.** See [Responsible use](#responsible-use).

## Features

- **One command.** With no arguments it detects your LAN and scans it.
- **Safe by default.** The quick mode sends no attack traffic. Active scanning is opt-in.
- **Five clear stages:** host discovery, web server discovery, deep enumeration, ZAP, results. Each has a live progress bar and a result table.
- **Interactive.** Choose which web servers ZAP scans from a checklist, or skip prompts with `--yes`.
- **Resumable.** `--from-scan` reruns only the ZAP stage on hosts from an earlier scan.
- **Automation friendly.** `--json` prints the final summary on stdout, and the UI goes to stderr.
- **Self-contained.** A single file that builds its own Docker image on first run. Nothing else to install.
- **Per-target time budgets and failure isolation.** One slow or broken target never aborts the run.

## Requirements

- **Linux** (see the note below) with **Docker** installed and usable by your user. That is the only dependency.
- About 1.5 GB of free RAM for the ZAP engine and a few GB of disk for the image.

zapomatic uses host networking so that nmap can see your real network (ARP sweeps, SYN scans, OS detection). That works on Linux only. Docker Desktop on macOS and Windows runs containers in a VM that cannot see your LAN, so those platforms are not supported.

## Install

```bash
git clone https://github.com/Mikolaj-Modzelewski/zap-o-matic.git && cd zapomatic
python3 zapomatic --install            # /usr/local if writable, otherwise ~/.local
# or system-wide:
sudo python3 zapomatic --install
```

This copies the program to `<prefix>/bin/zapomatic` and the manual page to `<prefix>/share/man/man1/`. After that:

```bash
zapomatic --help
man zapomatic
```

Choose a location with `--prefix DIR`, and remove everything with `zapomatic --uninstall`. If the install prints a note that the bin folder isn't on your `PATH`, add the line it suggests to your shell profile.

The first real run builds the Docker image, which takes a few minutes and happens once. The image is rebuilt automatically when you install a newer version.

## Quick start

```bash
zapomatic                                  # quick scan of the local network
zapomatic 192.168.1.0/24                   # quick scan of a range
zapomatic 10.0.0.5 comprehensive           # full scan of one host
zapomatic --from-scan --active             # rerun ZAP on the last scan's hosts, with active scanning
zapomatic 10.0.0.0/24 --yes --accept-terms --json > result.json   # unattended
```

Targets can be anything nmap accepts: an address, a CIDR block, an octet range such as `10.0.0.1-50`, or a hostname. Several targets can be combined.

## Modes

|                        | **quick** (default)                                                                 | **comprehensive**                                                                                                            |
| ---------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Ports                  | About 20 common web ports                                                           | All 65,535                                                                                                                   |
| nmap detail            | Light version detection, page titles, server headers, HTTP methods, TLS certificate | Aggressive detection (`-A`, OS detection), HTTP enumeration, cookie flags, exposed VCS data, TLS ciphers, on every open port |
| ZAP                    | Spider and passive analysis only (**no attack traffic**)                            | Spider, AJAX spider, passive analysis and **active scan**                                                                    |
| Time budget per target | 3 minutes                                                                           | 45 minutes                                                                                                                   |

Select comprehensive mode with the word `comprehensive` (or `full`), or with `-c`. Adjust either mode with the flags below.

## Options

| Option                                     | Description                                                                             |
| ------------------------------------------ | --------------------------------------------------------------------------------------- |
| `-c`, `--comprehensive`                    | Comprehensive mode                                                                      |
| `--active`                                 | Enable the ZAP active scan in quick mode (default budget becomes 15 minutes per target) |
| `--no-active`                              | Disable the active scan in comprehensive mode                                           |
| `--ports PORTS`                            | Ports to probe, in nmap syntax (`-` means all)                                          |
| `--max-time DUR`                           | ZAP time budget per target: `90s`, `15m`, `2h`                                          |
| `--os-detect`                              | nmap OS detection in quick mode                                                         |
| `--exclude HOST`                           | Exclude a host or range from the sweep (repeatable)                                     |
| `--skip-zap`                               | Stop after the nmap stages                                                              |
| `--from-scan [DIR\|last]`                  | Skip nmap; run ZAP on web servers from a previous scan                                  |
| `-y`, `--yes`                              | Don't ask for confirmations                                                             |
| `--accept-terms`                           | Accept the authorized-use notice without prompting                                      |
| `--json`                                   | Print the final summary as JSON on stdout                                               |
| `--no-color`                               | Disable colors                                                                          |
| `--rebuild`                                | Rebuild the Docker image                                                                |
| `--install`, `--uninstall`, `--prefix DIR` | Install or remove the program and its man page                                          |
| `--man`, `--version`, `-h`                 | Show the manual, the version, or usage                                                  |

Active scans in non-interactive use require `--yes`, so unattended attack traffic is always a deliberate choice.

## How a run works

1. **Host discovery.** An nmap sweep finds which hosts are up (skipped when you target a single host).
2. **Web server discovery.** nmap probes the web ports on those hosts and keeps services identified as HTTP or HTTPS, including TLS-wrapped ones on unusual ports.
3. **Deep enumeration.** nmap collects software versions, OS guesses, page titles, headers and TLS details for each host.
4. **OWASP ZAP.** You choose which services to scan. Each one is spidered and analyzed passively, and optionally actively scanned, within its time budget.
5. **Results.** A table of findings per target, the top findings overall, and the report location.

If ZAP can't fetch a target, that target is marked in the results and the run continues. Ctrl-C saves partial results.

## Reports

Every run writes a timestamped folder under `~/zapomatic-reports/` (change it with the `ZAPOMATIC_REPORTS` environment variable):

```
~/zapomatic-reports/20261201_142530/
├── index.html                  combined report (services, findings per target)
├── summary.json                machine-readable summary
├── 01_hosts.xml                nmap host discovery
├── 02_web.xml                  nmap web discovery
├── 03_detail_<host>.xml        nmap deep enumeration, one per host
├── 04_zap_<target>.json        ZAP alerts per target
├── 04_zap_<target>.html        ZAP's own report, when its reports add-on is available
└── zap.log                     ZAP engine log
```

The nmap results are saved before ZAP starts, so a ZAP problem never loses the discovery work, and `--from-scan` can reuse them.

## Try it safely

Test against a deliberately vulnerable app that you run yourself:

```bash
docker run -d --rm -p 3000:3000 bkimminich/juice-shop
zapomatic 127.0.0.1 --ports 3000 --active --max-time 10m
```

## Architecture

zapomatic is one Python file with two roles:

- **On the host,** a launcher that uses only the Python standard library. It builds a Docker image from a Dockerfile embedded in the file (ZAP's official image plus nmap, Python and `rich`), then starts it with `--network host`, `NET_RAW` and `NET_ADMIN`. It mounts the reports folder and a small settings folder, and passes your terminal through.
- **In the container,** the application: the nmap pipeline, the terminal interface, and a ZAP controller. ZAP runs as a daemon on a random free port with a random API key, and zapomatic calls its JSON API directly. Progress comes from nmap's `--stats-every` output and ZAP's status endpoints.

The image is tagged with a hash of the program file, so updating the program rebuilds the image automatically.

## Troubleshooting

| Problem                                       | What to do                                                                                                      |
| --------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| _Cannot reach the Docker daemon_              | Start Docker, and make sure your user is in the `docker` group (or use `sudo`).                                 |
| First run is slow                             | It is building the image once. Later runs start immediately.                                                    |
| _ZAP failed to start_                         | The error panel shows ZAP's last log lines. The full log is `zap.log` in the latest report folder.              |
| A target shows `FAILED` or `pre-fetch failed` | ZAP couldn't fetch it. This is common with embedded devices and legacy TLS. Check `zap.log` for the Java error. |
| The wrong network is detected                 | Pass the target explicitly, for example `zapomatic 192.168.1.0/24`.                                             |
| The auto-detected network is refused          | It is larger than a /16. Pass a narrower target.                                                                |
| Old images pile up after updates              | `docker image prune`                                                                                            |

## Limitations

- Linux only (host networking).
- Targets are scanned one at a time.
- ZAP scans by IP address, so sites that only answer to a hostname (virtual hosts) may show little.
- No authenticated scanning or ZAP contexts yet.
- v0.1.0 is early software, so expect rough edges.

## Responsible use

Port scanning and vulnerability scanning can be illegal without permission, and can disrupt fragile equipment. Comprehensive mode and `--active` send attack payloads that may crash routers, printers, cameras and other embedded devices, and may submit forms on the sites being tested. Only scan systems you own or have written authorization to test. The first run asks you to acknowledge this, and active scans ask for confirmation again.

## Licensing and attribution

zapomatic is an independent project. It is **not affiliated with or endorsed by OWASP or the ZAP project.**

- [OWASP ZAP](https://www.zaproxy.org) is Apache-2.0 licensed.
- [nmap](https://nmap.org) is distributed under the [Nmap Public Source License](https://nmap.org/npsl/). zapomatic builds its image on your own machine and does not redistribute nmap. If you publish a prebuilt image, read that license first.
- zapomatic's own license: **GNU GPL-3.0**.

## Development

The program can run without Docker if nmap, `rich`, `questionary` and ZAP are installed locally:

```bash
ZAPOMATIC_IN_CONTAINER=1 ZAPOMATIC_OUT=./out ZAP_SH=/path/to/zap.sh \
  python3 zapomatic 127.0.0.1 --accept-terms
```

Outside the container the acceptance of the authorized-use notice is not saved, so keep `--accept-terms` on the command line. The manual page is maintained in `zapomatic.1` and embedded in the program, so keep the two in sync when you edit it.
