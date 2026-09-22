### Create Certificate

```bash
gcloud certificate-manager certificates create CERT_NAME \
     --domains="example.com"
```

### Describe certificate

```bash
gcloud certificate-manager certificates describe CERT_NAME
```

### Create Certificate Map

```bash
gcloud certificate-manager maps create CERT_MAP_NAME
```

### Create Certificate Map Entry

```bash
gcloud certificate-manager maps entries create ENTRY_NAME \
     --map="CERT_MAP_NAME" --hostname="example.com" \
     --certificates="CERT_NAME"
```
