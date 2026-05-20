# Image Customization

## File overlays

The `ExtraTrees=` setting in a module's `mkosi.conf` overlays files from the host onto the image's filesystem. The example module uses two entries:

```ini
[Content]
ExtraTrees=modules/example/files
           modules/example/webserver.py:/opt/example/webserver.py
```

The first entry copies the contents of the `files` directory onto the image's filesystem at the matching paths. This puts `modules/example/files/etc/systemd/system/example.service` at `/etc/systemd/system/example.service` inside the image. The example uses the name `files`, but any other name (including the mkosi default of `mkosi.extra`) works as well.

The second `ExtraTrees` entry in the example module uses the colon syntax (`source:destination`) to map a single file or directory to an absolute path in the image. In this example, it puts `modules/example/webserver.py` into the image as `/opt/example/webserver.py`.

Files are copied verbatim along with their permissions, so executable files need the executable bit set on them in git. Git only tracks the executable bit of files within a repo, so files that need to have more specific permissions than `0644` or `0755` (such as `0400` or `0600`) need to be manually `chmod`'d in a PostInstallation script.

## PostInstallation Scripts

Sometimes, an image will need to be modified in ways other than just adding files. This includes files that need special permissions or ownership, computed file contents, or build-time commands inside the image's filesystem. For these scenarios, mkosi provides hook scripts called "PostInstallation scripts" that run after all the Debian package dependencies have been installed into the image's filesystem.

PostInstallation script can be registered by adding lines like `PostInstallationScripts=modules/myproject/mkosi.postinst` to the `[Content]` section of a module's `mkosi.conf`. Multiple scripts can be registered with a glob like `PostInstallationScripts=modules/myproject/mkosi.postinst.d/*`, which runs them in lexicographical order.

For example, the following script writes a metadata file into the image and creates a additional user:

```bash
#!/usr/bin/env bash
set -euxo pipefail

cat > "$BUILDROOT/usr/lib/example-build-info" <<EOF
distribution=$DISTRIBUTION
release=$RELEASE
EOF
mkosi-chroot useradd --system --no-create-home example-user
```

The first command writes a file directly into the image's filesystem, using `$BUILDROOT` as the root. `$DISTRIBUTION` and `$RELEASE` are environment variables that mkosi passes into postinst scripts, so the file ends up with values like `distribution=debian` and `release=trixie`.

The second command uses `mkosi-chroot`, which runs a command inside the image's filesystem rather than on the host. Inside the chroot, anything installed in the image is available, even if the host doesn't have it. In this case, the `useradd` binary from inside the image creates a new user by modifying the image's `/etc/passwd` and `/etc/group` files, rather than the build host's user database.

Postinst script files need to have the executable bit set. Otherwise, mkosi will refuse to run them.

For other hook scripts (`mkosi.prepare`, `mkosi.finalize`, etc.) and the full set of available environment variables, see the mkosi manual's [Scripts section](https://github.com/systemd/mkosi/blob/main/mkosi/resources/man/mkosi.1.md#scripts).
