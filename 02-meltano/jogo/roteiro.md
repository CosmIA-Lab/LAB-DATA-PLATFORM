# Roteiro do jogo de autoestudo do ponto 02 — "Os trilhos do Meltano"

Jogo para estudar sozinho o [guia do Meltano](../README.md). Abra o [`index.html`](index.html) no navegador. Todo fato vem do guia; a coluna **Fonte** diz de qual seção. O caso VendaJá é a plataforma fictícia do laboratório.

## Metáfora: uma ferrovia de carga

O trem leva a carga da VendaJá (pedidos, pagamentos e lojas) do **banco multilojas** até o **banco de análise**, parando em seis estações.

**Por que trem e nessa ordem:** a carga só parte depois que existem a ferrovia (o projeto), a locomotiva e os vagões (os plugins), o trilho certo (o ambiente) e a carga escolhida (o `select`); aí o trem parte (`meltano run`) e, ao chegar, anota no diário até onde foi (o estado). É a mesma ordem do passo a passo do guia (§3 e §4).

| Estação | Nome no mapa | O que se aprende | Seções do guia |
|---|---|---|---|
| Origem | Banco multilojas | de onde sai a carga (caso VendaJá) | — |
| 1 | Projeto | `meltano init`, `meltano.yml`, `.env`, `.meltano/` | §1, §2 Projeto, `.env` e `.meltano` |
| 2 | Plugins | `meltano add`, Meltano Hub, variante, lock file | §2 Plugin, Lock file, Hub; §3 passo 1; §4 passo 3 |
| 3 | Ambientes | `environments`, `meltano config set`, ordem de resolução | §2 Environments; §3 passo 2; §4 passo 4 |
| 4 | Seleção | `select`, `metadata`, métodos de replicação, catálogo gerado | §2 Extras; §3 passo 3 e métodos; §5 erros 6 e 7 |
| 5 | meltano run | `meltano run`, `meltano invoke`, `--dry-run` | §2 meltano run; §4 passos 5 e 6 |
| 6 | Estado | State ID, state backend, mescla de parciais, `--full-refresh` | §2 State ID; §3 passo 4 e tabela; §5 erros 2, 4 e 5 |
| Destino | Banco de análise | a mochila completa e as três primeiras | §6 |

## Elenco

| Papel | Personagem | O que faz |
|---|---|---|
| Guia | **Lia, a maquinista** | Faz a pergunta de cada estação, nomeia o princípio e dá o porquê de cada resposta. |
| Antagonista | **Gremlin dos trilhos** | Fala em primeira pessoa só falhas que o guia registra: `.env` no Git (§5 erro 9), `catalog` que anula o `select` (§5 erro 6), duplicata ao rodar de novo (§4 passo 6), estado perdido com o contêiner (§5 erro 5). |
| Pressão | **Prazo** (o relatório de vendas é sexta) | Faz a objeção real: "o script do ponto 01 já roda", "copia a tabela inteira toda noite", "é muita coisa até sexta". |

## Exercícios (um por estação)

| # | Estação | Tipo | Pergunta | Resposta certa | Fonte |
|---|---|---|---|---|---|
| 1 | Projeto | classificar | O que vai para o Git e o que fica fora? | Git: `meltano.yml` e lock files em `plugins/`. Fora: `.env` e `.meltano/` | §2 `.env` e `.meltano`; §5 erro 9 |
| 2 | Plugins | múltipla escolha | O `tap-postgres` instalado com `meltano add` é o quê? | Um tap Singer instalado como plugin: pacote pip, venv próprio e descrição que o Meltano entende | §2 Plugin; §5 erro 1; §7 pergunta 1 |
| 3 | Ambientes | múltipla escolha | Como rodar o pipeline da VendaJá contra produção? | `meltano --environment=prod run tap-postgres target-postgres` | §2 Environments; §4 passo 6 |
| 4 | Seleção | múltipla escolha | Um pedido apagado no banco multilojas precisa sumir do banco de análise. Que método enxerga a exclusão? | `LOG_BASED` (se o banco e o extrator suportarem) | §3 métodos de replicação; §6 ponto 06 |
| 5 | meltano run | ordenar | Ponha em ordem o que um `meltano run` faz | busca o estado → gera config, catálogo e `state.json` → tap emite mensagens → target grava e devolve STATE → Meltano grava o estado | §3 diagrama e passo a passo |
| 6 | Estado | múltipla escolha | Renomearam o ambiente `prod` para `producao`. E o estado? | Nasce outro State ID sem histórico; `meltano state copy` ou `move` levam o estado | §5 erro 4 |

## Roteiro beat a beat

Legenda: **Mapa** = onde o trem está (0 origem, 1 a 6 estações, 7 destino). **Mochila** = total de itens depois do beat. **Tela cheia** = o mapa some para a cena ganhar espaço.

| Beat | Quem fala | Fala | Cena | Itens revelados | Mapa | Mochila | Exercício | Fonte |
|---|---|---|---|---|---|---|---|---|
| 0 | Lia | Trem de carga na plataforma | abertura (tela inteira) | título, botão "Iniciar a viagem" | 0 | 0 | — | — |
| 1 | Lia | Seu bilhete: seis estações até o banco de análise da VendaJá | bilhete de embarque | passageiro, maquinista, rota, destino, tesouro | 0 | 0 | — | — |
| 2 | Lia | Antes de partir: o que é o Singer? | definições (tela cheia) | Singer | 0 | 0 | — | §1; §5 erro 1 |
| 3 | Lia | E o que é o Meltano? | definições | + Meltano, ELT | 0 | 0 | — | "Em uma frase"; §1 |
| 4 | Lia | E o estado incremental? | definições | + estado incremental | 0 | 0 | — | §1 |
| 5 | Lia | E a carga: a VendaJá | definições | + VendaJá | 0 | 0 | — | caso do laboratório |
| 6 | Lia | Por que importa: o jeito manual do ponto 01 | por que importa (tela cheia) | lista dos passos manuais | 0 | 0 | — | §1 |
| 7 | Lia | Dez pipelines em três ambientes: manual e frágil | por que importa | × 10 × 3 | 0 | 0 | — | §1 |
| 8 | Prazo | O relatório de vendas é sexta. Não dá para rodar o script de sempre? | por que importa | — | 0 | 0 | — | objeção |
| 9 | Lia | O Meltano assume a configuração, a seleção e o estado | por que importa | o que o Meltano assume | 0 | 0 | — | §1 |
| 10 | Lia | O objetivo desta viagem, em uma frase | objetivo | frase do objetivo | 0 | 0 | — | "Em uma frase" |
| 11 | Lia | A rota: a ordem em que um projeto Meltano nasce e roda | rota | 6 estações | 0 | 0 | — | §3, §4 |
| 12 | Lia | Em cada estação: pergunta, princípio, ferramenta, VendaJá e exercício | rota | o formato da estação | 0 | 0 | — | — |
| 13 | Lia | Estação 1: onde mora o pipeline? | estação 1 | pergunta, princípio | 1 | 0 | — | §1; §2 Projeto |
| 14 | Lia | Princípio: pipeline é projeto de software, em arquivos de texto | estação 1 | `meltano.yml`; divisão Git/fora do Git | 1 | 1 | — | §2 Projeto, meltano.yml, `.env`, `.meltano` |
| 15 | Lia | Na VendaJá: o projeto vendaja-analise vai para o Git | estação 1 | caso VendaJá | 1 | 1 | — | §2 `.env`; §6 ponto 05 |
| 16 | Gremlin | Eu torço para alguém commitar o `.env`: a senha do banco multilojas vai junto para o Git | estação 1 | — | 1 | 1 | — | §5 erro 9 |
| 17 | Lia | Exercício da estação 1: o que vai para o Git? | exercício 1 (tela cheia) | 4 arquivos para classificar | 1 | 1 | 1 classificar | §2; §5 erro 9 |
| 18 | Lia | Estação 2: quem extrai e quem carrega a carga? | estação 2 | pergunta, princípio | 2 | 1 | — | §2 Plugin |
| 19 | Lia | Princípio: use o conector pronto e trave a definição dele | estação 2 | `meltano add` e lock file; tipos de plugin | 2 | 2 | — | §2 Plugin, Lock file, Hub; §3 passo 1 |
| 20 | Lia | Na VendaJá: tap-postgres lê, target-postgres grava | estação 2 | caso VendaJá | 2 | 2 | — | §2 Herança e Variante; §4 passo 3 |
| 21 | Prazo | Para que plugin? O script Singer do ponto 01 já roda | estação 2 | — | 2 | 2 | — | objeção |
| 22 | Lia | O extrator continua sendo um tap Singer; o Meltano assume venv, configuração, catálogo e estado | estação 2 | — | 2 | 2 | — | §5 erro 1; §6 ponto 01 |
| 23 | Lia | Exercício da estação 2: o que é um extractor? | exercício 2 (tela cheia) | 3 opções | 2 | 2 | 2 múltipla escolha | §2 Plugin; §7 pergunta 1 |
| 24 | Lia | Estação 3: como o mesmo pipeline roda em desenvolvimento e em produção? | estação 3 | pergunta, princípio | 3 | 2 | — | §2 Environments |
| 25 | Lia | Princípio: um projeto, várias camadas de configuração | estação 3 | `environments`; ordem de resolução | 3 | 3 | — | §2 Environments; §3 passo 2; §4 passo 4 |
| 26 | Lia | Na VendaJá: cópia em dev, banco real em prod | estação 3 | caso VendaJá | 3 | 3 | — | §2 Environments; §3 passo 2 |
| 27 | Lia | Exercício da estação 3: rodar contra produção | exercício 3 (tela cheia) | 3 opções | 3 | 3 | 3 múltipla escolha | §2 Environments; §4 passo 6 |
| 28 | Lia | Estação 4: o que entra no vagão, e como cada tabela é lida? | estação 4 | pergunta, princípio | 4 | 3 | — | §2 Extras |
| 29 | Lia | Princípio: leve só o que a análise precisa | estação 4 | `select` e `metadata` | 4 | 4 | — | §2 Extras; §3 passo 3; §5 erro 7 |
| 30 | Lia | E o método de replicação diz como cada tabela é lida | estação 4 | três métodos | 4 | 4 | — | §3 métodos |
| 31 | Lia | Na VendaJá: pedidos, pagamentos e lojas, sem o e-mail do comprador | estação 4 | caso VendaJá | 4 | 4 | — | §2 Extras e Mappers |
| 32 | Gremlin | Eu deixei um `catalog` pronto no projeto. Suas regras de `select` nem foram aplicadas | estação 4 | — | 4 | 4 | — | §5 erro 6 |
| 33 | Lia | Com catálogo pronto, só `--select` e `--exclude` do `run` ainda valem | estação 4 | — | 4 | 4 | — | §5 erro 6; §7 pergunta 5 |
| 34 | Lia | Exercício da estação 4: o pedido apagado | exercício 4 (tela cheia) | 3 opções | 4 | 4 | 4 múltipla escolha | §3 métodos |
| 35 | Lia | Estação 5: o que acontece quando o trem parte? | estação 5 | pergunta, princípio | 5 | 4 | — | §2 meltano run |
| 36 | Lia | Princípio: um comando liga tudo, da esquerda para a direita | estação 5 | `meltano run`; `invoke` e `--dry-run` | 5 | 5 | — | §2 meltano run; §4 passos 5 e 6 |
| 37 | Lia | Na VendaJá: o cluster roda o pipeline de prod | estação 5 | caso VendaJá | 5 | 5 | — | §2 meltano run; §6 ponto 04 |
| 38 | Gremlin | Rodei duas vezes e os 3 clientes viraram 6 linhas. Na VendaJá, seriam pedidos em dobro | estação 5 | — | 5 | 5 | — | §4 passo 6 |
| 39 | Prazo | Então copia a tabela inteira toda noite e pronto | estação 5 | — | 5 | 5 | — | objeção |
| 40 | Lia | Tabela inteira com target que só acrescenta é a duplicata. Ler só o que mudou exige estado | estação 5 | — | 5 | 5 | — | §4 passo 6; §3 métodos |
| 41 | Lia | Exercício da estação 5: a ordem de um `meltano run` | exercício 5 (tela cheia) | 5 passos para ordenar | 5 | 5 | 5 ordenar | §3 diagrama e passos |
| 42 | Lia | Estação 6: como o trem sabe onde parou? | estação 6 | pergunta, princípio | 6 | 5 | — | §2 State ID |
| 43 | Lia | Princípio: o estado tem nome e endereço, fora do contêiner | estação 6 | State ID e state backend | 6 | 6 | — | §2 State ID e state backend |
| 44 | Lia | Quando algo dá errado: mescla, `--full-refresh` e lock | estação 6 | quando algo dá errado | 6 | 6 | — | §3 passo 4 e tabela; §5 erro 2 |
| 45 | Lia | Na VendaJá: o estado de prod vai para o S3 | estação 6 | caso VendaJá | 6 | 6 | — | §5 erro 5; §6 ponto 04 |
| 46 | Gremlin | O contêiner morreu e levou o `meltano.db`. O estado foi junto | estação 6 | — | 6 | 6 | — | §5 erro 5 |
| 47 | Lia | Exercício da estação 6: o ambiente renomeado | exercício 6 (tela cheia) | 3 opções | 6 | 6 | 6 múltipla escolha | §5 erro 4 |
| 48 | Lia | Chegamos ao banco de análise da VendaJá: a mochila completa | mochila | 6 itens, placar dos exercícios | 7 | 6 | — | §6 ponto 06 |
| 49 | Prazo | Seis ferramentas até sexta? O relatório não espera | mochila | — | 7 | 6 | — | objeção |
| 50 | Lia | Comece por três: projeto no Git, `meltano run` por ambiente, estado fora do contêiner | mochila | destaque dos itens 1, 5 e 6 | 7 | 6 | — | §6 pontos 04 e 05 |
| 51 | Lia | Agora explique sem olhar: o que acontece num `meltano run`? | mochila | botões recomeçar e apagar respostas; perguntas de revisão | 7 | 6 | — | §7 |

## Por que estas três no final

Projeto no Git (estação 1), `meltano run` por ambiente (estação 5) e estado fora do contêiner (estação 6) são o mínimo para o pipeline da VendaJá rodar num cluster, entregue por GitOps, sem perder o ponto em que parou (§6 pontos 04 e 05). `select`, ambientes extras e métodos de replicação refinam o pipeline depois que ele já roda.
