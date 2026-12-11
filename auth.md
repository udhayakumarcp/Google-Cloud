### Login

```bash
gcloud auth login
```

### List accounts

```bash
gcloud auth list
```

### Print Access token

```bash
gcloud auth print-access-token
```

### Configure Docker to use GCP credentials

```bash
gcloud auth configure-docker REGION-docker.pkg.dev
```

### Application login

```bash
gcloud auth application-default login
```

For using service account, add

```bash
 --impersonate-service-account=lens-api@lence-2026.iam.gserviceaccount.co
```
