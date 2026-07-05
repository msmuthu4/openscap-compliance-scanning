# OpenSCAP Compliance Scanning

Using OpenSCAP and SCAP Security Guide (SSG) to run policy-based compliance scans (XCCDF) and CVE/vulnerability scans (OVAL) against RHEL-family and Ubuntu systems.

## Architecture

- **OpenSCAP (`oscap` CLI)**: evaluates a host against a chosen security policy and produces an XML results file and a human-readable HTML report
- **XCCDF scans**: compare the running system against a named profile (CIS Benchmark, DISA-STIG, PCI-DSS, etc.) drawn from the SCAP Security Guide content bundle — each profile tests hundreds of configuration rules and flags pass/fail/notchecked
- **OVAL scans**: evaluate whether known CVEs or Ubuntu Security Notices (USNs) affect the installed packages on the host — useful as a lightweight "are my packages patched?" check without a full policy profile
- No agent required; `oscap` runs locally on the host being assessed

## Prerequisites

- **RHEL-family**: Rocky Linux 9, AlmaLinux 9, or RHEL 9 (or later) — the `scap-security-guide` package provides the SSG content bundles
- **Ubuntu**: Ubuntu 22.04 LTS or 24.04 LTS — OVAL content is downloaded from Canonical's security-metadata server
- Root or sudo access (many audit checks require reading privileged config files)
- Internet access for `--fetch-remote-resources` and OVAL downloads (or a local mirror)

---

## Method 1: XCCDF profile scan on Rocky Linux 9

> **The original source targeted CentOS 8 with the file `ssg-centos8-ds-1.2.xml`.** CentOS 8 reached full end of life on December 31, 2021 — its SSG content is no longer updated, so scans against it will miss any rules or remediations added since then. This method targets **Rocky Linux 9** and the corresponding `ssg-rl9-ds.xml` bundle instead. Substitute AlmaLinux 9 or RHEL 9 if you prefer — the SSG filenames are `ssg-al9-ds.xml` and `ssg-rhel9-ds.xml` respectively.

### 1. Install OpenSCAP and the SCAP Security Guide

```bash
dnf -y install openscap-scanner scap-security-guide
```

### 2. Inspect available profiles

```bash
ll /usr/share/xml/scap/ssg/content/
oscap info /usr/share/xml/scap/ssg/content/ssg-rl9-ds.xml
```

The `oscap info` output lists every available profile ID and title. Common ones for Rocky/RHEL 9:

| Profile ID (abbreviated) | Standard |
|---|---|
| `...cis_server_l1` | CIS Benchmark Level 1 (baseline) |
| `...cis` | CIS Benchmark Level 2 (strict) |
| `...stig` | DISA-STIG |
| `...pci-dss` | PCI-DSS |
| `...hipaa` | HIPAA |

Full profile IDs follow the pattern `xccdf_org.ssgproject.content_profile_<name>`.

### 3. Run the XCCDF scan

```bash
oscap xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_cis_server_l1 \
  --results ssg-rl9-cis-results.xml \
  --report ssg-rl9-cis-report.html \
  --fetch-remote-resources \
  /usr/share/xml/scap/ssg/content/ssg-rl9-ds.xml
```

> The original source's XCCDF command was malformed in the source document — the last positional argument (the SCAP input file) was cut off mid-word (`ssg-centos8-ds-1.2.xm` without the trailing `l`), and a `wget` command was appended on the same line as a line-continuation argument, which is not valid `oscap` syntax. The reconstructed intent was a single `oscap xccdf eval` call pointing at the SSG file; the `wget` was the start of the next, separate step. The command above is the corrected form for Rocky 9.

Open `ssg-rl9-cis-report.html` in a browser to review pass/fail rules and remediation guidance.

---

## Method 2: OVAL vulnerability scan on Ubuntu

> The original source hardcoded `jammy` (Ubuntu 22.04) in the OVAL filename and used the deprecated package `libopenscap8` (a shared library, not the scanner CLI). This method uses `$(lsb_release -cs)` so it resolves to whatever Ubuntu release you're running — on 24.04 LTS (Noble Numbat) it expands to `noble`, on 22.04 (Jammy Jellyfish) to `jammy`. The same URL pattern works for both.

### 1. Install OpenSCAP

```bash
apt update
apt -y install openscap-scanner openscap-utils bzip2
```

> The source installed `libopenscap8` here. `libopenscap8` is a shared library package — installing it alone gives you no `oscap` command. The correct package for the scanner CLI is `openscap-scanner` (which brings `libopenscap8` in as a dependency anyway). Optionally add `ssg-base ssg-debderived` if you also want SSG-based XCCDF profiles for Ubuntu/Debian.

### 2. Download and decompress the Canonical OVAL content

```bash
wget https://security-metadata.canonical.com/oval/com.ubuntu.$(lsb_release -cs).usn.oval.xml.bz2
bzip2 -d com.ubuntu.$(lsb_release -cs).usn.oval.xml.bz2
```

Canonical publishes three OVAL feeds per release — swap `usn` for `cve` (CVE-level data) or `pkg` (per-package vulnerability data) depending on what you need.

### 3. Run the OVAL scan and generate the report

```bash
oscap oval eval \
  --report oval-$(lsb_release -cs).html \
  com.ubuntu.$(lsb_release -cs).usn.oval.xml
```

On Ubuntu 24.04, this produces `oval-noble.html`. Open it in a browser — each row maps a USN to the affected package and whether the installed version is patched.

---

## Lessons Learned

- CentOS 8 reached end of life on December 31, 2021. Scanning it with a stale `ssg-centos8` content bundle produces results against outdated rules — any new CIS or STIG guidance published after that date won't appear. Use `ssg-rl9-ds.xml` (Rocky Linux 9) or `ssg-rhel9-ds.xml` for current RHEL-family XCCDF scans.
- `libopenscap8` is a shared library, not the scanner binary — installing it alone gives you no `oscap` command. Always install `openscap-scanner`; the library follows as a dependency.
- The XCCDF eval command requires the SCAP input file as a positional argument at the very end — it's easy to accidentally omit or truncate it when copying from a document, turning the scan into a silent no-op or an error. Always double-check the last argument is a valid file path.
- `--fetch-remote-resources` causes `oscap` to pull additional content (OVAL component files referenced inside the SSG bundle) from the internet during the scan. In an air-gapped environment, download those separately or use a local SCAP content mirror.
- Use `oscap info <file>` before running a scan to confirm which profiles and checks are available in the content bundle you have installed — the set differs significantly between RHEL 8, RHEL 9, Rocky 9, and Debian/Ubuntu.
- OVAL scans and XCCDF scans answer different questions: OVAL tells you "are my installed packages patched against known CVEs/USNs?"; XCCDF tells you "does this system's configuration comply with a security policy?" Both are useful; neither replaces the other.

## Security Note

This guide uses no hardcoded credentials — OpenSCAP reads the local system state and downloaded OVAL/SSG content, so there are no passwords to sanitize. Do note: XCCDF HTML reports can expose detailed information about your system's configuration and which controls it fails; treat them as sensitive documents and store them accordingly. The `--results` XML file is particularly verbose — restrict access to both output files on shared systems.
