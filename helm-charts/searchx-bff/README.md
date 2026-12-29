# searchx-bff Helm chart (NR-233)

Secrets are not in git. Create them from the existing cluster Secrets (no values printed):

```bash
kubectl create secret generic searchx-bff-keys \
  --from-literal=search-api-key="$(kubectl get secret nexarank-credentials -o jsonpath='{.data.search-api-key}' | base64 -d)" \
  --from-literal=nexarank-api-key="$(kubectl get secret nexarank-credentials -o jsonpath='{.data.internal-api-key}' | base64 -d)"
```

`search-api-key` is Kong consumer `searchx-internal` for now; NR-248 gives the BFF its own consumer.

Image (local, no registry yet):

```bash
docker build -t searchx-bff:<tag> ../../../searchx-bff && kind load docker-image searchx-bff:<tag>
helm upgrade --install searchx-bff helm-charts/searchx-bff --set image.tag=<tag>
```
