# Ponto 5 — GitOps

**Em uma frase:** GitOps é operar um sistema descrevendo o estado desejado dele em arquivos versionados (normalmente no Git) e deixar um agente dentro do ambiente puxar essa descrição e corrigir continuamente qualquer diferença entre o que está escrito e o que está rodando.

> Todas as citações em inglês abaixo vêm das páginas oficiais listadas no fim do guia, acessadas em 2026-12-11. Onde a doc oficial não confirmou algo, o texto diz "não confirmado na doc oficial".

---

## Que problema o GitOps resolve e por que ele existe

Sem GitOps, a forma comum de colocar algo num cluster Kubernetes é um pipeline de CI que, no fim, roda `kubectl apply` (ou `helm upgrade`) contra o cluster. Isso funciona, mas deixa três problemas em aberto:

1. **O cluster pode mudar sem ninguém saber.** Alguém roda `kubectl edit` às 2h da manhã para "apagar um incêndio", e a mudança nunca volta para o repositório. A partir daí, o que está no Git deixa de descrever o que está rodando.
2. **A automação só age quando alguém dispara.** O pipeline de CI roda quando há commit. Se o cluster se afasta do que foi aplicado por outro motivo, nada percebe nem corrige.
3. **Quem faz o deploy precisa de credencial do cluster.** O CI, que já executa código de terceiros (dependências, scripts de build), passa a guardar uma credencial com poder de escrita no cluster de produção.

O OpenGitOps, que padroniza o termo, define GitOps como "a set of principles for operating and managing software systems", "rooted in pre-existing and widely adopted best practices" ([PRINCIPLES.md](https://github.com/open-gitops/documents/blob/main/PRINCIPLES.md)). O vínculo do OpenGitOps com a CNCF não aparece no texto do site lido: não confirmado na doc oficial.

A doc do Flux resume a ideia assim: GitOps "is a way of managing your infrastructure and applications so that whole system is described declaratively and version controlled, and having an automated process that ensures that the deployed environment matches the state specified in one or more Git repositories" ([Flux, Core Concepts](https://fluxcd.io/flux/concepts/)).

---

## Os 4 princípios do OpenGitOps (versão 1.0.0)

O site oficial lista os princípios na versão [v1.0.0](https://github.com/open-gitops/documents/releases/tag/v1.0.0), precedidos da frase "The desired state of a GitOps managed system must be:" ([PRINCIPLES.md](https://github.com/open-gitops/documents/blob/main/PRINCIPLES.md)). Cada item abaixo traz a frase oficial e a explicação.

### Princípio 1 — Declarativo (Declarative)

> "A system managed by GitOps must have its desired state expressed declaratively." ([opengitops.dev](https://opengitops.dev/))

O glossário define descrição declarativa como "A configuration that describes the desired operating state of a system without specifying procedures for how that state will be achieved", separando a configuração (o estado desejado) da implementação ("commands, API calls, scripts etc.") ([GLOSSARY.md v1.0.0](https://github.com/open-gitops/documents/blob/v1.0.0/GLOSSARY.md)).

Na prática: um manifesto YAML que diz "existe um CronJob chamado `extrai-vendas` com agendamento `*/5 * * * *`" é declarativo. Um script que diz "rode `kubectl create`, depois `kubectl patch`" é procedimental.

### Princípio 2 — Versionado e imutável (Versioned and Immutable)

> "Desired state is stored in a way that enforces immutability, versioning and retains a complete version history." ([opengitops.dev](https://opengitops.dev/))

O glossário chama esse lugar de *State Store*: "A system for storing immutable versions of desired state declarations", que "should provide access control and auditing on the changes to the Desired State". Git é "the canonical example", mas "any other system that meets these criteria may be used" ([GLOSSARY.md](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md)).

Um cuidado que o Argo CD aponta: com Helm ou Kustomize, "it is possible for manifests to change their meaning from one day to the next" se uma base remota apontar para um branch móvel. A recomendação é fixar uma tag Git ou SHA de commit ([Argo CD, Best Practices](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/)).

### Princípio 3 — Puxado automaticamente (Pulled Automatically)

> "Software agents automatically pull the desired state declarations from the source." ([opengitops.dev](https://opengitops.dev/))

O glossário atual (branch `main`; a entrada não existe no glossário da tag v1.0.0) explica por que "pull" e não "push": "primarily because the software agents must be able to access the desired state from the state store at any time, not only when there is an intentional change in the state store triggering a push event" ([GLOSSARY.md](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md)). Ou seja, o pull é pré-requisito do princípio 4.

### Princípio 4 — Reconciliado continuamente (Continuously Reconciled)

> "Software agents continuously observe actual system state and attempt to apply the desired state." ([opengitops.dev](https://opengitops.dev/))

"Continuous" significa que "reconciliation continues to happen, not that it must be instantaneous" ([GLOSSARY.md v1.0.0](https://github.com/open-gitops/documents/blob/v1.0.0/GLOSSARY.md)). O agente não espera um evento de deploy: ele compara o tempo todo e age quando encontra diferença.

---

## Conceitos centrais com as definições oficiais

### Estado desejado (desired state)

- **OpenGitOps:** "The aggregate of all configuration data that is sufficient to recreate the system so that instances of the system are behaviourally indistinguishable." O glossário acrescenta que isso "generally does not include persistent application data, eg. database contents" ([GLOSSARY.md](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md)).
- **Argo CD** chama de *target state*: "The desired state of an application, as represented by files in a Git repository." O oposto é o *live state*: "What pods etc are deployed" ([Argo CD, Core Concepts](https://argo-cd.readthedocs.io/en/stable/core_concepts/)).

Para dados, isso importa: o GitOps versiona a definição do pipeline (agenda, imagem, parâmetros), não as tabelas que ele carrega.

### Desvio (drift)

- **OpenGitOps:** "When a system's actual state has moved or is in the process of moving away from the desired state, this is often referred to as drift" ([GLOSSARY.md](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md)).
- **Argo CD:** "A deployed application whose live state deviates from the target state is considered `OutOfSync`" ([Argo CD, Overview](https://argo-cd.readthedocs.io/en/stable/)). Entre as funcionalidades listadas está "Automated configuration drift detection and visualization".
- **Flux:** a cada intervalo, "the Kustomization runs a server-side apply dry-run to detect and correct drift inside the cluster" ([Flux, Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/)).

### Reconciliação (reconciliation)

- **OpenGitOps:** "The process of ensuring the actual state of a system matches its desired state." E o contraste com CI/CD tradicional: "Contrary to traditional CI/CD where automation is generally driven by pre-set triggers, in GitOps reconciliation is triggered whenever there is a divergence" ([GLOSSARY.md](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md)).

### Sincronização (sync)

O termo é do Argo CD, não do OpenGitOps:

- **Sync:** "The process of making an application move to its target state. E.g. by applying changes to a Kubernetes cluster."
- **Sync status:** "Whether or not the live state matches the target state."
- **Refresh:** "Compare the latest code in Git with the live state. Figure out what is different."
- **Health:** "The health of the application, is it running correctly? Can it serve requests?"

Todas de [Argo CD, Core Concepts](https://argo-cd.readthedocs.io/en/stable/core_concepts/). Note a diferença: *refresh* só compara; *sync* aplica.

### Fonte da verdade (source of truth)

- **Argo CD** usa "Git repositories as the source of truth for defining the desired application state" ([Argo CD, Overview](https://argo-cd.readthedocs.io/en/stable/)).
- **Flux** chama a origem de *Source*: "A Source defines the origin of a repository containing the desired state of the system and the requirements to obtain it (e.g. credentials, version selectors)". Exemplos: `GitRepository`, `OCIRepository`, `HelmRepository` e `Bucket` ([Flux, Core Concepts](https://fluxcd.io/flux/concepts/)).
- **OpenGitOps** não usa "source of truth" como entrada de glossário; o conceito equivalente é o *State Store* descrito no princípio 2.

---

## Como funciona o fluxo GitOps, do commit ao cluster

```mermaid
flowchart LR
    dev["Pessoa desenvolvedora<br/>edita o manifesto YAML"] --> pr["Pull request<br/>revisão e aprovação"]
    pr --> git[("Repositório Git<br/>estado desejado versionado")]
    agente["Agente GitOps no cluster<br/>Argo CD ou Flux"] -- "1. puxa o estado desejado<br/>(polling ou webhook)" --> git
    agente -- "2. compara com o estado real<br/>e aplica a diferença" --> cluster["Cluster Kubernetes<br/>CronJob do pipeline de dados"]
    cluster -- "3. observa o estado real<br/>continuamente" --> agente
    humano["Mudança manual<br/>kubectl edit ou patch"] -. "provoca drift" .-> cluster
```

Leitura do diagrama: a pessoa nunca fala com o cluster. Depois do merge do pull request, o agente que roda **dentro** do cluster busca a nova versão, compara com o que está rodando e aplica a diferença. Mudança manual no cluster (seta pontilhada) é detectada na próxima comparação e, se configurado, desfeita.

Frequência da busca: o Argo CD "checks (polls) Git repositories every 3 minutes", calculado como "120 seconds + up to 60 seconds of jitter", e pode ser acionado por webhook ([Argo CD, FAQ](https://argo-cd.readthedocs.io/en/stable/faq/)). No Flux, a reconciliação da `Kustomization` "runs every five minutes by default, but this can be changed with `.spec.interval`" ([Flux, Core Concepts](https://fluxcd.io/flux/concepts/)); na especificação da API, `.spec.interval` aparece como "a required field" ([Flux, Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/)).

### Push (CI roda `kubectl apply`) comparado a pull (agente no cluster busca no Git)

| Pergunta | Push: o CI empurra com `kubectl apply` | Pull: o agente no cluster puxa do Git | O que a fonte oficial diz |
|---|---|---|---|
| Quando a automação age? | Só quando o pipeline é disparado (commit, botão) | Sempre que há divergência, por qualquer motivo | OpenGitOps: em CI/CD tradicional a automação é "driven by pre-set triggers"; em GitOps, "triggered whenever there is a divergence" ([glossário](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md)) |
| Mudança manual no cluster é corrigida? | Não, até o próximo deploy | Sim, se a correção automática estiver ligada | Argo CD `selfHeal` ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)); Flux reverte `kubectl edit` ([Get Started](https://fluxcd.io/flux/get-started/)) |
| Quem precisa de credencial do cluster? | O sistema de CI | Só o agente, que já está dentro do cluster | Argo CD: com sync automático, "CI/CD pipelines no longer need direct access to the Argo CD API server"; o pipeline só faz "a commit and push to the Git repository" ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)) |
| Postura de segurança | Credencial de escrita fora do cluster | Menor privilégio | Flux lista "Pull vs. Push, least amount of privileges" entre seus princípios de segurança ([Flux](https://fluxcd.io/flux/)) |
| Por que o pull é exigido? | — | O agente precisa ler o estado desejado a qualquer momento | OpenGitOps: "not only when there is an intentional change in the state store triggering a push event" ([glossário](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md)) |

O CI não desaparece no modelo pull: continua testando e construindo a imagem, mas termina com um commit no repositório de configuração em vez de um `kubectl apply`.

---

## Argo CD comparado a Flux, segundo a documentação oficial de cada um

| Aspecto | Argo CD | Flux |
|---|---|---|
| Como a doc se define | "a declarative, GitOps continuous delivery tool for Kubernetes" ([Overview](https://argo-cd.readthedocs.io/en/stable/)) | "a tool for keeping Kubernetes clusters in sync with sources of configuration (like Git repositories)" ([Flux](https://fluxcd.io/flux/)) |
| Objeto principal | `Application`, um CRD definido por `source` (repositório, revisão, caminho) e `destination` (cluster e namespace) ([Declarative Setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)) | Dois objetos separados: uma fonte (`GitRepository`) e um aplicador (`Kustomization` ou `HelmRelease`) ligados por `.spec.sourceRef` ([Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/)) |
| De onde lê o estado desejado | Repositórios Git e repositórios Helm (campo `chart` em vez de `path`) ([Declarative Setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)) | Git, Helm, buckets compatíveis com S3 e registros OCI (`GitRepository`, `HelmRepository`, `Bucket`, `OCIRepository`) ([Core Concepts](https://fluxcd.io/flux/concepts/)) |
| Frequência de verificação | Polling a cada 3 minutos por padrão (120 s + até 60 s de jitter) ([FAQ](https://argo-cd.readthedocs.io/en/stable/faq/)) | `Kustomization` a cada cinco minutos por padrão, ajustável em `.spec.interval` ([Core Concepts](https://fluxcd.io/flux/concepts/)) |
| Correção de drift | Desligada por padrão: "changes that are made to the live cluster will not trigger automated sync"; liga com `selfHeal: true` ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)) | `Kustomization` corrige a cada intervalo ("server-side apply dry-run to detect and correct drift"); em `HelmRelease`, `.spec.driftDetection` é "an optional field", com modos `warn` e `enabled` ([Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/), [HelmRelease](https://fluxcd.io/flux/components/helm/helmreleases/)) |
| Remoção do que saiu do Git | Por padrão o sync automático "will not delete resources"; liga com `prune: true` ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)) | `.spec.prune` é "a required boolean field to enable/disable garbage collection" ([Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/)) |
| Instalação | `kubectl apply` do `install.yaml` oficial ([Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/)) | `flux bootstrap`, que instala os componentes e grava os próprios manifestos no Git: "Flux can manage itself" ([Core Concepts](https://fluxcd.io/flux/concepts/)) |
| Pausar a reconciliação | `spec.syncPolicy.automated.enabled: false` ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)) | `flux suspend kustomization <name>` ([Get Started](https://fluxcd.io/flux/get-started/)) |
| Status na CNCF | Não consta nas páginas do Argo CD lidas para este guia | "Flux is a CNCF Graduated project" ([Flux](https://fluxcd.io/flux/)) |

Pelas duas docs, ambos rodam como controladores dentro do cluster que buscam o estado desejado numa fonte. A diferença prática mais visível para quem começa é o padrão de correção de drift: no Argo CD você precisa ligar `selfHeal`; na `Kustomization` do Flux a correção acontece a cada intervalo, a menos que você suspenda.

---

## Exercício prático: Argo CD num cluster kind local, sincronizando o CronJob de um pipeline de dados

Objetivo: instalar o Argo CD num cluster kind, apontar uma `Application` para um repositório Git com o `CronJob` de um pipeline de dados, provocar drift alterando o recurso à mão e ver o self-heal desfazer a mudança.

Pré-requisitos: uma máquina Linux x86_64, `kubectl`, `git`, um runtime de contêiner que o kind reconheça (a doc do kind cita docker, podman e nerdctl, veja o [quick start do kind](https://kind.sigs.k8s.io/docs/user/quick-start/)) e um repositório Git **público** seu (público para não precisar cadastrar credencial no Argo CD neste exercício).

### Passo 1 de 8 — Instalar o kind e criar o cluster

Comando de instalação do [quick start do kind](https://kind.sigs.k8s.io/docs/user/quick-start/) (a página mostrava a versão v0.33.0 em 2026-12-11; confira a versão atual antes de copiar):

```bash
# For AMD64 / x86_64
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

Criação do cluster, como na página [Try Argo CD Locally](https://argo-cd.readthedocs.io/en/stable/try_argo_cd_locally/):

```bash
kind create cluster --name argocd-cluster
kubectl cluster-info --context kind-argocd-cluster
```

### Passo 2 de 8 — Instalar o Argo CD no cluster

Comandos do [Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/):

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

A doc explica o `--server-side`: alguns CRDs "exceed the 262KB annotation size limit imposed by client-side `kubectl apply`". Para produção, "Using a pinned version (like `v3.2.0`) is recommended".

Acompanhe os pods subirem com `kubectl get pods -n argocd` até todos ficarem `Running`.

### Passo 3 de 8 — Instalar a CLI `argocd` e fazer login

Instalação no Linux, da página [CLI Installation](https://argo-cd.readthedocs.io/en/stable/cli_installation/):

```bash
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64
sudo install -m 555 argocd-linux-amd64 /usr/local/bin/argocd
rm argocd-linux-amd64
```

Num **segundo terminal**, deixe o encaminhamento de porta rodando ([Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/)):

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

De volta ao primeiro terminal, pegue a senha inicial do usuário `admin` e faça login. A instalação padrão usa certificado autoassinado, e a doc indica usar "the --insecure flag on all Argo CD CLI operations in this guide":

```bash
argocd admin initial-password -n argocd
argocd login localhost:8080 --username admin --password <SENHA_DO_COMANDO_ANTERIOR> --insecure
```

A interface web fica em https://localhost:8080 com o mesmo usuário e senha.

### Passo 4 de 8 — Colocar o CronJob do pipeline de dados no seu repositório Git

No seu repositório público, crie o arquivo `pipeline-dados/cronjob.yaml`. A estrutura segue o exemplo oficial de [CronJob do Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) (`apiVersion: batch/v1`, `schedule`, `jobTemplate`, `restartPolicy: OnFailure`). O contêiner `busybox` só simula a extração; num pipeline real, seria a imagem do Meltano (ponto 02) ou do dlt (ponto 03).

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: extrai-vendas
spec:
  schedule: "*/5 * * * *"
  suspend: false
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      template:
        spec:
          containers:
          - name: extrai
            image: busybox:1.28
            imagePullPolicy: IfNotPresent
            command:
            - /bin/sh
            - -c
            - date; echo "extraindo vendas da origem e carregando no destino"
          restartPolicy: OnFailure
```

Pela doc do Kubernetes, `concurrencyPolicy: Forbid` pula uma execução se a anterior não terminou, e `suspend: true` suspende as execuções seguintes. Declaramos `suspend: false` de propósito, para o campo fazer parte do estado desejado. Se o Argo CD detecta mudança em campo que **não** está no Git: não confirmado na doc oficial; o exercício evita depender disso.

```bash
git add pipeline-dados/cronjob.yaml
git commit -m "Adiciona CronJob do pipeline de extração de vendas"
git push
```

### Passo 5 de 8 — Criar a Application do Argo CD apontando para o repositório

Crie localmente o arquivo `application.yaml` (ele não precisa ir para o Git neste exercício). Os campos seguem o exemplo mínimo de [Declarative Setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/), com `syncPolicy.automated` de [Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/) e `CreateNamespace=true` de [Sync Options](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: pipeline-dados
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<SEU_USUARIO>/<SEU_REPOSITORIO>.git
    targetRevision: HEAD
    path: pipeline-dados
  destination:
    server: https://kubernetes.default.svc
    namespace: pipeline-dados
  syncPolicy:
    automated: {}
    syncOptions:
      - CreateNamespace=true
```

O `metadata.namespace` precisa ser `argocd`: "The namespace must match the namespace of your Argo CD instance". Aplique e observe:

```bash
kubectl apply -n argocd -f application.yaml
argocd app get pipeline-dados
kubectl get cronjob -n pipeline-dados
```

Espere `Sync Status: Synced`. O **self-heal ainda está desligado**: `automated: {}` só sincroniza quando o Git muda. Em alguns minutos, `kubectl get jobs -n pipeline-dados` mostra as execuções. O Argo CD marca o CronJob como "Degraded" se o último job falhou ([Resource Health](https://argo-cd.readthedocs.io/en/stable/operator-manual/health/)).

### Passo 6 de 8 — Provocar drift sem self-heal e observar o OutOfSync

Simule alguém pausando o pipeline à mão, fora do Git:

```bash
kubectl patch cronjob extrai-vendas -n pipeline-dados -p '{"spec":{"suspend":true}}'
argocd app get pipeline-dados --refresh
argocd app diff pipeline-dados
```

O que esperar, segundo a doc:

- `argocd app get --refresh` mostra `OutOfSync` ([Core Concepts](https://argo-cd.readthedocs.io/en/stable/core_concepts/)).
- `argocd app diff` mostra a diferença em `suspend` e retorna "1 when a diff is found" ([argocd app diff](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_diff/)).
- O CronJob **continua pausado**: "changes that are made to the live cluster will not trigger automated sync" ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)). É o drift silencioso.

### Passo 7 de 8 — Ligar o self-heal e ver o Argo CD desfazer a mudança manual

Edite o `application.yaml` para ligar o self-heal ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)):

```yaml
  syncPolicy:
    automated:
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

```bash
kubectl apply -n argocd -f application.yaml
kubectl get cronjob extrai-vendas -n pipeline-dados -o jsonpath='{.spec.suspend}'
```

O valor volta para `false`. Com `selfHeal`, "the sync will be attempted again after self-heal timeout (5 seconds by default)". Rode o `kubectl patch` do passo 6 de novo e, alguns segundos depois, o mesmo `kubectl get ... -o jsonpath` mostra `false` outra vez. O registro das sincronizações aparece em `argocd app history pipeline-dados`.

### Passo 8 de 8 — Mudar o pipeline do jeito certo (pelo Git) e limpar o ambiente

Mudança legítima: edite `schedule` no `cronjob.yaml` do repositório (por exemplo, `"0 3 * * *"` para rodar às 3h), faça commit e push. Em até cerca de 3 minutos o Argo CD detecta o novo commit ([FAQ](https://argo-cd.readthedocs.io/en/stable/faq/)); para não esperar, rode `argocd app get pipeline-dados --refresh`. Confira com `kubectl get cronjob -n pipeline-dados`.

Para apagar tudo, a doc do kind usa `--name` para escolher o cluster:

```bash
kind delete cluster --name argocd-cluster
```

---

## Erros comuns e confusões sobre GitOps

### Colocar segredos em texto aberto no Git

O Git guarda histórico para sempre, e um `Secret` do Kubernetes não é cifrado por natureza: "Kubernetes Secrets are, by default, stored unencrypted in the API server's underlying data store (etcd)" ([Kubernetes, Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)). O Argo CD recomenda popular segredos "on the destination cluster", com ferramentas como Sealed Secrets, External Secrets Operator ou o Secrets Store CSI Driver, e "strongly caution[s]" contra injetar segredos na geração de manifestos, porque "Argo CD stores generated manifests in plaintext in its Redis cache" ([Argo CD, Secret Management](https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/)). O Flux documenta cifrar o segredo com SOPS antes de ir para o Git, decifrando no cluster via `.spec.decryption` da `Kustomization` ([Flux, SOPS](https://fluxcd.io/flux/guides/mozilla-sops/)).

### Manter credencial de cluster no CI "porque sempre foi assim"

Se o CI continua com `kubectl apply` e credencial de escrita no cluster, você tem um agente GitOps e um caminho push em paralelo, e o princípio 3 deixa de valer. O Argo CD descreve o fluxo esperado: o pipeline "makes a commit and push to the Git repository" e não precisa de acesso direto ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)).

### Achar que sync automático já corrige mudança manual

No Argo CD, sync automático e self-heal são coisas diferentes. Sem `selfHeal: true`, uma mudança feita à mão no cluster deixa a `Application` em `OutOfSync` e fica lá ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)). O mesmo vale para remoção: sem `prune: true`, recurso apagado do Git continua no cluster.

### Misturar código da aplicação e manifestos no mesmo repositório

O Argo CD recomenda "highly" um repositório separado para manifestos: histórico de auditoria mais limpo, acesso separado (quem escreve código não precisa poder mudar produção) e evitar "an infinite loop of build jobs and Git commit triggers" quando o CI faz commit de configuração ([Best Practices](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/)).

### Tentar fazer rollback pela ferramenta com sync automático ligado

No GitOps, voltar versão é reverter o commit. No Argo CD, "Rollback cannot be performed against an application with automated sync enabled" ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)).

---

## Como o GitOps se conecta com os outros pontos do laboratório

- **Ponto 01 — Singer:** trata de *como* os dados saem da origem e chegam ao destino. O GitOps não muda isso; ele versiona *onde e quando* esse código de extração e carga roda no cluster.
- **Ponto 02 — Meltano:** a imagem que executa o projeto Meltano é a que entraria no lugar do `busybox` no `CronJob` do exercício. O agendamento sai de um crontab de servidor e passa a ser revisado por pull request.
- **Ponto 03 — dlt:** um pipeline dlt empacotado em imagem segue o mesmo caminho. Credenciais de origem e destino seguem a regra de segredos acima, nunca em texto aberto no Git.
- **Ponto 04 — Kubernetes e OKD:** o GitOps pressupõe o modelo declarativo e o laço de controle do Kubernetes. O que o ponto 04 ensina (CronJob, Job, namespaces, RBAC) é o vocabulário que o agente aplica. A relação específica entre OKD e Argo CD não foi confirmada nas páginas lidas para este guia.
- **Ponto 05 — GitOps:** este ponto, que transforma os pipelines dos pontos 01 a 03 em estado desejado versionado sobre a plataforma do ponto 04.
- **Ponto 06 — CQRS:** separa o modelo de escrita do de leitura. Os componentes que materializam o lado de leitura (jobs de projeção, consumidores) também são recursos declarados, e o GitOps garante que todos os ambientes rodem a mesma versão deles.

---

## Perguntas de revisão sobre GitOps

**1. Quais são os quatro princípios do OpenGitOps v1.0.0?**

<details>
<summary>Ver resposta</summary>

Declarativo, versionado e imutável, puxado automaticamente e reconciliado continuamente ([opengitops.dev](https://opengitops.dev/)).

</details>

**2. Por que o OpenGitOps exige pull e não push?**

<details>
<summary>Ver resposta</summary>

Porque o agente precisa ler o estado desejado a qualquer momento, não só quando um commit dispara um evento. Sem isso não há reconciliação contínua (princípio 4) ([glossário, entrada Pull](https://github.com/open-gitops/documents/blob/main/GLOSSARY.md)).

</details>

**3. No Argo CD, qual a diferença entre `automated: {}` e `automated: { selfHeal: true }`?**

<details>
<summary>Ver resposta</summary>

O primeiro sincroniza quando o Git muda. O segundo também sincroniza quando o cluster muda à mão, tentando de novo após o timeout de self-heal (5 s por padrão) ([Automated Sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)).

</details>

**4. O que é drift e como o Argo CD e o Flux mostram que ele existe?**

<details>
<summary>Ver resposta</summary>

Drift é o estado real se afastando do desejado. O Argo CD marca a aplicação como `OutOfSync`; a `Kustomization` do Flux detecta com um server-side apply dry-run a cada intervalo e corrige ([Argo CD](https://argo-cd.readthedocs.io/en/stable/), [Flux Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/)).

</details>

**5. Qual abordagem de segredos o Argo CD recomenda e por quê?**

<details>
<summary>Ver resposta</summary>

Popular os segredos no cluster de destino (Sealed Secrets, External Secrets Operator etc.), porque o Argo CD não precisa ter acesso a eles e as atualizações de segredo ficam desacopladas dos syncs ([Secret Management](https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/)).

</details>

---

## Fontes oficiais consultadas (acesso em 2026-12-11)

OpenGitOps:

- https://opengitops.dev/
- https://github.com/open-gitops/documents/blob/main/PRINCIPLES.md
- https://github.com/open-gitops/documents/blob/main/GLOSSARY.md
- https://github.com/open-gitops/documents/blob/v1.0.0/GLOSSARY.md

Argo CD (documentação `stable`; parte lida também pelo código-fonte em https://github.com/argoproj/argo-cd/tree/stable/docs):

- https://argo-cd.readthedocs.io/en/stable/
- https://argo-cd.readthedocs.io/en/stable/core_concepts/
- https://argo-cd.readthedocs.io/en/stable/getting_started/
- https://argo-cd.readthedocs.io/en/stable/try_argo_cd_locally/
- https://argo-cd.readthedocs.io/en/stable/cli_installation/
- https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/
- https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/
- https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/
- https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/
- https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_diff/
- https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_login/
- https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_get/
- https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_set/
- https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/
- https://argo-cd.readthedocs.io/en/stable/operator-manual/health/
- https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/
- https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/
- https://argo-cd.readthedocs.io/en/stable/faq/

Flux:

- https://fluxcd.io/flux/
- https://fluxcd.io/flux/concepts/
- https://fluxcd.io/flux/get-started/
- https://fluxcd.io/flux/components/source/gitrepositories/
- https://fluxcd.io/flux/components/kustomize/kustomizations/
- https://fluxcd.io/flux/components/helm/helmreleases/
- https://fluxcd.io/flux/guides/mozilla-sops/
- https://fluxcd.io/flux/security/

Kubernetes e kind (para o exercício):

- https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/
- https://kubernetes.io/docs/concepts/configuration/secret/
- https://kind.sigs.k8s.io/docs/user/quick-start/
