# Onboarding external K8S Cluster

`POST /v1/topology/kubernetes_external`

```json
{
  "name": "BareMK8S",
  "nfvo_onboard": true,
  "credentials": "CONTENT OF /etc/kubernetes/admin.conf or other enabled admin users",
  "vim_name": "OS-3",
  "k8s_version": "1.24",
  "networks": ["radio_0SJDRI"],
  "areas": [
    0
  ]
}
```