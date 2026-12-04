# syncro-agent

Installs the Syncro RMM agent on a headless Linux machine and confirms that its systemd service (`syncro.service`) is running. If the agent is already installed but stopped, the script restarts it instead of reinstalling.

## Run

```bash
curl -fsSL https://davidaday.github.io/syncro-agent/install | sudo bash
```

The script prompts for the installer link (Syncro > Agent download > Linux > copy link). To skip the prompt, pass the link as an argument:

```bash
curl -fsSL https://davidaday.github.io/syncro-agent/install | sudo bash -s -- "<installer link>"
```

Quote the link, because it contains `&`.

If GitHub Pages is unavailable, use the raw file instead: `https://raw.githubusercontent.com/davidaday/syncro-agent/main/install`.

## What it does

1. Checks for `/dev/fuse`, which the agent needs because it runs as an AppImage. If it's missing, the script tries `modprobe fuse`. If it's still missing, the script stops before anything is installed or registered in Syncro, and prints the fix. Pass `--skip-fuse-check` to bypass this check.
2. Prompts for the link and asks again (up to 3 tries) if what you paste isn't a Syncro installer link.
3. Downloads the installer with `curl -L -OJ`, which keeps the server-provided filename. The installer reads its registration token from the `[[...]]` part of that filename.
4. Adds `--skip-os-check` automatically when `/etc/os-release` `ID` is not one of the distros Syncro supports: `ubuntu`, `debian`, `rhel`, `centos`, `fedora`. Pass `--skip-os-check` or `--no-skip-os-check` to override.
5. Runs the installer as root, then waits up to 30s for `syncro.service` (or the older `syncro-agent.service`) to become active and stay active.
6. Prints `SUCCESS` and exits 0, or prints `FAILURE` with the reason and recent service logs and exits 1.

If the agent is already installed, the script doesn't reinstall it. If the service is running, it reports that. If the service is stopped, it restarts it and verifies it.

## Proxmox LXC containers

LXC containers don't have FUSE by default. To enable it, run this as root on the Proxmox host, replacing `<hostname>` with the container's hostname. It finds the container by name, adds `fuse=1` to its existing features without dropping any, and reboots it:

```bash
CT=$(pct list | awk -v h=<hostname> '$NF==h{print $1; exit}'); if [ -z "$CT" ]; then echo "No container named <hostname>"; else f=$(pct config "$CT" | sed -n 's/^features: //p' | sed -E 's/(^|,)fuse=[01]//; s/^,//'); pct set "$CT" --features "${f:+$f,}fuse=1" && pct reboot "$CT"; fi
```

Or use the web UI: container > Options > Features > FUSE, then restart the container.

When FUSE is missing, the script prints this command with the container's hostname already filled in.

If the agent was installed before FUSE was enabled, enable FUSE and run the script again. It restarts the service without registering a duplicate device.

Installer links are signed and expire, so don't commit them here.

## Claude project instructions

[docs/syncro-agent-for-new-lxcs.md](docs/syncro-agent-for-new-lxcs.md) is a one-pager for a Claude project. It tells Claude to suggest this install whenever you set up a new LXC container, and covers the FUSE step and how to read the results.
