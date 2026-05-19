# Configuring Systemd Services

Easy-TEE images boot using a custom systemd target called `minimal.target`, which only runs a few essential startup services by default. To run additional programs during startup, you can write a systemd service definition file that contains the following configuration:

```
[Install]
WantedBy=minimal.target
```

## Writing unit files

Systemd unit files can be added to the image via the `ExtraTrees=` overlay (see [Image Customization](./Image-Customization) for how overlays work). The file should be put at the standard systemd path: `/etc/systemd/system/<unit>.service`.

For example, the included demo module contains a python webserver which needs to run at startup. To accomplish this, the example module contains the following file, located at `modules/example/files/etc/systemd/system/example.service`:

```ini
[Unit]
Description=Example webserver
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/bin/python3 /opt/example/webserver.py
Restart=always

[Install]
WantedBy=minimal.target
```

For systemd unit file syntax and the full list of directives, see `systemd.unit(5)`, `systemd.service(5)`, and the [systemd documentation](https://systemd.io/).

## Re-enabling a packaged service

By default, Easy-TEE prevents all but a handful of systemd services from running during boot. This includes services from installed Debian packages that would normally run during startup by default. To enable these services, you can add the following into your module's [PostInstallation script](./Image-Customization): 

```bash
mkosi-chroot systemctl add-wants minimal.target nginx.service
```

This is not necessary for DHCP, DNS, time-synchronization, and other core networking services, as these services start automatically.
