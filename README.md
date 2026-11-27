# Kubernetes Web

Atividade prática: laboratório local com Kubernetes.

Aplicação Node.js (Express) que roda na porta **3331**, empacotada em imagem Docker e implantada em um cluster Kubernetes local (Docker Desktop).

## Arquivos

| Arquivo | Descrição |
|---|---|
| `server.js` | Aplicação Express (rotas `/` e `/cpu`) |
| `Dockerfile` | Gera a imagem `kubernetes-web:v1` |
| `deployment.yaml` | Deployment com 2 réplicas da aplicação |
| `service.yaml` | Service do tipo NodePort (porta 80 → 3331) |
| `hpa.yaml` | HorizontalPodAutoscaler (2 a 5 réplicas, CPU 50%) |
| `teste-carga.js` | Script para gerar carga na rota `/cpu` |

## Como executar

1. Gerar a imagem:
   ```bash
   docker build -t kubernetes-web:v1 .
   ```

2. Aplicar os arquivos YAML no cluster:
   ```bash
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
   kubectl apply -f hpa.yaml
   ```

3. Verificar os recursos:
   ```bash
   kubectl get pods
   kubectl get services
   ```

4. Acessar a aplicação no navegador:
   ```bash
   kubectl port-forward service/kubernetes-web 8080:80
   ```
   Abrir **http://localhost:8080**. A resposta esperada é: `Minha aplicacao Kubernetes Funcionando`.
