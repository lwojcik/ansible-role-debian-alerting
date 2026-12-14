# lwojcik.debian_alerting

[![Build status](https://ci.appveyor.com/api/projects/status/7e3reio1awyd5q1l/branch/main?svg=true)](https://ci.appveyor.com/project/lwojcik/ansible-role-debian-alerting/branch/main)

Alerts by email from a Debian server: an `alert` command for your own scripts, a scheduled report of the server's state, a mail for every SSH login and a mail when auditd records changes you care about.

Supported and tested: Debian 13 (trixie), ansible-core 2.21 or newer.

## Install

In `requirements.yml`:

```yaml
roles:
  - name: lwojcik.debian_alerting
    version: v0.1.0
```

Then `ansible-galaxy install -r requirements.yml`.

## Use

The server needs a `sendmail` command, for example from [lwojcik.msmtp](https://github.com/lwojcik/ansible-role-msmtp). Run the role with `become: true`.

```yaml
- hosts: servers
  become: true
  tasks:
    - ansible.builtin.include_role:
        name: lwojcik.debian_alerting
      vars:
        alerting_to: me@example.com
        alerting_login_enabled: true
        alerting_report_lines:
          - {label: Swap used, command: "free -h | awk '/^Swap/ {print $3}'"}
```

## The alert command

```sh
alert "Backup failed" "Details of what happened"
some-command 2>&1 | alert "Output of some-command"
alert --key backup "Backup failed" "Details"   # not sent again while the message stays the same
alert --clear backup                           # send it again next time
```

Only root can run it.

## Variables

| Variable | Default | What it does |
|---|---|---|
| `alerting_to` | `root` | Who gets the mail. |
| `alerting_from` | `""` | The sender. Empty leaves it to the mail relay. |
| `alerting_sendmail` | `/usr/sbin/sendmail` | The command that sends the mail, with the sendmail options `-i` and `-t`. |
| `alerting_subject_prefix` | `""` | Start of every subject. Empty gives the hostname in brackets. |
| `alerting_max_lines` | `200` | Longer messages are cut. |
| `alerting_report_enabled` | `true` | Send a report: uptime, pending reboot, disk use, pending updates and failed units. |
| `alerting_report_calendar` | `Mon 08:00` | When, as a [systemd calendar expression](https://manpages.debian.org/trixie/systemd/systemd.time.7.en.html). |
| `alerting_report_random_delay` | `30m` | Spreads the send time over this long. |
| `alerting_report_lines` | `[]` | Extra lines, each with a `label` and a `command`. The commands run as root. |
| `alerting_login_enabled` | `false` | Mail every SSH login. |
| `alerting_audit_enabled` | `false` | Mail new audit events with one of the keys below. |
| `alerting_audit_calendar` | `*:0/15` | How often to check. |
| `alerting_audit_keys` | `[identity, sudoers, sshd, cron, systemd]` | Keys of the audit rules to report. |

Turning a feature off removes what it installed.

## Audit mails

They need `auditd` and audit rules that set the keys; the `auditing` role of [lwojcik.debian_hardening](https://github.com/lwojcik/ansible-collection-debian-hardening) is one source of such rules. The first run only notes where the log ends.

## License

MIT
