# Self-hosted Deployments

## Prerequisites

To deploy on self-hosted TDX hardware, you will need a server with the following:

- A TDX-capable CPU (4th/5th gen Intel Xeon Scalable) with TDX enabled in BIOS
- A Linux distro with TDX host support
- A QEMU build with TDX support
- Intel's Quote Generation Service running

This guide assumes the Intel Quote Generation service is running on a unix socket at `/var/run/tdx-qgs/qgs.socket`, which is the default for Ubuntu.

For more information, see [Canonical's TDX repo](https://github.com/canonical/tdx).

## Booting the image

To boot an Easy-TEE `efi` image on a TDX-capable host, run a command similar to the following:

```bash
sudo qemu-system-x86_64 -accel kvm \
  -cpu host,-avx10 \
  -m 4G \
  -nographic -nodefaults -vga none \
  -object '{"qom-type":"tdx-guest","id":"tdx","quote-generation-socket":{"type":"unix","path":"/var/run/tdx-qgs/qgs.socket"}}' \
  -object memory-backend-ram,id=mem0,size=4G \
  -machine q35,kernel_irqchip=split,confidential-guest-support=tdx,memory-backend=mem0 \
  -netdev user,id=net0,hostfwd=tcp::8080-:8080 \
  -device virtio-net-pci,netdev=net0 \
  -bios /usr/share/ovmf/OVMF.fd \
  -kernel build/latest.efi
```

Modify both `-m 4G` and the matching `size=4G` to change the amount of memory provided to the VM.

For network port forwarding, persistent disks, and other QEMU options, see [Local testing with QEMU](./Testing#local-testing-with-qemu).

## Testing the example image

The example image's webserver listens on TCP 8080. To make it reachable from the host, make sure port 8080 is forwarded in QEMU.

Once the VM is running, visit `http://<deployment-ip>:8080/` in your web browser or run `curl https://localhost:8080` for further instructions on how to verify that TDX is working properly.
