### List the project

```bash
gcloud projects list
```

### Add IAM policy

```bash
gcloud projects add-iam-policy-binding PROJECT_NAME \
  --member="serviceAccount:${SA}" \
  --role="roles/compute.networkAdmin"
```

