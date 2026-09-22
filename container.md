### List the container cluster

```bash
gcloud container clusters list
```

To filter the project

```
--project=PROJECT_ID
```

### Connect ot Cluster

```bash
gcloud container clusters get-credentials CLUSTER_NAME \
  --project=PROJECT_ID \
  --region=REGION
```

Describe

```bash
gcloud container clusters describe CLUSTER_NAME --region REGION \
  --format="get(addonsConfig.httpLoadBalancing)"
```
