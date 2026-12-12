# fsr-diagnose

FortiSOAR appliance troubleshooter. The script is published encrypted; get the key from whoever sent you here.

## What it checks

Run on the appliance, it reads the platform and reports what is wrong and what to do next. It changes nothing unless you pass `--fix`. Sections run in order; each prints OK, WARN, FAIL or info lines.

- **Platform and OS:** host, OS, kernel, FortiSOAR version; CPU, memory and swap against sizing floors; disk and LVM free space; config files an upgrade left unmerged; Python and workflow-environment health; proxy, DNS, NTP and reachability of the content repository and FortiGuard; a first-time setup or install that never finished; partial package upgrades.
- **Services that report running but do not work:** each core service's state, plus an active probe with a short timeout, so a deadlocked process is caught even when systemd says it is up; connection-pool exhaustion and login/logout loops; listening ports; UI boot state.
- **Login and licensing:** license registration failures, and whether the box can reach the licensing service; licence keystore mismatch on cloned or re-imaged VMs; an empty or out-of-sync content hub.
- **Data stores:** PostgreSQL connectivity and sessions stuck idle in a transaction; Elasticsearch health and missing search indexes; RabbitMQ authentication, vhost, permissions and hostname resolution; internal service credentials that disagree with each other (reported, never printed); field-encryption key mismatches that break publishing and solution-pack installs.
- **Playbooks, connectors and agents:** module seed completeness and module import errors; connector installs and their dependencies; failed playbooks over the last 14 days, grouped per playbook; workflow-engine error floods; remote-agent steps waiting on a reply; alert-to-case escalation that stopped while alerts keep arriving.
- **High availability:** cluster membership and node roles.
- **Security:** SELinux denials for FortiSOAR processes; TLS certificate expiry on web and messaging endpoints; sshd, sudo and PAM failures and kernel I/O errors in host logs; a root mailbox filling with failing cron jobs.
- **AI and MCP (8.0+):** the agentic AI and MCP services, and whether they answer.
- **Logs:** journal errors from the last 30 minutes; where each component logs and at what level, so you know what the logs cannot show; slowest sections.

It ends with a summary (warnings, failures, next steps) and exits 0 when clean, 1 with warnings, 2 with failures.

## Fixes (`--fix`)

Every fix the run found is listed in a Fixes section, with its impact, before anything is applied. Each one re-tests the problem before it acts and verifies the result after. Edited files are backed up first and the undo is printed. It fixes only the failed part, never re-runs the configuration wizard, and never applies a fix marked as wide or irreversible.

- `--fix` (root) applies the no-downtime fixes: reinstalling missing connectors and their Python dependencies, RabbitMQ permissions, a SELinux policy for one denied FortiSOAR log path, log rotation, a root cron line with an unexpanded macro, an AIDE integrity baseline rebuild (minutes of background CPU), and archiving root's mailbox once its notices are dealt with.
- `--fix --yes` also applies fixes that restart a service or reindex search. Without `--yes`, each one asks first.
- `--fix=ID[,ID]` applies only the named fixes, using the IDs shown in the Fixes section.

## Options

- `--bundle` collects the support log set and packages the transcript, logs and a manifest into one archive. `--upload-soar` or `--upload-s3` sends that archive onward.
- `--only=WORD[,WORD]` runs only matching sections; `--list` shows section names.
- `--no-full` turns off the inline log tails; `--show-fix` prints multi-line fix scripts in full.

## Run (on the FortiSOAR box, as csadmin)

```bash
curl -fsSL https://github.com/ftnt-dspille/fsr-diagnose/releases/latest/download/run.sh | sudo env bash
```

It asks for the key, then runs. Options go after `-s --`:

```bash
curl -fsSL https://github.com/ftnt-dspille/fsr-diagnose/releases/latest/download/run.sh | sudo env bash -s -- --fix
```

`--fix` applies no-downtime fixes; `--fix --yes` also applies ones that restart a service. Re-run later with `sudo env bash ~/fsr_diagnose.sh`.
