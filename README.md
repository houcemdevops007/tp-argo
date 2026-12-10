# tp-argo — Déploiement nginx avec Argo CD

```
tp-argo/
├── argocd/
│   └── application-dev.yaml   # Application Argo CD qui pointe sur dev/
└── dev/
    ├── deployment.yaml        # Deployment nginx (2 replicas)
    └── service.yaml           # Service NodePort 30080
```

## 1. Créer l'Application Argo CD

En CLI :
```bash
kubectl apply -f argocd/application-dev.yaml
```

Ou avec la CLI argocd :
```bash
argocd app create nginx-dev \
  --repo https://github.com/houcemdevops007/tp-argo.git \
  --path dev \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace dev \
  --sync-policy automated --auto-prune --self-heal \
  --sync-option CreateNamespace=true
```

Ou dans la console : **New App** → Repository URL = ce dépôt, Path = `dev`, Namespace = `dev`, cocher *Auto-Create Namespace*.

## 2. Vérifier

```bash
argocd app get nginx-dev
kubectl get deploy,svc,pods -n dev
curl http://<IP_NOEUD>:30080
```

## 3. Tester le GitOps

1. Modifier `replicas: 2` → `replicas: 4` dans `dev/deployment.yaml`, commit + push.
2. Argo CD synchronise automatiquement (≈3 min, ou bouton **Refresh**).
3. Self-heal : `kubectl scale deploy nginx -n dev --replicas=1` → Argo CD remet 4 replicas.
