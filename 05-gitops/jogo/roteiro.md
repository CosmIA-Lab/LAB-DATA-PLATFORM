# Roteiro do jogo de autoestudo do ponto 05: GitOps na VendaJá

Jogo: `index.html` nesta pasta. Fonte única de conteúdo: `../README.md` (guia do ponto 05, escrito a partir da documentação oficial). Nenhum fato do jogo vem de fora dele.

Público: o Alan, estudando sozinho. Ao final ele explica os quatro princípios do GitOps e sabe entregar o pipeline de dados da VendaJá por eles.

## Metáfora: o piloto automático que segue a carta náutica

| Parte da viagem | Parte do GitOps | Princípio do OpenGitOps |
|---|---|---|
| Porto 1: escrever na carta náutica o destino, não as manobras | Manifesto YAML declarativo | 1. Declarativo |
| Porto 2: a capitania confere, carimba e arquiva a carta; carta antiga nunca é rasurada | Pull request, merge e histórico no Git | 2. Versionado e imutável |
| Porto 3: o piloto automático, a bordo, vai buscar a carta no arquivo | Agente no cluster puxa do Git | 3. Puxado automaticamente |
| Porto 4: a corrente (ou uma mão no leme) desvia o navio; o piloto compara a posição com a carta e corrige o rumo | Drift, OutOfSync, self-heal | 4. Reconciliado continuamente |
| Destino: o navio chega onde a carta manda | `Synced`: estado real igual ao desejado | |

Por que esta metáfora: a viagem acontece na mesma ordem do fluxo real (escrever → aprovar e arquivar → o agente buscar → comparar e corrigir) e na mesma ordem dos quatro princípios, e um piloto automático nunca recebe ordem de fora: só segue a carta, o que mostra por que o modelo é *pull*.

## Elenco

| Personagem | Papel | O que fala |
|---|---|---|
| **Iara, a navegadora** (guia) | Faz a pergunta de cada porto e nomeia o princípio | Perguntas, princípios, a ferramenta e o caso VendaJá |
| **Atalho** (antagonista) | Fala em primeira pessoa os atalhos que o guia do ponto 05 manda evitar | `kubectl edit` às 2h que nunca volta para o Git; senha do banco em texto aberto no Git; CI com credencial de escrita no cluster; `kubectl patch` que pausa o pipeline e ninguém registra |
| **Prazo** (pressão) | A objeção real do dia a dia | "O relatório de vendas é sexta." |

## Caso VendaJá (aparece em todos os portos)

A VendaJá é uma plataforma fictícia de lojas virtuais com vários lojistas. No laboratório, o CronJob `extrai-vendas` copia pedidos, pagamentos e lojas do banco multilojas para o banco de análise (o modelo de leitura). O CronJob roda num cluster e é entregue por GitOps: o manifesto fica num repositório Git, e a `Application` `pipeline-dados` do Argo CD puxa e aplica no namespace `pipeline-dados` (os nomes vêm do exercício prático do README).

## Siglas das fontes (seções do `../README.md`)

| Sigla | Seção do README |
|---|---|
| [1F] | Em uma frase |
| [PR] | Que problema o GitOps resolve e por que ele existe (itens 1, 2 e 3) |
| [P1] a [P4] | Os 4 princípios do OpenGitOps, Princípio 1 a 4 |
| [ED] | Conceitos centrais > Estado desejado |
| [DR] | Conceitos centrais > Desvio (drift) |
| [RC] | Conceitos centrais > Reconciliação |
| [SY] | Conceitos centrais > Sincronização (sync) |
| [FL] | Como funciona o fluxo GitOps, do commit ao cluster |
| [PP] | Push (CI roda `kubectl apply`) comparado a pull |
| [AF] | Argo CD comparado a Flux |
| [EX4] a [EX8] | Exercício prático, Passo 4 a 8 |
| [ES] | Erros comuns > Colocar segredos em texto aberto no Git |
| [EC] | Erros comuns > Manter credencial de cluster no CI |
| [EA] | Erros comuns > Achar que sync automático já corrige mudança manual |
| [ER] | Erros comuns > Misturar código da aplicação e manifestos no mesmo repositório |
| [EB] | Erros comuns > Tentar fazer rollback pela ferramenta com sync automático ligado |
| [CN] | Como o GitOps se conecta com os outros pontos (Ponto 03 e Ponto 06) |

## Mochila (8 ferramentas)

1. Manifesto declarativo em YAML (porto 1) [P1]
2. Pull request num repositório só de manifestos (porto 2) [P2] [ER]
3. Voltar versão é reverter o commit (porto 2) [EB]
4. Segredo cifrado ou criado no cluster: Sealed Secrets, External Secrets Operator ou SOPS (porto 2) [ES]
5. Agente GitOps no cluster: Argo CD ou Flux (porto 3) [P3] [AF]
6. CI termina num commit, sem credencial do cluster (porto 3) [PP] [EC]
7. Drift visível: `OutOfSync` e `argocd app diff` (porto 4) [DR] [EX6]
8. `selfHeal: true` e `prune: true` (porto 4) [EA] [EX7]

"Comece por três": 1, 5 e 8 (escrever, puxar, corrigir), que são exatamente os passos 4, 5 e 7 do exercício prático [EX4] [EX5] [EX7].

## Exercícios (um por porto)

| Porto | Tipo | Pergunta | Resposta certa e o porquê |
|---|---|---|---|
| 1 | Classificar | Declarativo ou procedimental? (CronJob com `schedule`; script `kubectl create` + `kubectl patch`; `suspend: false` no manifesto; CI que termina em `helm upgrade`) | D, P, D, P. Declarativo descreve o estado sem dizer como chegar; comandos são implementação [P1] [EX4] [PR] |
| 2 | Múltipla escolha | Onde fica a senha do banco de análise que o `extrai-vendas` usa? | Criada no cluster (Sealed Secrets, External Secrets Operator) ou cifrada com SOPS. Secret do Kubernetes não é cifrado por padrão; Argo CD guarda manifestos gerados em texto aberto no Redis; o Git guarda histórico para sempre [ES] [CN] |
| 3 | Ordenar | Ordem da mudança de horário do `extrai-vendas` | Editar `schedule` → pull request → merge no Git → agente puxa → agente compara e aplica. Ninguém fala com o cluster [FL] [EX8] |
| 4 | Múltipla escolha | `automated: {}` sem `selfHeal`; às 2h alguém pausa o CronJob com `kubectl patch`. O que acontece? | Fica `OutOfSync` e continua pausado: mudança manual não dispara sync automático sem `selfHeal` [EA] [EX6] [EB] |

## Tabela de roteiro (uma linha por beat; o número é o `#` da URL)

Cenas: `chegada` (capa), `bilhete`, `definições`, `por quê`, `objetivo`, `caso` (diagrama da VendaJá), `elenco`, `rota`, `travessia N` (tela entre portos), `porto N`, `exercício N`, `mochila`. Posição no mapa: 0 cais, 1 a 4 portos, 5 destino.

| # | Quem fala | Fala | Cena | Itens revelados | Mapa | Mochila | Exercício | Fonte |
|---|---|---|---|---|---|---|---|---|
| 0 | Iara | Toque para começar a viagem. | chegada | título, botão "Começar o estudo" | 0 | 0 | | |
| 1 | Iara | Antes de partir: seu bilhete de embarque. | bilhete | quem, guia, rota, destino, tesouro | 0 | 0 | | |
| 2 | Iara | Cinco palavras de que a rota depende. | definições | título | 0 | 0 | | |
| 3 | Iara | Estado desejado: o que está escrito. Não inclui o conteúdo do banco. | definições | estado desejado / a carta | 0 | 0 | | [ED] |
| 4 | Iara | Estado real: o que está rodando agora no cluster. | definições | estado real / a posição do navio | 0 | 0 | | [ED] |
| 5 | Iara | Drift: o estado real se afastou do desejado. | definições | drift / a corrente | 0 | 0 | | [DR] |
| 6 | Iara | Reconciliação: fazer o real voltar a bater com o desejado. | definições | reconciliação / corrigir o leme | 0 | 0 | | [RC] |
| 7 | Iara | Agente GitOps: o programa dentro do cluster que reconcilia. Argo CD ou Flux. | definições | agente / o piloto automático | 0 | 0 | | [FL] [AF] |
| 8 | Iara | Por que isso importa? Três problemas do deploy sem GitOps. | por quê | título | 0 | 0 | | [PR] |
| 9 | Atalho | Rodei kubectl edit às 2h para apagar um incêndio. A mudança nunca voltou para o Git. | por quê | problema 1 | 0 | 0 | | [PR] item 1 |
| 10 | Iara | E a automação só age quando alguém dispara. Se o cluster se afasta, nada percebe. | por quê | problema 2 | 0 | 0 | | [PR] item 2 |
| 11 | Atalho | Eu sou o CI. Executo código de terceiros e guardo credencial de escrita no cluster de produção. | por quê | problema 3 | 0 | 0 | | [PR] item 3 |
| 12 | Prazo | O relatório de vendas é sexta. Um kubectl apply resolve. | por quê | | 0 | 0 | | objeção |
| 13 | Iara | Resolve hoje. E na sexta, quem garante que o que roda é o que está no Git? | objetivo | título | 0 | 0 | | |
| 14 | Iara | O objetivo: explicar GitOps e aplicar no pipeline da VendaJá. | objetivo | frase do objetivo | 0 | 0 | | [1F] |
| 15 | Iara | Nosso caso: a VendaJá. | caso | | 0 | 0 | | |
| 16 | Iara | Pedidos, pagamentos e lojas saem do banco multilojas para o banco de análise. | caso | os dois bancos | 0 | 0 | | caso |
| 17 | Iara | Quem copia é o CronJob extrai-vendas, que roda no cluster. | caso | CronJob no cluster | 0 | 0 | | [EX4] |
| 18 | Iara | O GitOps versiona o CronJob: agenda, imagem, parâmetros. As tabelas, não. | caso | repositório Git e o que fica fora | 0 | 0 | | [ED] |
| 19 | Iara | Eu sou a Iara: faço a pergunta de cada porto e digo o princípio. | elenco | 3 personagens | 0 | 0 | | |
| 20 | Atalho | Eu sou o Atalho: cada atalho que o guia manda evitar, eu já peguei. | elenco | | 0 | 0 | | [PR] [ES] [EC] |
| 21 | Prazo | E eu sou o Prazo. O relatório de vendas é sexta. | elenco | | 0 | 0 | | |
| 22 | Iara | A rota: quatro portos, na ordem dos princípios do OpenGitOps. | rota | título | 0 | 0 | | [P1]–[P4] |
| 23 | Iara | Escrever a carta, carimbar e arquivar, o piloto buscar, o leme corrigir. | rota | os 4 portos com a metáfora | 0 | 0 | | [FL] |
| 24 | Iara | Em cada porto: pergunta, princípio, ferramenta, VendaJá e um exercício. | rota | anatomia do porto | 0 | 0 | | |
| 25 | Iara | Porto 1 de 4: Declarativo. | travessia 1 | | 1 | 0 | | [P1] |
| 26 | Iara | O que o pipeline deve ser, sem dizer como chegar lá? | porto 1 | pergunta, princípio | 1 | 0 | | [P1] |
| 27 | Iara | Princípio 1: o estado desejado é expresso de forma declarativa. | porto 1 | ferramenta: manifesto | 1 | 1 | | [P1] |
| 28 | Iara | Na VendaJá: o CronJob extrai-vendas, a cada 5 minutos. | porto 1 | faixa VendaJá | 1 | 1 | | [EX4] |
| 29 | Iara | Exercício: declarativo ou procedimental? | exercício 1 | 4 itens | 1 | 1 | classificar | [P1] [EX4] [PR] |
| 30 | Iara | Porto 2 de 4: Versionado e imutável. | travessia 2 | | 2 | 1 | | [P2] |
| 31 | Iara | Onde cada mudança fica guardada, com histórico e com quem aprovou? | porto 2 | pergunta, princípio | 2 | 1 | | [P2] |
| 32 | Iara | Princípio 2: imutável, versionado e com histórico completo. | porto 2 | pull request em repositório de manifestos | 2 | 2 | | [P2] [ER] |
| 33 | Iara | E voltar versão é reverter o commit. | porto 2 | rollback | 2 | 3 | | [EB] |
| 34 | Iara | Na VendaJá: mudar o horário do extrai-vendas é um pull request. | porto 2 | faixa VendaJá | 2 | 3 | | [EX8] |
| 35 | Atalho | Commitei a senha do banco no YAML. Apaguei no commit seguinte. Resolvido. | porto 2 | | 2 | 3 | | [ES] |
| 36 | Iara | Não: o Git guarda o histórico para sempre. Segredo vai cifrado ou nasce no cluster. | porto 2 | segredos | 2 | 4 | | [ES] |
| 37 | Iara | Exercício: onde fica a senha do banco de análise? | exercício 2 | 4 opções | 2 | 4 | múltipla escolha | [ES] [CN] |
| 38 | Iara | Porto 3 de 4: Puxado automaticamente. | travessia 3 | | 3 | 4 | | [P3] |
| 39 | Iara | Quem vai até o Git: o CI empurra ou o agente puxa? | porto 3 | pergunta, princípio | 3 | 4 | | [P3] [PP] |
| 40 | Atalho | Sou o CI da VendaJá e ainda rodo kubectl apply no fim. Sempre foi assim. | porto 3 | | 3 | 4 | | [EC] |
| 41 | Iara | Princípio 3: agentes puxam o estado desejado da fonte, sozinhos. | porto 3 | agente GitOps | 3 | 5 | | [P3] [AF] |
| 42 | Iara | O CI continua testando e construindo, mas termina num commit. | porto 3 | CI sem credencial | 3 | 6 | | [PP] [EC] |
| 43 | Iara | Na VendaJá: a Application pipeline-dados puxa e aplica no cluster. | porto 3 | faixa VendaJá | 3 | 6 | | [EX5] |
| 44 | Prazo | Esperar 3 minutos pelo polling? O relatório é sexta. | porto 3 | | 3 | 6 | | [FL] |
| 45 | Iara | Não precisa esperar: o refresh compara na hora, ou um webhook avisa. | porto 3 | | 3 | 6 | | [FL] [EX8] |
| 46 | Iara | Exercício: ponha em ordem a mudança de horário do extrai-vendas. | exercício 3 | 5 passos | 3 | 6 | ordenar | [FL] [EX8] |
| 47 | Iara | Porto 4 de 4: Reconciliado continuamente. | travessia 4 | | 4 | 6 | | [P4] |
| 48 | Iara | Se o cluster se afastar do Git, quem percebe e corrige? | porto 4 | pergunta, princípio | 4 | 6 | | [P4] |
| 49 | Atalho | Às 2h pausei o extrai-vendas com kubectl patch. Ninguém registrou. | porto 4 | | 4 | 6 | | [EX6] |
| 50 | Iara | Princípio 4: o agente observa o estado real e tenta aplicar o desejado, sem parar. | porto 4 | drift visível | 4 | 7 | | [P4] [DR] [SY] |
| 51 | Iara | No Argo CD, corrigir mudança manual exige selfHeal: true. | porto 4 | selfHeal e prune | 4 | 8 | | [EA] [AF] |
| 52 | Iara | Na VendaJá: sem selfHeal, o extrai-vendas fica pausado e o banco de análise para de receber vendas. | porto 4 | faixa VendaJá | 4 | 8 | | [EX6] [EX7] |
| 53 | Iara | Exercício: o que acontece com o kubectl patch das 2h? | exercício 4 | 4 opções | 4 | 8 | múltipla escolha | [EA] [EX6] [EB] |
| 54 | Iara | Destino: Synced. O que roda é o que está no Git. | travessia destino | | 5 | 8 | | [SY] |
| 55 | Iara | Sua mochila: tudo o que você leva desta viagem. | mochila | 8 ferramentas, placar dos exercícios | 5 | 8 | | |
| 56 | Prazo | Oito ferramentas até sexta? É muita coisa. | mochila | | 5 | 8 | | objeção |
| 57 | Iara | Comece por três. | mochila | destaque: manifesto, agente, selfHeal | 5 | 8 | | [EX4] [EX5] [EX7] |
| 58 | Iara | Escrever, puxar, corrigir: os três já fecham o ciclo do GitOps. | mochila | | 5 | 8 | | [P1] [P3] [P4] |
| 59 | Iara | Próximo passo: o exercício prático do README, com kind e Argo CD. | mochila | botões de recomeçar | 5 | 8 | | Exercício prático |
