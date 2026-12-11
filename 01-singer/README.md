# Ponto 1 — Singer: o padrão de mensagens JSON entre extratores (taps) e carregadores (targets)

**Em uma frase:** Singer é uma especificação aberta que define como um programa que extrai dados (o *tap*) conversa com um programa que grava dados (o *target*), usando mensagens JSON uma por linha no `stdout`, para que qualquer tap funcione com qualquer target por meio de um pipe do Unix ([README do getting-started](https://github.com/singer-io/getting-started/blob/master/README.md)).

> Data de leitura de todas as fontes: 2026-12-11. A especificação lida é a **versão 0.3.0** ([SPEC.md](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md)).

---

## 1. Que problema o Singer resolve e por que ele existe

Toda empresa tem dados espalhados em bancos, APIs de SaaS, arquivos e filas. Sem um padrão, cada par "origem → destino" vira um script próprio: um para levar o Postgres ao BigQuery, outro para levar o HubSpot ao Postgres, outro para levar o HubSpot ao BigQuery. Com N origens e M destinos, isso dá N × M integrações para escrever e manter.

O Singer quebra esse produto em duas metades independentes:

- quem sabe **ler** de uma origem escreve só o tap;
- quem sabe **gravar** num destino escreve só o target;
- os dois combinam porque falam o mesmo formato.

O README oficial diz exatamente isso: o Singer é "um padrão aberto para mover dados entre bancos de dados, APIs web, arquivos, filas e praticamente qualquer outra coisa", e a especificação descreve como taps e targets se comunicam "usando um formato de dados padrão baseado em JSON sobre stdout", de modo que "taps e targets podem ser usados em qualquer combinação" ([getting-started/README.md](https://github.com/singer-io/getting-started/blob/master/README.md)).

A página principal resume a filosofia em três ideias ([singer.io](https://www.singer.io/)):

1. **Inspirado no Unix:** taps e targets se compõem com pipes, sem daemons nem plugins complexos.
2. **Baseado em JSON:** usa JSON Schema para dar tipos e estrutura mais ricos aos dados.
3. **Eficiente:** mantém estado entre execuções para permitir extração incremental.

Por que isso importa para um laboratório de plataforma de dados: o Singer é o "protocolo de fio" que o Meltano (ponto 02 deste laboratório) usa por baixo. A documentação do Meltano chama os extratores de "Singer taps" e os carregadores de "Singer targets" ([Meltano, Plugins](https://docs.meltano.com/concepts/plugins)). Entender as mensagens do Singer é o que permite depurar um pipeline do Meltano quando ele falha.

---

## 2. Conceitos centrais do Singer (definições tiradas da documentação oficial)

### Tap (o programa que extrai)

"Um *Tap* é uma aplicação que recebe um arquivo de *configuração* e um arquivo de *estado* opcional como entrada e produz um fluxo ordenado de mensagens *record*, *state* e *schema* como saída." Um tap pode ser escrito em qualquer linguagem ([SPEC.md](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md)).

### Target (o programa que carrega)

"Um Singer Target deve ler linhas do `stdin` e processar mensagens Schema, Record e State" ([RUNNING_AND_DEVELOPING.md, seção Developing a Target](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#developing-a-target)). As orientações oficiais para targets são: validar os registros contra o schema do stream; escrever as mensagens STATE no `stdout` **só depois** de processar todos os dados que vieram antes delas; e lidar com campos aninhados, achatando-os quando o destino exigir.

### Stream (o fluxo de uma entidade)

Cada mensagem RECORD e SCHEMA carrega um campo `stream` com o nome do fluxo de dados (por exemplo, `users`). Um mesmo tap pode emitir vários streams, mas cada mensagem RECORD pertence a um único stream ([SPEC.md, RECORD Message](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#record-message)).

### Mensagem RECORD (os dados)

Contém um ponto de dado. Campos ([SPEC.md](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#record-message)):

- `record` (obrigatório): um mapa JSON com o dado;
- `stream` (obrigatório): o nome do stream;
- `time_extracted` (opcional): quando o registro foi observado na origem, em formato RFC3339.

### Mensagem SCHEMA (os tipos)

Descreve os tipos dos dados do stream. Campos ([SPEC.md, SCHEMA Message](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#schema-message)):

- `schema` (obrigatório): um JSON Schema que descreve os registros do mesmo stream;
- `stream` (obrigatório): o nome do stream descrito;
- `key_properties` (obrigatório): lista de propriedades que formam a chave primária; pode ser lista vazia quando não há chave;
- `bookmark_properties` (opcional): lista das propriedades que o tap usa como marcador de progresso.

Se um RECORD chega sem um SCHEMA anterior para aquele stream, ele é tratado como sem schema ([SPEC.md](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#schema-message)).

### Mensagem STATE (o progresso)

"Mensagens STATE contêm o estado que o Tap deseja persistir." O único campo obrigatório é `value`. A semântica desse valor **não faz parte da especificação**: cada tap decide o que guarda ali ([SPEC.md, STATE Message](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#state-message)).

### Mensagem ACTIVATE_VERSION (experimental, fora da especificação 0.3.0)

A SPEC 0.3.0 lista só RECORD, SCHEMA e STATE como tipos com significado próprio, e diz que qualquer outro `type` é permitido ([SPEC.md, Output](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#output)). A página de especificação mantida pelo Meltano também fala só desses três tipos ([hub.meltano.com/singer/spec](https://hub.meltano.com/singer/spec/)). A mensagem `ACTIVATE_VERSION` aparece na biblioteca oficial `singer-python`, marcada como **EXPERIMENTAL**: ela tem os campos `stream` e `version` e serve para "streams versionados", e o próprio código avisa que os targets não deveriam precisar usar esse recurso ([singer-python, messages.py](https://github.com/singer-io/singer-python/blob/master/singer/messages.py)). Conclusão para estudo: **ACTIVATE_VERSION não está confirmada na especificação oficial 0.3.0**, apenas na biblioteca auxiliar.

### Mensagem METRIC (métricas em log, não em stdout)

A documentação de sync mode pede que o tap emita periodicamente linhas de log no formato `INFO METRIC: <json>`, com chaves `type` (`counter` ou `timer`), `metric`, `value` e `tags` ([SYNC_MODE.md, Metric Messages](https://github.com/singer-io/getting-started/blob/master/docs/SYNC_MODE.md#metric-messages)). Atenção: isso vai para o log (`stderr`), não para o fluxo de dados do `stdout` (ver a separação stdout/stderr no [SPEC.md, Output](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#output)).

### config.json (a configuração)

"O arquivo de configuração contém quaisquer parâmetros de que o Tap precisa para puxar dados da origem. Tipicamente inclui as credenciais." Precisa ser JSON com um objeto na raiz. Dois campos especiais são recomendados ([CONFIG_AND_STATE.md](https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md#config-file)):

- `start_date`: até onde voltar no primeiro sync, em RFC3339;
- `user_agent`: identificação com e-mail de contato para o dono da API.

Se a configuração mudar durante a execução (por exemplo, um token renovado), o tap deve gravar a mudança de volta no arquivo ([SPEC.md, Config](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#config)).

### state.json (o arquivo de estado)

"O estado é um mapa JSON usado para persistir informação entre invocações de um tap." O arquivo passado em `--state` tem o **mesmo formato do `value`** das mensagens STATE que o tap emite. Quando cada stream tem seu próprio estado, a convenção é uma chave `bookmarks` com um objeto por stream ([CONFIG_AND_STATE.md, State File e Bookmarks](https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md#state-file)):

```json
{
  "bookmarks": {
    "orders":    { "last_record": "2017-07-07T10:20:00Z" },
    "customers": { "last_record": 123 }
  }
}
```

### Catálogo (catalog.json) e discovery mode

**Discovery mode** é o modo em que o tap descreve os streams que suporta. Ele escreve no `stdout` uma lista de streams, chamada **catálogo**, cada um com um JSON Schema. Roda com a flag `--discover` ([DISCOVERY_MODE.md](https://github.com/singer-io/getting-started/blob/master/docs/DISCOVERY_MODE.md)).

O catálogo é um objeto com uma única chave `streams`, que aponta para uma lista. Cada item tem `stream` (nome), `tap_stream_id` (identificador único), `schema` (JSON Schema), e opcionalmente `table_name` e `metadata` ([DISCOVERY_MODE.md, The Catalog](https://github.com/singer-io/getting-started/blob/master/docs/DISCOVERY_MODE.md#the-catalog)). Alguns taps antigos usam o nome `properties.json` e a flag `--properties` no lugar de `catalog.json` e `--catalog` ([SYNC_MODE.md](https://github.com/singer-io/getting-started/blob/master/docs/SYNC_MODE.md)).

### Metadata do catálogo (seleção e método de replicação)

Cada entrada de metadata tem um `breadcrumb` (o caminho dentro do schema; vazio quando se refere ao stream inteiro) e um objeto `metadata`. As chaves que mais importam ([DISCOVERY_MODE.md, Metadata](https://github.com/singer-io/getting-started/blob/master/docs/DISCOVERY_MODE.md#metadata)):

- `selected`: `true` ou `false`; o usuário marcou o stream ou campo para replicar. Quem escreve é um sistema externo (UI, Meltano), não o tap.
- `inclusion`: `available` (pode ser selecionado), `automatic` (sempre sai) ou `unsupported` (existe na origem, mas o tap não entrega). Quem escreve é o tap.
- `replication-method`: `FULL_TABLE`, `INCREMENTAL` ou `LOG_BASED`.
- `replication-key`: o campo usado como marcador (por exemplo, `updated_at`).
- `valid-replication-keys` e `forced-replication-method`: o que o tap aceita.

### Sync mode

"Sync mode é o modo padrão de operação de um Tap": ele emite mensagens Schema, Record e State no `stdout` ([SYNC_MODE.md](https://github.com/singer-io/getting-started/blob/master/docs/SYNC_MODE.md)).

### Replicação incremental e replicação full table

Segundo a doc de sync mode ([SYNC_MODE.md, Replication Method](https://github.com/singer-io/getting-started/blob/master/docs/SYNC_MODE.md#replication-method)):

- **`INCREMENTAL`:** o tap guarda o progresso em bookmarks (ou outro mecanismo) no estado. Em cada sync, só registros novos ou atualizados são replicados.
- **`FULL_TABLE`:** o tap replica todos os registros disponíveis, desde o `start_date` da configuração, em **toda** execução.

A tabela de metadata do discovery também aceita `LOG_BASED` como valor de `replication-method` ([DISCOVERY_MODE.md](https://github.com/singer-io/getting-started/blob/master/docs/DISCOVERY_MODE.md#metadata)), mas a página de sync mode diz que os taps "podem suportar dois métodos". A documentação oficial do Singer não detalha o `LOG_BASED`; quem detalha é a doc do Meltano (ver o ponto 02).

---

## 3. Como o Singer funciona: o fluxo de uma execução

A sinopse oficial do tap é ([SPEC.md, Synopsis](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#synopsis)):

```
tap --config CONFIG [--state STATE] [--catalog CATALOG]
```

E a de discovery é ([DISCOVERY_MODE.md](https://github.com/singer-io/getting-started/blob/master/docs/DISCOVERY_MODE.md)):

```
tap --config CONFIG --discover > catalog.json
```

O diagrama abaixo junta as duas fases (descobrir e sincronizar) e o ciclo do estado entre uma execução e a próxima.

```mermaid
flowchart LR
    subgraph Descoberta["Fase 1: descobrir os streams (tap --discover)"]
        CFG1[config.json] --> TAPD[tap em discovery mode]
        TAPD --> CAT[catalog.json com schemas e metadata]
    end

    CAT -->|"usuário marca selected e replication-method"| CATSEL[catalog.json editado]

    subgraph Sync["Fase 2: sincronizar (tap | target)"]
        CFG2[config.json] --> TAP[tap em sync mode]
        CATSEL --> TAP
        ST[state.json da execução anterior] --> TAP
        TAP -->|"stdout: SCHEMA, RECORD, STATE (uma linha JSON cada)"| PIPE(("pipe do Unix"))
        PIPE --> TGT[target]
        TCFG[target_config.json] --> TGT
        TGT --> DEST[(destino: CSV, banco, planilha)]
        TAP -.->|"stderr: logs e INFO METRIC"| LOG[log]
    end

    TGT -->|"stdout: valor do STATE depois de gravar os dados"| OUT[state.json acumulado]
    OUT -->|"tail -1 guarda só o último estado"| ST
```

Como ler o diagrama, passo a passo:

1. **Descobrir.** O tap, com só a configuração, lista os streams e seus schemas no catálogo ([DISCOVERY_MODE.md](https://github.com/singer-io/getting-started/blob/master/docs/DISCOVERY_MODE.md)).
2. **Selecionar.** Você (ou uma ferramenta) edita a metadata do catálogo para escolher streams, campos e método de replicação ([RUNNING_AND_DEVELOPING.md, passo 5](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#running-a-singer-tap)).
3. **Sincronizar.** O tap escreve mensagens JSON no `stdout`, uma por linha; logs vão para o `stderr`; sucesso termina com código de saída zero, falha com código diferente de zero ([SPEC.md, Output](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#output)).
4. **Carregar.** O target lê do `stdin`, valida, grava no destino e, quando já processou todos os dados anteriores a um STATE, repete esse estado no próprio `stdout` ([RUNNING_AND_DEVELOPING.md, Guidelines](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#guidelines)).
5. **Guardar o estado.** O comando oficial acumula a saída do target num arquivo e mantém só a última linha:

```bash
~/.virtualenvs/<tap-foo>/bin/<tap-foo> --config tap_config.json --catalog catalog.json | ~/.virtualenvs/<target-bar>/bin/<target-bar> --config target_config.json >> state.json

tail -1 state.json > state.json.tmp && mv state.json.tmp state.json
```

(comando copiado de [RUNNING_AND_DEVELOPING.md, Running a Singer Tap with a Singer Target](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#running-a-singer-tap-with-a-singer-target)).

Por que o estado sai do **target** e não do tap: o target só repete o STATE depois de gravar os dados que vieram antes dele. Assim, o estado salvo nunca aponta para um ponto além do que realmente chegou ao destino. A doc resume: "o processo do Target na maioria dos casos não guarda o estado em lugar nenhum; só o repete de volta no stdout" ([RUNNING_AND_DEVELOPING.md](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#guidelines)).

Exemplo completo de fluxo, copiado da especificação ([SPEC.md, Example](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#example)):

```
{"type": "SCHEMA", "stream": "users", "key_properties": ["id"], "schema": {"required": ["id"], "type": "object", "properties": {"id": {"type": "integer"}}}}
{"type": "RECORD", "stream": "users", "record": {"id": 1, "name": "Chris"}}
{"type": "RECORD", "stream": "users", "record": {"id": 2, "name": "Mike"}}
{"type": "SCHEMA", "stream": "locations", "key_properties": ["id"], "schema": {"required": ["id"], "type": "object", "properties": {"id": {"type": "integer"}}}}
{"type": "RECORD", "stream": "locations", "record": {"id": 1, "name": "Philadelphia"}}
{"type": "STATE", "value": {"users": 2, "locations": 1}}
```

---

## 4. Mão na massa: um tap feito com `printf` ligado ao target-csv

Objetivo do exercício: ver com os próprios olhos as três mensagens (SCHEMA, RECORD, STATE) passando por um pipe, um target gravando um CSV e o estado voltando para um arquivo. Não precisa de conta em nenhuma API.

Por que esse caminho: a doc oficial mostra que "um Tap é só um programa que escreve no stdout seguindo a spec" e que o primeiro tap pode ser escrito na linha de comando com `printf` ([RUNNING_AND_DEVELOPING.md, Hello, world](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#hello-world)). O target escolhido é o `target-csv`, mantido na organização oficial `singer-io` ([target-csv](https://github.com/singer-io/target-csv)).

### Passo 1 de 4 — Instalar o target-csv num ambiente virtual próprio

A doc recomenda um ambiente virtual por tap e por target para não haver conflito de dependências ([RUNNING_AND_DEVELOPING.md](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#running-singer-with-python); [FAQ.md](https://github.com/singer-io/getting-started/blob/master/docs/FAQ.md)). Comandos do README do target-csv:

```bash
python3 -m venv ~/.virtualenvs/target-csv
source ~/.virtualenvs/target-csv/bin/activate
pip install target-csv
deactivate
```

> **Atenção, versão do Python (observado em teste local em 2026-12-11, não está na doc oficial):** o `target-csv` publicado é a versão 0.3.0, que fixa `singer-python==2.1.4` e `jsonschema==2.6.0` ([setup.py](https://github.com/singer-io/target-csv/blob/master/setup.py)). Em Python 3.12 ele falhou de duas formas: `ModuleNotFoundError: No module named 'pkg_resources'` (o ambiente não tinha setuptools) e, depois de instalar setuptools, `AttributeError: module 'collections' has no attribute 'MutableMapping'` (essa classe saiu do módulo `collections` no Python 3.10). Funcionou em **Python 3.9 com setuptools instalado**. A doc oficial do Singer ainda cita Python 3.5.2 ([RUNNING_AND_DEVELOPING.md](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#running-singer-with-python)). Se a sua máquina só tem Python 3.12, uma saída testada (ferramenta `uv`, **fora da doc do Singer**) foi:
>
> ```bash
> uv venv ~/.virtualenvs/target-csv --python 3.9
> VIRTUAL_ENV=~/.virtualenvs/target-csv uv pip install target-csv "setuptools<81"
> ```

### Passo 2 de 4 — Rodar o "Hello, world" da doc ligado ao target

O comando `printf` abaixo é o da doc oficial, só trocando o target de exemplo (`target-gsheet`) pelo `target-csv`:

```bash
mkdir -p ~/lab-singer && cd ~/lab-singer
printf '{"type":"SCHEMA", "stream":"hello","key_properties":[],"schema":{"type":"object", "properties":{"value":{"type":"string"}}}}\n{"type":"RECORD","stream":"hello","schema":"hello","record":{"value":"world"}}\n' | ~/.virtualenvs/target-csv/bin/target-csv
```

**Saída esperada:** um arquivo `hello-<timestamp>.csv` no diretório atual (o README do target-csv documenta o padrão `<stream>-{timestamp}.csv`, [target-csv README](https://github.com/singer-io/target-csv)). No teste local o arquivo se chamou `hello-20261211T090517.csv` e continha:

```
value
world
```

No `stderr` também apareceu a linha `INFO Sending version information to singer.io. To disable sending anonymous usage data, set the config parameter "disable_collection" to true` (observado no teste; para desligar, passe um config com `-c`, opção documentada no [README do target-csv](https://github.com/singer-io/target-csv)).

### Passo 3 de 4 — Acrescentar uma mensagem STATE e guardar o estado

Agora o "tap" de `printf` também emite um STATE, no formato de bookmarks da doc ([CONFIG_AND_STATE.md](https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md#bookmarks)). A saída do target é capturada com o padrão oficial `>> state.json` e `tail -1`:

```bash
echo '{"disable_collection": true}' > target_config.json

printf '{"type":"SCHEMA","stream":"hello","key_properties":[],"schema":{"type":"object","properties":{"value":{"type":"string"}}}}\n{"type":"RECORD","stream":"hello","record":{"value":"world"}}\n{"type":"STATE","value":{"bookmarks":{"hello":{"last_record":1}}}}\n' \
  | ~/.virtualenvs/target-csv/bin/target-csv -c target_config.json >> state.json

tail -1 state.json > state.json.tmp && mv state.json.tmp state.json
cat state.json
```

**Saída esperada** (observada no teste local):

```
{"bookmarks": {"hello": {"last_record": 1}}}
```

Repare que o target devolveu **só o `value`** do STATE, não a mensagem inteira. É exatamente o formato que a spec exige para o arquivo passado em `--state` na próxima execução ([SPEC.md, State](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#state)).

### Passo 4 de 4 — Ligar com um tap real (opcional)

Com um tap de verdade, o roteiro oficial é: instalar o tap no próprio ambiente virtual, preencher `tap_config.json`, rodar `--discover > catalog.json`, marcar `selected` na metadata e rodar o pipe ([RUNNING_AND_DEVELOPING.md, Running a Singer Tap](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#running-a-singer-tap)). A página inicial mostra o par `tap-exchangeratesapi | target-csv` ([singer.io](https://www.singer.io/)). Não testei esse tap neste estudo; se ele depende hoje de chave de API **não está confirmado na doc oficial**.

---

## 5. Erros comuns e confusões

1. **Achar que o estado é do target.** Quem define o conteúdo do estado é o tap; o target só o repete depois de gravar os dados ([RUNNING_AND_DEVELOPING.md, Guidelines](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#guidelines)). Se você salvar o STATE direto da saída do tap, pode registrar um progresso que nunca chegou ao destino.

2. **Salvar o estado cedo demais ou tarde demais.** A doc é explícita: "jobs interrompidos que salvam estado cedo demais terão dados faltando; os que salvam tarde demais aumentam as linhas duplicadas". E "quando um estado é escrito, nenhum dado anterior a ele será sincronizado" ([CONFIG_AND_STATE.md, Things to keep in mind](https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md#things-to-keep-in-mind)). Leitura deste guia (não é frase da doc): o desenho favorece duplicar em vez de perder, então trate duplicatas no destino usando `key_properties`.

3. **Esperar que incremental pegue registros apagados.** Bookmark por `updated_at` só enxerga o que foi criado ou alterado. Endpoints que não filtram nem devolvem timestamp de atualização "não suportam salvar estado" ([CONFIG_AND_STATE.md](https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md#things-to-keep-in-mind)). Para exclusões, a doc do Meltano aponta o método `LOG_BASED` (ver ponto 02).

4. **Confundir `start_date` com estado.** O `start_date` da configuração vale no primeiro sync; depois, o que manda é o bookmark do `state.json` ([CONFIG_AND_STATE.md](https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md#config-file)). Mudar o `start_date` para trás e rodar com o mesmo estado não traz o histórico.

5. **Misturar log com dado no `stdout`.** Tudo que não for mensagem Singer deve ir para o `stderr` ([SPEC.md, Output](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#output)). Um `print()` de depuração no `stdout` quebra o target, que tenta ler aquela linha como JSON.

6. **Instalar tap e target no mesmo ambiente Python.** Gera conflito de dependências; a resposta oficial do FAQ é usar ambientes virtuais separados ([FAQ.md](https://github.com/singer-io/getting-started/blob/master/docs/FAQ.md)).

7. **Esquecer que o catálogo decide o que sai.** Pela doc, streams não devem vir selecionados por padrão ([SYNC_MODE.md, Stream/Field Selection](https://github.com/singer-io/getting-started/blob/master/docs/SYNC_MODE.md#streamfield-selection)). Rodar um tap com catálogo sem nenhum `selected: true` pode resultar em execução que termina sem nenhum registro. Taps antigos procuram `"selected": true` direto no schema, um formato marcado como DEPRECATED ([SYNC_MODE.md, Legacy Stream/Field Selection](https://github.com/singer-io/getting-started/blob/master/docs/SYNC_MODE.md#legacy-streamfield-selection-deprecated)).

8. **Tratar ACTIVATE_VERSION como parte da spec.** Ela só existe como recurso experimental na `singer-python` ([messages.py](https://github.com/singer-io/singer-python/blob/master/singer/messages.py)); a SPEC 0.3.0 não a define.

9. **Tornar o schema mais restritivo sem subir a versão maior.** Adicionar `additionalProperties: false` ou trocar um tipo para `integer` pode quebrar quem usa o tap; a doc pede SemVer e versão MAJOR nesses casos ([BEST_PRACTICES.md, Schemas](https://github.com/singer-io/getting-started/blob/master/docs/BEST_PRACTICES.md#schemas); [SPEC.md, Versioning](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#versioning)).

10. **Datas sem fuso.** `2017-01-01 00:00:00` é o exemplo "ruim" da doc; use RFC3339 com fuso, de preferência UTC ([BEST_PRACTICES.md, Dates](https://github.com/singer-io/getting-started/blob/master/docs/BEST_PRACTICES.md#dates)).

Uma boa prática que evita bug sutil em fontes que mudam durante a extração é o **"signpost"**: fixar, antes de começar, um valor máximo de bookmark (por exemplo, o horário atual em UTC) e nunca salvar bookmark além dele, para não pular registros alterados no meio da execução ([BEST_PRACTICES.md, Parent-Child Relationships, item 2](https://github.com/singer-io/getting-started/blob/master/docs/BEST_PRACTICES.md#parent-child-relationships)).

---

## 6. Como o Singer se conecta com os outros pontos do laboratório

- **Ponto 01, Singer (este):** define o contrato de mensagens. Tudo que vem depois ou usa esse contrato, ou se compara a ele.
- **Ponto 02, Meltano:** é um orquestrador de taps e targets Singer. Ele gera o catálogo a partir de regras declaradas, instala cada plugin no próprio ambiente virtual e guarda o estado sozinho, identificado por um State ID, em vez do `>> state.json; tail -1` manual ([Meltano, Replicate Data](https://docs.meltano.com/guide/integration); [Meltano, Plugins](https://docs.meltano.com/concepts/plugins)). Ou seja: o Meltano automatiza exatamente os passos 1 a 5 da seção 3.
- **Ponto 03, dlt:** outro jeito de fazer extração e carga. Pergunta para levar ao ponto 03: onde o dlt guarda o equivalente ao `state.json` e ao catálogo, e se ele aceita ou produz mensagens Singer. (Este guia não afirma nada sobre o dlt; a resposta deve vir da doc oficial dele.)
- **Ponto 04, Kubernetes e OKD:** um tap e um target são processos que leem configuração de arquivo e terminam com código de saída zero ou diferente de zero ([SPEC.md, Output](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#output)). Isso encaixa num Job de contêiner. O ponto delicado é o estado: num pod efêmero, o `state.json` some com o pod se não for guardado fora dele.
- **Ponto 05, GitOps:** `config.json` sem segredo e o catálogo editado são arquivos de texto versionáveis; as credenciais não. A recomendação de fixar versões exatas de dependências ([BEST_PRACTICES.md, Dependency Versioning](https://github.com/singer-io/getting-started/blob/master/docs/BEST_PRACTICES.md#dependency-versioning)) é o mesmo princípio de reprodutibilidade que o GitOps cobra.
- **Ponto 06, CQRS:** o Singer é um fluxo unidirecional de mensagens de uma origem para um destino. Hipótese a testar no ponto 06: um target pode alimentar um modelo de leitura (o lado "Q") a partir do banco de escrita (o lado "C"). O contra-argumento a medir lá é a latência: um pipeline em lote com bookmark não é um barramento de eventos em tempo real.

---

## 7. Perguntas de revisão

<details>
<summary>1. Quais são os três tipos de mensagem com significado na especificação Singer 0.3.0, e qual campo é obrigatório em todas elas?</summary>

SCHEMA, RECORD e STATE. Toda mensagem precisa do atributo `type`; SCHEMA e RECORD também exigem `stream` ([SPEC.md, Output](https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md#output)).
</details>

<details>
<summary>2. Por que o estado salvo para a próxima execução vem da saída do target, e não da saída do tap?</summary>

Porque o target só repete um STATE depois de processar todos os dados que vieram antes dele. Assim o estado salvo nunca passa à frente do que foi gravado no destino ([RUNNING_AND_DEVELOPING.md, Guidelines](https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md#guidelines)).
</details>

<details>
<summary>3. Qual a diferença prática entre replicação INCREMENTAL e FULL_TABLE numa execução repetida?</summary>

INCREMENTAL usa o bookmark do estado e só traz registros novos ou alterados; FULL_TABLE traz tudo desde o `start_date` em toda execução ([SYNC_MODE.md, Replication Method](https://github.com/singer-io/getting-started/blob/master/docs/SYNC_MODE.md#replication-method)).
</details>

<details>
<summary>4. Para que serve o discovery mode e o que o catálogo contém?</summary>

Serve para o tap descrever os streams que suporta. O catálogo é um objeto com a chave `streams`; cada stream tem `stream`, `tap_stream_id`, `schema` e, opcionalmente, `metadata` com `selected`, `inclusion` e `replication-method` ([DISCOVERY_MODE.md](https://github.com/singer-io/getting-started/blob/master/docs/DISCOVERY_MODE.md#the-catalog)).
</details>

<details>
<summary>5. Um tap salvou o estado antes de gravar os registros e o job caiu no meio. O que acontece na próxima execução?</summary>

Os registros entre o estado salvo e a queda ficam faltando, porque nenhum dado anterior ao estado volta a ser sincronizado ([CONFIG_AND_STATE.md, Things to keep in mind](https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md#things-to-keep-in-mind)).
</details>

---

## 8. Fontes oficiais (todas acessadas em 2026-12-11)

- https://www.singer.io/
- https://github.com/singer-io/getting-started (README.md)
- https://github.com/singer-io/getting-started/blob/master/docs/SPEC.md
- https://github.com/singer-io/getting-started/blob/master/docs/RUNNING_AND_DEVELOPING.md
- https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md
- https://github.com/singer-io/getting-started/blob/master/docs/DISCOVERY_MODE.md
- https://github.com/singer-io/getting-started/blob/master/docs/SYNC_MODE.md
- https://github.com/singer-io/getting-started/blob/master/docs/BEST_PRACTICES.md
- https://github.com/singer-io/getting-started/blob/master/docs/FAQ.md
- https://github.com/singer-io/singer-python/blob/master/singer/messages.py
- https://github.com/singer-io/target-csv (README.md e setup.py)
- https://hub.meltano.com/singer/spec/
- https://docs.meltano.com/concepts/plugins
- https://docs.meltano.com/guide/integration
