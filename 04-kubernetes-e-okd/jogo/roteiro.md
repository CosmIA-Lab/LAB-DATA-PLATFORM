# Roteiro do jogo de autoestudo do ponto 04: Kubernetes e OKD

**O jogo:** `index.html`, nesta pasta. Abra no navegador, com a tela deitada. Setas ou os botões Anterior e Próximo avançam; M liga e desliga o som; o número da fala fica no endereço (`index.html#27` abre direto na fala 27).

**Fonte única do conteúdo:** o guia [`../README.md`](../README.md). Toda fala factual cita a seção do guia de onde veio, na última coluna da tabela. A VendaJá é uma plataforma fictícia de lojas virtuais; o guia simula o pipeline dela com pedidos falsos, e o jogo diz isso quando mostra o manifesto.

**Objetivo, em uma frase:** ao final, você explica o caminho de um manifesto, do `kubectl` até o Pod, e roda o pipeline da VendaJá como CronJob no Kubernetes e no OKD.

## A metáfora: um manifesto de carga atravessando um porto

**Por que um porto:** um manifesto de carga atravessa o porto na mesma ordem em que um manifesto YAML atravessa o cluster (entregue no cais, recebido num guichê único, registrado no livro, despachado para um navio, embarcado pelo contramestre, conferido sem parar e repetido numa linha com horário), e o que embarca são contêineres de verdade.

| Parada | No porto | No cluster | Seção do guia |
|---|---|---|---|
| 1 | O cais de embarque: você entrega o manifesto de carga | `kubectl apply` e o manifesto (objeto com `spec` e `status`) | Termos do Kubernetes |
| 2 | A capitania: o guichê único por onde tudo entra | kube-apiserver | Os componentes do cluster |
| 3 | O livro de registros da capitania | etcd, com Secret e ConfigMap guardados nele | Os componentes do cluster; Erros comuns, item 2 |
| 4 | O despacho: o mestre do cais escolhe o navio de cada carga | kube-scheduler | Os componentes do cluster |
| 5 | A bordo: o contramestre de cada navio embarca os contêineres | kubelet, container runtime e Pod | Os componentes do cluster; Termos do Kubernetes |
| 6 | O conferente: compara o manifesto com o que está no cais, sem parar | Controller e o loop de reconciliação | O loop de reconciliação, que é a base do GitOps |
| 7 | A linha regular: o navio que sai no horário, toda vez | CronJob e Job | Mão na massa, Passo 3; Erros comuns, item 1 |
| 8 | O porto OKD: o mesmo porto, com mais serviços e inspeção rígida | O que o OKD acrescenta; SCC `restricted-v2` | O que o OKD acrescenta ao Kubernetes puro |
| Destino | A doca do banco de análise da VendaJá | O modelo de leitura que recebe os pedidos | Como este ponto se conecta, item 06 CQRS |

## Elenco

| Personagem | Papel | Como fala |
|---|---|---|
| **Marina, mestre do porto** (guia) | Faz a pergunta de cada parada, nomeia o princípio e responde às objeções com o que o guia diz | Pergunta curta, depois o fato com a fonte |
| **Pane** (antagonista) | Fala em primeira pessoa uma falha real tirada do guia: token dentro da imagem, Secret legível no etcd, Job que roda duas vezes com append cego, imagem que exige root e quebra na SCC do OKD | Debochada, sempre uma falha que o guia descreve |
| **Prazo** (pressão) | Traz a objeção real de quem precisa entregar: "o relatório é sexta" | Impaciente; cada objeção vira uma resposta da Marina |

## As oito paradas

| Parada | Pergunta-guia | Princípio | Vai para a mochila | Na VendaJá | Exercício |
|---|---|---|---|---|---|
| 1 Cais | O que você entrega ao cluster? | Declare o destino, não os passos | Manifesto com `spec` e `status` | `pipeline-vendas.yaml`: ConfigMap, Secret e CronJob, sem namespace fixo | Classificar: `spec` ou `status` |
| 2 Capitania | Por onde o manifesto entra no cluster? | Tudo passa por uma porta só | kube-apiserver | `kubectl apply` ou `oc apply` entregam o arquivo ao API server | Múltipla escolha: o que o controller de Job faz |
| 3 Livro | Onde fica guardado o que você pediu? | Segredo fora da imagem, e o livro protegido | Secret e ConfigMap, guardados no etcd | Token do banco de análise por Secret; lote e código por ConfigMap | Classificar: ConfigMap ou Secret |
| 4 Despacho | Em qual node o Pod vai rodar? | Diga quanto precisa; o cluster encaixa | kube-scheduler | Cada execução vira um Pod sem node; no CRC há um node só | Múltipla escolha: quem roda o container |
| 5 A bordo | Quem liga o container, e quanto tempo ele dura? | O Pod é descartável: nunca crie Pod solto | kubelet e Pod efêmero | `python:3.12-slim` com o código montado em `/app`; estado sai do Pod | Ordenar: o caminho do CronJob até o log |
| 6 Conferente | Quem garante que o cluster continue como você pediu? | Desejado contra atual, sem parar | Controller e o loop de reconciliação | `suspend: true` pausa a agenda sem ordem de parar | Múltipla escolha: o efeito de `suspend: true` |
| 7 Linha regular | Como o pipeline roda no horário, e se rodar duas vezes? | Rodar duas vezes não pode duplicar dados | CronJob idempotente | A cada 2 minutos, em UTC, sem sobrepor; o intervalo é o atraso do banco de análise | Múltipla escolha: o que evita pedidos duplicados |
| 8 Porto OKD | O que muda quando o cluster é OKD? | Mesmos objetos; mudam os acréscimos e a segurança padrão | SCC `restricted-v2` e os acréscimos do OKD | O mesmo arquivo, sem mudar uma linha, com `oc new-project lab-dados` | Classificar: Kubernetes puro ou acréscimo do OKD |

**Comece por três (final):** manifesto com `spec`, loop de reconciliação e CronJob idempotente. Com o primeiro você explica o que entrega ao cluster (e é a base do GitOps do ponto 05); com o segundo, por que o cluster se corrige sozinho; com o terceiro, como o pipeline da VendaJá roda sem duplicar pedidos no banco de análise.

## Tabela de roteiro, fala por fala

Legenda: **Mapa** é a posição do navio (0 partida, 1 a 8 paradas, 9 destino). **Mochila** é o total de itens depois da fala. Seções do guia abreviadas: *Problema* = "O problema que o Kubernetes resolve"; *Por que OKD* = "Por que o OKD existe"; *Termos K8s* = "Termos do Kubernetes"; *Termos OKD* = "Termos que o OKD acrescenta"; *Componentes* = "Os componentes do cluster"; *Caminho* = "O caminho de um CronJob, do kubectl apply até o log"; *Loop* = "O loop de reconciliação, que é a base do GitOps"; *Acréscimos* = "O que o OKD acrescenta ao Kubernetes puro"; *Restrita* = "Segurança restrita por padrão, na prática"; *Passo N* = "Mão na massa", passo N; *Erro N* = "Erros comuns e confusões", item N; *Conexões* = "Como este ponto se conecta com os outros pontos".

| # | Quem | Fala | Cena | Itens revelados | Mapa | Mochila | Exercício | Fonte no guia |
|---|---|---|---|---|---|---|---|---|
| 0 | Marina | Um manifesto vai atravessar o porto. Você vai junto. | Abertura: navio chegando | Título, botão "Começar a viagem" | 0 | 0 | | |
| 1 | Marina | Seu bilhete de embarque: quem vai, com quem, por onde e para quê. | Bilhete de embarque | Bilhete, motivo da metáfora | 0 | 0 | | |
| 2 | Marina | Antes de zarpar: cinco palavras de que a rota depende. | Definições | Título | 0 | 0 | | |
| 3 | Marina | Cluster: um control plane e um ou mais nodes. No porto, é o porto inteiro. | Definições | Cluster | 0 | 0 | | Termos K8s |
| 4 | Marina | Control plane: coordena o cluster e mantém o estado desejado. É a capitania. | Definições | Control plane | 0 | 0 | | Termos K8s |
| 5 | Marina | Node: a máquina de trabalho, virtual ou física. Cada node é um navio de carga. | Definições | Node | 0 | 0 | | Termos K8s |
| 6 | Marina | Pod: um ou mais containers que rodam juntos. É o lote de contêineres que embarca junto. | Definições | Pod | 0 | 0 | | Termos K8s |
| 7 | Marina | Objeto: um registro de intenção, escrito num manifesto YAML. É o manifesto de carga. | Definições | Objeto | 0 | 0 | | Termos K8s |
| 8 | Marina | Por que isso importa para uma plataforma de dados? | Por que importa | Título | 0 | 0 | | Problema |
| 9 | Marina | Execução em lote: um pipeline de ingestão é carga de lote, e o container que falha é substituído. | Por que importa | Execução em lote | 0 | 0 | | Problema, item 1 |
| 10 | Marina | Autocorreção: reinicia, substitui e mata o container que não responde à verificação de saúde. | Por que importa | Autocorreção | 0 | 0 | | Problema, item 2 |
| 11 | Marina | Segredos e configuração: tokens ficam fora da imagem e mudam sem reconstruí-la. | Por que importa | Segredos | 0 | 0 | | Problema, item 3 |
| 12 | Marina | Encaixe automático: você diz quanta CPU e memória precisa; ele distribui pelos nodes. | Por que importa | Encaixe, faixa VendaJá | 0 | 0 | | Problema, item 4 |
| 13 | Prazo | Pra que cluster? Põe um cron no servidor e pronto. O relatório é sexta. | Por que importa | | 0 | 0 | | |
| 14 | Marina | Se aquele servidor cair, o cron cai junto. No cluster, o Job tenta de novo e o container que falha é substituído. | Por que importa | | 0 | 0 | | Problema, item 1; Termos K8s (Job) |
| 15 | Marina | O objetivo desta viagem, em uma frase. | Objetivo | Objetivo e tesouro | 0 | 0 | | |
| 16 | Marina | A rota: oito paradas, na ordem em que o manifesto anda. | Rota | As oito paradas | 0 | 0 | | Caminho |
| 17 | Marina | Em cada parada: pergunta, princípio, um item para a mochila, a VendaJá e um exercício. | Rota | O que tem em cada parada | 0 | 0 | | |
| 18 | Marina | A carga desta viagem: o pipeline-vendas.yaml da VendaJá. | Rota | Faixa VendaJá | 0 | 0 | | Passo 3 |
| 19 | Pane | Eu sou a Pane. Apareço em cada aviso do guia. Não invento nada: eu sou o aviso. | Rota | | 0 | 0 | | Erros comuns |
| 20 | Marina | Parada 1 de 8: o cais de embarque. | Travessia | Placa da parada 1 | 1 | 0 | | |
| 21 | Marina | O que você entrega ao cluster? | Parada 1 | Pergunta | 1 | 0 | | |
| 22 | Marina | Um registro de intenção: você declara o destino, não os passos. | Parada 1 | Princípio | 1 | 0 | | Termos K8s (Objeto); Problema |
| 23 | Marina | Na mochila: o manifesto, com spec (o que você quer) e status (o que aconteceu). | Parada 1 | Item da mochila | 1 | 1 | | Termos K8s (`spec` e `status`; apiVersion, kind, metadata, spec) |
| 24 | Marina | Na VendaJá: três objetos num arquivo, sem namespace fixo, para rodar igual no OKD. | Parada 1 | Faixa VendaJá | 1 | 1 | | Passo 2; Passo 3 |
| 25 | Prazo | Faz um script: A, depois B, depois C. É mais rápido. | Parada 1 | | 1 | 1 | | |
| 26 | Marina | O Kubernetes dispensa esse roteiro: controllers levam o atual ao desejado, por qualquer caminho. | Parada 1 | | 1 | 1 | | Problema (eliminates the need for orchestration) |
| 27 | Marina | Exercício: spec ou status? Classifique cada informação. | Exercício 1 | Quatro informações do CronJob | 1 | 1 | Classificar `spec` ou `status` | Termos K8s; Caminho, passo 5; Passo 6 |
| 28 | Marina | Parada 2 de 8: a capitania. | Travessia | Placa da parada 2 | 2 | 1 | | |
| 29 | Marina | Por onde o manifesto entra no cluster? | Parada 2 | Pergunta | 2 | 1 | | |
| 30 | Marina | Por uma porta só: tudo passa pelo API server. | Parada 2 | Princípio | 2 | 1 | | Componentes |
| 31 | Marina | Na mochila: o kube-apiserver, a API HTTP do cluster. | Parada 2 | Item da mochila | 2 | 2 | | Componentes |
| 32 | Marina | Na VendaJá: kubectl apply ou oc apply entregam o pipeline-vendas.yaml ao API server. | Parada 2 | Faixa VendaJá | 2 | 2 | | Passo 4; Passo 8; Por que OKD |
| 33 | Marina | Nem os controllers agem sozinhos: eles mandam mensagens ao API server. | Parada 2 | | 2 | 2 | | Componentes ("Tudo passa pelo API server") |
| 34 | Marina | Exercício: o que o controller de Job faz quando precisa de um Pod? | Exercício 2 | Quatro opções | 2 | 2 | Múltipla escolha | Caminho, passo 3; Componentes |
| 35 | Marina | Parada 3 de 8: o livro de registros. | Travessia | Placa da parada 3 | 3 | 2 | | |
| 36 | Marina | Onde fica guardado o que você pediu? | Parada 3 | Pergunta | 3 | 2 | | |
| 37 | Marina | No etcd. E o que está no livro, quem tem acesso lê. | Parada 3 | Princípio | 3 | 2 | | Componentes; Erro 2 |
| 38 | Marina | Na mochila: Secret para o que é sensível, ConfigMap para o resto. | Parada 3 | Item da mochila | 3 | 3 | | Termos K8s (ConfigMap, Secret) |
| 39 | Marina | Na VendaJá: o token do banco de análise entra por Secret; lote e código, por ConfigMap. | Parada 3 | Faixa VendaJá | 3 | 3 | | Passo 3 |
| 40 | Prazo | Põe o token direto na imagem. O relatório é sexta. | Parada 3 | | 3 | 3 | | |
| 41 | Pane | Põe, sim. Aí, para trocar o token, só reconstruindo a imagem. | Parada 3 | | 3 | 3 | | Problema, item 3 |
| 42 | Pane | E tem mais: Secret fica sem criptografia no etcd por padrão. Quem cria Pods no namespace lê os Secrets dele. | Parada 3 | | 3 | 3 | | Erro 2 |
| 43 | Marina | A doc recomenda criptografia em repouso, RBAC (controle de acesso por papéis) com menor privilégio e provedor externo de segredos. | Parada 3 | | 3 | 3 | | Erro 2 |
| 44 | Marina | Exercício: ConfigMap ou Secret? Onde entra cada dado da VendaJá? | Exercício 3 | Quatro dados | 3 | 3 | Classificar ConfigMap ou Secret | Termos K8s; Passo 3; Erro 2 |
| 45 | Marina | Parada 4 de 8: o despacho. | Travessia | Placa da parada 4 | 4 | 3 | | |
| 46 | Marina | Em qual node o Pod vai rodar? | Parada 4 | Pergunta | 4 | 3 | | |
| 47 | Marina | Você diz quanto precisa; o cluster encaixa. | Parada 4 | Princípio | 4 | 3 | | Problema, item 4 |
| 48 | Marina | Na mochila: o kube-scheduler, que escolhe um node para cada Pod sem node. | Parada 4 | Item da mochila | 4 | 4 | | Componentes |
| 49 | Marina | Na VendaJá: cada execução vira um Pod sem node. No CRC, há um node só, que é control plane e worker. | Parada 4 | Faixa VendaJá | 4 | 4 | | Caminho, passo 4; Passo 8 |
| 50 | Marina | Exercício: quem faz o container rodar de fato? | Exercício 4 | Quatro opções | 4 | 4 | Múltipla escolha | Componentes; Caminho, passo 4 |
| 51 | Marina | Parada 5 de 8: a bordo. | Travessia | Placa da parada 5 | 5 | 4 | | |
| 52 | Marina | Quem liga o container, e quanto tempo ele dura? | Parada 5 | Pergunta | 5 | 4 | | |
| 53 | Marina | O kubelet liga; o Pod é descartável. | Parada 5 | Princípio | 5 | 4 | | Componentes; Termos K8s (Pod) |
| 54 | Marina | Na mochila: kubelet e Pod. O kubelet faz o container runtime rodar o Pod. | Parada 5 | Item da mochila | 5 | 5 | | Componentes; Termos K8s (Pod) |
| 55 | Marina | Na VendaJá: python:3.12-slim com o código montado do ConfigMap em /app. O estado precisa sair do Pod. | Parada 5 | Faixa VendaJá | 5 | 5 | | Passo 3; Conexões, item 01 Singer |
| 56 | Prazo | Cria o Pod na mão, é mais rápido que CronJob. | Parada 5 | | 5 | 5 | | |
| 57 | Marina | A doc manda criar Pods por um recurso de carga de trabalho, como Deployment ou Job, e não soltos. | Parada 5 | | 5 | 5 | | Erro 3 |
| 58 | Marina | Exercício: ponha em ordem o caminho do CronJob até o log. | Exercício 5 | Cinco passos embaralhados | 5 | 5 | Ordenar | Caminho, passos 1 a 5 |
| 59 | Marina | Parada 6 de 8: o conferente. | Travessia | Placa da parada 6 | 6 | 5 | | |
| 60 | Marina | Quem garante que o cluster continue como você pediu? | Parada 6 | Pergunta | 6 | 5 | | |
| 61 | Marina | Como um termostato: compara desejado e atual, sem parar. | Parada 6 | Princípio | 6 | 5 | | Loop (analogia do termostato) |
| 62 | Marina | Na mochila: o controller e seu loop de reconciliação. | Parada 6 | Item da mochila | 6 | 6 | | Termos K8s (Controller); Loop, três consequências |
| 63 | Marina | Na VendaJá: suspend: true e apply. Nenhum Job novo nasce, e você não mandou parar. | Parada 6 | Faixa VendaJá | 6 | 6 | | Passo 6 |
| 64 | Marina | É a base do GitOps: se o spec vem do Git, um agente compara Git e cluster e aplica a diferença. | Parada 6 | | 6 | 6 | | Loop ("Por que isso é a base do GitOps") |
| 65 | Marina | Exercício: o que acontece com suspend: true no meio de um Job? | Exercício 6 | Quatro opções | 6 | 6 | Múltipla escolha | Passo 6; Passo 7 |
| 66 | Marina | Parada 7 de 8: a linha regular. | Travessia | Placa da parada 7 | 7 | 6 | | |
| 67 | Marina | Como o pipeline roda no horário, e se rodar duas vezes? | Parada 7 | Pergunta | 7 | 6 | | |
| 68 | Marina | Rodar duas vezes não pode duplicar dados. | Parada 7 | Princípio | 7 | 6 | | Erro 1 |
| 69 | Marina | Na mochila: CronJob e Job, com agenda, fuso, tentativas e prazo. | Parada 7 | Item da mochila | 7 | 7 | | Termos K8s (Job, CronJob); Passo 3 (campos) |
| 70 | Pane | Sou o Job que nasceu duas vezes no mesmo horário. Com append cego, pedidos em dobro no banco de análise. | Parada 7 | | 7 | 7 | | Erro 1 |
| 71 | Marina | O CronJob cria um Job aproximadamente uma vez: às vezes dois, às vezes nenhum. Carga com merge pela chave. | Parada 7 | | 7 | 7 | | Erro 1 |
| 72 | Marina | Na VendaJá: a cada 2 minutos, em UTC, sem sobrepor. Esse intervalo é o atraso máximo do banco de análise. | Parada 7 | Faixa VendaJá | 7 | 7 | | Passo 3; Conexões, item 06 CQRS |
| 73 | Marina | Exercício: dois Jobs no mesmo horário. O que mantém o banco de análise certo? | Exercício 7 | Quatro opções | 7 | 7 | Múltipla escolha | Erro 1; Passo 3 (campos) |
| 74 | Marina | Parada 8 de 8: o porto OKD. | Travessia | Placa da parada 8 | 8 | 7 | | |
| 75 | Marina | O que muda quando o cluster é OKD? | Parada 8 | Pergunta | 8 | 7 | | |
| 76 | Marina | Mesmos objetos; mudam os acréscimos e a segurança padrão. | Parada 8 | Princípio | 8 | 7 | | Erro 5; Por que OKD |
| 77 | Marina | Na mochila: a SCC restricted-v2 e o que o OKD acrescenta. | Parada 8 | Item da mochila | 8 | 8 | | Acréscimos; Restrita; Termos OKD |
| 78 | Pane | Minha imagem só roda como root. No minikube passou; no OKD, ganhei um UID da faixa do project e quebrei. | Parada 8 | | 8 | 8 | | Restrita |
| 79 | Prazo | Então edita a SCC padrão e libera tudo. É sexta. | Parada 8 | | 8 | 8 | | |
| 80 | Marina | SCC padrão volta ao padrão em algumas atualizações: crie uma própria. Melhor ainda: imagem que não depende de root. | Parada 8 | | 8 | 8 | | Erro 5; Restrita; Passo 8 |
| 81 | Marina | Na VendaJá: o mesmo arquivo, sem mudar uma linha: oc new-project lab-dados e oc apply. | Parada 8 | Faixa VendaJá | 8 | 8 | | Passo 8 |
| 82 | Marina | Exercício: Kubernetes puro ou acréscimo do OKD? | Exercício 8 | Seis itens | 8 | 8 | Classificar | Acréscimos; Termos OKD; Erro 5 |
| 83 | Marina | Destino: a doca do banco de análise da VendaJá. | Travessia | Placa do destino | 9 | 8 | | Conexões, item 06 CQRS |
| 84 | Marina | A mochila completa: oito itens, um por parada. | Mochila | Oito itens | 9 | 8 | | |
| 85 | Prazo | Oito itens antes de sexta? É muita coisa. | Mochila | | 9 | 8 | | |
| 86 | Marina | Comece por três: manifesto com spec, loop de reconciliação e CronJob idempotente. | Mochila | Três itens destacados | 9 | 8 | | Loop; Erro 1 |
| 87 | Marina | Com esses três você explica o cluster e põe o pipeline da VendaJá de pé sem duplicar pedidos. | Mochila | Três itens destacados | 9 | 8 | | Loop; Erro 1 |
| 88 | Marina | Próximo passo: rodar os Passos 1 a 8 do guia, no minikube e depois no CRC. | Placar e próximo passo | Placar, exercícios a rever, recomeçar | 9 | 8 | | Mão na massa |

## Os oito exercícios e o porquê de cada resposta

Cada exercício mostra o retorno da opção escolhida, certa ou errada, e a primeira resposta conta no placar. As respostas ficam salvas no navegador (chave `lab-data-platform:04-kubernetes-e-okd:jogo`).

1. **`spec` ou `status`** (Termos K8s; Caminho, passo 5; Passo 6): agenda e `suspend` são `spec`; "Job marcado como concluído" e "quantos Pods terminaram" são `status`.
2. **O que o controller de Job faz** (Componentes; Caminho, passo 3): pede ao API server que crie o Pod. Ele não roda containers, não grava no etcd e não chama o kubelet direto.
3. **ConfigMap ou Secret** (Termos K8s; Passo 3; Erro 2): `lote_tamanho` e `pipeline.py` em ConfigMap; token do banco de análise e senha do banco multilojas em Secret.
4. **Quem roda o container** (Componentes): o kubelet do node, pelo container runtime. O scheduler só escolhe; o etcd só guarda; o kube-proxy cuida da rede dos Services.
5. **Ordenar o caminho** (Caminho): apply e gravação no etcd; controller de CronJob cria o Job; controller de Job pede o Pod; scheduler e kubelet; Job concluído e `kubectl logs`.
6. **`suspend: true` no meio de um Job** (Passo 6): o Job em andamento termina; nenhum Job novo nasce até `suspend` voltar a `false`.
7. **Dois Jobs no mesmo horário** (Erro 1; Passo 3): carga com merge pela chave `pedido_id`. `Forbid` não basta; `backoffLimit` maior gera mais execuções.
8. **Kubernetes puro ou OKD** (Acréscimos; Termos OKD; Erro 5): CronJob `batch/v1`, Namespace, ConfigMap e Secret já vêm no Kubernetes; Route, BuildConfig e SCC `restricted-v2` são acréscimos do OKD.
