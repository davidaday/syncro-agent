# Syncro agent on new Proxmox LXC containers

David monitors his Proxmox containers with Syncro RMM. Whenever he is setting up a new LXC container, Claude should suggest installing the Syncro agent as part of the setup.

## When to suggest it

- He's creating or configuring a new LXC container, or writing a setup checklist or script for one.
- Suggest it once, near the end of base setup (after `apt update && apt upgrade` and the hostname are set). Add it to any checklist or setup script you write for him.
- Skip it if he says the container already has the agent or he doesn't want it. A full VM can use the same command; the FUSE step below applies only to LXC containers.

## Step 1: FUSE (LXC only)

The agent runs as an AppImage and can't start without FUSE. LXC containers don't have it by default, and the install script stops with instructions if it's missing.

- **New container from the CLI:** include FUSE at creation, e.g. `pct create <CTID> ... --features nesting=1,fuse=1`.
- **Existing container:** run this as root on the Proxmox host, replacing `<hostname>` with the container's hostname. It adds `fuse=1` to the existing features without dropping any, then reboots the container:

```bash
CT=$(pct list | awk -v h=<hostname> '$NF==h{print $1; exit}'); if [ -z "$CT" ]; then echo "No container named <hostname>"; else f=$(pct config "$CT" | sed -n 's/^features: //p' | sed -E 's/(^|,)fuse=[01]//; s/^,//'); pct set "$CT" --features "${f:+$f,}fuse=1" && pct reboot "$CT"; fi
```

- **Web UI alternative:** container > Options > Features > FUSE, then restart the container.

## Step 2: Install

1. In Syncro, go to Agent download > Linux and copy the installer link. Links are signed and expire, so get a fresh one each time.
2. In the container, as root:

```bash
curl -fsSL https://davidaday.github.io/syncro-agent/install | sudo bash
```

3. Paste the link at the prompt. To skip the prompt, pass the link as an argument in quotes: `... | sudo bash -s -- "<installer link>"`.

## Reading the result

- **`SUCCESS: Syncro agent installed`:** done. The device should appear in the Syncro dashboard.
- **`SUCCESS: ... already installed and syncro.service is running`:** nothing to do.
- **FAILURE about `/dev/fuse`:** do step 1; the message prints the host one-liner with the hostname filled in. Then rerun the install command. If the agent was already installed, it restarts it instead of reinstalling, so no duplicate device is created.
- **`Download failed`:** the link expired; copy a fresh one.
- **`syncro.service is not active`, with log lines:** read the logs it prints. Check FUSE first, then `systemctl status syncro` and `journalctl -u syncro -n 50`.

## Rules

- Never write an installer link into a script, file or repo, because it contains a signed token.
- Don't suggest `--skip-fuse-check`; the agent won't run without FUSE.
- Unsupported distros (anything other than Ubuntu, Debian, RHEL, CentOS or Fedora) are handled automatically with `--skip-os-check`.
- Source and docs: https://github.com/davidaday/syncro-agent
