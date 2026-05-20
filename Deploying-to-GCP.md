# Deploying to GCP

Deploying to GCP requires three steps:
1. upload `build/latest.tar.gz` to Cloud Storage
2. Create a GCP compute image with TDX feature flags
3. Launch a TDX confidential VM from that image

## Prerequisites

- The `gcloud` CLI, authenticated to a project that has access to confidential compute
- A Cloud Storage bucket in the same project for image uploads

## Upload to Cloud Storage

```bash
gsutil cp build/latest.tar.gz gs://<your-bucket>/<your-image>.tar.gz
```

## Create the GCP compute image

```bash
printf '\x30\x82\x01\x0a\x02\x82\x01\x01' > /tmp/empty.der

gcloud beta compute images create <your-image> \
  --source-uri=gs://<your-bucket>/<your-image>.tar.gz \
  --guest-os-features=UEFI_COMPATIBLE,VIRTIO_SCSI_MULTIQUEUE,GVNIC,TDX_CAPABLE \
  --platform-key-file=/tmp/empty.der \
  --key-exchange-key-file=/tmp/empty.der \
  --signature-database-file=/tmp/empty.der \
  --forbidden-database-file=/tmp/empty.der
```

The four `*-file=/tmp/empty.der` arguments override the default secure boot keys supplied by GCP. Easy-TEE doesn't use secure boot since it's redundant with the security guarantees offered by TDX. But, because these default keys are frequently updated, the image's measurement can change if they aren't hardcoded. The 8-byte payload (`0x3082010a02820101`) is the smallest possible valid certificate.

## Open firewall ports

The example image's webserver listens on TCP 8080. To reach it from the internet, create a firewall rule allowing traffic on that port:

```bash
gcloud compute firewall-rules create allow-port-8080 \
  --direction=INGRESS \
  --network=default \
  --action=ALLOW \
  --rules=tcp:8080 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=tdx-example
```

Adjust the port and tag for your own services.

## Launch the VM

```bash
gcloud beta compute instances create <vm-name> \
  --image=<your-image> \
  --machine-type=c3-standard-4 \
  --zone=us-central1-a \
  --confidential-compute-type=TDX \
  --maintenance-policy=TERMINATE \
  --no-shielded-secure-boot \
  --no-shielded-vtpm \
  --tags=tdx-example
```

Change `machine-type` and `zone` to match your desired machine configuration and region. TDX is available on the `c3-standard-*` machine types in zones that support it.

## Verify it's running

```bash
gcloud compute instances list
curl http://<external-ip>:8080/
```

Visit `http://<external-ip>:8080/` in your web browser for further instructions on how to verify that TDX is working.

## Persistent storage

Easy-TEE images use an ephemeral filesystem, so nothing on the image persists across reboots. To add external storage, create a persistent disk and attach it at when running instance create:

```bash
gcloud compute disks create <disk-name> \
  --zone=us-central1-a \
  --size=200GB \
  --type=pd-balanced

gcloud beta compute instances create <vm-name> \
  ... \
  --disk=device-name=data,name=<disk-name>
```

This disk will appear inside the VM at `/dev/disk/by-id/google-data`.

__Information stored to persistant disks is not encrypted by default and can be tampered with. For information about how to protect against this, see [Best Practices](./Best-Practices).__

