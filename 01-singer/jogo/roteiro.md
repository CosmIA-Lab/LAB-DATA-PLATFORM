# Roteiro do jogo de autoestudo do ponto 01: Singer

Jogo: `index.html` nesta pasta. Fonte única do conteúdo: o guia [`../README.md`](../README.md). Toda fala factual cita a seção do guia de onde veio (coluna "Fonte no guia"). O que não está no guia é aplicação ao caso VendaJá (fictício) e vem marcado como "aplicação".

Como citar: `§2 Tap` é a subseção "Tap" da seção 2 do guia; `§5.7` é o item 7 da seção 5 ("Erros comuns"); `§6 p04` é o ponto 04 na seção 6; `§7 q2` é a pergunta de revisão 2.

## Metáfora: uma linha de trem de carga com sete estações

Por que o trem: uma execução Singer acontece numa ordem fixa (configurar, descobrir, selecionar, emitir mensagens, passar pelo pipe, gravar no target, guardar o estado) e o trem também: passagem, inventário, manifesto, vagões, trilho, destino e recibo, e o recibo volta à origem para a próxima viagem, como o `state.json` volta como `--state` (§3, diagrama e passos 1 a 5).

| Estação no mapa | Conceito do Singer | Princípio (poucas palavras) | Vai para a mochila | Fonte no guia |
|---|---|---|---|---|
| 1 Bilheteria | `config.json` | Configuração é a passagem: credencial e ponto de partida | `config.json` com `start_date` e `user_agent` | §2 config.json |
| 2 Inventário | Discovery mode e catálogo | Antes de carregar, saber o que existe | `--discover` e `catalog.json` | §2 Catálogo; §3 passo 1 |
| 3 Manifesto | Metadata: `selected` e `replication-method` | Só viaja o que foi marcado | `selected`, `FULL_TABLE` e `INCREMENTAL` | §2 Metadata; §2 Replicação; §3 passo 2 |
| 4 Vagões | Mensagens SCHEMA, RECORD e STATE | Primeiro a ficha do vagão, depois a carga | As três mensagens | §2 Mensagens; §3 exemplo |
| 5 Trilho | Pipe, `stdout` e `stderr` | Um trilho só para carga | `tap \| target` com `stdout` limpo | §3 passo 3; §2 METRIC; §5.5; §5.6 |
| 6 Destino | Target | Conferir antes de descarregar | O target que valida, grava e repete o STATE | §2 Target; §3 passo 4 |
| 7 Recibo | `state.json`, bookmarks e `--state` | O recibo diz de onde partir amanhã | `>> state.json`, `tail -1` e `--state` | §2 state.json; §3 passo 5; §4 passo 3 |

## Elenco

| Personagem | Papel | Como fala |
|---|---|---|
| **Lia, a maquinista** (guia) | Faz a pergunta de cada estação e nomeia o princípio | Frases curtas, sempre com o porquê |
| **Desvio** (antagonista) | Fala em primeira pessoa um erro real do guia (§5) que tira o trem do trilho | "Eu salvo o estado cedo demais..." |
| **Prazo** (pressão) | Traz a objeção real de quem precisa do número | "O relatório de vendas é sexta." |

## O caso VendaJá em toda estação

A VendaJá (fictícia) é uma plataforma de lojas virtuais multi-inquilino. Neste laboratório, ela copia **pedidos, pagamentos e lojas** do banco multilojas para o **banco de análise**, que é o modelo de leitura; o pipeline roda num cluster e é entregue por GitOps. Cada estação mostra o conceito aplicado a essa cópia (linha "Na VendaJá" da cena). Nomes como `tap-vendaja` e `target-analise` são fictícios.

## Antes de partir (beats 1 a 12)

- **Bilhete de embarque:** passageiro Alan; guia Lia, a maquinista; rota de 7 estações, da Bilheteria ao Recibo; destino: o banco de análise da VendaJá; tesouro: ligar qualquer tap a qualquer target sem perder pedido.
- **Definições de que a rota depende:** tap, target, stream, mensagem, `stdout` e `stdin`, pipe (§2; frase de abertura do guia).
- **Por que importa:** N origens × M destinos viram N × M scripts; o Singer quebra isso em duas metades; o Meltano usa Singer por baixo (§1).
- **Objetivo em uma frase:** ao fim, explicar como um tap e um target conversam por mensagens JSON e montar o pipe que copia os pedidos da VendaJá para o banco de análise sem perder pedido.

## Final (beats 49 a 53)

Mochila completa com os 7 itens; o Prazo objeta que é muito para sexta; Lia diz "comece por três" e destaca: **as três mensagens** (estação 4), **o catálogo com `selected`** (estação 3) e **o estado salvo da saída do target** (estação 6). Tela de placar com os exercícios errados e o próximo passo: o exercício prático da §4 do guia.

## Tabela de roteiro (uma linha por beat; o número é o do hash da URL, `index.html#N`)

Legenda de cena: `abertura` e `viagem` são telas cheias; `ex1` a `ex7` são os exercícios. "Itens" é quantos blocos da cena estão visíveis. "Mapa" é a posição do trem (0 embarque, 1 a 7 estações, 8 fim da linha). "Mochila" é o total de itens guardados.

| # | Quem fala | Fala | Cena | Itens | Mapa | Mochila | Exercício | Fonte no guia |
|---|---|---|---|---|---|---|---|---|
| 0 | Lia | Todos a bordo: hoje o trem leva os pedidos da VendaJá até o banco de análise. | abertura | 0 | 0 | 0 | | aplicação |
| 1 | Lia | Este é o seu bilhete de embarque. Confira quem viaja com você e a rota. | bilhete | 0 | 0 | 0 | | aplicação |
| 2 | Lia | Antes de partir, seis palavras. Tap é o programa que extrai; target, o que grava. | definições | 1 | 0 | 0 | | §2 Tap; §2 Target |
| 3 | Lia | Stream é o fluxo de uma entidade, como pedidos. Cada coisa que viaja é uma mensagem JSON numa linha. | definições | 2 | 0 | 0 | | §2 Stream; abertura do guia |
| 4 | Lia | O tap escreve no stdout; o target lê do stdin. O pipe liga um ao outro, e só isso os une. | definições | 3 | 0 | 0 | | abertura do guia; §3 passo 3 e 4 |
| 5 | Lia | Por que isso importa? Sem um padrão, cada par origem e destino vira um script próprio. | por que | 1 | 0 | 0 | | §1 |
| 6 | Lia | Com o Singer, quem lê escreve só o tap, quem grava escreve só o target, e qualquer par combina. | por que | 2 | 0 | 0 | | §1 |
| 7 | Prazo | Estudar protocolo agora? O relatório de vendas é sexta. | por que | 2 | 0 | 0 | | objeção |
| 8 | Lia | O Meltano roda taps e targets Singer por baixo. Quando o pipeline falhar na quinta, são estas mensagens que você vai ler. | por que | 3 | 0 | 0 | | §1 último parágrafo |
| 9 | Lia | O objetivo desta viagem, em uma frase. | objetivo | 0 | 0 | 0 | | §1; §3 |
| 10 | Lia | A rota: sete estações, na mesma ordem de uma execução de verdade. | rota (estações e faixa VendaJá da carga) | 1 | 0 | 0 | | §3 diagrama |
| 11 | Lia | Em cada estação: uma pergunta, um princípio, um item para a mochila e um exercício. | rota | 2 | 0 | 0 | | aplicação |
| 12 | Desvio | E eu sou o Desvio. Em cada estação, conto um erro real que tira o trem do trilho. | rota | 2 | 0 | 0 | | §5 |
| 13 | Lia | Com que credencial e desde quando o trem parte? | viagem → estação 1 | 0 | 1 | 0 | | §2 config.json |
| 14 | Lia | Configuração é a passagem: credencial e ponto de partida. Primeiro item para a mochila. | estação 1 | 1 | 1 | 1 | | §2 config.json |
| 15 | Lia | Na VendaJá: o tap do banco multilojas recebe a credencial de leitura e o start_date. No Git, só o config sem segredo. | estação 1 | 2 | 1 | 1 | | §2 config.json; §6 p05 |
| 16 | Desvio | Eu escrevo o start_date como 2024-01-01 00:00:00, sem fuso. De que hora eu falo? Ninguém sabe. | estação 1 | 2 | 1 | 1 | | §5.10 |
| 17 | Lia | Exercício: qual start_date vai no config.json da VendaJá? | ex1 | | 1 | 1 | ex1, múltipla escolha | §2 config.json; §2 state.json; §5.4; §5.10 |
| 18 | Lia | O que esta origem tem para levar? | viagem → estação 2 | 0 | 2 | 1 | | §2 Catálogo |
| 19 | Lia | Antes de carregar, saber o que existe: com --discover, o tap lista os streams no catálogo. | estação 2 | 1 | 2 | 2 | | §2 Catálogo; §3 passo 1 |
| 20 | Lia | Na VendaJá: o discover do banco multilojas lista pedidos, pagamentos e lojas, cada um com seu schema. | estação 2 | 2 | 2 | 2 | | §2 Catálogo (aplicação) |
| 21 | Lia | Exercício: quem escreve cada chave da metadata do catálogo? | ex2 | | 2 | 2 | ex2, classificar | §2 Metadata; §3 passo 2 |
| 22 | Lia | Quais streams embarcam, e de que jeito? | viagem → estação 3 | 0 | 3 | 2 | | §2 Metadata |
| 23 | Lia | Só viaja o que foi marcado: selected escolhe o stream; replication-method diz como ele viaja. | estação 3 | 1 | 3 | 3 | | §2 Metadata; §2 Replicação |
| 24 | Lia | Na VendaJá: pedidos e pagamentos marcados, INCREMENTAL por updated_at. Lojas sem data de atualização vão em FULL_TABLE. | estação 3 | 2 | 3 | 3 | | §2 Replicação; §5.3 |
| 25 | Desvio | Eu entrego o catálogo sem nenhum selected: true. O sync roda, termina, e não sai nenhum registro. | estação 3 | 2 | 3 | 3 | | §5.7 |
| 26 | Lia | Exercício: como trazer só os pagamentos novos ou alterados? | ex3 | | 3 | 3 | ex3, múltipla escolha | §2 Replicação; §5.3; §5.7 |
| 27 | Lia | Como a carga vai escrita para qualquer destino entender? | viagem → estação 4 | 0 | 4 | 3 | | §2 Mensagens |
| 28 | Lia | Primeiro a ficha do vagão, o SCHEMA; depois a carga, os RECORD; por fim o STATE. | estação 4 | 1 | 4 | 4 | | §2 SCHEMA, RECORD, STATE; §3 exemplo |
| 29 | Lia | Na VendaJá: o stream pedidos, com key_properties id, viaja assim, uma mensagem por linha. | estação 4 | 2 | 4 | 4 | | §2 SCHEMA; §3 exemplo (aplicação) |
| 30 | Desvio | Eu troco um campo do schema para integer sem subir a versão maior do tap. Quem lia ontem quebra hoje. | estação 4 | 2 | 4 | 4 | | §5.9 |
| 31 | Lia | Exercício: ponha as linhas do tap de pedidos na ordem certa. | ex4 | | 4 | 4 | ex4, ordenar | §2 SCHEMA; §2 Target; §3 exemplo |
| 32 | Lia | Por onde a carga corre, e por onde vai todo o resto? | viagem → estação 5 | 0 | 5 | 4 | | §3 passo 3 |
| 33 | Lia | Um trilho só para carga: no stdout, só mensagens Singer; log e métrica vão para o stderr. | estação 5 | 1 | 5 | 5 | | §3 passo 3; §2 METRIC; §5.5 |
| 34 | Lia | Na VendaJá: tap e target, cada um no seu ambiente virtual, ligados por um pipe. O código de saída diz se deu certo. | estação 5 | 2 | 5 | 5 | | §3 passo 3; §5.6; §6 p04 |
| 35 | Prazo | Dois ambientes virtuais? Instala tudo num só e pronto. É sexta. | estação 5 | 2 | 5 | 5 | | objeção |
| 36 | Lia | Num ambiente só, as dependências entram em conflito. A resposta oficial do FAQ é separar tap e target. | estação 5 | 2 | 5 | 5 | | §5.6 |
| 37 | Desvio | Eu deixo um print() de depuração no stdout. O target tenta ler minha linha como JSON e quebra. | estação 5 | 2 | 5 | 5 | | §5.5 |
| 38 | Lia | Exercício: cada linha vai para o stdout ou para o stderr? | ex5 | | 5 | 5 | ex5, classificar | §2 METRIC; §4 passo 2; §5.5 |
| 39 | Lia | O que o target faz antes de dizer que a carga chegou? | viagem → estação 6 | 0 | 6 | 5 | | §2 Target |
| 40 | Lia | Conferir antes de descarregar: validar contra o schema, gravar e só então repetir o STATE. | estação 6 | 1 | 6 | 6 | | §2 Target; §3 passo 4 |
| 41 | Lia | Na VendaJá: o target grava no banco de análise, o modelo de leitura, separado do banco onde as vendas são escritas. | estação 6 | 2 | 6 | 6 | | §6 p06 |
| 42 | Lia | Exercício: de qual saída a VendaJá guarda o state.json? | ex6 | | 6 | 6 | ex6, múltipla escolha | §3 passo 4 e 5; §5.1; §7 q2 |
| 43 | Desvio | Eu salvo o STATE direto da saída do tap. Registro um progresso que nunca chegou ao banco de análise. | ex6 | | 6 | 6 | | §5.1 |
| 44 | Lia | Amanhã, o trem parte de onde? | viagem → estação 7 | 0 | 7 | 6 | | §2 state.json |
| 45 | Lia | O recibo diz de onde partir: o último STATE repetido pelo target vira o --state da próxima execução. | estação 7 | 1 | 7 | 7 | | §2 state.json; §3 passo 5; §4 passo 3 |
| 46 | Lia | Na VendaJá: um bookmark por stream. No cluster, o state.json mora fora do pod, ou some com ele. | estação 7 | 2 | 7 | 7 | | §2 state.json; §6 p04 |
| 47 | Desvio | Eu salvo o estado cedo demais. O job cai, e os pedidos entre o estado e a queda nunca mais voltam. | estação 7 | 2 | 7 | 7 | | §5.2; §7 q5 |
| 48 | Lia | Exercício: se o job cair no meio, de que lado é melhor errar? | ex7 | | 7 | 7 | ex7, múltipla escolha | §5.2; §7 q5 |
| 49 | Lia | Fim da linha. Esta é a mochila completa da viagem. | mochila | 0 | 8 | 7 | | todas acima |
| 50 | Prazo | Sete itens até sexta? Assim o relatório de vendas não sai. | mochila | 0 | 8 | 7 | | objeção |
| 51 | Lia | Comece por três: as três mensagens, o catálogo com selected e o estado salvo da saída do target. | mochila (três em destaque) | 0 | 8 | 7 | | §2; §3; §7 q1 e q2 |
| 52 | Lia | Com os três, o pedido certo embarca, nada viaja sem querer e amanhã o trem sabe de onde partir. | mochila (três em destaque) | 0 | 8 | 7 | | §3; §5.7 |
| 53 | Lia | Seu placar e o próximo passo: rodar o exercício da seção 4 do guia, com printf e target-csv. | placar | 0 | 8 | 7 | | §4 |

## Os sete exercícios (o feedback ensina o porquê, certo ou errado)

| Exercício | Tipo | Pergunta | Resposta certa | Fonte no guia |
|---|---|---|---|---|
| ex1 | Múltipla escolha | Qual valor vai no `start_date` do `config.json` da VendaJá? | `2024-01-01T00:00:00Z` (RFC 3339 com fuso). As erradas: data sem fuso; id do último pedido (isso é estado) | §2 config.json; §5.4; §5.10 |
| ex2 | Classificar | Quem escreve cada chave da metadata: o tap ou você (ou uma ferramenta)? | Tap: `inclusion`, `valid-replication-keys`, `forced-replication-method`. Você: `selected`, `replication-method` | §2 Metadata; §3 passo 2 |
| ex3 | Múltipla escolha | Como trazer só os pagamentos novos ou alterados? | `INCREMENTAL` com `replication-key: updated_at` (e o limite: exclusões não aparecem) | §2 Replicação; §5.3; §5.7 |
| ex4 | Ordenar | Ordem das linhas que o tap de pedidos escreve | SCHEMA, RECORD, RECORD, STATE | §2 SCHEMA; §2 Target; §3 exemplo |
| ex5 | Classificar | Cada linha vai para `stdout` ou `stderr`? | `stdout`: RECORD e STATE. `stderr`: `INFO METRIC`, `print()` de depuração, aviso do target-csv | §2 METRIC; §4 passo 2; §5.5 |
| ex6 | Múltipla escolha | De qual saída guardar o `state.json`? | Do `stdout` do target, que repete o STATE depois de gravar | §3 passo 4 e 5; §5.1; §7 q2 |
| ex7 | Múltipla escolha | Se o job cair no meio, de que lado errar? | Salvar tarde: duplica, e a duplicata se trata no destino pela `key_properties` (leitura do guia, não frase da doc) | §5.2; §7 q5 |

## Fora do guia, de propósito

- Nada sobre `ACTIVATE_VERSION` nem `LOG_BASED` como fato: o guia diz que a primeira não está na especificação 0.3.0 e que a doc do Singer não detalha a segunda (§2). O exercício ex3 só cita que, para exclusões, a doc do Meltano aponta o `LOG_BASED` (§5.3).
- A regra "prefira duplicar a perder" aparece marcada como leitura do guia, como o próprio guia marca (§5.2).
