# Roteiro do jogo de autoestudo do ponto 03: o trem dos pedidos (dlt, data load tool)

Jogo para o Alan estudar sozinho o dlt usando o caso fictício VendaJá. Fonte única do conteúdo: [`../README.md`](../README.md). Toda fala factual cita a seção do README de onde veio (coluna "Fonte no README"). A coluna "Fala" traz o texto exato que aparece no jogo.

## Metáfora: um trem de carga que leva os pedidos da VendaJá até o banco de análise

**Por que o trem:** um trem de carga passa pelas estações numa ordem fixa, igual ao `pipeline.run()`: embarca a carga ainda bruta (extract), separa os vagões no pátio de triagem (normalize, que desmonta listas em tabelas filhas) e descarrega no armazém (load); nas viagens de todo dia, a agulha escolhe o trilho (modo de escrita), o maquinista anota na caderneta até onde já levou (cursor incremental), o armazém troca a caixa de mesma etiqueta em vez de empilhar outra (merge) e o trem dorme numa garagem que apaga tudo à noite (state restaurado do destino no cluster).

| Estação no mapa | Conceito do dlt | Pergunta da estação | Princípio | Ferramenta que vai para a mochila |
|---|---|---|---|---|
| Partida | definições, por que importa, objetivo | (bilhete de embarque) | | |
| 1 Embarque | extract | De onde vêm os dados e o que embarca? | Extrair tudo para o disco antes de mexer | Source e resource |
| 2 Pátio de triagem | normalize | Qual é o formato desses dados? | O schema nasce dos dados | Tabela filha e `_dlt_parent_id` |
| 3 Armazém | load | Como a carga chega inteira ao destino? | Carga registrada é carga confiável | `_dlt_loads` com `status = 0` |
| 4 Agulha | write disposition | Meu dado muda ou não? | Escolher o trilho pela pergunta "meu dado muda?" | `write_disposition` |
| 5 Caderneta do maquinista | carga incremental | Como trazer só o que mudou? | Um cursor lembra até onde você foi | `dlt.sources.incremental("updated_at")` |
| 6 Etiqueta | merge | Como atualizar o pedido sem duplicar? | Uma chave para cada registro | `merge` com `primary_key` |
| 7 Garagem no cluster | state | Se o contêiner perder o disco, de onde o pipeline continua? | A memória do pipeline mora no destino | O mesmo `pipeline_name` e segredo em variável de ambiente |
| Destino | banco de análise da VendaJá (modelo de leitura) | | | mochila completa, "comece por três" |

## Elenco

| Personagem | Papel | Como fala |
|---|---|---|
| **Lia, a maquinista** (guia) | Faz a pergunta de cada estação, nomeia o princípio e explica o porquê de cada resposta. | Frases curtas, sempre ligadas a uma seção do README. |
| **Gremlin da carga** (antagonista) | Conta em primeira pessoa um erro real que o README descreve: append duplicando pedidos, `max_table_nesting=0` sumindo com a tabela filha, mesmo nome para pipeline e dataset no DuckDB, incremental declarado dentro de `params` (DEPRECATED), `replace` curto zerando o state, `pipeline_name` trocado entre execuções, state usado como banco. | Primeira pessoa, debochado. Nenhuma falha inventada. |
| **Prazo** (pressão) | A objeção real: "o relatório de vendas é sexta". Empurra atalhos (recarregar tudo com `replace`, pular ferramentas). | Impaciente; a Lia responde com o que a doc recomenda. |

## Bilhete de embarque, definições, por que importa e objetivo

- **Bilhete:** passageiro Alan, estudando sozinho; guia Lia, a maquinista; rota de 7 estações na ordem em que o dlt trabalha; destino o banco de análise da VendaJá; tesouro 7 ferramentas na mochila e 7 exercícios.
- **Definições de que a rota depende:** dlt (data load tool), pipeline, destino e dataset, schema do dlt, banco de análise da VendaJá (modelo de leitura).
- **Por que importa:** dado de API chega aninhado; rodar de novo no modo padrão duplica; o contêiner perde o disco a cada execução.
- **Objetivo em uma frase:** explicar como o dlt extrai, normaliza e carrega os pedidos da VendaJá e montar uma carga incremental com merge que não duplica pedido.

## Tabela de roteiro (uma linha por fala)

Legenda das colunas: **#** é o número da fala, que também vai no endereço da página (`index.html#23`); **Cena** é o quadro principal; **Itens revelados** é quantos blocos da cena estão visíveis; **Mapa** é a posição do trem (0 = Partida, 1 a 7 = estações, 8 = Destino); **Mochila** é o total de ferramentas guardadas; **Exercício** é o código do exercício da estação.

| # | Quem fala | Fala | Cena | Itens revelados | Mapa | Mochila | Exercício | Fonte no README |
|---|---|---|---|---|---|---|---|---|
| 0 | Lia | O trem dos pedidos da VendaJá vai partir. Toque para começar. | abertura (trem chegando) | 0 | 0 | 0 | | |
| 1 | Lia | Antes de partir: o seu bilhete de embarque. | bilhete | 1 | 0 | 0 | | |
| 2 | Lia | Cinco palavras de que a rota depende. | definições | 0 | 0 | 0 | | |
| 3 | Lia | dlt: uma biblioteca Python que você importa no script. Não é serviço nem framework. | definições | 1 | 0 | 0 | | Em uma frase; Que problema o dlt resolve |
| 4 | Lia | Pipeline: leva os dados do seu código Python até um destino. | definições | 2 | 0 | 0 | | Conceitos centrais (Pipeline) |
| 5 | Lia | Destino e dataset: onde as tabelas vão morar. | definições | 3 | 0 | 0 | | Conceitos centrais (Destination, Dataset) |
| 6 | Lia | Schema do dlt: o formato que o dlt descobre olhando os dados. | definições | 4 | 0 | 0 | | Conceitos centrais (Schema do dlt) |
| 7 | Lia | Banco de análise: a cópia da VendaJá só para leitura, o modelo de leitura. | definições | 5 | 0 | 0 | | Como o dlt se conecta (06 CQRS) |
| 8 | Lia | Por que isso importa? Dado de API chega aninhado: o pedido traz a lista de itens dentro. | por que importa | 1 | 0 | 0 | | Que problema o dlt resolve; Como o dlt transforma JSON aninhado |
| 9 | Gremlin | Eu sou o Gremlin da carga. Rode duas vezes no modo padrão e eu dobro as suas vendas. | por que importa | 2 | 0 | 0 | | Erros comuns 1 |
| 10 | Lia | E o pipeline roda num contêiner que perde o disco a cada execução. | por que importa | 3 | 0 | 0 | | Erros comuns 3 |
| 11 | Prazo | O relatório de vendas é sexta. Precisa mesmo de tudo isso? | por que importa | 3 | 0 | 0 | | (objeção de pressão) |
| 12 | Lia | Precisa do certo, na ordem certa. Uma estação de cada vez. | por que importa | 3 | 0 | 0 | | |
| 13 | Lia | Objetivo: explicar o dlt e montar, na VendaJá, uma carga incremental que não duplica pedido. | objetivo | 1 | 0 | 0 | | Mão na massa (objetivo) |
| 14 | Lia | A rota segue a ordem do pipeline.run(): extract, normalize, load. | rota | 1 | 0 | 0 | | Como o dlt funciona |
| 15 | Lia | Depois vêm as viagens de todo dia: modo de escrita, incremental, merge e state. | rota | 2 | 0 | 0 | | Conceitos centrais; Mão na massa |
| 16 | Lia | Em cada estação: uma pergunta, um princípio, uma ferramenta para a mochila e um exercício. | rota | 3 | 0 | 0 | | |
| 17 | Lia | Estação 1, Embarque. De onde vêm os dados e o que embarca? | chegada à estação 1 | 0 | 1 | 0 | | |
| 18 | Lia | O extract copia tudo da fonte para o disco, num load package com load_id. | estação 1 | 1 | 1 | 0 | | Como o dlt funciona (1. Extract) |
| 19 | Lia | Para a mochila: source e resource. | estação 1 | 2 | 1 | 1 | | Conceitos centrais (Source, Resource) |
| 20 | Lia | Na VendaJá: a API da plataforma é a source; pedidos, pagamentos e lojas são resources. | estação 1 | 3 | 1 | 1 | | Conceitos centrais (Source, Resource) |
| 21 | Lia | Exercício da estação 1: classifique as peças do pipeline da VendaJá. | exercício | | 1 | 1 | E1 classificar | Conceitos centrais (Source, Resource, Destination) |
| 22 | Lia | Estação 2, Pátio de triagem. Qual é o formato desses dados? | chegada à estação 2 | 0 | 2 | 1 | | |
| 23 | Lia | O normalize descobre o schema e desmonta o que está aninhado. | estação 2 | 1 | 2 | 1 | | Como o dlt funciona (2. Normalize) |
| 24 | Lia | Para a mochila: tabela filha e _dlt_parent_id. Dicionário vira coluna com __; lista vira tabela. | estação 2 | 2 | 2 | 2 | | Como o dlt transforma JSON aninhado |
| 25 | Lia | Na VendaJá: a lista de itens vira pedidos__itens. Pedido sem itens não gera linha filha. | estação 2 | 3 | 2 | 2 | | Mão na massa (Passo 3) |
| 26 | Gremlin | Pus max_table_nesting=0 no resource. Os itens viraram JSON e a tabela pedidos__itens nem nasceu. | estação 2 | 3 | 2 | 2 | | Como o dlt transforma JSON aninhado (max_table_nesting) |
| 27 | Lia | max_table_nesting limita a profundidade. A doc diz que 2 ou 3 costuma dar o schema mais legível. | estação 2 | 3 | 2 | 2 | | Como o dlt transforma JSON aninhado |
| 28 | Lia | Valor que muda de tipo vira variant column, como __v_text. Não é erro. | estação 2 | 3 | 2 | 2 | | Conceitos centrais (Evolução de schema); Erros comuns 6 |
| 29 | Lia | Exercício da estação 2: qual coluna liga o item ao pedido? | exercício | | 2 | 2 | E2 múltipla escolha | Como o dlt transforma JSON aninhado |
| 30 | Lia | Estação 3, Armazém. Como a carga chega inteira ao destino? | chegada à estação 3 | 0 | 3 | 2 | | |
| 31 | Lia | O load migra o schema no destino e carrega em pedaços, os load jobs. | estação 3 | 1 | 3 | 2 | | Como o dlt funciona (3. Load) |
| 32 | Lia | Caiu a conexão no meio? Rodar de novo é seguro: o dlt continua os jobs do pacote atual. | estação 3 | 2 | 3 | 2 | | Como o dlt funciona (3. Load) |
| 33 | Lia | Para a mochila: _dlt_loads, onde status 0 quer dizer carga completa. | estação 3 | 3 | 3 | 3 | | Conceitos centrais (Load package e load_id) |
| 34 | Lia | Na VendaJá: o modelo de leitura só usa linhas de cargas com status 0. | estação 3 | 4 | 3 | 3 | | Como o dlt se conecta (06 CQRS) |
| 35 | Gremlin | Dei ao pipeline e ao dataset o mesmo nome. O DuckDB não distinguiu e lançou Binder Error. | estação 3 | 4 | 3 | 3 | | Erros comuns 5 |
| 36 | Lia | Exercício da estação 3: ponha a viagem do pedido em ordem. | exercício | | 3 | 3 | E3 ordenar | Como o dlt funciona (diagrama e etapas 1 a 3) |
| 37 | Lia | Estação 4, Agulha. Meu dado muda ou não? | chegada à estação 4 | 0 | 4 | 3 | | Erros comuns 1 |
| 38 | Lia | Três trilhos: append acrescenta, replace substitui tudo, merge mescla pela chave. | estação 4 | 1 | 4 | 3 | | Conceitos centrais (Write disposition) |
| 39 | Gremlin | Rodei duas vezes no modo padrão, o append. O relatório mostrou o dobro de pedidos. | estação 4 | 1 | 4 | 3 | | Erros comuns 1 |
| 40 | Lia | Para a mochila: write_disposition, escolhido pela pergunta "meu dado muda?". | estação 4 | 2 | 4 | 4 | | Erros comuns 1 |
| 41 | Lia | Na VendaJá: pedido e pagamento mudam de status, então merge. Log de auditoria só cresce: append com incremental. | estação 4 | 3 | 4 | 4 | | Erros comuns 1 |
| 42 | Lia | Exercício da estação 4: qual trilho para cada tabela da VendaJá? | exercício | | 4 | 4 | E4 classificar | Erros comuns 1 |
| 43 | Lia | Estação 5, Caderneta do maquinista. Como trazer só o que mudou? | chegada à estação 5 | 0 | 5 | 4 | | |
| 44 | Lia | O incremental guarda o maior updated_at visto e filtra o que já veio. | estação 5 | 1 | 5 | 4 | | Conceitos centrais (Incremental) |
| 45 | Lia | Para a mochila: dlt.sources.incremental com o cursor updated_at. | estação 5 | 2 | 5 | 5 | | Mão na massa (Passo 2) |
| 46 | Lia | Na VendaJá: na 2ª carga, o pedido 1 veio igual e foi descartado. Só 2 linhas normalizadas. | estação 5 | 3 | 5 | 5 | | Mão na massa (Passo 4) |
| 47 | Lia | Na 3ª execução nada mudou: 0 load packages. O filtro é inclusivo e deduplica. | estação 5 | 4 | 5 | 5 | | Mão na massa (Passo 4) |
| 48 | Gremlin | Copiei do tutorial o incremental dentro de params, "since": {"type": "incremental"}. Está DEPRECATED. | estação 5 | 4 | 5 | 5 | | Erros comuns 7 |
| 49 | Lia | Na REST API source, use o placeholder {incremental.start_value} com a seção incremental. | estação 5 | 4 | 5 | 5 | | Erros comuns 7 |
| 50 | Lia | Exercício da estação 5: qual é o start_value da 2ª execução? | exercício | | 5 | 5 | E5 múltipla escolha | Mão na massa (Passo 2 e 4) |
| 51 | Lia | Estação 6, Etiqueta. Como atualizar o pedido sem duplicar? | chegada à estação 6 | 0 | 6 | 5 | | |
| 52 | Lia | merge com primary_key: o dlt acha o registro pela chave e mescla. | estação 6 | 1 | 6 | 5 | | Mão na massa (Passo 2); Conceitos centrais (Write disposition) |
| 53 | Lia | O padrão é delete-insert: staging, deduplica, apaga a mesma chave, insere. | estação 6 | 2 | 6 | 5 | | Mão na massa (Passo 2) |
| 54 | Lia | Para a mochila: write_disposition="merge" com primary_key="id". | estação 6 | 3 | 6 | 6 | | Mão na massa (Passo 2) |
| 55 | Lia | Na VendaJá: o pedido 2 virou pago e o pedido 4 entrou. 4 linhas, não 6. | estação 6 | 4 | 6 | 6 | | Mão na massa (Passo 4) |
| 56 | Prazo | Põe replace e recarrega tudo de uma vez. O relatório é sexta. | estação 6 | 4 | 6 | 6 | | (objeção de pressão) |
| 57 | Gremlin | Fiz isso. A forma curta do replace zerou o state e o incremental voltou ao initial_value. | estação 6 | 4 | 6 | 6 | | Erros comuns 2 |
| 58 | Lia | Para recarregar tudo, a doc recomenda refresh: drop_data, drop_resources ou drop_sources. | estação 6 | 4 | 6 | 6 | | Erros comuns 2 |
| 59 | Lia | Exercício da estação 6: quantas linhas a tabela pedidos tem no fim? | exercício | | 6 | 6 | E6 múltipla escolha | Mão na massa (Passo 4); Perguntas de revisão 2 |
| 60 | Lia | Estação 7, Garagem no cluster. Se o contêiner perder o disco, de onde continua? | chegada à estação 7 | 0 | 7 | 6 | | |
| 61 | Lia | O state vive no diretório local e também no destino, na tabela _dlt_pipeline_state. | estação 7 | 1 | 7 | 6 | | Conceitos centrais (State) |
| 62 | Lia | Disco vazio? O dlt restaura o state pelo nome do pipeline, pelo destino e pelo dataset. | estação 7 | 2 | 7 | 6 | | Erros comuns 3 |
| 63 | Lia | Para a mochila: o mesmo pipeline_name sempre, e segredo em variável de ambiente. | estação 7 | 3 | 7 | 7 | | Erros comuns 3; Como o dlt se conecta (04 Kubernetes e OKD) |
| 64 | Lia | Na VendaJá: o contêiner sobe pelo GitOps, começa sem disco, e o state volta do banco de análise. | estação 7 | 4 | 7 | 7 | | Como o dlt se conecta (04 e 05) |
| 65 | Gremlin | Troquei o pipeline_name entre uma execução e outra. A ligação com o state quebrou. | estação 7 | 4 | 7 | 7 | | Erros comuns 3 |
| 66 | Gremlin | E guardei no state a lista de todos os pedidos já vistos. Milhões. | estação 7 | 4 | 7 | 7 | | Erros comuns 4 |
| 67 | Lia | O state é para pouco: a doc sugere listas de até uns 100 mil itens. Para mais, consulte os dados carregados. | estação 7 | 4 | 7 | 7 | | Erros comuns 4 |
| 68 | Lia | Exercício da estação 7: o state volta ou a ligação quebra? | exercício | | 7 | 7 | E7 classificar | Erros comuns 3; Conceitos centrais (State) |
| 69 | Lia | Destino: o banco de análise da VendaJá. | chegada ao destino | 0 | 8 | 7 | | |
| 70 | Lia | A mochila completa: sete ferramentas, na ordem da viagem. | mochila | 0 | 8 | 7 | | |
| 71 | Prazo | Sete ferramentas? O relatório é sexta. | mochila | 0 | 8 | 7 | | (objeção de pressão) |
| 72 | Lia | Comece por três. | mochila (três destacadas) | 0 | 8 | 7 | | |
| 73 | Lia | Incremental com updated_at, merge com primary_key e o mesmo pipeline_name. Sem eles, o relatório duplica ou recomeça. | mochila (três destacadas) | 0 | 8 | 7 | | Mão na massa (Passo 2); Erros comuns 1 a 3 |
| 74 | Lia | Agora explique em voz alta e rode o Passo 2 do guia com os pedidos da VendaJá. | mochila (três destacadas, botões finais) | 0 | 8 | 7 | | Mão na massa |

## Exercícios (um por estação, o feedback ensina o porquê)

| Código | Fala | Tipo | Pergunta | Resposta certa | Porquê (resumo) | Fonte no README |
|---|---|---|---|---|---|---|
| E1 | 21 | classificar | Na VendaJá, o que é cada peça do pipeline: source, resource ou destino? | API da plataforma = source; endpoint de pedidos e de pagamentos = resource; banco de análise = destino | Se os endpoints são os resources, a API é a source; o destino é onde o dlt cria o schema e carrega | Conceitos centrais |
| E2 | 29 | múltipla escolha | Na tabela `pedidos__itens`, qual coluna liga cada item ao pedido? | `_dlt_parent_id` | Aponta para o `_dlt_id` da linha mãe; `_dlt_list_idx` é a posição, `_dlt_load_id` é a carga, `_dlt_root_id` só existe com merge | Como o dlt transforma JSON aninhado; Destination tables |
| E3 | 36 | ordenar | Ponha a viagem de um pedido na ordem do `pipeline.run()` | fonte → extract → normalize → load → destino com `_dlt_loads` | O normalize só roda depois de um extract concluído; o load migra o schema e carrega | Como o dlt funciona |
| E4 | 42 | classificar | Qual trilho para cada tabela: merge com `primary_key` ou append com incremental? | pedidos, pagamentos e lojas = merge; log de auditoria = append com incremental | A pergunta de partida da doc é "meu dado muda ou não?" | Erros comuns 1 |
| E5 | 50 | múltipla escolha | Na 2ª execução, qual é o `start_value`? | o maior `updated_at` da execução anterior, guardado no state | `initial_value` só vale na 1ª execução; o cursor é campo do dado, não relógio | Mão na massa (Passo 2 e 4) |
| E6 | 59 | múltipla escolha | Carga 1 com pedidos 1, 2, 3; carga 2 com 1 igual, 2 pago, 4 novo. Quantas linhas? | 4 | Incremental descarta o 1, merge atualiza o 2 e insere o 4; 6 seria rodar de novo em append | Mão na massa (Passo 4); Perguntas de revisão 2 |
| E7 | 68 | classificar | O state volta do destino ou a ligação quebra? | contêiner novo com mesmo nome, destino e dataset = volta; senha por variável de ambiente = volta; trocar `pipeline_name` = quebra; trocar `dataset_name` = quebra | O state é identificado por nome do pipeline, destino e dataset | Erros comuns 3 |

## Final: mochila e "comece por três"

A mochila mostra as 7 ferramentas na ordem das estações. O Prazo objeta ("Sete ferramentas? O relatório é sexta.") e a Lia destaca três:

1. `dlt.sources.incremental("updated_at")` (estação 5): trazer só o que mudou.
2. `write_disposition="merge"` com `primary_key="id"` (estação 6): atualizar sem duplicar.
3. O mesmo `pipeline_name` em toda execução (estação 7): o state volta do destino quando o contêiner perde o disco.

São as três linhas do Passo 2 do README que separam um relatório certo de um relatório com pedidos duplicados ou recarregados do zero (Erros comuns 1 a 3).
