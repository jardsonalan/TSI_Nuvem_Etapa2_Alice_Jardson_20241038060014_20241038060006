# TSI_Nuvem_Etapa2_Alice_Jardson_20241038060014_20241038060006

Atividade Avaliativa – Etapa 2: WordPress + MySQL com persistência de dados no Kubernetes (Minikube).
IFRN – Tecnólogo em Sistemas para Internet – Desenvolvimento Web para a Nuvem.

### Convenções

Abaixo estão as convenções utilizadas para configuração.

| Primeiros nomes | 3 últimos dígitos da matrícula |
| --- | --- |
| `alice` | 014 | 
| `jardson` | 006 |

---

### Configurações

| Item | Valor |
|---|---|
| Namespace | `wp-alice-jardson-014-006` |
| PVC do banco | `pvc-bd-wp-alice-jardson` (500Mi) |
| PVC do WordPress | `pvc-app-wp-alice-jardson` (500Mi) |
| Host do Ingress | `wordpress-alice-jardson.local` |
| Título do site | `Portal TSI - Maria Alice de Medeiros Silva e Jardson Alan Vieira da Silva` |

---

## Estrutura do pacote

```
TSI_Nuvem_Etapa2_Alice_Jardson_20241038060014_20241038060006/
├── readme.md
└── manifestos/
    ├── 00-namespace.yaml
    ├── 01-secret.yaml
    ├── 02-pv-wp-bd.yaml
    ├── 03-pv-wp-web.yaml
    ├── 04-pvc-mysql.yaml
    ├── 05-pvc-wordpress.yaml
    ├── 06-mysql-deployment.yaml
    ├── 07-mysql-service.yaml
    ├── 08-wordpress-deployment.yaml
    ├── 09-wordpress-service.yaml
    └── 10-wordpress-ingress.yaml
```

---

## Etapa 1 – Preparação e validação do ambiente

### 1.1 Iniciar o Minikube

```bash
minikube start --driver=docker
```

### 1.2 Habilitar o Ingress e verificar a StorageClass

```bash
minikube addons enable ingress
kubectl get storageclass
kubectl get pods -n ingress-nginx      # aguarde o controller ficar Running
```

### 1.3 Criar os diretórios de persistência dentro do nó

```bash
minikube ssh
sudo mkdir -p /mnt/wp/bd /mnt/wp/front
exit
```

> O `-p` é necessário porque `/mnt/wp` ainda não existe.

### 1.4 Criar a estrutura do projeto

```bash
mkdir -p TSI_Nuvem_Etapa2_Alice_Jardson_20241038060014_20241038060006/manifestos
cd TSI_Nuvem_Etapa2_Alice_Jardson_20241038060014_20241038060006/manifestos
```

---

## Etapa 2 – Namespace, Secret, PVs e PVCs

### 2.1 Criar o Namespace e defini-lo como padrão

```bash
kubectl apply -f 00-namespace.yaml
kubectl config set-context --current --namespace=wp-alice-jardson-014-006
```

### 2.2 Aplicar Secret, PVs e PVCs

```bash
kubectl apply -f 01-secret.yaml \
              -f 02-pv-wp-bd.yaml \
              -f 03-pv-wp-web.yaml \
              -f 04-pvc-mysql.yaml \
              -f 05-pvc-wordpress.yaml
```

### 2.3 Validar (ambos os PVCs devem estar `Bound`)

```bash
kubectl get pv
kubectl get pvc -n wp-alice-jardson-014-006
```

---

## Etapa 3 – Banco de dados (MySQL)

```bash
kubectl apply -f 06-mysql-deployment.yaml \
              -f 07-mysql-service.yaml
```

---

## Etapa 4 – Aplicação (WordPress)

```bash
kubectl apply -f 08-wordpress-deployment.yaml \
              -f 09-wordpress-service.yaml
```

---

## Etapa 5 – Exposição externa via Ingress

### 5.1 Aplicar o Ingress

```bash
kubectl apply -f 10-wordpress-ingress.yaml
```

### 5.2 Acompanhar os recursos

```bash
kubectl get all,ingress -n wp-alice-jardson-014-006
kubectl get pods -n wp-alice-jardson-014-006 -w      # espere 1/1 Running nos dois pods
```

### 5.3 Obter o IP do Minikube e configurar o `hosts`

```bash
minikube ip
```

**Linux / macOS:**

```bash
echo "$(minikube ip) wordpress-alice-jardson.local" | sudo tee -a /etc/hosts
```

**Windows:** edite `C:\Windows\System32\drivers\etc\hosts` como administrador e adicione:

```
<IP_DO_MINIKUBE> wordpress-alice-jardson.local
```

**macOS / Windows com driver docker:** o IP do Minikube não é acessível pelo host. Use o túnel (deixe o terminal aberto) e aponte o host para `127.0.0.1`:

```bash
minikube tunnel
```

```
127.0.0.1 wordpress-alice-jardson.local
```

### 5.4 Acessar e instalar o WordPress

Abra `http://wordpress-alice-jardson.local` no navegador e:

1. Conclua o assistente de instalação.
2. Defina o título do site: `Portal TSI - Maria Alice de Medeiros Silva e Jardson Alan Vieira da Silva`.
3. Publique uma postagem de teste com **nome, matrícula e data da execução**.

---

## Etapa 6 – Teste de resiliência e persistência

### 6.1 Evidências antes da exclusão

Capture prints da tela inicial do blog e da lista de Pods:

```bash
kubectl get pods -n wp-alice-jardson-014-006 -o wide
```

### 6.2 Excluir os Pods

```bash
kubectl delete pod -l tier=frontend -n wp-alice-jardson-014-006
kubectl delete pod -l tier=mysql -n wp-alice-jardson-014-006
```

Ou, pelo nome do pod:

```bash
kubectl delete pod <nome-do-pod> -n wp-alice-jardson-014-006
```

### 6.3 Aguardar a recriação (novos nomes e IPs)

```bash
kubectl get pods -n wp-alice-jardson-014-006 -o wide -w
```

### 6.4 Comprovar a persistência

Atualize `http://wordpress-alice-jardson.local` e confirme que instalação, tema e postagem permanecem intactos. Capture novos prints.

> Se aparecer "Error establishing a database connection" logo após a recriação, aguarde de 30 a 60 s (o MySQL demora a subir).

---

## Comandos úteis de diagnóstico

```bash
kubectl describe pvc -n wp-alice-jardson-014-006
kubectl describe pod <nome-do-pod> -n wp-alice-jardson-014-006
kubectl logs deploy/wordpress-mysql -n wp-alice-jardson-014-006
kubectl logs deploy/wordpress -n wp-alice-jardson-014-006
kubectl get events -n wp-alice-jardson-014-006 --sort-by=.lastTimestamp
kubectl get pods -n ingress-nginx
```

| Sintoma | Causa provável | Solução |
|---|---|---|
| PVC em `Pending` | `storageClassName` ou `volumeName` divergente do PV | Conferir `manual` nos dois lados; `kubectl describe pvc` |
| MySQL em `CrashLoopBackOff` | Permissão ou lixo no diretório | `minikube ssh` → `sudo rm -rf /mnt/wp/bd/*` → `sudo chmod 777 /mnt/wp/bd` |
| Ingress sem ADDRESS | Controller ainda subindo | `kubectl get pods -n ingress-nginx` |
| 404 do nginx | Host incorreto no `hosts` | Conferir `wordpress-alice-jardson.local` |

---

## Empacotamento para entrega

```bash
cd ..
zip -r TSI_Nuvem_Etapa2_Alice_Jardson_20241038060014_20241038060006.zip TSI_Nuvem_Etapa2_Alice_Jardson_20241038060014_20241038060006/
```

Alternativa em `.tar.gz`:

```bash
tar -czf TSI_Nuvem_Etapa2_Alice_Jardson_20241038060014_20241038060006.tar.gz TSI_Nuvem_Etapa2_Alice_Jardson_20241038060014_20241038060006/
```

---

## Limpeza (opcional, após a entrega)

```bash
kubectl delete namespace wp-alice-jardson-014-006
kubectl delete pv pv-bd-wp-alice-jardson pv-web-wp-alice-jardson
minikube ssh -- sudo rm -rf /mnt/wp
minikube stop
```

Caso deseje apagar tudo de uma vez, utilize:

```bash
minikube delete
```