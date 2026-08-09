# Linux Commands for Daily Use and Debugging

## 1) Check current directory quickly
**Scenario:** You are lost in terminal tabs and want to confirm where you are before running destructive or important commands.

```bash
pwd
```

**Notes:** Use this first when scripts fail due to wrong working directory.

## 2) List files with details
**Scenario:** You need to inspect permissions, owner, and modification times during debugging.

```bash
ls -lah
```

**Notes:** `-l` detailed view, `-a` hidden files, `-h` human-readable sizes.

## 3) Find text across files fast
**Scenario:** You want to locate config keys, errors, or function usage in a codebase.

```bash
rg "DATABASE_URL"
```

**Notes:** Replace `DATABASE_URL` with your target text; `rg` is much faster than classic grep in many projects.

## 4) Show running processes
**Scenario:** A service is hanging or consuming CPU and you need to identify the process.

```bash
ps aux
```

**Notes:** Pipe to `rg` for filtering, for example: `ps aux | rg node`.

## 5) Watch logs in real time
**Scenario:** You are debugging runtime errors and need live output while reproducing an issue.

```bash
tail -f /var/log/syslog
```

**Notes:** Use `Ctrl + C` to stop following logs.

## 6) Check port usage
**Scenario:** Your app cannot start because a port is already in use.

```bash
ss -tulnp | rg ":3000"
```

**Notes:** Replace `3000` with your port.

## 7) Check disk usage by folder
**Scenario:** System or CI jobs fail because disk is full and you need quick hotspot identification.

```bash
du -sh ./*
```

**Notes:** Run inside a target directory to spot large folders quickly.

## 8) Check free disk space
**Scenario:** Builds, containers, or downloads fail with "no space left on device."

```bash
df -h
```

**Notes:** Focus on partitions close to 100% usage.

## 9) Test network reachability
**Scenario:** You suspect DNS/network issues between your machine and a remote host.

```bash
ping -c 4 google.com
```

**Notes:** `-c 4` sends 4 packets and exits.

## 10) Check HTTP response quickly
**Scenario:** An API is down or returning unexpected status; you want status and headers fast.

```bash
curl -I https://example.com
```

**Notes:** Use `curl -v` for more detailed connection debugging.

## 11) Follow systemd service logs
**Scenario:** A Linux service is restarting/failing and you need service-specific logs.

```bash
journalctl -u nginx -f
```

**Notes:** Replace `nginx` with your service name.

## 12) Trace command execution in script
**Scenario:** A shell script fails silently and you need line-by-line command visibility.

```bash
bash -x ./script.sh
```

**Notes:** Great for debugging variable expansion and control flow.
