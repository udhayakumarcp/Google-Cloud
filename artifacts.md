### List the repos in the project

```bash
gcloud artifacts repositories list --project=PROJECT-ID
```

### Grant Reader access

```bash
gcloud artifacts repositories add-iam-policy-binding REPOSITORY_NAME \
  --project=FROM-PROJECT-ID \
  --location=REGION \
  --member="serviceAccount:GKE_NODE_SA@PROJECT-ID.iam.gserviceaccount.com" \
  --role="roles/artifactregistry.reader"
```

### Grant Right access for user

```bash
gcloud artifacts repositories add-iam-policy-binding REPOSITORY_NAME \
  --location=REGION \
  --member="user:email@example.com" \
  --role="roles/artifactregistry.writer"
```

### List the images inside the repo

```bash
gcloud artifacts docker images list REGION-docker.pkg.dev/PROJECT-ID/REPO-NAME
```

For include Tags

```
--include-tags
```
