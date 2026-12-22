# Product: iac-proxmox-vm

**What:** Reusable OpenTofu/Terraform module for one `proxmox_virtual_environment_vm` guarded with `prevent_destroy`, with `on_boot` and `reboot_after_update` as inputs so a plan can be made unable to reboot the VM.

**For whom:** the platform owner, for VMs that must never be destroyed or rebooted by a plan (for example a GPU VM); consumed by the live-infra repository.

**What good looks like:**
- a plan can never destroy the VM and cannot reboot it unless an input allows it;
- an adopted VM shows an empty first plan.

**Out of scope:** LXC containers (see iac-proxmox-lxc), guest OS configuration.
