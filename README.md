# NV ProjectLab Cybersecurity - Task 5

This repository holds my Task 5 security assessment and incident response notes for the NV ProjectLab Cybersecurity program. I ran the tests on December 28, 2026 against the TryHackMe `404` lab machine (`10.145.177.19`, web title *Byte Lotus*) from CachyOS over OpenVPN.

## Summary

The scan found two open TCP ports on the host: SSH on `22` and a Python web app on `8080`. Port `2909` came back as filtered with no banner.

The main issue is a publicly readable `.git` folder on port `8080`. Because the repository metadata and directory listing under `/.git/` were left open over HTTP, I could inspect the repository structure, recover the tracked application files (`README.md`, `app.js`, and `index.html`), and get the staging flag without logging in. On a live company server, that same misconfiguration exposes source code and anything sensitive committed in the past.

The web app also runs directly on Werkzeug (`3.0.1`), which is intended for development rather than production traffic, and reveals its exact software versions in the `Server` header.

## Scope and scan data

Target IP: `10.145.177.19` (TryHackMe `404`, authorized lab environment)  
Date: December 28, 2026 (14:45 local time)  
Scanner: Nmap `7.993` (`nmap -sV -sC -oN nmap.text 10.145.177.19`)  
Raw output: `nmap.txt`

The flag value is redacted in both the screenshot and this report.

## Open ports

| Port | State | Service | Version |
| :--- | :--- | :--- | :--- |
| `22/tcp` | `open` | SSH | `OpenSSH 9.6p1 Ubuntu 3ubuntu13.16` |
| `2909/tcp` | `filtered` | `funk-dialout` | Unknown |
| `8080/tcp` | `open` | HTTP | `Werkzeug httpd 3.0.1 (Python 3.12.3)` |

The remaining 997 common TCP ports were closed (`conn-refused`).

## Findings

| ID | Issue | Port | Severity |
| :--- | :--- | :--- | :--- |
| F-01 | Exposed `.git` repository (`/.git/` and `/.git/objects/`) | `8080/tcp` | High |
| F-02 | Werkzeug development server exposed directly | `8080/tcp` | Medium |
| F-03 | Software versions shown in HTTP `Server` header | `8080/tcp` | Low |
| F-04 | Filtered port `2909/tcp` needs firewall review | `2909/tcp` | Info |

### F-01: Exposed `.git` repository (High)

Nmap's `http-git` script detected a Git repository at `http://10.145.177.19:8080/.git/` with the commit message `initial Byte Lotus guest platform`. Opening `http://10.145.177.19:8080/.git` in the browser confirmed that directory indexing was enabled, exposing `HEAD`, `config`, `index`, `logs/`, `objects/`, and `refs/`.



Inside the lab, I used `git-dumper` to pull the exposed repository into a local `loot` folder.



The recovered folder contained `app.js`, `index.html`, and `README.md`. Reading `README.md` revealed an internal staging note along with the lab flag (redacted below).



In production, `.git` should never sit inside a public web directory. Remove it during deployment, block dotfile paths (`/.git`, `/.env`, etc.) at the reverse proxy so they return `403` or `404`, and rotate any credentials or keys that were ever committed to history.

### F-02: Werkzeug development server (Medium)

The app listens on port `8080` using `Werkzeug/3.0.1`. Werkzeug is fine on a laptop during coding, not on a networked server. Put a production WSGI server like Gunicorn or uWSGI behind Nginx or Caddy, keep debug mode off, and serve traffic over HTTPS.

### F-03: Version disclosure in `Server` header (Low)

Responses from port `8080` include `Werkzeug/3.0.1 Python/3.12.3`. That does not break anything by itself, though it saves time for someone mapping out potential software bugs. Hide or rewrite the header at the reverse proxy.

### F-04: Filtered port 2909 (Info)

`2909/tcp` showed up as filtered. Check whether anything on the machine actually needs it; if not, keep it closed in the firewall rules.

## Incident response plan

If a real server went live with an exposed `.git` directory like this one, I would handle it in three steps.

### Detect

Check web server and proxy logs for repeated requests to `/.git/HEAD`, `/.git/config`, `/.git/index`, or `/.git/objects/`. Set up an alert when one IP hits multiple dotfile paths in a short window or gets `200 OK` on paths that should be blocked. Also check SSH logs for logins from unfamiliar addresses in case any leaked file contained passwords or keys.

### Contain

Block `/.git` and all dotfiles at the reverse proxy or firewall right away. If the fix takes time, pull port `8080` offline briefly. Before replacing files on disk, save a copy of the access logs and affected web folder so the team can see what was accessed and by which IPs.

### Recover

Redeploy a clean build of the app with no `.git` folder, placed behind Gunicorn and Nginx with TLS turned on and version headers hidden. Rotate any secrets, API tokens, or passwords that appeared in Git history. After checking recent system and SSH logs for unexpected changes, run a quick rescan to confirm `/.git/` returns `403` or `404` before reopening normal access.