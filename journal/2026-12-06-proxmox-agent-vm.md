# 2026-12-06: Proxmox inside my desktop, and a VM just for AI agents

**Result:** Proxmox VE runs as a VM on my Linux desktop. Inside it, a small Debian VM exists
only for AI agents. Ansible builds that VM from code, and Alchemy (TypeScript
infrastructure as code) deployed a first "hello" Cloudflare Worker from it. Nothing secret
lives in the repo.

## Why

I want my AI agents walled off from everything else, and I want the whole setup written
down as code so I can throw it away and rebuild it. I only have one big machine, so
Proxmox runs nested on the desktop instead of on its own box.

## The big picture

```mermaid
flowchart TB
    subgraph Desktop [Linux desktop]
      BR[br0 bridge<br/>on the wired card]
      subgraph PVE [Proxmox VE VM, libvirt/QEMU]
        subgraph AV [agent VM, Debian 13]
          D[Docker] --> A[Alchemy<br/>TypeScript IaC]
        end
      end
    end
    OP[1Password<br/>Agents vault] -->|service account,<br/>read only| AV
    A -->|scoped API token| CF[Cloudflare<br/>hello Worker]
    GH[Private Git repo] -->|read-only deploy key| AV
```

## What I did, in order

1. **Checks.** CPU virtualization and nested virtualization both on, a wired network card,
   btrfs root.
2. **Snapshot, then update.** Took a btrfs snapshot, ran a full system update, installed
   QEMU, libvirt and virt-manager, and rebooted.
3. **Network bridge.** Put a `br0` bridge on the wired card so VMs get their own address on
   the home network. A rollback timer was armed while I tested it, so a broken bridge would
   undo itself.
4. **Proxmox VM.** 8 GB RAM, 4 vCPUs with host CPU passthrough, UEFI, a 128 GB thin disk on
   a no-copy-on-write folder. Checked the installer ISO's SHA-256 before using it.
5. **Install.** Proxmox VE 9.3 on ext4 (not ZFS, since it's already sitting on btrfs).
   I typed the root password myself and saved it straight into the password manager.
6. **After install.** SSH key login from the desktop, switched to the free update channel,
   fully updated, and took a `fresh-install` snapshot with the VM off.
7. **Autostart.** The Proxmox VM starts with the desktop and gets up to 3 minutes to shut
   down cleanly on power off.
8. **Test container.** A throwaway Debian container got an address and pinged the internet,
   then I deleted it.
9. **Router reservation.** Reserved the Proxmox VM's address in the router so it never
   moves.

## The agent VM

- Debian 13 cloud image (checksum verified), 2 cores, 4 GB, 40 GB, starts on boot.
- Cloud-init creates an `ansible` user with key-only login.
- An Ansible playbook installs the guest agent, Docker, the 1Password CLI and Bun, and
  clones the repo. Running it a second time changes nothing, which is the point.
- Proxmox snapshot taken once the base was in place.

## Where secrets live

| Secret | Can do | If it leaks |
|---|---|---|
| 1Password service account token | Read the **Agents** vault only (checked it can't see my personal vault) | Revoke it in 1Password |
| Cloudflare API token | Workers, KV, R2, Pages and Secrets Store in one account | Delete it in Cloudflare |
| Git deploy key | Pull one repo, read only (checked that pushing is refused) | Remove it from the repo settings |

The repo only has references like "the Cloudflare item in the Agents vault". 1Password
fills in the real values each time Alchemy runs.

## What went wrong

- **No workers.dev subdomain yet.** A brand new Cloudflare account doesn't have one until you
  open Workers & Pages once. After that it took about 2 minutes to come online, so the
  first deploy timed out. Running it again finished cleanly.
- **Self-signed certificate warning** on the Proxmox web page. Expected on a fresh install;
  I clicked past it once.
- **Clipboard on Wayland.** Browser automation can't copy a new API key to the clipboard,
  only a real click can. I did that click myself, which also means the assistant never saw
  the key.

## How to undo

- Proxmox: VM off, then restore the `fresh-install` qcow2 snapshot, or delete the VM.
- Agent VM: roll back to its Proxmox snapshot, or delete and rerun the playbook.
- Bridge: a one-line rollback script puts the network back the way it was.
- Cloudflare: `bun run destroy` removes everything Alchemy made.

## Next

Run the first real agent on the VM: Claude Code in a Docker container that works only on
this infrastructure repo and opens pull requests instead of pushing.
