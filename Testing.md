# Testing

## Building Debug Images

`make build-dev IMAGE=<image>` builds a debug image for the specified image. This adds a serial console, root SSH login with a fixed root password, and inspection tools like `vim` and `strace`. It can be used for local QEMU testing or for debugging a running cloud VM.

Build artifacts appear in `build/` just like regular builds, but with `-dev` in the filename. Caches are shared between debug builds and regular builds. **Debug builds are insecure and should not be used for production deployments.**

### Included debugging tools

The configuration for the debug module is in `mkosi.profiles/devtools/`. It:

- installs cli tools including `apt`, `tcpdump`, `strace`, `vim`, `jq`, `iftop`, `iotop`, `netcat`, `socat`. The full list is in `mkosi.profiles/devtools/mkosi.conf`
- enables a serial console, which provides a root bash shell over serial port. This allows you to connect to the image without having to use SSH
- sets the root password to `dqSPjo4p` and unlocks root login
- creates an `/etc/devmode` marker file other scripts can detect

The password is hard-coded so builds stay identical across machines. __Because of this, debug builds should not be exposed to the public internet.__ Future versions of Easy-TEE will be switching to public-key-based ssh authentication to make public debug deployments easier.

### Extending the debug tools

Additional debug functionality can be added to debug builds by adding scripts to `mkosi.profiles/devtools/custom.postinst.d` or extra files to `mkosi.profiles/devtools/custom`. These files will be ignored by git, but they will affect the hash of all debug images made on the machine. Production images will not be affected.

## Local testing with QEMU

To test with QEMU, run:

```bash
sudo qemu-system-x86_64 -enable-kvm \
  -machine q35 \
  -m 4G \
  -nographic \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
  -drive if=pflash,format=raw,file=/usr/share/OVMF/OVMF_VARS_4M.fd \
  -netdev user,id=net0,hostfwd=tcp::8080-:8080,hostfwd=tcp::1022-:22 \
  -device virtio-net-pci,netdev=net0 \
  -kernel build/latest.efi
```

Modify `-m 4G` to change the amount of Memory provided to the VM.

Some Linux distros place the `.fd` files in other directories.

Dev images will provide you directly with a root shell after they finish booting. To shutdown the VM and exit QEMU, press `Ctrl-a` then `x`.

### Forwarding ports

The `hostfwd=` entries in the `-netdev` line forward TCP ports from the host into the guest. The example above forwards host port 8080 to guest port 8080 (the example service) and host port 1022 to guest port 22 (SSH).

With the example image and the command above, you can connect to the example service with `curl localhost:8080/`. In a build created using `make build-dev`, you can connect to a root shell with `ssh -p 1022 root@localhost`.

To forward another port, append `hostfwd=tcp::HOSTPORT-:GUESTPORT` to the `-netdev` line, separated by commas.

### Adding a persistent disk

Easy-TEE images use an ephemeral filesystem, so nothing persists across QEMU reboots by default. To attach a persistent disk, create a qcow2 file and pass it as a virtio-scsi device like so:

```bash
qemu-img create -f qcow2 ~/easy-tee-disk.qcow2 200G
```

```bash
  -device virtio-scsi-pci,id=scsi0 \
  -drive file=~/easy-tee-disk.qcow2,format=qcow2,if=none,id=disk0 \
  -device scsi-hd,drive=disk0,bus=scsi0.0,channel=0,scsi-id=0,lun=10 \
```

Inside the guest, the disk appears as a virtio-scsi block device (typically `/dev/sda`).

Data stored to persistent disks is not protected by TDX's guarantees. For more information on securely managing persistant filesystems in TDX images, see [Best Practices](./Best-Practices.md)

## Testing with TDX

QEMU can't emulate TDX. With the example image, `/` works in QEMU, but `/quote` returns HTTP 500 because `attest prove` requires TDX hardware to function properly. To test attestation end-to-end, deploy the image to TDX hardware. See [Deploying to GCP](./Deploying-to-GCP), [Deploying to Azure](./Deploying-to-Azure), or [Self-hosted Deployments](./Self-hosted-Deployments).
