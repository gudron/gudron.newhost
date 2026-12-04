# gudron.newhost

Prepares a freshly installed host for managed operation: sets the
hostname and DNS resolvers, creates user accounts with SSH keys and
sudo privileges (via dependent roles), hardens the SSH server
configuration, removes stale SSH host key fingerprints and generates
per-host Ansible inventory files with vaulted credentials.

## Requirements

- The dependent roles must be installed at the playbook level from
  the consuming playbook requirements file:
  `gudron.ssh_keys_generator`, `gudron.os_users` (with its own
  dependencies `gudron.os_users_manager`, `gudron.shells`,
  `gudron.shells_preparer`, `gudron.sudo`) and `gudron.ssh_server`.
  The role repository ships a `requirements.yml` file (in the root
  of the repository) with the exact pinned versions this role is
  developed and tested against; install them with
  `ansible-galaxy role install -r requirements.yml` before running
  the role.
- A non-interactive vault password (for example
  `ANSIBLE_VAULT_PASSWORD_FILE`) is required on the control machine:
  the generated host inventory encrypts every sensitive value with
  `ansible-vault encrypt_string`.
- The comparison of an existing generated inventory file decrypts
  its vaulted values, so the role must run with the same vault
  password the file was encrypted with. After a vault password
  rotation the run fails with a vault decryption error during the
  comparison instead of silently regenerating or re-encrypting the
  file; the file itself is left untouched. To recover, remove the
  existing host inventory files — they are then regenerated with the
  new password. Manually decrypting and re-encrypting the values
  under the new password is also possible, but removal is the
  practical path (`ansible-vault rekey` does not work on these
  files: inline `!vault` scalars are not valid input for it).
- The managed hosts are expected to run systemd (hostname and service
  management) and to have an installed, running OpenSSH server.

## Supported platforms

- Ubuntu 22.04 (jammy)
- Ubuntu 24.04 (noble)
- Ubuntu 26.04 (resolute)
- Debian 10 (buster)
- Debian 11 (bullseye)
- Debian 12 (bookworm)
- Debian 13 (trixie)
- Alpine (all)

Ubuntu 20.04 and the generic OtherLinux fallback are not supported.

## Role Variables

The main input variables (see `defaults/main.yml` for the full
structure):

- `new_groups_params` — list of groups to create.
- `new_users_params` — list of users to create (sudo flags, login
  shell, password, group membership, SSH key items).
- `inventory_params` — target group name and output paths of the
  generated inventory files (default: next to the used inventory).
- `ssh_params` — SSH connection port for the generated inventory and
  sshd hardening switches (root login, empty passwords, password
  authentication).
- `dns_resolver` — name servers and search domain written to
  `/etc/resolv.conf` (default: 1.1.1.1, 8.8.8.8, company.local).

## Dependencies

- gudron.ssh_keys_generator
- gudron.os_users
- gudron.ssh_server

The full pinned dependency closure (including the transitive
dependencies of `gudron.os_users`) is declared in the repository
`requirements.yml` file.

## Example Playbook

    - hosts: to_init
      become: true
      roles:
        - role: gudron.newhost

## Testing with Molecule

The `default` scenario (docker driver) converges the role on Ubuntu
22.04/24.04/26.04 and Debian 10/11/12/13 containers running systemd,
checks the idempotence of a second converge run and verifies the
resulting host state and the generated inventory files. Run it from
the role directory:

    molecule test

The scenario installs the role dependencies declared in the
repository `requirements.yml` (and the collections declared in the
scenario `collections.yml`) on every run into a scenario-scoped
ephemeral directory: the install is forced, so the declared pinned
versions are always downloaded anew, no stale cached copies can
leak between runs, and neither the workspace nor the role
directory is touched. The scenario resolves this role itself from
the parent directory of the repository checkout, while the freshly
installed dependency copies take precedence over any same-named
roles found elsewhere. The self-contained fixtures (test users,
passwords, SSH keys generated during the run and a throwaway vault
password) live in `molecule/default/` and contain no real
credentials.

## License

Apache

## Author Information

Alex V Kotelnikov
