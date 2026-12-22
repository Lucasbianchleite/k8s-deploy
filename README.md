# Deploy Kubernetes da Hello App

Manifests do fluxo GitOps documentado em [CI/CD com GitHub Actions](https://github.com/Lucasbianchleite/CI-CD-com-o-Github-Actions). O pipeline de [api-fastapi](https://github.com/Lucasbianchleite/api-fastapi) atualiza a imagem em `deployment.yaml` após validar e publicar um commit na branch `main`.

## Aplicar

```bash
kubectl apply -f deployment.yaml -f service.yaml
kubectl rollout status deployment/hello-app
kubectl port-forward service/hello-app 8080:8080
curl --fail http://localhost:8080/health
```

A imagem usa uma tag de commit; os probes consultam `/health`. O contêiner roda sem privilégios e possui limites de CPU e memória. Antes de sincronizar com Argo CD, ajuste a imagem para uma versão da API que já ofereça `/health`.
