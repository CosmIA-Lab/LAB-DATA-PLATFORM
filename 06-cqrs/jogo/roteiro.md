# Roteiro do jogo de autoestudo do ponto 06: CQRS

Fonte única do conteúdo: `06-cqrs/README.md`. Cada fala factual cita a seção do README de onde veio (coluna "Fonte no README"). Falas sem fonte são de condução (perguntas, transições) ou aplicação ao caso fictício VendaJá.

## Metáfora: o livro do cartório e o quadro da praça

Uma cidade onde todo pedido de mudança passa pelo **balcão**, é decidido no **cartório**, lavrado no **livro de registros** (só se acrescenta, nunca se apaga), passado a limpo pelo **copista** no **quadro da praça**, onde o passante lê. Depois a rota visita o **relógio da praça** (o quadro atrasa), o **livro relido** (o quadro estragado se refaz relendo o livro) e a **vila vizinha** (vila pequena não precisa de copista). Destino: o **mirante**, onde se abre a mochila.

Justificativa em uma linha: o fato anda pela cidade na mesma ordem em que anda no CQRS (comando → write model → evento → projeção → read model ← consulta), e as três últimas paradas são os efeitos que só existem porque o quadro é cópia do livro (atraso, reconstrução, custo).

| Lugar na cidade | Peça do CQRS |
|---|---|
| Balcão | Comando (command) |
| Cartório | Write model (modelo de escrita) |
| Livro de registros | Evento em log append-only (event sourcing, opcional) |
| Mesa do copista e marcador de página | Projeção e checkpoint |
| Quadro da praça e o passante | Read model (modelo de leitura) e consulta (query) |
| Relógio da praça | Consistência eventual |
| Livro relido | Replay (reconstrução do read model) |
| Vila vizinha | Quando não usar CQRS |
| Mirante | Mochila completa e "comece por três" |

## Elenco

| Personagem | Papel | Como fala |
|---|---|---|
| **Lia, a escrivã** | Guia | Faz a pergunta de cada parada e nomeia o princípio. |
| **Atalho** | Antagonista | Conta em primeira pessoa tropeços reais descritos no README (ler o read model para validar comando; projeção não idempotente; leitura desatualizada mostrada como verdade; efeito externo no replay; CQRS no sistema inteiro). |
| **Sexta-feira** | Pressão | A objeção real de prazo: "O relatório é sexta." |

## Paradas (8) e exercícios (8)

| Parada | Pergunta-guia | Princípio | Mochila | Exercício |
|---|---|---|---|---|
| 1 Balcão | Como se pede uma mudança? | Peça como tarefa de negócio; o pedido pode ser recusado. | Comando com nome de tarefa | Múltipla escolha: o comando bem escrito |
| 2 Cartório | Quem decide se o pedido vale? | A regra decide com o write model, nunca com o read model. | Write model com versão (concorrência otimista) | Múltipla escolha: onde conferir o reembolso |
| 3 Livro | O que fica escrito, e pode ser apagado? | Grave o que aconteceu, em ordem, sem sobrescrever. | Evento em log append-only | Múltipla escolha: o que CQRS exige |
| 4 Copista | Como o fato chega ao quadro sem ser contado duas vezes? | Projeção idempotente: read model e checkpoint na mesma transação. | Projeção com checkpoint | Múltipla escolha: o pod cai no meio da projeção |
| 5 Quadro | Como responder rápido sem passar pelo cartório? | A consulta só lê, numa tabela já montada para a pergunta. | Read model desnormalizado | Classificar: comando ou consulta |
| 6 Relógio | Quanto atrás o quadro pode estar? | A leitura pode estar atrasada; conte com isso e não decida com ela. | Janela de consistência eventual | Ordenar: caminho de um pagamento |
| 7 Livro relido | E se o quadro estragar? | O read model é descartável: refaça relendo o log. | Replay | Múltipla escolha: o que o `replace` devolve |
| 8 Vila vizinha | Esta parte precisa mesmo de CQRS? | CQRS só no bounded context que pede. | Teste do "precisa mesmo?" | Classificar: CRUD, Reporting Database ou CQRS |

"Comece por três" (final): projeção idempotente (parada 4), conte com o atraso e não decida com a leitura (parada 6), precisa mesmo? (parada 8). Cada uma desarma um tropeço do Atalho: contar duas vezes, leitura atrasada como verdade, CQRS onde não precisava.

## Tabela de roteiro (uma linha por beat)

Legenda: **Cena** = id da cena no `index.html`; **Revela** = itens que aparecem; **Mapa** = posição do envelope (0 portão, 1 a 8 paradas, 9 mirante); **Mochila** = total de itens após o beat.

| # | Quem fala | Fala | Cena | Revela | Mapa | Mochila | Exercício | Fonte no README |
|---|---|---|---|---|---|---|---|---|
| 0 | Lia | Uma cidade onde todo pedido passa por um cartório e aparece num quadro na praça. | open | título, ilustração, botão de começar | 0 | 0 | | Em uma frase |
| 1 | Lia | Antes de partir, confira o seu bilhete de embarque e o caso que vamos usar. | ticket | bilhete (quem, guia, rota, destino, tesouro) e VendaJá | 0 | 0 | | (condução) |
| 2 | Lia | Primeiro, as palavras de que a rota depende. De onde vem o nome? | defs | CQS, CQRS | 0 | 0 | | A origem |
| 3 | Lia | Dois pedidos: o comando muda, a consulta só lê. E o evento registra o que mudou. | defs | comando, consulta, evento | 0 | 0 | | Conceitos centrais |
| 4 | Lia | E os dois modelos, ligados pela projeção, com um atraso entre eles. | defs | write model, read model, projeção, consistência eventual | 0 | 0 | | Conceitos centrais |
| 5 | Lia | Por que importa? Um modelo só para escrever e ler acaba fazendo as duas coisas mal. | why | card Fowler | 0 | 0 | | O problema |
| 6 | Lia | E a leitura costuma ter duas ou mais ordens de grandeza a mais de transações. | why | card Azure (sintomas), card Young | 0 | 0 | | O problema |
| 7 | Lia | Na VendaJá, o checkout e o relatório disputam o mesmo banco multilojas. | why | card VendaJá | 0 | 0 | | O problema (aplicado) |
| 8 | Sexta-feira | O relatório é sexta. Não dá para rodar a consulta pesada no banco do checkout mesmo? | why | | 0 | 0 | | (objeção) |
| 9 | Lia | Dá, e é esse o problema: consulta complexa pesa no banco e disputa locks com a escrita. | why | | 0 | 0 | | O problema (Azure) |
| 10 | Lia | O objetivo desta jornada, em uma frase. | goal | objetivo | 0 | 0 | | (condução) |
| 11 | Lia | Três vozes vão te acompanhar. Eu faço a pergunta de cada parada e dou nome ao princípio. | goal | elenco | 0 | 0 | | (condução) |
| 12 | Atalho | Eu sou o Atalho. Cada tropeço que eu contar está descrito no guia, e eu cometi todos. | goal | | 0 | 0 | | Erros comuns |
| 13 | Sexta-feira | E eu sou a Sexta-feira. Quando algo parecer demais, eu lembro do prazo. | goal | | 0 | 0 | | (condução) |
| 14 | Lia | A rota: cada lugar da cidade é uma peça do CQRS, na ordem em que o dado anda. | route | tabela lugar → peça | 0 | 0 | | Como funciona |
| 15 | Lia | Parada 1, o balcão: como se pede uma mudança? | p1 | pergunta | 1 | 0 | | (condução) |
| 16 | Lia | Princípio: peça como tarefa de negócio, e aceite que o pedido pode ser recusado. | p1 | princípio, ferramenta | 1 | 1 | | Conceitos centrais (Command) |
| 17 | Lia | Na VendaJá: o webhook do gateway vira o comando ConfirmarPagamento, não um UPDATE na tabela. | p1 | Na VendaJá | 1 | 1 | | Conceitos centrais (aplicado) |
| 18 | Lia | Exercício da parada 1: escolha o comando bem escrito. | x1 | exercício | 1 | 1 | Múltipla escolha | Conceitos centrais |
| 19 | Lia | Parada 2, o cartório: quem decide se o pedido vale? | p2 | pergunta | 2 | 1 | | (condução) |
| 20 | Lia | Princípio: a regra decide com o write model, nunca com o read model. | p2 | princípio, ferramenta | 2 | 2 | | Erros comuns; Conceitos centrais |
| 21 | Atalho | Eu validei o saque lendo a tabela de saldos do read model. Ela estava atrasada. | p2 | | 2 | 2 | | Erros comuns ("Ler o read model para validar um comando") |
| 22 | Lia | Na VendaJá: o reembolso relê os eventos do pedido, e a versão barra o reembolso em dobro. | p2 | Na VendaJá | 2 | 2 | | Mão na massa, passo 6 (aplicado) |
| 23 | Lia | Exercício da parada 2: onde o handler confere se o pedido já foi reembolsado? | x2 | exercício | 2 | 2 | Múltipla escolha | Erros comuns; Revisão 3 |
| 24 | Lia | Parada 3, o livro de registros: o que fica escrito, e pode ser apagado? | p3 | pergunta | 3 | 2 | | (condução) |
| 25 | Lia | Princípio: grave o que aconteceu, em ordem, sem sobrescrever. | p3 | princípio, ferramenta | 3 | 3 | | Conceitos centrais (Event sourcing); Onde a analogia quebra |
| 26 | Lia | Na VendaJá: PagamentoAprovado entra no fim do log, e o status atual se calcula relendo. | p3 | Na VendaJá | 3 | 3 | | Mão na massa (aplicado) |
| 27 | Lia | Exercício da parada 3: o que é obrigatório para fazer CQRS? | x3 | exercício | 3 | 3 | Múltipla escolha | Por que CQRS não exige event sourcing; Erros comuns |
| 28 | Lia | Parada 4, a mesa do copista: como o fato chega ao quadro sem ser contado duas vezes? | p4 | pergunta | 4 | 3 | | (condução) |
| 29 | Lia | Princípio: projeção idempotente. Read model e checkpoint mudam na mesma transação. | p4 | princípio, ferramenta | 4 | 4 | | Mão na massa; Revisão 4 |
| 30 | Atalho | Processei o mesmo evento duas vezes, e o read model divergiu do log. | p4 | | 4 | 4 | | Erros comuns ("Projeção não idempotente") |
| 31 | Lia | Na VendaJá: o checkpoint é o bookmark da mensagem STATE do Singer, até onde já processei. | p4 | Na VendaJá | 4 | 4 | | Ponte (Checkpoint); Conexões, ponto 01 |
| 32 | Lia | Exercício da parada 4: o pod cai no meio da projeção. O que acontece quando ele volta? | x4 | exercício | 4 | 4 | Múltipla escolha | Mão na massa, passo 5 |
| 33 | Lia | Parada 5, o quadro da praça: como responder rápido sem passar pelo cartório? | p5 | pergunta | 5 | 4 | | (condução) |
| 34 | Lia | Princípio: a consulta só lê, numa tabela já montada para a pergunta. | p5 | princípio, ferramenta | 5 | 5 | | Conceitos centrais (Query, Read model) |
| 35 | Lia | Na VendaJá: o banco de análise já guarda a receita somada por loja e por dia. | p5 | Na VendaJá | 5 | 5 | | Ponte (Onde a analogia vale) |
| 36 | Lia | Exercício da parada 5: classifique cada pedido como comando ou consulta. | x5 | exercício | 5 | 5 | Classificar | A origem (CQS) |
| 37 | Lia | Parada 6, o relógio da praça: quanto atrás o quadro pode estar? | p6 | pergunta | 6 | 5 | | (condução) |
| 38 | Lia | Princípio: a leitura pode estar atrasada. Conte com isso e não decida com ela. | p6 | princípio, ferramenta | 6 | 6 | | Conceitos centrais (Consistência eventual) |
| 39 | Atalho | Respondi "nenhuma venda" com cinco eventos já gravados. A projeção nem tinha rodado. | p6 | | 6 | 6 | | Mão na massa, passo 2 |
| 40 | Sexta-feira | O relatório é sexta. Não dá para esperar a projeção alcançar. | p6 | | 6 | 6 | | (objeção) |
| 41 | Lia | Então meça a janela: o intervalo do pipeline diz quanto o relatório pode estar atrás. | p6 | Na VendaJá | 6 | 6 | | Ponte (Consistência eventual); Conexões, ponto 02 |
| 42 | Lia | Exercício da parada 6: ordene o caminho de um pagamento, do webhook ao relatório. | x6 | exercício | 6 | 6 | Ordenar | Como funciona |
| 43 | Lia | Parada 7, o livro relido: e se o quadro da praça estragar? | p7 | pergunta | 7 | 6 | | (condução) |
| 44 | Lia | Princípio: o read model é descartável. Apague e refaça relendo o log desde o início. | p7 | princípio, ferramenta | 7 | 7 | | Conceitos centrais (Materialized view); Mão na massa, passo 7 |
| 45 | Atalho | No replay, reenviei os avisos de pagamento. O sistema de fora não sabia que era replay. | p7 | | 7 | 7 | | Erros comuns ("Efeitos externos durante o replay", Fowler) |
| 46 | Lia | Na VendaJá: com cópia por cursor, refazer traz o estado de hoje, não a história. | p7 | Na VendaJá | 7 | 7 | | Onde a analogia quebra (Transacionalidade e replay) |
| 47 | Lia | Exercício da parada 7: o banco de análise corrompeu. O que o replace devolve? | x7 | exercício | 7 | 7 | Múltipla escolha | Onde a analogia quebra |
| 48 | Lia | Parada 8, a vila vizinha: esta parte do sistema precisa mesmo de CQRS? | p8 | pergunta | 8 | 7 | | (condução) |
| 49 | Lia | Princípio: CQRS só no bounded context que pede, nunca no sistema inteiro. | p8 | princípio, ferramenta | 8 | 8 | | O alerta de Fowler; Erros comuns |
| 50 | Atalho | Pus CQRS em toda a VendaJá, até no cadastro de categorias. Só ganhei complexidade. | p8 | | 8 | 8 | | Erros comuns ("Aplicar no sistema inteiro"); O alerta de Fowler |
| 51 | Lia | Na VendaJá: o banco de análise abastecido por ELT é um Reporting Database, não CQRS completo. | p8 | Na VendaJá | 8 | 8 | | Ponte (Conclusão honesta) |
| 52 | Lia | Exercício da parada 8: para cada parte da VendaJá, o que cabe? | x8 | exercício | 8 | 8 | Classificar | Sinais a favor e contra |
| 53 | Lia | Chegamos ao mirante. Esta é a sua mochila completa. | bag | 8 ferramentas | 9 | 8 | | (condução) |
| 54 | Sexta-feira | Oito ferramentas? O relatório é sexta. É coisa demais. | bag | | 9 | 8 | | (objeção) |
| 55 | Lia | Comece por três. Cada uma desarma um tropeço do Atalho. | bag | destaque das 3 | 9 | 8 | | Erros comuns; Quando usar |
| 56 | Lia | Agora explique em voz alta: comando, write model, evento, projeção, read model, consulta. | bag | placar e botões de recomeço | 9 | 8 | | Como funciona |

## Exercícios: gabarito e porquê

| Parada | Tipo | Resposta certa | Por que (fonte no README) |
|---|---|---|---|
| 1 | Múltipla escolha | `ReembolsarPedido(812, motivo)` | Tarefa de negócio, como o "Book hotel room" do Azure; UPDATE cru é o "Set ReservationStatus" desaconselhado; listar é consulta. (Conceitos centrais) |
| 2 | Múltipla escolha | Nos eventos do pedido no write model | O read model pode estar atrasado; no laboratório, o saque relê os eventos. (Erros comuns; Revisão 3) |
| 3 | Múltipla escolha | Nenhum dos três (event sourcing, fila, dois bancos) | CQRS Journey: "neither one necessarily implies the other"; Azure: mensageria "isn't a requirement"; CQRS básico com banco compartilhado. (Por que CQRS não exige event sourcing; Erros comuns) |
| 4 | Múltipla escolha | Reaplica o evento e a receita conta duas vezes | Checkpoint ficou para trás; por isso read model e checkpoint na mesma transação. (Mão na massa, passo 5) |
| 5 | Classificar | Webhook e cancelamento = comando; painel, API e BI = consulta | CQS de Meyer: comando muda estado, consulta não tem efeito colateral. (A origem) |
| 6 | Ordenar | validar → gravar evento → projeção lê após checkpoint → atualiza receita e checkpoint → SELECT | Entre gravar e projetar fica a janela de consistência eventual. (Como funciona) |
| 7 | Múltipla escolha | O estado de hoje das tabelas | "Um replace refaz o destino a partir do estado de hoje, não da história." (Onde a analogia quebra) |
| 8 | Classificar | Categorias e "Sobre a loja" = CRUD; relatório de madrugada = Reporting Database; checkout disputado = candidato a CQRS | Sinais contra (CRUD basta), ReportingDatabase de Fowler, sinais a favor (colaborativo, cargas diferentes). (Quando usar CQRS e quando não usar) |

## Notas de fidelidade

- O briefing diz que "o banco de análise é o modelo de leitura". O README conclui que um banco analítico abastecido por ELT é materialized view ou Reporting Database e que chamá-lo de CQRS "é exagero". O jogo trata o banco de análise como read model nas paradas 4 a 7 e, na parada 8, mostra a conclusão honesta do README, sem contradizê-lo.
- Nomes de comandos, eventos e tabelas da VendaJá (`ConfirmarPagamento`, `PagamentoAprovado`, `receita_por_loja_por_dia`, pedido 812) são do caso fictício, não do README.
- "De hora em hora" vem do README ("Um ELT em lote roda de hora em hora ou de madrugada").
