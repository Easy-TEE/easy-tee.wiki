# Creating a Module

The Easy-TEE repo allows VM images to be created through a modular system of "images" and "modules." Each `.conf` file in the `images/` folder represents a VM image that can be built by running `make build IMAGE=<file-name-without-.conf-here>`. These `image/*.conf` files specify a list of module folders to include along with a timestamp for pinning package versions. This image+module system allows a single Easy-TEE repository to contain multiple distinct image files that reference shared code.

Every image should import `shared/mkosi.conf` via an `Include=` line. The shared config provides a minimized Debian Linux installation, a security-hardened kernel, and shared systemd and boot setup.

## Modules

A module is a directory in the `modules/` folder that adds content to an image. Modules don't build on their own. Instead, they're added as layers into one of the top top-level image configuration file in the `images/` folder.

The included `modules/example/` is a minimal working example. It contains a Python web service that generates a random string and provides a TDX quote attesting to that string. The provided TDX quote can be verified using the [attest](https://github.com/easy-tee/attest) cli. This verification process proves it came from the code in the example module.

## Module layout

The example module contains five files:

```
modules/example/
├── mkosi.conf      # packages, scripts, mkosi settings
├── mkosi.build     # compiles attest from source
├── webserver.py    # the service code
└── files/
    └── etc/systemd/system/example.service
        # A systemd service definition for the webserver
```

Only `mkosi.conf` is required. The other entries are referenced from `mkosi.conf`.

## Configuring an image

Basic information about building modules can be found in [Adding Software](./Adding-Software) and [Configuring Systemd Services](./Configuring-Systemd-Services). For a full list of mkosi configuration options, see [the mkosi manual](https://github.com/systemd/mkosi/blob/main/mkosi/resources/man/mkosi.1.md).

## Importing a module into an Easy-TEE image

An image is a top-level config in `images/` that imports the Easy-TEE base configuration from `shared/` and one or more modules. For example, `images/example.conf.template` looks like this:

```ini
[Distribution]
# Pin to a Debian snapshot. See Getting Started for how to choose one.
Snapshot=

[Include]
Include=shared/mkosi.conf
Include=modules/example/mkosi.conf

[Config]
Profiles=gcp,azure
```

To start a new image, copy the template to `images/<your-image>.conf` and edit the `Include=` lines to point at your module's `mkosi.conf`. (See [Getting Started](./Getting-Started)) To use more than one module, add an `Include=` line for each.

### Removing deployment profiles

`Profiles=gcp,azure` produces both GCP (`.tar.gz`) and Azure (`.vhd`) outputs. To produce only one, remove the other like so:

```ini
[Config]
Profiles=gcp
```

To produce neither, remove the `Profiles=` line entirely. Only the `.efi` file will be produced, which is used for booting directly on self-hosted deployments.

Changing the enabled profiles will affect the measurements of all built outputs, since enabling a profile adds platform-specific dependencies into the image.

## Next Steps

See [Getting Started](./Getting-Started) for the full build flow and [Testing](./Testing) for booting the image locally. For deployment, see [Deploying to GCP](./Deploying-to-GCP), [Deploying to Azure](./Deploying-to-Azure), or [Self-hosted Deployments](./Self-hosted-Deployments).