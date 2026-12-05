# arch-audit-weekly

A weekly email listing installed **Arch Linux** packages with known security vulnerabilities, filtered down to the ones **worth acting on**. If nothing qualifies, no email is sent.

A package is reported when at least one of these is true:

1. **An update that fixes it is available** (`sudo pacman -Syu` will fix it)
2. It's rated **High or Critical** risk by the Arch Security Team
3. One of its CVEs is in CISA's **Known Exploited Vulnerabilities (KEV)** catalog, meaning attackers are actually using it, whatever its rating

## Why this script exists

[arch-audit](https://gitlab.archlinux.org/archlinux/arch-audit) lists every installed package with a published vulnerability, from the [Arch Security Tracker](https://security.archlinux.org). On a normal desktop that's dozens of lines, most of them low-risk issues with no fix yet. A list that long gets ignored, which defeats the point.

I wanted an email only when there's something to do: an update to install, a serious vulnerability, or one that's being exploited right now. The KEV catalog from the US Cybersecurity and Infrastructure Security Agency (CISA) is a free, public list of vulnerabilities seen in real attacks, which makes it a good tie-breaker for "medium" issues.

## Requirements

- **Arch Linux** (or an Arch-based distribution) with **systemd**
- **arch-audit**, **jq** and **curl**: `sudo pacman -S arch-audit jq curl`
- A **`mail` command** that works for root, e.g. **s-nail** with **msmtp** set up for your email provider

## Setup

**1. Install**

```bash
sudo install -Dm 755 arch-audit-weekly /usr/local/sbin/arch-audit-weekly
sudo install -Dm 644 systemd/arch-audit-weekly.service systemd/arch-audit-weekly.timer -t /etc/systemd/system/
sudo install -Dm 644 examples/arch-audit-weekly.conf /etc/arch-audit-weekly/arch-audit-weekly.conf
```

**2. Set your email address** in `/etc/arch-audit-weekly/arch-audit-weekly.conf`.

**3. Test**

```bash
sudo arch-audit-weekly --dry-run              # shows what would be emailed; sends nothing
sudo FORCE_EMAIL=1 arch-audit-weekly          # sends an email even if nothing qualifies
```

**4. Turn on the weekly timer** (Mondays about 4:15 AM; change `OnCalendar=` in the timer if you like):

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now arch-audit-weekly.timer
```

## Usage

| Command | What it does |
| --- | --- |
| `sudo arch-audit-weekly` | Normal run (what the timer does) |
| `sudo arch-audit-weekly --dry-run` | Show what would be emailed; send nothing |
| `sudo arch-audit-weekly --ignore PKG …` | Mark PKG's current CVEs as checked (see below) |
| `sudo arch-audit-weekly --unignore PKG` | Remove PKG from the ignore list |
| `arch-audit-weekly --list-ignored` | Show ignored packages and their CVEs |
| `sudo FORCE_EMAIL=1 arch-audit-weekly` | Also email when nothing qualifies (mail test) |

**The ignore list** is for tracker entries you've checked and found don't apply (for example a vulnerability that's really already fixed in your version). Ignoring records the package's *current* CVEs; if the package later picks up a **new** CVE, it's reported again, marked `[NEW since ignored: …]`.

## What the email looks like

```
arch-audit report for myhost — 2026-12-07 04:15

1 qualifying, 14 below threshold (Medium/Low, not in KEV), 0 ignored as checked.
CISA KEV catalog: 2026-12-05

* openssl — FIX AVAILABLE; High severity
    openssl is affected by multiple issues. High risk!
    CVEs: CVE-2026-1111,CVE-2026-2222
    https://security.archlinux.org/package/openssl

To fix: sudo pacman -Syu
```

## Maintenance

- **Most reports are fixed by updating:** `sudo pacman -Syu`. Run the dry run again afterwards to confirm.
- **Coverage:** arch-audit only knows about packages from the official repositories. Software from the AUR, Flatpak, or installed by hand (e.g. from GitHub) isn't checked.
- **KEV download failing:** a cached copy up to 30 days old is used, and the email says so. Older than that, the KEV check is skipped for that week (also noted in the email).
- **Network or VPN reconnecting at the scheduled time:** each download is retried (3 tries, 2 minutes apart by default; `AUDIT_TRIES` and `AUDIT_WAIT` in the conf).
- **Changed your email password?** Many providers cancel app passwords when you change your main password; update your mail setup, then `sudo FORCE_EMAIL=1 arch-audit-weekly`.

## Troubleshooting

- **"arch-audit: ERROR" email:** arch-audit couldn't reach the Arch Security Tracker even after retries. Run `arch-audit` by hand to see the error.
- **"no EMAIL set":** fill in `/etc/arch-audit-weekly/arch-audit-weekly.conf`.
- **No email for weeks:** that's normal when nothing qualifies. Check the last run with `journalctl -u arch-audit-weekly -n 5`; it prints the counts every time.

## Files

| Path | Contents |
| --- | --- |
| `/usr/local/sbin/arch-audit-weekly` | The script |
| `/etc/arch-audit-weekly/arch-audit-weekly.conf` | Email address and retry settings |
| `/etc/arch-audit-weekly/ignore` | Ignored packages and their CVEs |
| `/var/cache/arch-audit-weekly/kev.json` | Cached KEV catalog |

## About this code

- **Written with Claude**, Anthropic's AI assistant, for my own Arch Linux machine, then tested and used there before being shared.
- **Personal details have been removed:** my usernames, email addresses, passwords and API keys are not in these files. Anything that needs your own details (email address, user name, folders, keys) is a setting you fill in yourself.
- Read the script before running it, as you should with any script from the internet, especially one that runs as root.

## License

GPL-3.0-or-later. See `LICENSE`.
