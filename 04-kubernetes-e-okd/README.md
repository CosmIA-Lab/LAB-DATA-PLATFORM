# Ponto 4 — Kubernetes e OKD

**Em uma frase:** o Kubernetes recebe uma descrição do estado desejado (quais containers, com qual imagem, em qual horário) e mantém controladores trabalhando sem parar para que o cluster chegue a esse estado; o OKD é uma distribuição comunitária do Kubernetes que já vem com rotas HTTP, projetos, builds de imagem, Operators, console web e segurança restrita por padrão.

> Todas as afirmações deste guia vêm da documentação oficial do Kubernetes, do minikube, do OKD e do CRC (OpenShift Local), lida em 2026-12-11. O link vai junto de cada afirmação importante. O que a documentação não confirma está marcado como **não confirmado na doc oficial**.

---

## Que problema o Kubernetes resolve e por que o OKD existe

### O problema que o Kubernetes resolve

A documentação define o Kubernetes como *"a portable, extensible, open source platform for managing containerized workloads and services that facilitate both declarative configuration and automation"* ([Overview](https://kubernetes.io/docs/concepts/overview/)). O ponto de partida: containers empacotam bem uma aplicação, mas em produção alguém precisa administrá-los e garantir que não haja parada. Se um container cai, outro precisa subir. O Kubernetes é *"a framework to run distributed systems resiliently"* (mesma página).

Das capacidades listadas na visão geral, quatro importam diretamente para uma plataforma de dados ([Overview](https://kubernetes.io/docs/concepts/overview/)):

1. **Execução em lote:** além de serviços, o Kubernetes administra cargas de lote e de CI, substituindo containers que falham. Um pipeline de ingestão é uma carga de lote.
2. **Autocorreção:** reinicia containers que falham, substitui containers e mata os que não respondem à verificação de saúde.
3. **Segredos e configuração:** senhas, tokens e chaves ficam fora da imagem e podem ser atualizados sem reconstruí-la.
4. **Encaixe automático:** você diz quanta CPU e memória cada container precisa, e o Kubernetes distribui os containers pelos nodes.

A mesma página diz o que o Kubernetes **não é**: não é um PaaS completo, não faz deploy de código-fonte, não compila a aplicação, não traz banco de dados nem Spark embutidos e não impõe solução de log ou monitoramento. Ele entrega *"the building blocks for building developer platforms"*.

A frase mais importante aqui: o Kubernetes *"eliminates the need for orchestration"* no sentido clássico (faça A, depois B, depois C). Ele é formado por *"a set of independent, composable control processes that continuously drive the current state towards the provided desired state"*, e não importa o caminho de A até C ([Overview](https://kubernetes.io/docs/concepts/overview/)). Essa ideia é a base do GitOps (ponto 05).

### Por que o OKD existe

O site do projeto diz que o OKD é *"the community distribution of Kubernetes"* e que ele *"adds developer and operations-centric tools on top of Kubernetes"* ([About OKD](https://okd.io/docs/project/about)). A documentação do OKD reconhece a lacuna: o Kubernetes *"does not specify or manage platform-level requirements or deployment processes"*, e ferramentas de gestão de plataforma são o benefício que o OKD oferece ([OKD architecture](https://docs.okd.io/latest/architecture/architecture.html)).

Relação com o OpenShift: o OKD também é chamado de **Origin** no GitHub e na documentação ([About OKD](https://okd.io/docs/project/about)); o site aponta o OpenShift da Red Hat como a versão "Enterprise" e diz que a semelhança técnica faz do OKD um laboratório para quem contribui com o OpenShift ([okd.io](https://okd.io/)); a documentação do CRC chama o OKD de *"an upstream, community-driven distribution"* ([Using CRC](https://crc.dev/docs/using/)). O release atual é o 5.0 ([okd.io](https://okd.io/)).

O OKD não é um Kubernetes diferente: é uma distribuição Kubernetes certificada, e por isso o `kubectl` funciona contra um cluster OKD ([Usage of oc and kubectl commands](https://docs.okd.io/latest/cli_reference/openshift_cli/usage-oc-kubectl.html)).

---

## Conceitos centrais do Kubernetes e do OKD, com a definição da documentação oficial

### Termos do Kubernetes

| Termo | Definição da documentação oficial (tradução fiel) | Fonte |
|---|---|---|
| Cluster | Um control plane e um ou mais nodes de trabalho. | [Components](https://kubernetes.io/docs/concepts/overview/components/) |
| Control plane | Coordena o cluster: agenda aplicações, mantém o estado desejado, escala e aplica atualizações. | [Cluster intro](https://kubernetes.io/docs/tutorials/kubernetes-basics/create-cluster/cluster-intro/) |
| Node | Máquina de trabalho, virtual ou física, gerenciada pelo control plane. | [Explore your app](https://kubernetes.io/docs/tutorials/kubernetes-basics/explore/explore-intro/) |
| Objeto | Um "registro de intenção": depois de criado, o sistema trabalha constantemente para garantir que ele exista. | [Objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/) |
| `spec` e `status` | `spec` é o estado desejado, definido por você. `status` é o estado atual, atualizado pelo Kubernetes. | [Objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/) |
| Controller | Laço de controle que observa o estado do cluster e faz ou pede mudanças para aproximar o atual do desejado. | [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/) |
| Pod | A menor unidade implantável: um ou mais containers com armazenamento e rede compartilhados. Efêmero; quase nunca é criado diretamente. | [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) |
| Deployment | Gerencia Pods de uma aplicação, geralmente sem estado, levando o estado real ao desejado num ritmo controlado. | [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) |
| Job | Tarefa única que roda até terminar; cria Pods e tenta de novo até que o número definido termine com sucesso. | [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) |
| CronJob | Cria Jobs numa agenda repetida no formato do cron; equivale a uma linha de um crontab. | [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) |
| Service | Forma de expor uma aplicação de rede que roda em um ou mais Pods, escolhidos por um selector de labels. | [Service](https://kubernetes.io/docs/concepts/services-networking/service/) |
| ConfigMap | Guarda dados **não confidenciais** em chave-valor, consumidos como variável de ambiente, argumento ou arquivo. Limite de 1 MiB. | [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) |
| Secret | Pequena quantidade de dado sensível (senha, token, chave), para que ele não fique no código nem na imagem. | [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) |
| Namespace | Isola grupos de recursos dentro de um cluster; nomes são únicos dentro do namespace. | [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) |

Três detalhes que a tabela não cobre:

- Todo manifesto tem `apiVersion`, `kind`, `metadata` (com `name` e, opcionalmente, `namespace`) e `spec` ([Objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/)).
- Os tipos de Service são `ClusterIP` (padrão), `NodePort`, `LoadBalancer` e `ExternalName` ([Service](https://kubernetes.io/docs/concepts/services-networking/service/)).
- Os namespaces iniciais são `default`, `kube-node-lease`, `kube-public` e `kube-system` ([Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)).

### Termos que o OKD acrescenta

| Termo | Definição da documentação oficial (tradução fiel) | Fonte |
|---|---|---|
| Project | Permite que uma comunidade de usuários organize seu conteúdo isolada das outras; mapeia namespaces para usuários autenticados. | [Projects](https://docs.okd.io/latest/applications/projects/working-with-projects.html), [oc e kubectl](https://docs.okd.io/latest/cli_reference/openshift_cli/usage-oc-kubectl.html) |
| Route | Publica um Service numa URL pública, com ou sem TLS. | [Basic routes](https://docs.okd.io/latest/networking/ingress_load_balancing/routes/creating-basic-routes.html) |
| ImageStream | Abstração para referenciar imagens; não guarda a imagem, apresenta uma visão virtual de imagens relacionadas e pode disparar build ou deploy. | [Images](https://docs.okd.io/latest/openshift_images/index.html) |
| Build e BuildConfig | Build transforma código-fonte numa imagem executável; o BuildConfig define o processo. Estratégias: Docker, Source-to-image (S2I) e Custom. | [Image builds](https://docs.okd.io/latest/cicd/builds/understanding-image-builds.html) |
| Operator | Extensões do control plane, o método preferido para empacotar e administrar serviços. Cluster Operators são geridos pelo Cluster Version Operator; os opcionais, pelo Operator Lifecycle Manager (OLM). | [Operators](https://docs.okd.io/latest/operators/index.html) |
| Security Context Constraints (SCC) | Controlam o que um Pod pode fazer: container privilegiado, escalada de privilégio, UID, volumes do host, SELinux. | [SCCs](https://docs.okd.io/latest/authentication/managing-security-context-constraints.html) |
| Console web | Interface gráfica para tarefas de administração e diagnóstico; roda como Pods no project `openshift-console`. | [Web console](https://docs.okd.io/latest/web_console/web-console-overview.html) |
| `oc` | CLI com as capacidades do `kubectl` mais recursos do OKD, login embutido e comandos como `oc new-project`. | [oc e kubectl](https://docs.okd.io/latest/cli_reference/openshift_cli/usage-oc-kubectl.html) |

---

## Como o Kubernetes funciona por dentro: arquitetura e loop de reconciliação

### Os componentes do cluster

Componentes do control plane, que administram o estado do cluster ([Components](https://kubernetes.io/docs/concepts/overview/components/)):

- **kube-apiserver:** expõe a API HTTP do Kubernetes. Você, o scheduler, os controllers e o kubelet falam com o cluster por ele.
- **etcd:** armazenamento chave-valor consistente e altamente disponível para todos os dados do API server.
- **kube-scheduler:** procura Pods ainda sem node e escolhe um node adequado para cada um.
- **kube-controller-manager:** roda os controllers que implementam o comportamento da API (Job, CronJob, Deployment e outros).
- **cloud-controller-manager (opcional):** integra o cluster ao provedor de nuvem.

Componentes que rodam em todo node (mesma página):

- **kubelet:** garante que os Pods, com seus containers, estejam rodando.
- **kube-proxy (opcional):** mantém regras de rede nos nodes para implementar Services.
- **Container runtime:** o software que de fato roda os containers.

```mermaid
flowchart LR
    USUARIO["Você com kubectl ou oc"] -->|"envia o manifesto pela API HTTP"| API

    subgraph CP["Control plane: administra o estado do cluster"]
        API["kube-apiserver<br/>porta única de entrada"]
        ETCD[("etcd<br/>guarda spec e status dos objetos")]
        SCHED["kube-scheduler<br/>escolhe o node de cada Pod"]
        CM["kube-controller-manager<br/>controllers de Job, CronJob, Deployment"]
        API <-->|"lê e grava"| ETCD
        SCHED <-->|"observa Pods sem node e grava a escolha"| API
        CM <-->|"compara desejado e atual, pede mudanças"| API
    end

    subgraph NODE["Node de trabalho"]
        KUBELET["kubelet<br/>agente do node"]
        RUNTIME["Container runtime"]
        PODS["Pods com os containers"]
        PROXY["kube-proxy<br/>regras de rede dos Services"]
        KUBELET -->|"pede para rodar"| RUNTIME
        RUNTIME --> PODS
    end

    KUBELET <-->|"busca os Pods do seu node e reporta o status"| API
    PROXY <-->|"observa Services"| API
```

Tudo passa pelo API server: um controller normalmente não executa a ação sozinho, ele envia mensagens ao API server que têm efeitos colaterais úteis ([Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)).

### O caminho de um CronJob, do `kubectl apply` até o log

1. `kubectl apply -f` envia o manifesto; o API server grava o objeto, que fica guardado no etcd ([Objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/), [Components](https://kubernetes.io/docs/concepts/overview/components/)).
2. Na hora da agenda, o controller de CronJob cria um Job a partir do `jobTemplate` ([CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)).
3. O controller de Job não roda containers: ele pede ao API server que crie Pods e garante que os kubelets rodem o número certo deles ([Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)).
4. O kube-scheduler escolhe o node do Pod, e o kubelet daquele node faz o container runtime rodá-lo ([Components](https://kubernetes.io/docs/concepts/overview/components/)).
5. Quando o trabalho termina, o controller de Job marca o Job como concluído ([Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)), e `kubectl logs` imprime a saída do container ([Explore your app](https://kubernetes.io/docs/tutorials/kubernetes-basics/explore/explore-intro/)).

### O loop de reconciliação, que é a base do GitOps

A documentação usa a analogia do termostato: a temperatura que você ajusta é o **estado desejado**; a temperatura real da sala é o **estado atual**; o termostato liga ou desliga o equipamento para aproximar um do outro. Em automação isso se chama *control loop*, um laço sem fim que regula o estado de um sistema ([Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)).

Cada controller acompanha pelo menos um tipo de recurso. O `spec` é o estado desejado; o controller trabalha para aproximar o estado atual dele e reporta o resultado, que aparece no `status` ([Controllers](https://kubernetes.io/docs/concepts/architecture/controller/), [Objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/)). Três consequências, todas da página de controllers:

1. **Não existe "rodar uma vez e pronto".** O laço continua comparando desejado e atual enquanto o controller estiver rodando.
2. **O cluster pode nunca ficar parado.** Enquanto os controllers conseguirem fazer mudanças úteis, não importa se o estado geral está estável.
3. **Muitos controllers pequenos, não um grande.** Controllers podem falhar, e o sistema é projetado para tolerar isso.

**Por que isso é a base do GitOps:** se o cluster já converge sozinho para o que está no `spec`, sobra uma pergunta: de onde vem o `spec`. O GitOps responde: de um repositório Git. Um agente faz o papel de um controller um nível acima, comparando o Git (desejado) com o cluster (atual) e aplicando a diferença. O mapa deste laboratório chama isso de "estado declarado e reconciliado" ([00-mapa-de-estudo.md](../00-mapa-de-estudo.md)); o agente é assunto do ponto 05.

---

## O que o OKD acrescenta ao Kubernetes puro

A documentação do OKD lista como diferenças um sistema operacional próprio nos nodes, instalação e atualização simplificadas, Operators como base da plataforma, melhorias em rede, autenticação, logs, monitoramento e roteamento, o console web e a CLI `oc` ([OKD architecture](https://docs.okd.io/latest/architecture/architecture.html)).

| Necessidade | Kubernetes puro | OKD |
|---|---|---|
| Expor aplicação HTTP para fora do cluster | Service do tipo `NodePort` ou `LoadBalancer` ([Service](https://kubernetes.io/docs/concepts/services-networking/service/)) | `Route` (`route.openshift.io/v1`), criada com `oc expose svc <nome>` ([Basic routes](https://docs.okd.io/latest/networking/ingress_load_balancing/routes/creating-basic-routes.html)) |
| Isolar equipes | Namespace | Project ligado a usuários autenticados; `oc new-project` cria e já troca para ele ([oc e kubectl](https://docs.okd.io/latest/cli_reference/openshift_cli/usage-oc-kubectl.html)) |
| Construir a imagem a partir do código | Fora do escopo: *"does not deploy source code and does not build your application"* ([Overview](https://kubernetes.io/docs/concepts/overview/)) | BuildConfig com Docker build (via Buildah), S2I ou Custom ([Image builds](https://docs.okd.io/latest/cicd/builds/understanding-image-builds.html)) |
| Versionar e promover imagens | Nome e tag da imagem direto no campo `image`, como `nginx:1.14.2` ([Pods](https://kubernetes.io/docs/concepts/workloads/pods/)) | ImageStream com tags que apontam para digests e disparam build ou deploy ([Images](https://docs.okd.io/latest/openshift_images/index.html)) |
| Instalar e atualizar serviços do cluster | Extensível sem mudar o código upstream ([Overview](https://kubernetes.io/docs/concepts/overview/)); as páginas lidas não trazem gerenciador de Operators | Cluster Version Operator e OLM com catálogo de software ([Operators](https://docs.okd.io/latest/operators/index.html)) |
| Segurança do Pod por padrão | As páginas lidas não definem padrão restritivo equivalente | SCC restrita para usuários autenticados ([SCCs](https://docs.okd.io/latest/authentication/managing-security-context-constraints.html)) |
| Interface gráfica | Dashboard é addon opcional ([Components](https://kubernetes.io/docs/concepts/overview/components/)) | Console web embutido, gerido por um Operator ([Web console](https://docs.okd.io/latest/web_console/web-console-overview.html)) |
| Sistema operacional dos nodes | Fora do escopo ([Overview](https://kubernetes.io/docs/concepts/overview/)) | *"Nodes run an immutable operating system that is updated and managed through cluster APIs"* ([okd.io](https://okd.io/)) |

### Segurança restrita por padrão, na prática

Todos os usuários autenticados têm acesso à SCC `restricted-v2`, que exige UID de uma faixa pré-alocada ao project, descarta todas as capabilities e usa `seccompProfile` `runtime/default`. Se o Pod não pede UID, o OKD usa o primeiro valor da faixa do project, que muda de project para project ([SCCs](https://docs.okd.io/latest/authentication/managing-security-context-constraints.html)). Consequência: imagem que depende de rodar como root, ou de UID fixo para escrever num diretório, pode funcionar no minikube e falhar no OKD.

**Não confirmado na doc oficial:** a mesma página também diz que a SCC `restricted-v3` (que força user namespace do Linux) "será usada por padrão para usuários autenticados" numa instalação nova. A doc afirma as duas coisas e não deixa claro qual vale num OKD 5 novo. Da mesma forma, o sistema operacional dos nodes aparece como Fedora CoreOS na [introdução](https://docs.okd.io/latest/welcome/ocp-overview.html) e como RHCOS na [página de arquitetura](https://docs.okd.io/latest/architecture/architecture.html); por isso a tabela usa só a frase neutra do site.

---

## Mão na massa: rodar um CronJob que simula um pipeline de dados

Um script Python roda a cada dois minutos como um pipeline de ingestão: lê um parâmetro de um ConfigMap e um token de um Secret, gera registros falsos e imprime no log. O código mora no ConfigMap, montado como arquivo, então não é preciso construir imagem: o container usa a imagem oficial `python:3.12-slim` do Docker Hub.

**Por que minikube:** a doc trata kind e minikube como opções equivalentes ([Install Tools](https://kubernetes.io/docs/tasks/tools/), [Learning environment](https://kubernetes.io/docs/setup/learning-environment/)); o minikube é o usado no tutorial básico oficial ([Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)).

### Passo 1: instalar e subir o cluster local com minikube

Requisitos: 2 CPUs, 2 GB de memória livre, 20 GB de disco e um gerenciador de containers ou de VM, como Docker, Podman ou KVM ([minikube start](https://minikube.sigs.k8s.io/docs/start/)). Instalação no Linux x86-64, como na doc:

```bash
curl -LO https://github.com/kubernetes/minikube/releases/latest/download/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube && rm minikube-linux-amd64

minikube start
minikube status
kubectl get po -A
```

Sem `kubectl` instalado, use `minikube kubectl -- get po -A` ([minikube start](https://minikube.sigs.k8s.io/docs/start/)).

### Passo 2: criar o namespace do laboratório e torná-lo o padrão

```bash
kubectl create namespace lab-dados
kubectl config set-context --current --namespace=lab-dados
kubectl config view --minify | grep namespace:
```

Comandos de [kubectl create namespace](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_namespace/) e [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/). Os manifestos **não** fixam `metadata.namespace`, para que o mesmo arquivo funcione no OKD.

### Passo 3: escrever os manifestos YAML

Salve tudo em `pipeline-vendas.yaml`. Os documentos são separados por `---`, como no exemplo da [doc de Secrets](https://kubernetes.io/docs/concepts/configuration/secret/).

```yaml
# 1) Configuração não confidencial e o código do pipeline
#    (mesmo formato do exemplo game-demo da doc de ConfigMap).
apiVersion: v1
kind: ConfigMap
metadata:
  name: pipeline-vendas-config
data:
  lote_tamanho: "5"
  pipeline.py: |
    import datetime
    import json
    import os
    import random

    def extrair(tamanho):
        agora = datetime.datetime.now(datetime.timezone.utc)
        return [
            {"pedido_id": f"{agora:%Y%m%d%H%M}-{i}", "valor": round(random.uniform(10, 500), 2)}
            for i in range(tamanho)
        ]

    def transformar(registros):
        return [dict(r, valor_com_imposto=round(r["valor"] * 1.1, 2)) for r in registros]

    def carregar(registros, token):
        # Simula a carga: imprime no stdout em vez de gravar num banco.
        print(json.dumps({"etapa": "carga", "destino_token": token[:3] + "***", "linhas": len(registros)}))
        for r in registros:
            print(json.dumps(r))

    if __name__ == "__main__":
        registros = transformar(extrair(int(os.environ["LOTE_TAMANHO"])))
        carregar(registros, os.environ["DESTINO_TOKEN"])
        print(json.dumps({"etapa": "fim", "status": "ok"}))
---
# 2) Dado sensível. stringData aceita texto puro e é juntado ao campo data.
apiVersion: v1
kind: Secret
metadata:
  name: pipeline-vendas-credenciais
stringData:
  token: "abc123-token-de-laboratorio"
---
# 3) O CronJob que agenda o pipeline.
apiVersion: batch/v1
kind: CronJob
metadata:
  name: pipeline-vendas
spec:
  schedule: "*/2 * * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 120
      template:
        metadata:
          labels:
            app: pipeline-vendas
        spec:
          restartPolicy: Never
          containers:
          - name: pipeline
            image: python:3.12-slim
            command: ["python", "/app/pipeline.py"]
            env:
            - name: LOTE_TAMANHO
              valueFrom:
                configMapKeyRef:
                  name: pipeline-vendas-config
                  key: lote_tamanho
            - name: DESTINO_TOKEN
              valueFrom:
                secretKeyRef:
                  name: pipeline-vendas-credenciais
                  key: token
            volumeMounts:
            - name: codigo
              mountPath: "/app"
              readOnly: true
          volumes:
          - name: codigo
            configMap:
              name: pipeline-vendas-config
              items:
              - key: "pipeline.py"
                path: "pipeline.py"
```

Campos do CronJob, segundo a [doc de CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/):

- `schedule` é obrigatório e segue o cron (minuto, hora, dia do mês, mês, dia da semana); `timeZone` define o fuso da agenda, senão vale o fuso do kube-controller-manager.
- `concurrencyPolicy: Forbid` pula a execução nova se a anterior não terminou; o padrão é `Allow`, e existe `Replace`.
- `successfulJobsHistoryLimit` e `failedJobsHistoryLimit` guardam Jobs terminados; os padrões são 3 e 1.
- `jobTemplate` é obrigatório e tem o schema de um Job, sem `apiVersion` nem `kind`.
- O nome do CronJob tem no máximo 52 caracteres, porque o controller acrescenta 11 ao criar cada Job.

Campos do Job dentro do `jobTemplate`, segundo a [doc de Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/):

- `backoffLimit` é o número de novas tentativas antes de o Job falhar; o padrão é 6.
- `activeDeadlineSeconds` limita a duração total; ao atingi-lo, os Pods são encerrados e o Job falha com `DeadlineExceeded`.
- `restartPolicy` num Job só aceita `Never` ou `OnFailure`.

O consumo de ConfigMap como variável (`configMapKeyRef`) e como arquivo (`volumes` com `configMap` e `items`) segue o exemplo `configure-pod.yaml` da [doc de ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/); o `secretKeyRef` segue [Distribute Credentials Securely Using Secrets](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/).

### Passo 4: aplicar e observar o agendamento

```bash
kubectl apply -f pipeline-vendas.yaml
kubectl get cronjob pipeline-vendas
kubectl get jobs --watch
```

`kubectl get cronjob` mostra as colunas `SCHEDULE`, `SUSPEND`, `ACTIVE` e `LAST SCHEDULE`, e `kubectl get jobs --watch` acompanha a criação do Job ([Running Automated Tasks with a CronJob](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/)). Saia do `--watch` com Ctrl+C.

### Passo 5: disparar uma execução sem esperar a agenda e ler o log

```bash
kubectl create job pipeline-vendas-manual --from=cronjob/pipeline-vendas
kubectl describe job pipeline-vendas-manual
kubectl get pods --selector=batch.kubernetes.io/job-name=pipeline-vendas-manual
kubectl logs jobs/pipeline-vendas-manual
kubectl get job pipeline-vendas-manual -o yaml
```

O `--from=cronjob/...` cria um Job a partir do template de um CronJob, e só CronJob é aceito como origem ([kubectl create job](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_job/)). Os outros comandos são os do exemplo da [doc de Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/). O log deve trazer uma linha da etapa de carga com o token mascarado, cinco pedidos e uma linha final com `"status": "ok"`. No último comando, compare as seções `spec` (o que você pediu) e `status` (o que aconteceu).

### Passo 6: ver a reconciliação acontecer

Acrescente `suspend: true` no `spec` do CronJob (mesmo nível de `schedule`) e aplique de novo:

```bash
kubectl apply -f pipeline-vendas.yaml
kubectl get cronjob pipeline-vendas
```

A coluna `SUSPEND` vira `True` e nenhum Job novo é criado. Você não deu a ordem "pare": mudou o estado desejado, e o controller de CronJob ajustou o comportamento. A doc confirma que `suspend` vale `false` por padrão, não afeta Jobs já iniciados, e que mudar um CronJob só afeta Jobs criados depois ([CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)). Volte para `false`, aplique, e a agenda retoma.

### Passo 7: limpar o laboratório do minikube

```bash
kubectl delete cronjob pipeline-vendas
minikube stop
minikube delete --all
```

Apagar o CronJob remove os Jobs e Pods que ele criou ([Running Automated Tasks with a CronJob](https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/)); `minikube delete --all` apaga todos os clusters do minikube ([minikube start](https://minikube.sigs.k8s.io/docs/start/)).

### Passo 8: rodar o mesmo manifesto no OKD local com `oc`

**Forma oficial de rodar OKD na máquina local:** o **CRC**, também chamado OpenShift Local, com o preset `okd`. O CRC aceita os presets `openshift`, `okd` e `microshift` ([Configuring CRC](https://crc.dev/docs/configuring/)). O preset `okd` cria um cluster OKD mínimo de um node, pede pelo menos 4 CPUs, 10,5 GB de RAM e 35 GB de disco, e não exige pull secret, que só o preset `openshift` pede ([Using CRC](https://crc.dev/docs/using/), [CRC for OKD](https://okd.io/docs/project/crc)). O cluster é efêmero, não serve para produção, não tem caminho de atualização e usa um único node como control plane e worker ([Introducing CRC](https://crc.dev/docs/introducing/)).

**Não confirmado na doc oficial:** qual versão do OKD o preset `okd` entrega hoje. A página do okd.io sobre CRC fala em "single node OKD 4 cluster", e o release atual do OKD é o 5.0. A mesma página avisa que ainda não há payload OKD para arm64.

```bash
crc config set preset okd
crc setup
crc start
crc oc-env                    # imprime o comando que põe o oc no PATH; rode o comando impresso
oc login -u developer https://api.crc.testing:6443
crc console --credentials     # mostra as senhas de developer e kubeadmin
```

Comandos de [Configuring CRC](https://crc.dev/docs/configuring/) e [Using CRC](https://crc.dev/docs/using/). O preset só vale para instância nova; se já existir outra, rode `crc delete` antes.

Aplicar o mesmo arquivo, sem mudar uma linha:

```bash
oc new-project lab-dados
oc apply -f pipeline-vendas.yaml
oc create job pipeline-vendas-manual --from=cronjob/pipeline-vendas
oc get pods
oc logs <nome-do-pod-listado-acima>
crc console
```

`oc new-project` cria o project e o torna o padrão ([Getting started with the OpenShift CLI](https://docs.okd.io/latest/cli_reference/openshift_cli/getting-started-cli.html), [oc e kubectl](https://docs.okd.io/latest/cli_reference/openshift_cli/usage-oc-kubectl.html)). `oc apply -f`, `oc create job --from=cronjob/...`, `oc get pods` e `oc logs <pod>` estão na [referência de comandos de desenvolvedor](https://docs.okd.io/latest/cli_reference/openshift_cli/developer-cli-commands.html). A doc de Jobs do OKD usa o mesmo `batch/v1`, os mesmos campos e os mesmos padrões de histórico ([Running tasks in pods using jobs](https://docs.okd.io/latest/nodes/jobs/nodes-nodes-jobs.html)). `crc console` abre o console web, onde o CronJob aparece no project `lab-dados`.

**O que muda no OKD sem você pedir:** o Pod roda sob a SCC restrita, com UID da faixa do project ([SCCs](https://docs.okd.io/latest/authentication/managing-security-context-constraints.html)). Este script só lê `/app` e escreve no stdout, então não depende de root.

Limpar:

```bash
oc delete cronjob/pipeline-vendas
crc stop
crc delete
```

O formato `oc delete cronjob/<nome>` vem da [doc de Jobs do OKD](https://docs.okd.io/latest/nodes/jobs/nodes-nodes-jobs.html); `crc stop` e `crc delete`, de [Using CRC](https://crc.dev/docs/using/).

---

## Erros comuns e confusões sobre Kubernetes e OKD

1. **Achar que o CronJob roda exatamente uma vez por horário.** Ele cria um Job "aproximadamente uma vez"; às vezes cria dois, ou nenhum, e por isso os Jobs precisam ser **idempotentes** ([CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)). O próprio Job pode iniciar o programa duas vezes, e a aplicação precisa lidar com arquivos temporários, travas e saída incompleta ([Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)). Num pipeline de dados: carga com merge pela chave, nunca append cego (veja o ponto 03).
2. **Tratar Secret como cofre.** Por padrão, Secrets ficam **sem criptografia** no etcd; quem acessa a API ou o etcd lê e altera, e quem cria Pods num namespace lê os Secrets dele. A doc recomenda criptografia em repouso, RBAC com menor privilégio e provedor externo de segredos ([Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)). ConfigMap não oferece sigilo nenhum ([ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)).
3. **Criar Pods soltos.** A doc manda criar Pods por um recurso de carga de trabalho, como Deployment ou Job, e não diretamente ([Pods](https://kubernetes.io/docs/concepts/workloads/pods/)).
4. **Pôr fuso horário dentro do `schedule`.** `CRON_TZ` ou `TZ` em `.spec.schedule` dá erro de validação; use `.spec.timeZone` ([CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)).
5. **Confundir OKD com "outro Kubernetes".** Os objetos `batch/v1` são os mesmos; mudam os acréscimos e o padrão de segurança ([oc e kubectl](https://docs.okd.io/latest/cli_reference/openshift_cli/usage-oc-kubectl.html)). Duas armadilhas do OKD, segundo a doc:
   - Editar as SCCs padrão: elas voltam ao padrão em algumas atualizações; crie SCCs próprias ([SCCs](https://docs.okd.io/latest/authentication/managing-security-context-constraints.html)).
   - Rodar carga nos projects `default`, `kube-system` ou `openshift-*`: são privilegiados e reservados ao cluster ([Projects](https://docs.okd.io/latest/applications/projects/working-with-projects.html)).

---

## Como este ponto se conecta com os outros pontos do laboratório

- **01 Singer:** tap e target empacotados numa imagem viram o `command` de um CronJob; o `state.json` precisa sair do Pod (volume ou banco), porque o Pod é efêmero ([Pods](https://kubernetes.io/docs/concepts/workloads/pods/)).
- **02 Meltano:** o CronJob roda a imagem com o projeto Meltano, e as credenciais dos plugins entram por Secret, não pelo arquivo do projeto.
- **03 dlt:** trocar o `pipeline.py` por um pipeline dlt real é a evolução natural deste exercício; a carga com merge do dlt responde ao aviso de idempotência do CronJob.
- **04 Kubernetes e OKD (este ponto):** a camada de execução, que agenda, reexecuta em falha e mantém o estado desejado.
- **05 GitOps:** o `pipeline-vendas.yaml` vai para um repositório Git e um agente aplica e corrige desvios; mudar a agenda vira pull request, não `kubectl apply` manual.
- **06 CQRS:** o CronJob copia dados do lado de escrita para o modelo de leitura; o intervalo do `schedule` é o atraso máximo da leitura, ou seja, a consistência eventual aceita.

---

## Cinco perguntas de revisão sobre Kubernetes e OKD

**1. Qual a diferença entre `spec` e `status` num objeto Kubernetes, e quem escreve cada um?**

<details>
<summary>Resposta</summary>

`spec` é o estado desejado, escrito por você. `status` é o estado atual, atualizado pelo Kubernetes e seus componentes ([Objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/)).

</details>

**2. O que é o loop de reconciliação e por que ele torna o GitOps possível?**

<details>
<summary>Resposta</summary>

É o laço sem fim de cada controller: observar o cluster pelo API server, comparar com o `spec` e pedir mudanças para aproximar os dois, como um termostato ([Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)). Como o cluster já converge para o que está declarado, basta guardar a declaração no Git e ter um agente que aplique a diferença.

</details>

**3. Por que um Job disparado por CronJob precisa ser idempotente?**

<details>
<summary>Resposta</summary>

Porque o CronJob às vezes cria dois Jobs ou nenhum ([CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)), e o Job pode iniciar o mesmo programa duas vezes ([Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)). Rodar duas vezes não pode duplicar dados.

</details>

**4. Cite três recursos que o OKD acrescenta ao Kubernetes e o que cada um resolve.**

<details>
<summary>Resposta</summary>

Route publica um Service numa URL ([Basic routes](https://docs.okd.io/latest/networking/ingress_load_balancing/routes/creating-basic-routes.html)); BuildConfig transforma código-fonte em imagem ([Image builds](https://docs.okd.io/latest/cicd/builds/understanding-image-builds.html)); SCC limita o que um Pod pode fazer, com UID da faixa do project por padrão ([SCCs](https://docs.okd.io/latest/authentication/managing-security-context-constraints.html)). Também valem Project, ImageStream, Operators com OLM e o console web.

</details>

**5. Qual é a forma oficial de rodar OKD numa máquina local e o que ela exige?**

<details>
<summary>Resposta</summary>

O CRC (OpenShift Local) com `crc config set preset okd`, depois `crc setup` e `crc start`. Pede no mínimo 4 CPUs, 10,5 GB de RAM e 35 GB de disco, dispensa pull secret e cria um cluster de um node, efêmero e sem caminho de atualização ([Using CRC](https://crc.dev/docs/using/), [Introducing CRC](https://crc.dev/docs/introducing/)).

</details>

---

## Fontes oficiais consultadas (acesso em 2026-12-11)

Kubernetes e minikube:

- https://kubernetes.io/docs/concepts/overview/
- https://kubernetes.io/docs/concepts/overview/components/
- https://kubernetes.io/docs/concepts/overview/working-with-objects/
- https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/
- https://kubernetes.io/docs/concepts/architecture/controller/
- https://kubernetes.io/docs/concepts/workloads/pods/
- https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- https://kubernetes.io/docs/concepts/workloads/controllers/job/
- https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/
- https://kubernetes.io/docs/concepts/services-networking/service/
- https://kubernetes.io/docs/concepts/configuration/configmap/
- https://kubernetes.io/docs/concepts/configuration/secret/
- https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/
- https://kubernetes.io/docs/tasks/job/automated-tasks-with-cron-jobs/
- https://kubernetes.io/docs/tasks/tools/
- https://kubernetes.io/docs/setup/learning-environment/
- https://kubernetes.io/docs/tutorials/kubernetes-basics/
- https://kubernetes.io/docs/tutorials/kubernetes-basics/create-cluster/cluster-intro/
- https://kubernetes.io/docs/tutorials/kubernetes-basics/explore/explore-intro/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_job/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_namespace/
- https://minikube.sigs.k8s.io/docs/start/

OKD:

- https://okd.io/
- https://okd.io/docs/project/about
- https://okd.io/docs/project/crc
- https://docs.okd.io/
- https://docs.okd.io/latest/welcome/ocp-overview.html
- https://docs.okd.io/latest/architecture/architecture.html
- https://docs.okd.io/latest/applications/projects/working-with-projects.html
- https://docs.okd.io/latest/networking/ingress_load_balancing/routes/creating-basic-routes.html
- https://docs.okd.io/latest/authentication/managing-security-context-constraints.html
- https://docs.okd.io/latest/openshift_images/index.html
- https://docs.okd.io/latest/cicd/builds/understanding-image-builds.html
- https://docs.okd.io/latest/operators/index.html
- https://docs.okd.io/latest/web_console/web-console-overview.html
- https://docs.okd.io/latest/cli_reference/openshift_cli/getting-started-cli.html
- https://docs.okd.io/latest/cli_reference/openshift_cli/usage-oc-kubectl.html
- https://docs.okd.io/latest/cli_reference/openshift_cli/developer-cli-commands.html
- https://docs.okd.io/latest/nodes/jobs/nodes-nodes-jobs.html

CRC (OpenShift Local), a ferramenta oficial para rodar OKD localmente:

- https://crc.dev/docs/introducing/
- https://crc.dev/docs/configuring/
- https://crc.dev/docs/using/
