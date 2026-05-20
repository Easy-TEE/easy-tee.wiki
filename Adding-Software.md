# Adding Software

Easy-TEE supports software both from Debian packages and from source.

## Debian packages

### Packages vs BuildPackages

Software available in the [Debian package repository](https://packages.debian.org/trixie/) can be added to an image by specifying the `Packages=` parameter in the `[Content]` section of a module's `mkosi.conf`.

Alternatively, `BuildPackages=` can be used to install packages into a temporary build overlay that's only mounted while the build scripts run. This can be used for anything needed only at build time, such as compilers, build tools, and headers packages.

For example, in the example module, both of these parameters are used:

```ini
[Content]
Packages=libtss2-esys-3.0.2-0t64
         libtss2-tctildr0t64
BuildPackages=cargo/trixie-backports
              rustc/trixie-backports
              libtss2-dev
```

The `libtss2-*` runtime libraries are required by the `attest` CLI at runtime, but the Rust toolchain and `libtss2-dev` headers are only needed at build time.

For the related settings (`VolatilePackages=`, `RemovePackages=`, `PackageDirectories=`, `WithRecommends=`, and others), see the [`[Content]` section](https://github.com/systemd/mkosi/blob/main/mkosi/resources/man/mkosi.1.md#content-section) of the mkosi manual.

### Using Debian backports

By default, packages come from a stable Debian release. At the time of writing, the latest stable Debian release is Trixie. However, sometimes the packages available in the main Debian stable repository are not recent enough. In this case, they may be available as backports from a newer Debian release. To install packages from a backports repository such as [`trixie-backports`](https://packages.debian.org/en/trixie-backports/), append `/trixie-backports` to the package name:

```ini
BuildPackages=cargo/trixie-backports
              rustc/trixie-backports
```

These backported packages are pinned to the same timestamp as the main repository, so if you need a newer version, you'll have to update the snapshot timestamp defined in your top level image configuration file.

## Building from source

Easy-TEE also supports building software reproducibly from source directly as part of the image build process. This can be done by writing build scripts. Build scripts can be registered by adding lines like `BuildScripts=modules/myproject/mkosi.build` to the `[Content]` section of a module's `mkosi.conf`. Multiple scripts can also be registered with a glob like `BuildScripts=modules/myproject/mkosi.build.d/*`, which runs them in lexicographical order.

Easy-TEE includes two helper scripts in `scripts/` for the common case of cloning a git repo and building it at a pinned commit.

### Compiling rust software

One of these helper script (`scripts/build_rust_package.sh`) is designed to compile and install Rust projects reproducibly. The example module uses this to build `attest` from source:

```bash
source "$SRCDIR/scripts/build_rust_package.sh"

build_opts=(
    attest                                       # binary name
    732adb0eb6418153994963562d507a7e0ba38d25     # commit, tag, or branch
    "https://github.com/easy-tee/attest.git"     # repo URL
    ""                                           # path to pre-built binary (optional)
    prove                                        # cargo features
    "-l z -l zstd"                               # extra RUSTFLAGS
    attest-cli                                   # cargo package name (optional)
)
build_rust_package "${build_opts[@]}"
```

The binary is installed at `/usr/bin/<name>` and cached to `mkosi.builddir/` for future builds.

### Compiling other software

For projects that aren't written in Rust, a more general script (`scripts/make_git_package.sh`) is provided. It can be used like so:

```bash
source "$SRCDIR/scripts/make_git_package.sh"

make_git_package \
    myproject \
    v1.2.3 \
    "https://github.com/example/myproject.git" \
    "make && make install" \
    "/usr/bin/myproject:/usr/bin/myproject" \
    "/usr/share/myproject:/usr/share/myproject"
```

Like the Rust script, the build command runs in an overlay. Each `<source>:<destination>` argument copies a build output from the overlay to a path in the final image. These build outputs are also cached.

### Custom build scripts

In build scripts, several environment variables are available to help with compilation. The primary ones are `$SRCDIR`, which contains the Easy-TEE repo root, and `$DESTDIR`, which contains the filesystem root for files that should go into the image. `$BUILDDIR` is a persistent cache shared across builds.

In order to run build commands inside the build overlay, they must be prefixed with `mkosi-chroot`. This chroot context is different than the one available to PostInstallation scripts, since it is ephemeral and contains the BuildPackages.

To enable network access for build scripts, add `WithNetwork=true` in the `[Build]` section of a `.conf` file for the module or image.

See the [Scripts section](https://github.com/systemd/mkosi/blob/main/mkosi/resources/man/mkosi.1.md#scripts) of the mkosi manual for the full reference.