## Addresses

### List the External IPs

```bash
gcloud compute addresses list
```

### Create an External IP

```bash
gcloud compute addresses create NAME
```

### Delete an External IP

```bash
gcloud compute addresses delete NAME
```

> use `--global` for creating in Global region

## SSH

```bash
gcloud compute ssh <vm-name> \
  --project=<PROJECT_ID> \
  --zone=<vm-zone>
```
For Route the connection through Identity-Aware Proxy (IAP) instead of connecting directly to the VM's IP.

```bash
--tunnel-through-iap
```

## Instances

### List

```bash
gcloud compute instances list --project=<PROJECT_ID>
```

## SSL Certificate

### List the SSL certificates

```bash
gcloud compute ssl-certificates list
```
