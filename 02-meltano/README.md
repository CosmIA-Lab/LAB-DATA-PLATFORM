# Ponto 2 — Meltano: o gerenciador de projetos e pipelines construído sobre taps e targets Singer

**Em uma frase:** o Meltano é um motor de integração de dados de código aberto em que o seu pipeline vira um projeto de arquivos de texto (`meltano.yml`), os extratores e carregadores são taps e targets Singer instalados como plugins, e o comando `meltano run` liga esses plugins e guarda sozinho o estado incremental entre uma execução e a próxima ([Meltano, Plugins](https://docs.meltano.com/concepts/plugins); [Meltano, Replicate Data](https://docs.meltano.com/guide/integration)).

> Data de leitura de todas as fontes: 2026-12-11. Versão do Meltano usada no teste local: **4.4.1** (a mais recente no PyPI nessa data, exigindo Python 3.10 ou mais novo). O tutorial oficial foi escrito para Meltano 3.x ou mais novo ([Getting Started, parte 1](https://docs.meltano.com/getting-started/part1)), e a página do Meltano Hub diz que seus exemplos valem para o Meltano 4.2 ([Meltano Hub, guia](https://docs.meltano.com/connectors/meltano-hub)).

---

## 1. Que problema o Meltano resolve e por que ele existe

O ponto 01 mostrou que o Singer resolve o formato das mensagens, mas deixa nas suas mãos todo o resto: criar um ambiente virtual por tap e por target, escrever `config.json`, rodar `--discover`, editar o catálogo à mão para marcar `selected`, montar o pipe e guardar o estado com `>> state.json; tail -1`. Repetir isso para dez pipelines, em três ambientes (desenvolvimento, homologação e produção), vira trabalho manual e frágil.

O Meltano existe para assumir esse trabalho. A documentação diz que ele "gerencia a configuração dos seus taps e targets", "facilita selecionar quais streams e propriedades extrair" e "mantém o estado de replicação incremental, para que execuções seguintes com o mesmo State ID continuem exatamente de onde a anterior parou" ([Replicate Data](https://docs.meltano.com/guide/integration)).

A segunda ideia é tratar o pipeline como software. "Um projeto Meltano é só um diretório no seu sistema de arquivos contendo arquivos de texto", então ele aceita controle de versão, revisão de código e CI/CD ([Meltano, Projects](https://docs.meltano.com/concepts/project)). A página de visão geral fala em "DataOps" e em configurar ferramentas como conectores Singer, Airflow e dbt "por um único plano de controle" ([Meltano at a Glance](https://docs.meltano.com/meltano-open/meltano-at-a-glance)).

Hoje existem duas edições ([Which Meltano Is Right for You?](https://docs.meltano.com/getting-started/which-meltano)):

- **Meltano Open:** "o motor de ELT baseado em Singer", código aberto (licença MIT), você cuida da infraestrutura. É o que este laboratório usa.
- **Meltano Cloud:** serviço gerenciado e pago, construído sobre o Meltano Open.

---

## 2. Conceitos centrais do Meltano (definições tiradas da documentação oficial)

### Projeto Meltano

"No centro da experiência Meltano está o seu projeto, que representa a única fonte de verdade sobre os seus pipelines de ELT": como os dados são integrados e transformados, como os pipelines são orquestrados e como os plugins são configurados. É criado com `meltano init` ([Projects](https://docs.meltano.com/concepts/project)).

### `meltano.yml` (o arquivo do projeto)

"No mínimo, um projeto Meltano precisa conter um arquivo chamado `meltano.yml`, que contém a configuração do projeto e diz ao Meltano que aquele diretório é um projeto." Nele ficam `plugins` (organizados por tipo: `extractors`, `loaders`...), `environments`, `jobs` e `schedules` ([Projects, meltano.yml](https://docs.meltano.com/concepts/project#meltano-yml-project-file)). Um projeto recém-criado tem só `default_environment`, `project_id` e três ambientes ([Getting Started, parte 1](https://docs.meltano.com/getting-started/part1)).

### `.env` e diretório `.meltano`

- **`.env`:** guarda configuração sensível ou específica do ambiente (por exemplo, tokens). Fica no `.gitignore` por padrão. O `meltano config set` decide sozinho se grava em `meltano.yml` ou em `.env` ([Projects, .env](https://docs.meltano.com/concepts/project#env)).
- **`.meltano/`:** arquivos internos que não vão para o Git: o banco de sistema `meltano.db` (SQLite), os logs de cada execução e um ambiente virtual Python por plugin em `.meltano/<tipo>/<nome>/venv/` ([Projects, .meltano directory](https://docs.meltano.com/concepts/project#meltano-directory)).

### Plugin

O Meltano monta projetos e pipelines a partir de plugins de tipos diferentes, "principalmente extratores (taps Singer), carregadores (targets Singer) e utilitários (dbt para transformação, Airflow/Dagster para orquestração e muito mais)" ([Plugins](https://docs.meltano.com/concepts/plugins)). Os tipos atuais são ([Plugins, Types](https://docs.meltano.com/concepts/plugins#types)):

- **Extractors (extratores):** "pacotes pip usados por `meltano run` ou `meltano invoke`", responsáveis por puxar dados de bancos, APIs de SaaS ou arquivos. "O Meltano suporta taps Singer: executáveis que implementam a especificação Singer."
- **Loaders (carregadores):** carregam os dados extraídos em destinos. "O Meltano suporta targets Singer."
- **Mappers:** "transformam ou manipulam dados depois da extração e antes da carga": renomear streams e propriedades, filtrar registros, mascarar dados pessoais, remover ou adicionar propriedades. "Hoje só estão disponíveis com `meltano run`."
- **Utilities (utilitários):** "todos os plugins que não são de extração e carga". O que antes era `transformers` (dbt) e `orchestrators` (Airflow, Dagster) está migrando para este tipo. Qualquer pacote pip com um executável pode virar um utilitário customizado.
- **File bundles:** pacotes de arquivos para colocar no projeto.

O tipo `transforms` está marcado como obsoleto ([Plugins, Types](https://docs.meltano.com/concepts/plugins#types)).

### Plugin descobrível, variante e plugin customizado

- **Descobrível (discoverable):** plugin cuja descrição já foi publicada no Meltano Hub e funciona "de fábrica" ([Plugins, Discoverable plugins](https://docs.meltano.com/concepts/plugins#discoverable-plugins)).
- **Variante:** implementações diferentes do mesmo conector (por exemplo, vários `target-postgres`). Cada plugin descobrível tem uma variante padrão, e você escolhe outra com `--variant` ([Plugins, Variants](https://docs.meltano.com/concepts/plugins#variants)).
- **Customizado:** plugin cuja descrição você mesmo escreve (`namespace`, `pip_url`, `executable`, `capabilities`, `settings`), com `meltano add --custom` ou `--from-ref` ([Plugins, Custom plugins](https://docs.meltano.com/concepts/plugins#custom-plugins)).
- **Herança:** o mesmo pacote usado várias vezes com configurações diferentes, por exemplo `tap-postgres--billing` herdando de `tap-postgres` com `inherit_from` ([Projects, Inheriting plugin definitions](https://docs.meltano.com/concepts/project#inheriting-plugin-definitions)).

### Lock file (arquivo de trava do plugin)

Ao adicionar um plugin do Hub, a definição completa é gravada em `plugins/<tipo>/<nome>--<variante>.lock`, para que a definição fique "estável e versionada". Execuções seguintes leem desse arquivo. Plugins customizados e herdados não ganham lock file ([Plugins, Lock artifacts](https://docs.meltano.com/concepts/plugins#lock-artifacts)).

### Meltano Hub

"O Meltano Hub é o índice central de plugins que o Meltano consegue instalar e configurar de fábrica. Quando você roda `meltano add`, o Meltano procura o plugin no Hub, baixa a definição e a escreve no seu projeto" ([Meltano Hub, guia](https://docs.meltano.com/connectors/meltano-hub)). O site anuncia conectores para "600+ fontes e destinos" e organiza os plugins em Extractors, Loaders, Mappers, Utilities e Files ([hub.meltano.com](https://hub.meltano.com/)).

### Environments (ambientes)

"Ambientes permitem definir camadas próprias de configuração dentro do projeto", para rodar os mesmos comandos contra vários ambientes "passando uma única variável de ambiente ou opção de linha de comando", sem precisar trocar entre vários arquivos `.env` ([Environments](https://docs.meltano.com/concepts/environments)). Cada ambiente pode sobrescrever `config` e `select` de cada plugin, definir variáveis em `env` e um `state_id_suffix`. O `meltano init` já cria `dev`, `staging` e `prod`, com `default_environment: dev` ([Getting Started, parte 1](https://docs.meltano.com/getting-started/part1)).

### Extras de extrator: `select`, `metadata`, `schema`, `catalog`, `state`

São as configurações que o Meltano usa para **gerar o catálogo Singer por você** ([Plugins, Extractors, Extras](https://docs.meltano.com/concepts/plugins#extractors)):

- `select`: regras de quais streams e propriedades extrair, com curingas e `!` para excluir. Se nenhuma regra existir, vale `*.*` (tudo) ([Replicate Data, Selecting streams](https://docs.meltano.com/guide/integration#selecting-streams-and-properties-for-extraction)).
- `metadata`: metadata Singer por stream, por exemplo `replication-method` e `replication-key`.
- `schema`: sobrescreve ou acrescenta trechos do JSON Schema descoberto.
- `catalog`: caminho de um catálogo pronto; quando definido, a descoberta é pulada e `select`, `schema` e `metadata` **não** são aplicados.
- `state`: caminho de um arquivo de estado para usar com `meltano el`.

### `meltano run`

"Roda um conjunto de blocos de comando em série", da esquerda para a direita; "uma falha em qualquer bloco aborta a execução inteira". Pares extrator e carregador são ligados automaticamente, e mappers e comandos de utilitários podem entrar no meio, como em `meltano run tap-gitlab target-postgres dbt-postgres:run` ([CLI, run](https://docs.meltano.com/reference/command-line-interface#run)).

### State ID e state backend

- **State ID:** com um ambiente ativo, o `meltano run` gera um identificador por par extrator e carregador no formato `<ambiente>:<tap>-to-<target>`, com um sufixo opcional. Nomes de mapper não entram no ID ([CLI, run](https://docs.meltano.com/reference/command-line-interface#run)).
- **State backend:** onde esse estado é guardado. O padrão é `systemdb` (o banco de sistema do projeto). Também há sistema de arquivos local (`file://`), Amazon S3 e compatíveis (`s3://`), Azure Blob Storage (`azure://`) e Google Cloud Storage (`gs://`), configurados pela opção `state_backend.uri` ([State Backends](https://docs.meltano.com/concepts/state_backends)).

---

## 3. Como o Meltano funciona: do `meltano.yml` ao estado salvo

O diagrama mostra o que acontece num `meltano run tap-csv target-jsonl` com o ambiente `dev` ativo.

```mermaid
flowchart LR
    HUB["Meltano Hub ou arquivo --from-ref"] -->|"meltano add: baixa a definição do plugin"| LOCK["plugins/*.lock e meltano.yml"]
    LOCK --> RUN["meltano run tap-csv target-jsonl"]
    CFG["meltano.yml, .env, variáveis de ambiente e o ambiente ativo"] --> RUN

    RUN -->|"1. busca o estado do State ID dev:tap-csv-to-target-jsonl"| SB[("state backend: systemdb, file, s3, azure ou gs")]
    RUN -->|"2. gera config, catálogo filtrado por select e state.json"| TAP["tap Singer no próprio venv em .meltano/extractors"]
    TAP -->|"mensagens SCHEMA, RECORD, STATE"| MAP["mapper opcional, por exemplo mascarar e-mail"]
    MAP --> TGT["target Singer no próprio venv em .meltano/loaders"]
    TGT --> DEST[("destino: arquivo JSONL, Postgres, Snowflake")]
    TGT -->|"STATE depois de gravar os dados"| RUN
    RUN -->|"3. grava o estado novo"| SB
```

Passo a passo, com a fonte de cada etapa:

1. **Instalação dos plugins.** `meltano add` procura a definição no Hub, grava no `meltano.yml`, cria o lock file e instala o pacote pip num ambiente virtual dedicado em `.meltano/<tipo>s/<nome>/venv` ([CLI, add](https://docs.meltano.com/reference/command-line-interface#add)). Isso é o "um venv por tap e por target" que a doc do Singer recomenda, agora automático.
2. **Resolução da configuração.** O `meltano run` monta a configuração de cada plugin olhando, nesta ordem, o ambiente do processo, o `.env`, o banco de sistema e o `meltano.yml`, e por fim o valor padrão ([Replicate Data, Plugin configuration](https://docs.meltano.com/guide/integration#plugin-configuration)).
3. **Geração do catálogo.** Muitos taps esperam um catálogo. Como esses arquivos "podem ser muito grandes e ficam desatualizados", o Meltano roda o discovery e aplica na hora as regras de `select`, `metadata` e `schema` ([Replicate Data, Extractor catalog generation](https://docs.meltano.com/guide/integration#extractor-catalog-generation)). Os arquivos gerados ficam em `.meltano/run/elt/<state_id>/<run_id>/` (`tap.config.json`, `tap.properties.json`, `state.json`) ([Projects, .meltano directory](https://docs.meltano.com/concepts/project#meltano-directory)).
4. **Leitura do estado.** O Meltano busca no state backend o estado da execução **completa** mais recente daquele State ID. Se uma execução anterior abortou no meio, os estados parciais são mesclados com o último estado completo, para o pipeline continuar de onde parou ([Replicate Data, Internal State Merge Logic](https://docs.meltano.com/guide/integration#internal-state-merge-logic)).
5. **Execução e gravação do estado.** O tap emite mensagens Singer, o target grava e devolve o STATE, e o Meltano grava esse estado no backend. Isso funciona porque os targets Singer devem emitir STATE "só depois de persistir os dados" ([Replicate Data](https://docs.meltano.com/guide/integration#internal-state-merge-logic), citando o [CONFIG_AND_STATE.md do Singer](https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md)).

### Como o Meltano gerencia o estado incremental

Este é o ponto que mais muda em relação ao Singer puro:

| O que acontece | No Singer puro (ponto 01) | No Meltano |
|---|---|---|
| Onde fica o estado | um `state.json` que você mantém | no state backend, por State ID ([State Backends](https://docs.meltano.com/concepts/state_backends)) |
| Como o tap recebe o estado | você passa `--state state.json` | o `meltano run` busca e passa sozinho ([Replicate Data](https://docs.meltano.com/guide/integration#incremental-replication-state)) |
| Como o estado é salvo | `>> state.json` e `tail -1` | automático ao fim de cada par extrator e carregador |
| Execução interrompida | depende do último STATE que você salvou | estados parciais são mesclados ao último completo |
| Recomeçar do zero | apagar ou trocar o `state.json` | `meltano run --full-refresh ...` ou `meltano state clear <state_id>` ([CLI, state](https://docs.meltano.com/reference/command-line-interface#state)) |
| Execuções simultâneas | sem proteção | lock por State ID; `--force` ignora um job conflitante ([State Backends, Locking](https://docs.meltano.com/concepts/state_backends#locking); [CLI, run](https://docs.meltano.com/reference/command-line-interface#run)) |

Opções do `meltano run` que mexem no estado ([CLI, run](https://docs.meltano.com/reference/command-line-interface#run)):

- `--full-refresh`: ignora o estado anterior, mas grava o novo estado no fim;
- `--no-state-update`: não grava estado nesta execução;
- `--state-id-suffix`: acrescenta um sufixo ao State ID gerado;
- `--state-strategy`: `auto` (padrão), `merge` ou `overwrite`;
- `--force`: roda mesmo com outro job do mesmo ID em andamento.

E o comando `meltano state` tem os subcomandos `list`, `get`, `set`, `merge`, `clear`, `copy`, `move`, `export` e `import` ([CLI, state](https://docs.meltano.com/reference/command-line-interface#state)). No Meltano 4, `meltano state get` passou a imprimir JSON compacto numa linha, pronto para `meltano state set`; o formato antigo, indentado, sai com `--format=pretty`.

Os métodos de replicação são os do Singer, configurados pela chave `replication-method` na metadata ([Replicate Data, Replication methods](https://docs.meltano.com/guide/integration#replication-methods)):

- **`LOG_BASED`:** lê os logs binários do banco e pega inclusões, alterações **e exclusões**; nem todo banco e nem todo extrator suportam.
- **`INCREMENTAL`** (baseado em chave): usa uma coluna como `updated_at` ou um `id` crescente; pega inclusões e alterações, **não** exclusões.
- **`FULL_TABLE`:** extrai todos os registros em toda execução.

Extratores de APIs de SaaS normalmente já vêm com o método fixo por stream; extratores de banco costumam deixar você escolher por tabela.

---

## 4. Mão na massa: CSV local para arquivo JSONL com `meltano run`

Objetivo: criar um projeto, adicionar um extrator (`tap-csv`) e um carregador (`target-jsonl`), rodar o pipeline, ver as mensagens Singer por baixo e inspecionar o estado guardado. Escolhi `tap-csv` no lugar do `tap-github` do tutorial oficial porque não precisa de token. Todos os comandos abaixo foram rodados numa máquina Linux em 2026-12-11 com Meltano 4.4.1; as saídas mostradas são as observadas.

### Passo 1 de 6 — Instalar o Meltano

A doc oferece `uv`, `pipx`, Docker ou `pip` num ambiente virtual limpo ([Installation](https://docs.meltano.com/meltano-open/installation)):

```bash
uv tool install meltano
# ou
pipx install "meltano"

meltano --version
```

Saída esperada: `meltano, version 4.4.1` (ou a versão mais nova que existir quando você rodar).

### Passo 2 de 6 — Criar o projeto

```bash
meltano init lab-meltano --no-usage-stats
cd lab-meltano
cat meltano.yml
```

`--no-usage-stats` desliga o envio de estatísticas anônimas ([CLI, init](https://docs.meltano.com/reference/command-line-interface#init)). Saída esperada do `cat`:

```yaml
default_environment: dev
project_id: <um identificador único>
environments:
- name: dev
- name: staging
- name: prod
send_anonymous_usage_stats: false
```

### Passo 3 de 6 — Adicionar o extrator e o carregador

```bash
meltano add tap-csv
meltano add target-jsonl
```

No Meltano 4 o tipo do plugin é detectado pelo nome (`tap-` vira extrator, `target-` vira carregador). A sintaxe antiga `meltano add extractor tap-csv` foi **removida na versão 4.0** ([Meltano Hub, guia](https://docs.meltano.com/connectors/meltano-hub)).

Saída esperada (resumida): `Added extractor 'tap-csv' to your project`, `Variant: meltanolabs (default)`, `Installed extractor 'tap-csv'`; e o mesmo para `target-jsonl` com a variante `andyh1203`. Aparecem os lock files `plugins/extractors/tap-csv--meltanolabs.lock` e `plugins/loaders/target-jsonl--andyh1203.lock`.

> **Sobre conta no Meltano Cloud:** a doc atual diz que ler definições do Hub com `meltano add` **exige uma conta no Meltano Cloud e login no CLI** com `meltano cloud auth login` ([CLI, add](https://docs.meltano.com/reference/command-line-interface#add); [Meltano Hub, guia](https://docs.meltano.com/connectors/meltano-hub)). No teste local com 4.4.1 **sem login** (`meltano cloud auth status --offline` respondeu `Not logged in to Meltano Cloud.`), o `meltano add tap-csv` funcionou e só exibiu a dica `Run 'meltano cloud auth login' to get supported plugins from Meltano Cloud`. Se na sua versão o `add` recusar sem login, use o caminho sem conta documentado, apontando para a definição pública no repositório do Hub (testado, funcionou):
>
> ```bash
> meltano add tap-csv --from-ref https://raw.githubusercontent.com/meltano/hub/main/_data/meltano/extractors/tap-csv/meltanolabs.yml
> meltano add target-jsonl --from-ref https://raw.githubusercontent.com/meltano/hub/main/_data/meltano/loaders/target-jsonl/andyh1203.yml
> ```
>
> Por esse caminho o plugin vira customizado: a definição vai inteira para o `meltano.yml` e não há lock file ([Meltano Hub, Option 1](https://docs.meltano.com/connectors/meltano-hub)).

### Passo 4 de 6 — Criar o CSV e configurar o extrator

A configuração `files` do `tap-csv` é uma lista de objetos com `entity` (nome do stream), `path` (caminho relativo ao projeto) e `keys` (colunas da chave), conforme a definição do plugin no Hub ([tap-csv no Meltano Hub](https://hub.meltano.com/extractors/tap-csv--meltanolabs)). O `target-jsonl` grava por padrão no diretório `output`, que precisa existir; o `meltano init` já o cria.

```bash
printf 'id,nome,cidade\n1,Ana,Fortaleza\n2,Bruno,Recife\n3,Carla,Natal\n' > extract/clientes.csv

meltano config set tap-csv files '[{"entity": "clientes", "path": "extract/clientes.csv", "keys": ["id"]}]'
```

No Meltano 4 o subcomando vem antes do plugin: `meltano config set <plugin> <nome> <valor>` ([CLI, config](https://docs.meltano.com/reference/command-line-interface#config)). Saída esperada: ``Extractor 'tap-csv' setting 'files' was set in `meltano.yml` ``.

### Passo 5 de 6 — Ver o Singer por baixo e rodar o pipeline

Primeiro, rode só o tap com `meltano invoke`, que executa o plugin com a configuração gerada pelo Meltano ([CLI, invoke](https://docs.meltano.com/reference/command-line-interface#invoke)):

```bash
meltano invoke tap-csv 2>/dev/null
```

Saída observada: exatamente as mensagens do ponto 01 (as linhas foram encurtadas aqui):

```
{"type":"SCHEMA","stream":"clientes","schema":{"properties":{"id":{"type":["string","null"]}, ...},"key_properties":["id"]}
{"type":"RECORD","stream":"clientes","record":{"id":"1","nome":"Ana","cidade":"Fortaleza"},"time_extracted":"..."}
{"type":"RECORD","stream":"clientes","record":{"id":"2","nome":"Bruno","cidade":"Recife"},"time_extracted":"..."}
{"type":"RECORD","stream":"clientes","record":{"id":"3","nome":"Carla","cidade":"Natal"},"time_extracted":"..."}
{"type":"STATE","value":{"bookmarks":{"clientes":{}}}}
```

Agora o pipeline completo ([Getting Started, parte 1](https://docs.meltano.com/getting-started/part1)):

```bash
meltano run tap-csv target-jsonl
cat output/clientes.jsonl
```

Trechos observados do log:

```
Environment 'dev' is active
Running job with name 'dev:tap-csv-to-target-jsonl' and run ID '...'
tap-csv  Beginning sync of 'clientes' in full_table mode
tap-csv  METRIC: {"type":"counter","metric":"record_count","value":3, ...}
Using systemdb state backend
Incremental state has been updated at ...
Run completed
```

E o arquivo gerado:

```
{"id": "1", "nome": "Ana", "cidade": "Fortaleza"}
{"id": "2", "nome": "Bruno", "cidade": "Recife"}
{"id": "3", "nome": "Carla", "cidade": "Natal"}
```

### Passo 6 de 6 — Inspecionar o estado e repetir a execução

```bash
meltano state list
meltano state get dev:tap-csv-to-target-jsonl
```

Saída observada: `dev:tap-csv-to-target-jsonl` e depois `{"singer_state":{"bookmarks":{"clientes":{}}}}`. O bookmark está vazio porque este `tap-csv` roda em `full_table` (a definição dele no Hub não declara a capacidade `state`). Para ver um bookmark com data, o tutorial oficial usa o `tap-github`, que precisa de token ([Getting Started, parte 1](https://docs.meltano.com/getting-started/part1)).

Experimente também:

```bash
meltano run tap-csv target-jsonl
wc -l output/clientes.jsonl          # observado: 6 linhas, os 3 clientes duplicados
meltano --environment=prod run tap-csv target-jsonl
meltano state list                   # observado: dev:... e prod:...
meltano run --dry-run tap-csv target-jsonl
```

O que cada resultado ensina: `full_table` mais um target que só acrescenta linhas gera duplicatas; cada ambiente tem o próprio State ID; `--dry-run` só valida e explica o que rodaria ([CLI, run](https://docs.meltano.com/reference/command-line-interface#run)).

---

## 5. Erros comuns e confusões

1. **Achar que o Meltano substitui o Singer.** Ele orquestra taps e targets Singer; os dados continuam passando como mensagens SCHEMA, RECORD e STATE ([Plugins](https://docs.meltano.com/concepts/plugins)). Quando um pipeline falha, `meltano invoke <tap>` mostra o fluxo cru, como no passo 5.

2. **Mudar o `start_date` para trás e esperar o histórico.** O bookmark do estado tem prioridade sobre o `start_date`. Para buscar dados anteriores, use `meltano run --full-refresh ...` ([Replicate Data, Start date and incremental replication](https://docs.meltano.com/guide/integration#start-date-and-incremental-replication)).

3. **Rodar sem ambiente e esperar estado.** A referência diz que, sem ambiente ativo, o `meltano run` "não gera State ID e não acompanha estado"; a mesma página também diz que o `run` "sempre exige um ambiente" ([CLI, run](https://docs.meltano.com/reference/command-line-interface#run)). As duas frases convivem na doc; na prática o `meltano init` define `default_environment: dev` e o problema some, a menos que você o remova.

4. **Trocar o nome do tap, do target ou do ambiente e "perder" o estado.** O State ID é `<ambiente>:<tap>-to-<target>`; mudar qualquer parte cria outro ID, sem histórico ([CLI, run](https://docs.meltano.com/reference/command-line-interface#run)). Para mover estado, há `meltano state copy` e `meltano state move` ([CLI, state](https://docs.meltano.com/reference/command-line-interface#state)).

5. **Usar `systemdb` em contêiner efêmero.** O banco de sistema padrão é um SQLite dentro de `.meltano/`; se o contêiner morre, o estado vai junto. A doc cria os state backends remotos justamente para "projetos rodando em ambientes efêmeros" ([State Backends](https://docs.meltano.com/concepts/state_backends)). Lembre de instalar o extra: `meltano[s3]`, `meltano[azure]` ou `meltano[gcs]`.

6. **Definir `catalog` e esperar que `select` funcione.** Com catálogo pronto, `select`, `schema` e `metadata` não são aplicados; só `select_filter` (as flags `--select` e `--exclude` do `run`) continua valendo ([Replicate Data, select vs select_filter](https://docs.meltano.com/guide/integration#select-vs-select_filter)).

7. **Exclusão que não volta.** Numa regra `select`, exclusão vence inclusão: depois de um `!*.*_url`, nenhuma regra de inclusão traz o campo de volta até você apagar a exclusão do `meltano.yml` ([Replicate Data](https://docs.meltano.com/guide/integration#selecting-streams-and-properties-for-extraction)).

8. **Copiar comando de Meltano 3 para o Meltano 4.** Mudaram: `meltano add extractor tap-x` virou `meltano add tap-x`; `meltano config <plugin> set ...` virou `meltano config set <plugin> ...`; `meltano state get` passou a imprimir JSON compacto ([Meltano Hub, guia](https://docs.meltano.com/connectors/meltano-hub); [CLI, config](https://docs.meltano.com/reference/command-line-interface#config); [CLI, state](https://docs.meltano.com/reference/command-line-interface#state)). A própria página de state backends ainda mostra um exemplo no formato antigo (`meltano config meltano state_backend.lock_timeout_seconds <valor>`) ([State Backends, Locking](https://docs.meltano.com/concepts/state_backends#locking)).

9. **Commitar `.env` ou `.meltano/`.** O `.gitignore` criado pelo `meltano init` já os exclui, porque guardam segredo e coisas específicas da máquina; o resto do projeto deve ir para o Git ([Projects, .gitignore](https://docs.meltano.com/concepts/project#gitignore)). Os lock files em `plugins/` **devem** ir para o Git ([Meltano Hub, guia](https://docs.meltano.com/connectors/meltano-hub)).

10. **Estado que não avança depois de falha.** "Alguns loaders só emitem estado quando o trabalho termina por completo"; se o pipeline cair, não haverá estado novo e a próxima execução recomeça do último completo ([Replicate Data, Internal State Merge Logic](https://docs.meltano.com/guide/integration#internal-state-merge-logic)).

---

## 6. Como o Meltano se conecta com os outros pontos do laboratório

- **Ponto 01, Singer:** o Meltano é a camada de gestão em cima do protocolo Singer. Cada passo manual do ponto 01 tem um equivalente aqui: venv por plugin vira `meltano add`; `config.json` vira `meltano config set`; `--discover` e editar o catálogo viram `select` e `metadata`; `>> state.json; tail -1` vira o state backend com State ID.
- **Ponto 03, dlt:** outra ferramenta de extração e carga. Perguntas para levar ao ponto 03: o dlt usa mensagens Singer ou um formato próprio? Onde ele guarda o estado incremental, e existe algo parecido com o State ID por ambiente? (Este guia não afirma nada sobre o dlt; a resposta deve vir da doc oficial dele.)
- **Ponto 04, Kubernetes e OKD:** existe a imagem oficial `meltano/meltano` no Docker Hub, com variantes `-slim` ([Installation, Docker](https://docs.meltano.com/meltano-open/installation)). Num pod, o `.meltano/` é efêmero, então o estado deve ir para um backend remoto como S3 ([State Backends](https://docs.meltano.com/concepts/state_backends)), e o lock por State ID evita que dois pods rodem o mesmo pipeline ao mesmo tempo ([State Backends, Locking](https://docs.meltano.com/concepts/state_backends#locking)).
- **Ponto 05, GitOps:** o projeto Meltano já nasce como "projeto de software" em arquivos de texto, com controle de versão, revisão e CI/CD ([Projects](https://docs.meltano.com/concepts/project)). Os lock files tornam a instalação reproduzível em CI e produção sem login no Hub ([Meltano Hub, guia](https://docs.meltano.com/connectors/meltano-hub)). O `meltano.yml` com `environments` é o artefato natural para um repositório GitOps.
- **Ponto 06, CQRS:** hipótese a testar lá: um `meltano run` agendado poderia alimentar um modelo de leitura (o lado "Q") a partir do banco de escrita (o lado "C"), usando mappers para remover dados pessoais no caminho ([Inline Data Mapping](https://docs.meltano.com/guide/mappers)). O contra-argumento mais forte é a latência e a consistência: um pipeline em lote com bookmark não é um barramento de eventos, e o método `INCREMENTAL` não enxerga exclusões ([Replicate Data](https://docs.meltano.com/guide/integration#key-based-incremental-replication)). O que medir no ponto 06: atraso entre a escrita e a leitura e o tratamento de exclusões.

---

## 7. Perguntas de revisão

<details>
<summary>1. Qual é a relação entre um extractor do Meltano e um tap Singer?</summary>

O extractor é um tap Singer instalado como plugin: um pacote pip, com ambiente virtual próprio e descrição (settings, capabilities) que o Meltano entende ([Plugins, Extractors](https://docs.meltano.com/concepts/plugins#extractors)).
</details>

<details>
<summary>2. Como o Meltano monta o State ID de um <code>meltano run tap-csv target-jsonl</code> no ambiente <code>prod</code>?</summary>

`prod:tap-csv-to-target-jsonl`, no formato `<ambiente>:<tap>-to-<target>`, mais um sufixo opcional; mappers não entram no ID ([CLI, run](https://docs.meltano.com/reference/command-line-interface#run)).
</details>

<details>
<summary>3. Se o último <code>meltano run</code> caiu no meio, de onde vem o estado da próxima execução?</summary>

Do último estado completo daquele State ID, mesclado com os estados parciais gravados depois dele ([Replicate Data, Internal State Merge Logic](https://docs.meltano.com/guide/integration#internal-state-merge-logic)).
</details>

<details>
<summary>4. Por que trocar o state backend de <code>systemdb</code> para S3 ao rodar em contêiner?</summary>

Porque o `systemdb` padrão é um SQLite dentro de `.meltano/` e some com o contêiner; os backends remotos existem para ambientes efêmeros ([State Backends](https://docs.meltano.com/concepts/state_backends)).
</details>

<details>
<summary>5. Você definiu o extra <code>catalog</code> e suas regras de <code>select</code> pararam de valer. Por quê?</summary>

Com catálogo pronto o Meltano pula a descoberta e não aplica `select`, `schema` nem `metadata`; só o `select_filter` (`--select`/`--exclude`) continua ([Replicate Data, select vs select_filter](https://docs.meltano.com/guide/integration#select-vs-select_filter)).
</details>

---

## 8. Fontes oficiais (todas acessadas em 2026-12-11)

Páginas de docs.meltano.com (lidas também no código-fonte da documentação, em https://github.com/meltano/meltano/tree/main/docs/docs):

- https://docs.meltano.com/
- https://docs.meltano.com/getting-started/which-meltano
- https://docs.meltano.com/getting-started/part1
- https://docs.meltano.com/meltano-open/installation
- https://docs.meltano.com/meltano-open/meltano-at-a-glance
- https://docs.meltano.com/concepts/project
- https://docs.meltano.com/concepts/plugins
- https://docs.meltano.com/concepts/environments
- https://docs.meltano.com/concepts/state_backends
- https://docs.meltano.com/guide/integration
- https://docs.meltano.com/guide/mappers
- https://docs.meltano.com/reference/command-line-interface
- https://docs.meltano.com/connectors/meltano-hub

Meltano Hub:

- https://hub.meltano.com/
- https://hub.meltano.com/singer/spec/
- https://hub.meltano.com/extractors/tap-csv--meltanolabs (definição pública em https://raw.githubusercontent.com/meltano/hub/main/_data/meltano/extractors/tap-csv/meltanolabs.yml)
- https://hub.meltano.com/loaders/target-jsonl--andyh1203 (definição pública em https://raw.githubusercontent.com/meltano/hub/main/_data/meltano/loaders/target-jsonl/andyh1203.yml)

Singer (citado na comparação):

- https://github.com/singer-io/getting-started/blob/master/docs/CONFIG_AND_STATE.md
