# Directory Ledger

**Copyright © 2026 Shawn DuRee. All rights reserved.** Proprietary software. This repository holds only the official downloads and documentation. Use is governed by [LICENSE.txt](LICENSE.txt).

Directory Ledger is a Windows tool for IT administrators. It shows who changed what in Active Directory and Group Policy, when and from where, with the values before and after. It also audits password policies and risky accounts. It only reads: it never changes your directory and never reads passwords.

> ⚠️ **Version 1.x is a beta (pre-release).** It has been tested mostly with simulated data, not yet across a wide range of production domains. Check its findings before relying on them.

## Screenshots

![Change history with a Group Policy setting shown before and after](screenshots/change-history.png)
*Every change with its author, time, source computer, and the values before and after.*

![Password audit findings ranked by severity](screenshots/password-audit.png)
*Password policies and risky accounts, scored against published standards.*

<sub>Screenshots use the built-in fictional demo domain (demo.example).</sub>

## Download

Get the latest version from **[Releases](../../releases)**:

| File | What it is |
|---|---|
| `DirectoryLedger-<version>-x64.msi` | Windows installer (recommended). Includes everything below. |
| `DirectoryLedger.exe` | Portable version: a single file that runs without installing |
| `DirectoryLedgerCmd.exe` | Command line version, for scheduled collection and servers |
| `*.sha256` | SHA-256 checksums for verifying downloads |

Check a download in PowerShell with `Get-FileHash`, and compare the result with the `.sha256` file.

**Requirements:** 64-bit Windows 10, Windows 11 or Windows Server 2016+, a connection to a domain controller, and a domain account. Not yet code-signed, so Windows SmartScreen may show "Windows protected your PC". Choose **More info ▸ Run anyway** only if the checksum matches.

## User's Guide

**[Download the User's Guide (PDF)](Directory-Ledger-Users-Guide.pdf)**: setting up auditing, collecting on a schedule, finding who changed what, auditing passwords, troubleshooting and a printable checklist. It is also built into the program.

## What it does

**Change history**
- Reads the Security log on every domain controller, and compares snapshots of the directory and Group Policy settings
- Marks each author as recorded, matched from a related event, or not recorded
- Searches, exports to a web page or spreadsheet, and runs on a schedule
- Seals each record, so edits to the saved history can be detected

**Password audit**
- Privileged, inactive, never-expiring and otherwise risky accounts
- Domain and fine-grained password policies
- Alignment with NIST SP 800-63B-4, PCI DSS, CJIS, NCSC, ANSSI and CNIL. HITRUST is included but **unverified**

**Windows only records who made most changes if auditing is turned on.** The [User's Guide](Directory-Ledger-Users-Guide.pdf) explains how, and **Check setup** shows what is missing. Without it, many changes show "Not recorded". The password audit does not find breached, shared or blank passwords.

## Updates and privacy

Once a day the program downloads [updates.txt](updates.txt), a small signed file that lists the newest version, versions that are no longer supported, and canceled licenses. It can also carry a short message. The request includes the program's version number, but nothing about you, your license or your domain. Turn it off in **Settings > Updates**. Updates install only when you choose to, and only if they match their signed checksum.

## Buy a license

Every download includes a full **14-day free trial**, with no sign-up. After that, collecting changes and auditing a real domain need a license key. Searching and exporting saved history keep working.

1. **Order:** [open a "License request" issue](../../issues/new?title=License%20request) saying who the license is for and how many computers it will run on. **Issues are public, so don't post payment details or private information.** You'll be sent a secure payment link.
2. **Receive your key:** after payment, your license key is emailed to you.
3. **Activate:** choose **Help > License key** at the top, then paste the key or load the `.lic` file.

One license covers everyone on one computer.

## ⚠️ Important warnings

- **Only use it on directories you own or are authorized in writing to administer.**
- **It records what named people did.** You are responsible for any notice, consent, retention and privacy duties that apply to monitoring staff.
- **Records can be incomplete.** They depend on what Windows logged and what the account could read.
- **Scores are guidance.** They do not certify compliance with any standard.

## Disclaimer and limitation of liability

THE SOFTWARE IS PROVIDED **"AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND**, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY AND NON-INFRINGEMENT.

TO THE MAXIMUM EXTENT PERMITTED BY LAW, **IN NO EVENT SHALL THE AUTHOR OR COPYRIGHT HOLDER BE LIABLE** FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, INCLUDING ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL OR EXEMPLARY DAMAGES (SUCH AS LOSS OF DATA, ACCESS, SERVICE, BUSINESS OR PROFITS, OR SECURITY INCIDENTS), HOWEVER CAUSED AND UNDER ANY THEORY OF LIABILITY, ARISING FROM OR IN CONNECTION WITH THE SOFTWARE, ITS RECORDS OR ITS FINDINGS, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

You use the software at your own risk and are solely responsible for your directory and your compliance with applicable laws and policies. Some jurisdictions do not allow certain exclusions, so some of the above may not apply to you. If this summary and [LICENSE.txt](LICENSE.txt) differ, LICENSE.txt governs.

## Trademarks

Active Directory and Windows are trademarks of the Microsoft group of companies. Directory Ledger is an independent product and is not affiliated with, sponsored or endorsed by Microsoft or any other vendor.
