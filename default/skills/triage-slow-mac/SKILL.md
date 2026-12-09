---
name: triage-slow-mac
description: Diagnose a slow, noisy, or hot macOS machine and safely purge idle containers and orphaned processes without interrupting active work. Use when asked why the computer is slow, loud, or running hot, to inspect running Docker or Colima containers, to purge unused background workloads, or to re-check host CPU, memory, and swap pressure.
---

# Triage a Slow or Noisy Mac

Audit host load, memory/swap pressure, container runtimes, and orphaned processes before removing anything. Only purge workloads verified to be idle or orphaned, preserve persistent data, then re-measure and report before/after impact.

## Step 1: Read-only host snapshot

Collect load, memory/swap pressure, and top CPU/RAM consumers in parallel:

```bash
uptime; sysctl -n vm.loadavg; sysctl hw.memsize vm.swapusage
memory_pressure | tail -n 10
ps -arcwwwxo pid,ppid,%cpu,%mem,rss,etime,comm,args | head -n 35
ps -amcwwwxo pid,ppid,%cpu,%mem,rss,etime,comm | head -n 35
ps -eo rss,comm | awk '{mem[$2]+=$1; cnt[$2]++} END {for (k in mem) printf "%8.1f MB  (%3d)  %s\n", mem[k]/1024, cnt[k], k}' | sort -rn | head -n 25
```

Pay close attention to swap usage (`vm.swapusage`), compressor pressure (`memory_pressure` / `vm_stat`), VM processes (`com.apple.Virtualization.VirtualMachine`, `limactl`, `qemu`), and grouped Electron/browser memory (Chrome, Slack, etc.).

## Step 2: Inspect container runtimes and containers

Check which runtimes exist and what is actually running inside them:

```bash
which docker colima orb podman lima nerdctl 2>&1
colima list 2>&1
docker ps -a --format 'table {{.ID}}\t{{.Image}}\t{{.Status}}\t{{.Names}}' 2>&1
docker stats --no-stream --format 'table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.NetIO}}\t{{.BlockIO}}' 2>&1
docker compose ls -a 2>&1
docker system df 2>&1
```

Before deciding a container is idle, verify it is not actively used:

- **Check host parents:** `ps -ef | grep -E 'docker|colima|lima'` — containers launched via `docker run -i --rm ...` as children of a live editor, coding agent, or MCP host are active MCP/tool servers and must be kept.
- **Inspect metadata and ports:** `docker inspect --format '{{.Name}} | Created={{.Created}} | Restart={{.HostConfig.RestartPolicy.Name}} | Ports={{.NetworkSettings.Ports}} | Labels={{.Config.Labels}}' <names>` and `lsof -nP -iTCP:<port>`.
- **Distinguish real traffic from background noise:** check `docker logs --tail 20 --timestamps <name>` and `--since 12h` / `--since 24h`. Periodic 30-second healthchecks, feature-flag sync timeouts, or `connection refused` export retries do not count as active use.
- **Inspect ambiguous sandboxes:** `docker exec <name> ps -ef | head -n 20` to spot idle `tail -f /dev/null` containers or `<defunct>` children.

## Step 3: Hunt orphaned and abandoned host processes

Inspect orphaned user processes (`PPID == 1`, excluding macOS system and GUI apps):

```bash
ps -eo pid,ppid,user,%cpu,rss,etime,comm,args | awk '$2 == 1 && $3 == "'"$USER"'"' | grep -v -E '/Applications/|/System/|/usr/libexec/|/Library/'
```

Look for common leaks:

- **Orphaned plugin/provider binaries** whose parent CLI exited days ago (for example, `terraform-provider-*`, stray language servers, or abandoned dev/test servers with `PPID=1`).
- **Abandoned `tmux` panes** running finished TUIs or completed agent loops that burn continuous redraw CPU or pin a sandbox container:
  ```bash
  tmux list-panes -a -F '#{session_name}:#{window_index}.#{pane_index} #{pane_current_command} #{pane_current_path} #{pane_pid}' 2>&1
  tmux capture-pane -t <target> -p | tail -n 20
  ```
- **Active agent sessions:** if running inside an agent harness (such as OpenChamber/OpenCode), list busy sessions before terminating anything that could belong to parallel work.

## Step 4: Purge safely

Only purge items confirmed idle or orphaned:

- **Idle Docker Compose stacks:** tear down with `docker compose -p <project> down`. Do **not** pass `-v` unless the user explicitly asks to wipe volumes, so local databases and buckets survive.
- **Standalone idle, failing-loop, stopped, or created containers:** remove with `docker rm -f <names>`.
- **Confirmed orphaned host processes and completed idle TUIs:** send `SIGTERM` (`kill <pids>`), wait briefly, and verify they exited.

### Never touch without explicit user approval

- **Active MCP/tool containers** attached to live editors or agent servers — and do not stop Colima/Docker while active MCP servers rely on it.
- **Corporate security, DLP, MDM, or endpoint agents** (even during CPU spikes) — report them, never kill them.
- **Interactive desktop apps** (browsers, Slack, IDEs, conferencing apps) — report their RAM/swap footprint and recommend restarting them.
- **Docker images, named volumes, and build cache** — report reclaimable disk space from `docker system df` and offer to prune separately.
- **Busy agent or terminal workloads** currently running tests, builds, or git operations.

## Step 5: Re-measure and report

Re-run the host and container snapshot (`uptime`, `sysctl vm.swapusage`, `memory_pressure`, `docker ps -a`, `docker stats --no-stream`, and top CPU/RAM processes) and report:

1. **Before vs. after metrics:** load average, free memory percentage, swap used, VM CPU/RSS, and container RAM.
2. **What was purged:** each stack, container, or process group with its idle age, reclaimed footprint, and confirmation that volumes were preserved.
3. **What was left alone and why:** active MCP containers, corporate agents, heavy GUI apps, and unpruned Docker disk cache.
4. **Remaining bottlenecks and next steps:** concrete actions the user can take (restarting long-lived browser or Electron apps, lowering or restarting the Colima VM, or pruning Docker images/volumes/cache).

For follow-up checks (such as "check now"), run only the read-only snapshot from Steps 1–2 and compare against the previous measurement.
