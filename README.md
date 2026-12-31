# changethelocks

Change the locks on your SSH servers. An Ansible playbook that moves OpenSSH **host keys** off 256-bit elliptic curves (ECDSA P-256 and Ed25519) to **ECDSA P-384**, in two phases so clients never see a "host key changed" warning and Ansible never locks itself out.

## Why

In December 2026 several projects moved away from 256-bit curves for long-lived keys. OpenSSH 10.7 changed the default `ssh-keygen` key type from Ed25519 to ECDSA P-384 ([release notes](https://www.openssh.org/releasenotes.html)), and browser root programs announced plans to stop trusting P-256 certificate authority keys. No practical attack on these curves has been published. This playbook is for operators who want to rotate host keys now, without hand-editing every server.

It does **not** touch user keys, `authorized_keys`, or TLS certificates.

## What it does

**Phase 1: `add`**
1. Backs up all host keys to `/root/hostkey-backup/<timestamp>/`.
2. Replaces `ssh_host_ecdsa_key` with a P-384 key (skips hosts that already have one).
3. Moves every `HostKey` line into one drop-in (`/etc/ssh/sshd_config.d/00-hostkeys.conf`) listing the keys sshd serves **right now** (read from `sshd -T`) plus the new ECDSA key, so no client sees a change. A key that's already been retired, even if its file is still on disk, stays off. Hosts serving keys from non-standard paths are stopped and left for you to handle.
4. Runs `sshd -t`, then reloads sshd. If the test fails, the config is rolled back and sshd is not reloaded.
5. Reads the new public key over the authenticated Ansible session and adds it to the control node's `known_hosts` (no trust-on-first-use keyscan).
6. Scans the live host and checks it now offers the P-384 key.

**Phase 2: `retire`**
1. Refuses to run unless the host has the new key **and** the control node already trusts it.
2. Rewrites the drop-in to serve only the kept key types (default: ECDSA P-384 and RSA).
3. Tests, reloads, and checks the live host no longer offers Ed25519.

## Requirements

- Ansible (ansible-core 2.15+) on the control node, with `ssh-keygen` and `ssh-keyscan`.
- Target hosts running **OpenSSH** with systemd, and an `Include /etc/ssh/sshd_config.d/*.conf` line in `sshd_config` (default on Debian 12+, Ubuntu 22.04+, RHEL/Rocky/Alma 9+, Fedora). Hosts without it stop at the first check, are left unchanged, and get a message explaining the fix. Hosts upgraded in place from older releases often kept a pre-2020 `sshd_config` with no Include line. If that's you, sshd is also ignoring anything you've put in `sshd_config.d/`.
- Not for Dropbear (common on routers, access points and embedded devices).

## Usage

```bash
cp inventory.example.yml inventory.yml   # edit with your hosts

# Phase 1: dry run, then for real
ansible-playbook -i inventory.yml changethelocks.yml -e hostkey_phase=add --check --diff
ansible-playbook -i inventory.yml changethelocks.yml -e hostkey_phase=add
```

**Between phases**, every machine that connects to these hosts needs to learn the new key. The Ansible control node is handled for you. On other clients:

```bash
ssh -o UpdateHostKeys=yes <host>   # learns the new key on connect
ssh-keygen -F <host> -l            # should list a 384 ... (ECDSA) entry
```

Recent OpenSSH clients do this automatically (`UpdateHostKeys` is on by default in most cases), so a normal login is usually enough. If a client doesn't pick up the key, check its `known_hosts`. Clients before 10.7 may not learn a new key when the host appears there under more than one name, and 10.7 won't update combined `name1,name2` entries ([release notes](https://www.openssh.org/releasenotes.html)). In either case, remove the old entry with `ssh-keygen -R <host>`, reconnect, and check the fingerprint against `ssh-keygen -lf /etc/ssh/ssh_host_ecdsa_key.pub` on the server.

```bash
# Phase 2
ansible-playbook -i inventory.yml changethelocks.yml -e hostkey_phase=retire
```

Start with one host: `-e hostkey_target=web1`.

## Variables

| Variable | Default | Notes |
|---|---|---|
| `hostkey_phase` | `add` | `add` or `retire` |
| `hostkey_target` | `all` | Host pattern to run against |
| `hostkey_ecdsa_bits` | `384` | `384` or `521` |
| `hostkey_retire_keep` | `[ecdsa, rsa]` | Key types served after `retire`. Must include `ecdsa`, must not include `ed25519`. Use `[ecdsa]` to drop RSA too |
| `hostkey_dropin` | `/etc/ssh/sshd_config.d/00-hostkeys.conf` | File that owns all `HostKey` lines |
| `hostkey_backup_root` | `/root/hostkey-backup` | Backup location on each host |
| `hostkey_known_hosts` | `~/.ssh/known_hosts` | Control node file to update in phase 1. Set to `""` to skip |

## Notes and caveats

- `HostKey` lines are cumulative across `sshd_config` and its drop-ins, and setting any of them disables sshd's built-in defaults. That's why the playbook comments out `HostKey` lines in the main file and keeps the full list in one drop-in. If another drop-in also sets `HostKey`, the run stops rather than guess.
- The old Ed25519 key file stays on disk after `retire` (sshd just stops serving it). Some distros regenerate missing host keys at boot, so deleting it would bring it back anyway.
- FIDO/security-key **user** keys can't be P-384 today (`ecdsa-sk` is fixed to P-256). Out of scope here.
- RSA and P-384 are no better than Ed25519 against a future quantum computer. The long-term direction is OpenSSH's hybrid post-quantum signature keys. This playbook is a bridge, not the destination.
- `--check --diff` shows exactly what would change, but the `sshd -t` step in check mode tests the **current** config, not the proposed one. The real run tests the new config before reloading and rolls back if it fails.
- To roll back, copy the files from the backup directory into `/etc/ssh/`, remove the drop-in, uncomment the `HostKey` lines in `sshd_config`, and reload sshd.

## License

MIT. See [LICENSE](LICENSE).
