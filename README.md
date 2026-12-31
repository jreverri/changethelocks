# changethelocks

Change the locks on your SSH servers. An Ansible playbook that moves OpenSSH **host keys** off 256-bit elliptic curves (ECDSA P-256 and Ed25519) to **ECDSA P-384**, in two phases so clients never see a "host key changed" warning and Ansible never locks itself out.

## Why

In December 2026 several projects moved away from 256-bit curves for long-lived keys. OpenSSH 10.7 changed the default `ssh-keygen` key type from Ed25519 to ECDSA P-384 ([release notes](https://www.openssh.org/releasenotes.html)), and browser root programs announced plans to stop trusting P-256 certificate authority keys. No practical attack on these curves has been published. This playbook is for operators who want to rotate host keys now, without hand-editing every server.

It does **not** touch user keys, `authorized_keys`, or TLS certificates.

## What it does

**Phase 1: `add`** (adds a key, removes nothing)
1. Backs up all host keys to `/root/hostkey-backup/<timestamp>/`.
2. Generates a P-384 key at `/etc/ssh/ssh_host_ecdsa384_key`, **next to** the existing ECDSA key. Many clients are pinned to the old ECDSA P-256 key (older OpenSSH clients preferred it), so it keeps being served until `retire`. If `ssh_host_ecdsa_key` is already P-384 (for example, you rotated it by hand), that key is used and nothing is generated.
3. Moves every `HostKey` line into one drop-in (`/etc/ssh/sshd_config.d/00-hostkeys.conf`) listing the keys sshd serves **right now** (read from `sshd -T`) plus the new key, so no client sees a change. A key that's already been retired, even if its file is still on disk, stays off. Hosts serving keys from non-standard paths are stopped and left for you to handle.
4. Runs `sshd -t`, then reloads sshd. If the test fails, the config is rolled back and sshd is not reloaded.
5. Reads the new public key over the authenticated Ansible session and adds it to the control node's `known_hosts` (no trust-on-first-use keyscan). Hashed `known_hosts` files stay hashed.
6. Probes the live host and checks it now offers the P-384 key.

**Phase 2: `retire`**
1. Refuses to run unless the host has the new key **and** the control node already trusts it.
2. Rewrites the drop-in to serve only the P-384 key, plus RSA unless you drop it. ECDSA P-256 and Ed25519 stop being served.
3. Tests, reloads, and checks the live host no longer offers ECDSA P-256 or Ed25519.

## Tested on

| Target OS | OpenSSH | What was run |
|---|---|---|
| Ubuntu 24.04 LTS | 9.6p1 | Full `add` + `retire` |
| Ubuntu 26.04 LTS | 10.2p1 | Full `add` + `retire` |
| Debian 12 (bookworm) | 9.2p1 | Full `add` + `retire` |
| Debian 13 (trixie) | 10.0p2 | `add` (`retire` pending) |

Control node: macOS with ansible-core 2.22. Other distros meeting the requirements below should work but haven't been tried. Reports welcome.

## Requirements

- Ansible (ansible-core 2.15+) on the control node, with `ssh` and `ssh-keygen`.
- Target hosts running **OpenSSH** with systemd, and an `Include /etc/ssh/sshd_config.d/*.conf` line in `sshd_config` (default on Debian 12+, Ubuntu 22.04+, RHEL/Rocky/Alma 9+, Fedora). Hosts without it stop at the first check, are left unchanged, and get a message explaining the fix. Hosts upgraded in place from older releases often kept a pre-2020 `sshd_config` with no Include line. If that's you, sshd is also ignoring anything you've put in `sshd_config.d/`.
- Not for Dropbear (common on routers, access points and embedded devices).

## Usage

```bash
cp inventory.example.yml inventory.yml   # edit with your hosts

# Phase 1: dry run, then for real
ansible-playbook -i inventory.yml changethelocks.yml -e hostkey_phase=add --check --diff
ansible-playbook -i inventory.yml changethelocks.yml -e hostkey_phase=add
```

**Between phases**, every machine that connects to these hosts needs to learn the new key. **This step is not optional.** A client that still knows only the old ECDSA P-256 key gets the full `REMOTE HOST IDENTIFICATION HAS CHANGED` warning after `retire` (OpenSSH treats the P-384 key as a changed ECDSA key, not a new key type), and anything using strict host key checking, including Ansible run from that machine, stops connecting. The Ansible control node running this playbook is handled for you. On every other client:

```bash
ssh -o UpdateHostKeys=yes <host>   # learns the new key on connect
ssh-keygen -F <host> -l            # should list a 384 ... (ECDSA) entry
```

Recent OpenSSH clients do this automatically (`UpdateHostKeys` is on by default in most cases), so a normal login is usually enough. If a client doesn't pick up the key, check its `known_hosts`. Clients before 10.7 may not learn a new key when the host appears there under more than one name, and 10.7 won't update combined `name1,name2` entries ([release notes](https://www.openssh.org/releasenotes.html)). In either case, remove the old entry with `ssh-keygen -R <host>`, reconnect, and check the fingerprint against `ssh-keygen -lf /etc/ssh/ssh_host_ecdsa384_key.pub` on the server (or `ssh_host_ecdsa_key.pub` if that one was already P-384).

```bash
# Phase 2
ansible-playbook -i inventory.yml changethelocks.yml -e hostkey_phase=retire
```

If a client missed the step and hits the warning after `retire`, first check that the fingerprint it shows matches `ssh-keygen -lf /etc/ssh/ssh_host_ecdsa384_key.pub` on the server. Then remove the stale entries and reconnect:

```bash
ssh-keygen -R <host>
ssh-keygen -R <host-ip>
ssh <host>   # confirm the fingerprint again before accepting
```

Start with one host: `-e hostkey_target=web1`.

### sudo passwords

Hosts run **one at a time** by default. On each host the playbook checks whether sudo needs a password. If it does, and you haven't supplied one, it asks for that host by name:

```text
BECOME password for web1:
```

Hosts with passwordless sudo never prompt, and each host can have a different password. Login users can differ per host too: set `ansible_user` on the host in your inventory (see `inventory.example.yml`). You don't need `-K`. If you'd rather use `-K` (one password for every host), add `-e hostkey_become_prompt=false`.

For unattended runs (cron, CI) there's no terminal to prompt on, so store each host's password with `ansible-vault` instead. Hosts with a supplied password are never prompted:

```bash
mkdir -p host_vars
ansible-vault create host_vars/web1.yml   # add: ansible_become_password: <password>
ansible-playbook -i inventory.yml changethelocks.yml -e hostkey_phase=add --ask-vault-pass
```

`host_vars/` is git-ignored in this repo. Running one host at a time also means a failed host stops the run before the next one starts. For larger fleets where sudo is passwordless or vaulted, set `-e hostkey_serial=5` (or a percentage like `25%`) to run hosts in parallel batches.

## Variables

| Variable | Default | Notes |
|---|---|---|
| `hostkey_phase` | `add` | `add` or `retire` |
| `hostkey_target` | `all` | Host pattern to run against |
| `hostkey_ecdsa_bits` | `384` | `384` or `521` |
| `hostkey_retire_keep` | `[ecdsa, rsa]` | Key types served after `retire`. `ecdsa` (the new key) is required, `rsa` is optional. Use `[ecdsa]` to drop RSA too |
| `hostkey_dropin` | `/etc/ssh/sshd_config.d/00-hostkeys.conf` | File that owns all `HostKey` lines |
| `hostkey_backup_root` | `/root/hostkey-backup` | Backup location on each host |
| `hostkey_known_hosts` | `~/.ssh/known_hosts` | Control node file to update in phase 1. Set to `""` to skip |
| `hostkey_become_prompt` | `true` | Prompt per host for a sudo password when needed and none is supplied. Set `false` when using `-K` |
| `hostkey_serial` | `1` | Hosts per batch. Prompting works per batch, so keep `1` when hosts need different interactive passwords |

## Notes and caveats

- `HostKey` lines are cumulative across `sshd_config` and its drop-ins, and setting any of them disables sshd's built-in defaults. That's why the playbook comments out `HostKey` lines in the main file and keeps the full list in one drop-in. If another drop-in also sets `HostKey`, the run stops rather than guess.
- The old Ed25519 and ECDSA P-256 key files stay on disk after `retire` (sshd just stops serving them). Some distros regenerate missing host keys at boot, so deleting them would bring them back anyway. The new key stays at `ssh_host_ecdsa384_key` permanently. Clients only see the key, not the filename.
- To check by hand, don't rely on `ssh-keyscan`: it reports only **one** ECDSA key even when a server offers both P-256 and P-384. Ask for each algorithm instead: `ssh -v -o HostKeyAlgorithms=ecdsa-sha2-nistp384 <host> true 2>&1 | grep 'Server host key'`.
- FIDO/security-key **user** keys can't be P-384 today (`ecdsa-sk` is fixed to P-256). Out of scope here.
- RSA and P-384 are no better than Ed25519 against a future quantum computer. The long-term direction is OpenSSH's hybrid post-quantum signature keys. This playbook is a bridge, not the destination.
- `--check --diff` shows exactly what would change, but the `sshd -t` step in check mode tests the **current** config, not the proposed one. The real run tests the new config before reloading and rolls back if it fails.
- To roll back, remove the drop-in, uncomment the `HostKey` lines in `sshd_config`, and reload sshd. Nothing in `add` deletes or overwrites an existing key, but a backup of all host keys is kept in the backup directory anyway.
- **The backups contain private host keys.** Each `add` run that generates a key copies every `/etc/ssh/ssh_host_*` file, private keys included, into a new `hostkey-backup/<timestamp>/` directory (mode 700, owned by root). Nothing cleans these up. Once you've confirmed the host is working after `retire`, delete them: `sudo rm -rf /root/hostkey-backup/<timestamp>`.
- The final check compares the fingerprint the live server presents with the fingerprint of the key file, read over the authenticated Ansible connection. If they differ, the run fails, because something other than your server answered.

## License

MIT. See [LICENSE](LICENSE).
