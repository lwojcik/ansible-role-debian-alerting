# Working in this repository

This is the Ansible role `lwojcik.debian_alerting`. It supports Debian 13 (trixie) and ansible-core 2.21 or newer. [README.md](README.md) describes how to use it.

Variable names, the `alert` command and its options, and the files written on servers (`/usr/local/sbin/alert*`, the `alert-*` units, `/var/lib/alerting`) are the public interface. Treat renaming or removing any of them as a breaking change.

The role depends on no other role or collection. It sends through whatever `sendmail` the server has: keep details of mail relays out of it.

## Checks

```sh
pip install -r requirements-test.txt
```

| Command | Checks | Needs |
|---|---|---|
| `ansible-lint` | Ansible and YAML | |
| `shellcheck --shell=sh .githooks/commit-msg tests/*.sh molecule/default/files/*` | Shell scripts | |
| `tests/molecule.sh` | The alert command, the report, the login and audit mails and turning them off, with a stand-in for `sendmail`, and refused settings | Docker with privileged containers, `rsync` |

auditd cannot run in a container, so the test writes audit events into the log itself. In `verify.yml`, start the name of each `assert` task with "Assert": those tasks become the test results in AppVeyor.

## Conventions and releases

Conventional Commits (`git config core.hooksPath .githooks`), tests in AppVeyor (`.appveyor.yml`), releases through the Release workflow, which uses [lwojcik/github-action-ansible-galaxy-release](https://github.com/lwojcik/github-action-ansible-galaxy-release) and has a dry run option. The version is the git tag; do not tag or edit `CHANGELOG.md` by hand. The workflow needs the secrets `GALAXY_API_KEY` and `RELEASE_TOKEN`.
