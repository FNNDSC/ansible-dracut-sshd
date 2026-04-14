# `fnndsc.dracut_sshd`

An [Ansible Role](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
to install [dracut-sshd](https://github.com/gsauthof/dracut-sshd)
for remote unlock of LUKS-encrypted root partition via password on AlmaLinux 10.

## Variables

This entire role is feature-gated by `dracut_sshd_enabled`, which by default is
auto-detected by the presence of `rd.luks.uuid` in kernel parameters.

Other defaults and behavior assume that your server is connected to Ethernet
and relies on IPv4 DHCP. Static IP configuration or IPv6 would need to be
configured manually.

## Example Playbook

```yaml
---
- hosts: all
  roles:
    - fnndsc.dracut_sshd
```

## Notes

- `/etc/hostname` seems to be included in the initrd by default.
  (It would also be possible to set the kernel parameter
  [`systemd.hostname=`](https://www.freedesktop.org/software/systemd/man/latest/hostname.html))
