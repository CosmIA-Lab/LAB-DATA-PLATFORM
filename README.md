# LAB-DATA-PLATFORM

Laboratório de estudo sobre plataforma de dados: como tirar dados de vários sistemas (Singer, Meltano, dlt), rodar esses pipelines num cluster (Kubernetes e OKD), entregar tudo pelo Git (GitOps) e onde isso encosta num padrão de arquitetura que separa escrita de leitura (CQRS).

Cada guia foi escrito a partir da documentação oficial de cada ferramenta, com o link de cada afirmação e a data de acesso.

## Por onde começar

1. Leia o [mapa do estudo](00-mapa-de-estudo.md): mostra como as seis peças se encaixam numa plataforma só.
2. Siga os pontos na ordem abaixo. Cada um tem conceitos, um diagrama, um exercício que roda numa máquina Linux e perguntas de revisão.

## Os pontos do estudo

| Ponto | Tema | Pergunta que o ponto responde | Jogo de autoestudo |
|---|---|---|---|
| [01](01-singer/README.md) | Singer | Como um extrator e um carregador de dados conversam sem se conhecer? | [trem de carga com 7 estações](https://cosmia-lab.github.io/LAB-DATA-PLATFORM/01-singer/jogo/) |
| [02](02-meltano/README.md) | Meltano | Como gerenciar dezenas de extratores e carregadores Singer num projeto só? | [ferrovia de carga com 6 estações](https://cosmia-lab.github.io/LAB-DATA-PLATFORM/02-meltano/jogo/) |
| [03](03-dlt/README.md) | dlt (data load tool) | Como escrever o mesmo pipeline em Python, com schema inferido e carga incremental? | [trem de carga com 7 estações](https://cosmia-lab.github.io/LAB-DATA-PLATFORM/03-dlt/jogo/) |
| [04](04-kubernetes-e-okd/README.md) | Kubernetes e OKD | Onde e como esses pipelines rodam de forma agendada e recuperável? | [manifesto de carga atravessando um porto, 8 paradas](https://cosmia-lab.github.io/LAB-DATA-PLATFORM/04-kubernetes-e-okd/jogo/) |
| [05](05-gitops/README.md) | GitOps | Como o Git vira a fonte da verdade do que roda no cluster? | [piloto automático que segue a carta náutica, 4 portos](https://cosmia-lab.github.io/LAB-DATA-PLATFORM/05-gitops/jogo/) |
| [06](06-cqrs/README.md) | CQRS | O que muda quando o modelo de leitura é separado do modelo de escrita? | [o livro e o quadro, 8 paradas](https://cosmia-lab.github.io/LAB-DATA-PLATFORM/06-cqrs/jogo/) |

### Como usar os jogos

Clique no link do jogo na tabela: ele abre no navegador pelo GitHub Pages, sem instalar nada. Também funciona offline: baixe o repositório e abra o `jogo/index.html` do ponto. Use as setas ou os botões Anterior e Próximo; `M` liga e desliga o som. Cada parada aplica o tema à VendaJá, uma plataforma fictícia de lojas virtuais, e termina com um exercício que explica o porquê da resposta. O progresso fica salvo no navegador. O `jogo/roteiro.md` de cada ponto mostra todas as falas e de que seção do guia cada uma veio.

Sugestão de ordem por ponto: ler o guia, jogar o jogo, fazer o exercício prático do guia.

## O que você precisa na máquina

- Python 3.12 para os pontos 02, 03 e 06. O carregador `target-csv` do ponto 01 só funcionou em **Python 3.9**: o guia do ponto 01 mostra como criar esse ambiente com `uv` sem trocar o Python da máquina.
- Docker ou Podman e `kubectl`. O ponto 04 usa `minikube`, o mesmo do tutorial oficial do Kubernetes, e o ponto 05 usa `kind`. Os dois podem ficar instalados na mesma máquina.
- Opcional, para ver o OKD no ponto 04: o CRC (OpenShift Local). O exercício principal desse ponto roda só no minikube.
- Git e um repositório público seu no GitHub, de onde o Argo CD lê os manifestos no ponto 05.

## Como os guias foram verificados

| Ponto | Exercício rodado nesta máquina em 2026-12-11? |
|---|---|
| 01 Singer | Sim, com a saída real colada no guia |
| 02 Meltano | Sim, com Meltano 4.4.1 |
| 03 dlt | Sim, com dlt 1.33.0 |
| 04 Kubernetes e OKD | Parcial: os manifestos YAML e o script foram validados, mas o cluster não foi criado |
| 05 GitOps | Não: os comandos foram copiados da documentação oficial, mas não foram executados |
| 06 CQRS | Sim, com Python 3.12, e a saída colada é a real |

Onde a documentação oficial não confirma algo ou se contradiz, o guia marca o trecho com **não confirmado na doc oficial**.
