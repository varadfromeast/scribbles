# Check Hugging Face access from a Jupyter GPU pod

Run this in the Jupyter terminal. It assumes the hostname matches the pod name.

```sh
POD=$(hostname)
NS=$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace 2>/dev/null)

if [ -n "$NS" ]; then
  kubectl -n "$NS" get pod "$POD" \
    -o custom-columns='NAMESPACE:.metadata.namespace,POD:.metadata.name,SERVICE_ACCOUNT:.spec.serviceAccountName'
else
  kubectl get pods -A --field-selector "metadata.name=$POD" \
    -o custom-columns='NAMESPACE:.metadata.namespace,POD:.metadata.name,SERVICE_ACCOUNT:.spec.serviceAccountName'
fi
```

If the pod is missing or the cluster-wide lookup is forbidden, check your kubectl context and list pods in the Jupyter namespace with `kubectl -n <namespace> get pods -o wide`. Rerun the lookup with the actual pod name. A service account named `default` belongs to the namespace shown.

Check HTTPS connectivity without installing the Hugging Face CLI.

```sh
curl -sS -I --connect-timeout 5 --max-time 10 https://huggingface.co/
```

If the request times out, share the namespace, pod name, service account, and curl error with the platform team. Ask whether outbound access is granted to the workload, a proxy identity, or an individual corporate user. The Kubernetes service account identifies the pod for Kubernetes API access. Hugging Face account identity depends on the credential used by the download client.
