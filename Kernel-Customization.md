# Kernel Customization

Easy-TEE builds the Linux kernel from source, using Debian's `linux-source-<version>` package as a base. However, modules can supply additional config fragments and kernel patches to modify the build.

The kernel is built with `CONFIG_MODULES` disabled, so all functionality has to be compiled into the kernel image. There's no support for loading kernel modules at runtime.

## Kernel version

Modules can specify a kernel version in the `[Build]` of their `mkosi.conf` by setting the `KERNEL_VERSION` environment variable. For instance:

```ini
[Build]
Environment=KERNEL_VERSION=6.20
```

The version must match a `linux-source-<version>` package available in the configured Debian snapshot.

## Config fragments

You can adjust kernel configuration parameters by adding lines like `CONFIG_FOO=y` or `# CONFIG_BAR is not set` to a file in a directory registered with an environment variable. The variable name must match `KERNEL_CONFIG_SNIPPETS*`:

```ini
[Build]
Environment=KERNEL_CONFIG_SNIPPETS_MYMODULE=modules/mymodule/kernel/config.d
```

## Patches

Kernel patches work the same way. A module can register a directory of `.patch` files via a `KERNEL_PATCHES*` environment variable in its `mkosi.conf`:

```ini
[Build]
Environment=KERNEL_PATCHES_MYMODULE=modules/mymodule/kernel/patches
```

See `mkosi.profiles/gcp/kernel/patches/` for a working example.

## Caching

Any change to the kernel version, the Debian snapshot, or the contents of registered config fragments or patches triggers a full kernel rebuild on the next invocation of `make build`. Cached kernels are stored under `mkosi.builddir/`.
