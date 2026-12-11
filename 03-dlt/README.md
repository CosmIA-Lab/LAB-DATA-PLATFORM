# Ponto 3 — dlt (data load tool)

**Em uma frase:** o dlt é uma biblioteca Python de código aberto que lê dados de fontes variadas e bagunçadas (APIs REST, bancos SQL, arquivos, listas Python), infere o schema, desmonta JSON aninhado em tabelas relacionais e carrega tudo num destino (DuckDB, Postgres, BigQuery e outros), inclusive de forma incremental.

> Todas as afirmações deste guia vêm da documentação oficial do dlt, lida em 2026-12-11. O link vai junto de cada afirmação importante. O que a documentação não confirma está marcado como **não confirmado na doc oficial**.

---

## Que problema o dlt resolve e por que ele existe

A documentação define o dlt assim: *"dlt is an open-source Python library that loads data from various, often messy data sources into well-structured datasets"* ([Getting started](https://dlthub.com/docs/intro)). A licença é Apache 2.0, e a empresa por trás dele (dltHub) vende um produto pago separado, também chamado dltHub, que adiciona plataforma gerenciada e orquestração ([dlt and dltHub](https://dlthub.com/docs/hub/getting-started/oss-and-dlthub)). Este guia trata só da biblioteca aberta.

O problema que ele ataca é o trabalho repetitivo de toda ingestão de dados:

1. **Extrair** de APIs REST, bancos SQL, armazenamento em nuvem e estruturas Python ([Getting started](https://dlthub.com/docs/intro)).
2. **Descobrir o formato** dos dados: inferir schema e tipos, normalizar e desmontar estruturas aninhadas ([Getting started](https://dlthub.com/docs/intro)).
3. **Manter o pipeline vivo** quando a fonte muda: carga incremental, evolução de schema e contratos de schema e de dados ([Getting started](https://dlthub.com/docs/intro)).
4. **Rodar em qualquer lugar onde Python roda**: Airflow, funções serverless ou outra nuvem ([Getting started](https://dlthub.com/docs/intro)).

A ideia central é que o dlt é **uma biblioteca, não um framework nem um serviço**. Você importa o pacote no seu script e chama `pipeline.run(...)`. A página de arquitetura diz que o dlt é "simplesmente um pacote Python" que roda localmente, em notebooks ou em orquestradores, e que você pode desenvolver localmente com DuckDB e trocar o destino na hora do deploy ([How dlt works](https://dlthub.com/docs/reference/explainers/how-dlt-works)).

### O que a dltHub diz sobre Singer e Meltano

A **documentação** do dlt não fala de Singer nem de Meltano. Procurei no índice oficial da documentação ([llms.txt](https://dlthub.com/docs/llms.txt)) e nas páginas lidas para este guia e não achei nenhuma menção. A comparação abaixo vem do **blog** da dltHub, que é um canal oficial da empresa, mas é texto de opinião de quem vende o produto concorrente:

- O artigo "From Singer to simplicity", de Adrian Brudaru (cofundador da dltHub, publicado em 03/06/2025), diz que a Stitch publicou a especificação Singer para extração, mas nunca liberou a parte de produção (orquestração, gestão de estado, deploy, escala, monitoramento), e que a GitLab criou o Meltano em cima do Singer para preencher essas lacunas ([blog: Singer vs dlt](https://dlthub.com/blog/singer-vs-dlt)).
- O mesmo artigo posiciona o dlt como "biblioteca Python, não framework" e traz números de produtividade sem metodologia independente: trate-os como alegação de fornecedor ([blog: Singer vs dlt](https://dlthub.com/blog/singer-vs-dlt)).
- Rodar taps Singer dentro de um pipeline dlt: **não confirmado na doc oficial**. Um estudo de caso no site da dltHub menciona isso, mas não há página de documentação com o procedimento.

A comparação técnica fica para os pontos 01 e 02, cada um com a doc oficial da sua ferramenta.

---

## Conceitos centrais do dlt, com a definição da documentação oficial

| Termo | Definição segundo a doc oficial | Fonte |
|---|---|---|
| **Source (fonte)** | Um local que guarda dados com certa estrutura, organizado em um ou mais resources. Se os endpoints de uma API são os resources, a API é a source. No código, é uma função decorada com `@dlt.source` que devolve um ou mais resources e pode definir um schema. | [Glossary](https://dlthub.com/docs/general-usage/glossary), [Source](https://dlthub.com/docs/general-usage/source) |
| **Resource (recurso)** | Um agrupamento lógico de dados dentro de uma source, com estrutura e origem parecidas (um endpoint, uma aba de planilha, uma tabela). No código, é uma função (opcionalmente assíncrona) que faz `yield` de dados, decorada com `@dlt.resource`. Por padrão, o nome do resource vira o nome da tabela. | [Glossary](https://dlthub.com/docs/general-usage/glossary), [Resource](https://dlthub.com/docs/general-usage/resource) |
| **Pipeline** | Move dados do seu código Python para um destino. Aceita sources, resources, generators, listas e qualquer iterável. É criado com `dlt.pipeline(pipeline_name=..., destination=..., dataset_name=...)`. | [Pipeline](https://dlthub.com/docs/general-usage/pipeline) |
| **Destination (destino)** | O local onde o dlt cria e mantém a versão atual do schema e carrega os dados: bancos, data lakes, bancos vetoriais ou arquivos. | [Destination](https://dlthub.com/docs/general-usage/destination) |
| **Dataset** | Grupo lógico de tabelas no destino: o `schema` num banco relacional ou uma pasta de arquivos. Se você não passar `dataset_name`, o padrão é `{pipeline_name}_dataset` nos destinos que exigem dataset. | [Pipeline](https://dlthub.com/docs/general-usage/pipeline) |
| **Schema do dlt** | Descreve a estrutura dos dados normalizados (tabelas, colunas, tipos) e dá instruções de como processar e carregar. O dlt gera o schema a partir dos dados na normalização; você influencia com **hints** (dicas) no decorador ou no `run`. Não é a mesma coisa que o "schema" do banco (o dataset). | [Schema](https://dlthub.com/docs/general-usage/schema), [Destination tables](https://dlthub.com/docs/general-usage/destination-tables) |
| **Evolução de schema** | O dlt infere o schema na primeira execução e o adapta quando a fonte muda: coluna nova é criada, mudança de tipo gera uma **variant column** (por exemplo `inventory_nr__v_text`), coluna removida simplesmente para de receber dados. | [Schema evolution](https://dlthub.com/docs/general-usage/schema-evolution) |
| **Write disposition (modo de escrita)** | Como os dados novos entram na tabela: `append` (acrescenta, é o padrão), `replace` (substitui tudo) ou `merge` (deduplica e mescla por `primary_key` e/ou `merge_key`). | [Incremental loading](https://dlthub.com/docs/general-usage/incremental-loading), [Resource](https://dlthub.com/docs/general-usage/resource) |
| **Incremental (`dlt.sources.incremental`)** | Carregar só dados novos ou alterados. Você indica o **cursor field** (ex.: `updated_at`) e o dlt guarda o maior valor visto, filtra o que já foi carregado e deduplica. | [Cursor-based incremental loading](https://dlthub.com/docs/general-usage/incremental/cursor) |
| **State (estado)** | Um dicionário Python que vive junto dos seus dados: você grava valores nele e lê de volta na próxima execução. Fica no diretório de trabalho do pipeline e também é carregado no destino, na tabela `_dlt_pipeline_state`. | [State](https://dlthub.com/docs/general-usage/state) |
| **Load package e `load_id`** | Cada execução gera um ou mais pacotes de carga, identificados por um `load_id`. Esse id vai para a coluna `_dlt_load_id` das tabelas e para a tabela `_dlt_loads`, onde `status = 0` significa carga completa. | [Destination tables](https://dlthub.com/docs/general-usage/destination-tables) |
| **Verified source (fonte verificada)** | Módulo Python distribuído com `dlt init`, com testes, dados de teste, scripts de demonstração e documentação revisados. Fica num repositório separado e o código é copiado para o seu projeto. | [Glossary](https://dlthub.com/docs/general-usage/glossary), [Sources](https://dlthub.com/docs/dlt-ecosystem/verified-sources) |
| **Core source e REST API source** | As core sources (REST API, bancos SQL, filesystem) são genéricas e vêm dentro da biblioteca. A REST API source extrai de qualquer API REST com configuração declarativa: endpoints, relações entre eles, paginação e autenticação. | [Sources](https://dlthub.com/docs/dlt-ecosystem/verified-sources), [REST API source](https://dlthub.com/docs/dlt-ecosystem/verified-sources/rest_api/basic) |

### Como o dlt transforma JSON aninhado em tabelas

Esse é o ponto que mais confunde quem vem de SQL. A regra da doc ([Destination tables](https://dlthub.com/docs/general-usage/destination-tables), [Schema](https://dlthub.com/docs/general-usage/schema)):

- Dicionários aninhados viram **colunas achatadas** com `__` no nome (`address` com `building` vira a coluna `address__building`).
- Listas viram **tabelas filhas** (nested tables) com `__` no nome: uma lista `pets` dentro de `users` vira a tabela `users__pets`.
- Toda linha recebe `_dlt_id` (chave da linha). A tabela filha recebe `_dlt_parent_id`, que aponta para o `_dlt_id` da linha mãe, e `_dlt_list_idx`, que guarda a posição do item na lista.
- Com `merge`, as tabelas filhas também recebem `_dlt_root_id`, que aponta direto para a tabela raiz.
- O padrão de nomes converte identificadores para snake_case minúsculo ([Schema](https://dlthub.com/docs/general-usage/schema)).

Para limitar a profundidade, use `max_table_nesting` na source ou no resource: `0` não gera tabela filha nem achata dicionários (tudo vira JSON), `1` gera só um nível. A doc diz que, por experiência, 2 ou 3 costuma dar o schema mais legível para fontes muito aninhadas, como MongoDB ([Source](https://dlthub.com/docs/general-usage/source)).

---

## Como o dlt funciona: extract, normalize e load

Quando você chama `pipeline.run(...)`, o dlt executa três etapas em sequência. Cada uma também pode ser chamada sozinha: `pipeline.extract(data)`, `pipeline.normalize()` e `pipeline.load()` ([How dlt works](https://dlthub.com/docs/reference/explainers/how-dlt-works)).

```mermaid
flowchart LR
    A["Fonte de dados<br/>API REST, banco SQL,<br/>arquivo ou lista Python"] --> B["Extract<br/>grava os dados brutos em disco<br/>num load package com load_id"]
    B --> C["Normalize<br/>infere e evolui o schema,<br/>desmonta listas em tabelas filhas"]
    C --> D["Load<br/>migra o schema no destino<br/>e carrega em load jobs"]
    D --> E["Destino<br/>DuckDB, Postgres, BigQuery...<br/>tabelas de dados + _dlt_loads,<br/>_dlt_version, _dlt_pipeline_state"]
    S[("Diretório de trabalho<br/>~/.dlt/pipelines/nome<br/>state, schemas, pacotes")] -.-> B
    D -.-> S
```

1. **Extract.** O dlt extrai os dados por completo da fonte para o disco local, num novo load package com id único, ainda no formato em que vieram. Nessa etapa entram as dicas de schema (tipos, chave primária), o limite de itens e o cursor incremental ([How dlt works](https://dlthub.com/docs/reference/explainers/how-dlt-works)).
2. **Normalize.** O dlt inspeciona os dados, calcula o schema, desmonta estruturas aninhadas em tabelas filhas e cria variant columns quando um valor não bate com o tipo já conhecido. Só roda se houver extração concluída ([How dlt works](https://dlthub.com/docs/reference/explainers/how-dlt-works)).
3. **Load.** O dlt aplica as migrações de schema necessárias no destino e carrega os dados em pedaços menores (load jobs), que podem rodar em paralelo. Se a conexão cair, é seguro rodar de novo: o dlt continua os jobs do pacote atual. Também cria as tabelas internas com o schema, o histórico de cargas e o estado ([How dlt works](https://dlthub.com/docs/reference/explainers/how-dlt-works)).

O diretório de trabalho de cada pipeline fica por padrão em `~/.dlt/pipelines/<pipeline_name>` e guarda arquivos extraídos, pacotes, schemas inferidos, traces e o state ([Pipeline](https://dlthub.com/docs/general-usage/pipeline)). Dois scripts que criam pipelines com o **mesmo nome** compartilham esse diretório e o estado.

---

## Mão na massa: carregar pedidos no DuckDB e depois fazer carga incremental com merge

**Objetivo:** carregar uma lista Python de pedidos (com itens aninhados) no DuckDB, ver a tabela filha nascer, e depois rodar uma segunda carga que só traz o que mudou e atualiza a linha existente em vez de duplicar.

O código adapta o padrão dos exemplos oficiais: o `@dlt.resource` com `write_disposition="merge"`, `primary_key="id"` e `dlt.sources.incremental("updated_at", initial_value=...)` vem do tutorial [Build advanced dlt pipeline from scratch](https://dlthub.com/docs/tutorial/load-data-from-an-api); a leitura com `pipeline.dataset()` e `fetchall()` vem de [Dataset access](https://dlthub.com/docs/general-usage/dataset-access/dataset). No lugar da API do GitHub, a fonte é uma lista Python, para rodar sem rede.

### Passo 1: criar o ambiente e instalar o dlt com DuckDB

A doc pede Python 3.10 a 3.14 e recomenda ambiente virtual com `uv` ([Installation](https://dlthub.com/docs/reference/installation)). O comando de instalação com DuckDB é o da página do destino ([DuckDB](https://dlthub.com/docs/dlt-ecosystem/destinations/duckdb)).

```sh
mkdir -p ~/lab-dlt && cd ~/lab-dlt
uv venv --python 3.10
source .venv/bin/activate
uv pip install "dlt[duckdb]"
dlt --version
```

Sem `uv`, use `python3 -m venv .venv` e `pip install "dlt[duckdb]"` (no Ubuntu, exige o pacote `python3-venv`). No teste deste guia, `dlt --version` mostrou `dlt 1.33.0`: versão observada, não requisito da doc.

### Passo 2: escrever o pipeline

Crie `pedidos_pipeline.py`:

```py
import sys

import dlt

# Simula a fonte: a carga 1 é o "ontem", a carga 2 é o "hoje".
CARGA_1 = [
    {"id": 1, "cliente": "Ana", "status": "novo", "updated_at": "2026-12-01T10:00:00Z",
     "itens": [{"sku": "A1", "qtd": 2}, {"sku": "B7", "qtd": 1}]},
    {"id": 2, "cliente": "Bruno", "status": "novo", "updated_at": "2026-12-01T11:00:00Z",
     "itens": [{"sku": "C3", "qtd": 5}]},
    {"id": 3, "cliente": "Carla", "status": "novo", "updated_at": "2026-12-01T12:00:00Z",
     "itens": []},
]

CARGA_2 = [
    # id 1 não mudou: updated_at antigo, o incremental descarta
    {"id": 1, "cliente": "Ana", "status": "novo", "updated_at": "2026-12-01T10:00:00Z",
     "itens": [{"sku": "A1", "qtd": 2}, {"sku": "B7", "qtd": 1}]},
    # id 2 mudou de status: o merge atualiza a linha existente
    {"id": 2, "cliente": "Bruno", "status": "pago", "updated_at": "2026-12-02T09:00:00Z",
     "itens": [{"sku": "C3", "qtd": 5}]},
    # id 4 é novo: o merge insere
    {"id": 4, "cliente": "Davi", "status": "novo", "updated_at": "2026-12-02T09:30:00Z",
     "itens": [{"sku": "A1", "qtd": 1}]},
]


@dlt.resource(table_name="pedidos", write_disposition="merge", primary_key="id")
def pedidos(
    updated_at=dlt.sources.incremental("updated_at", initial_value="2026-01-01T00:00:00Z"),
):
    carga = CARGA_2 if sys.argv[1:] == ["2"] else CARGA_1
    print(f"start_value desta execução: {updated_at.start_value}")
    yield carga


pipeline = dlt.pipeline(
    pipeline_name="lab_pedidos",
    destination="duckdb",
    dataset_name="loja",
)

load_info = pipeline.run(pedidos)
print(load_info)
print(pipeline.last_trace.last_normalize_info.row_counts)

dataset = pipeline.dataset()
print(dataset.pedidos.select("id", "cliente", "status", "updated_at").fetchall())
print(dataset.pedidos__itens.select("sku", "qtd", "_dlt_parent_id").fetchall())
```

O que cada parte faz:

- `write_disposition="merge"` com `primary_key="id"`: o dlt usa a chave para achar o registro existente e mesclar em vez de duplicar. A estratégia padrão de merge é `delete-insert`: carrega num dataset de staging, deduplica, apaga no destino as linhas com a mesma chave e insere as novas ([Merge loading](https://dlthub.com/docs/general-usage/merge-loading)).
- `dlt.sources.incremental("updated_at", initial_value=...)`: na primeira execução, `start_value` é o `initial_value`; nas seguintes, é o maior `updated_at` da execução anterior, guardado no state ([Cursor-based incremental loading](https://dlthub.com/docs/general-usage/incremental/cursor)).
- O arquivo do banco fica no diretório atual com o nome `<pipeline_name>.duckdb`, aqui `lab_pedidos.duckdb` ([DuckDB](https://dlthub.com/docs/dlt-ecosystem/destinations/duckdb)).

### Passo 3: primeira carga

```sh
python pedidos_pipeline.py 1
```

Saída obtida no teste deste guia. Os números de `load_id`, os tempos e os ids aleatórios mudam a cada execução:

```text
start_value desta execução: 2026-01-01T00:00:00Z
Pipeline lab_pedidos load step finished in 0.37 seconds
1 load package(s) were loaded to destination duckdb and into dataset loja
The duckdb destination used duckdb:////home/voce/lab-dlt/lab_pedidos.duckdb location to store data
Load package 1796990782.0052433 is LOADED and contains no failed jobs
{'pedidos': 3, 'pedidos__itens': 3, '_dlt_pipeline_state': 1}
[(1, 'Ana', 'novo', datetime.datetime(2026, 12, 1, 10, 0, tzinfo=...)), (2, 'Bruno', 'novo', ...), (3, 'Carla', 'novo', ...)]
[('C3', 5, 'C7ivxSmuQw2y+g'), ('A1', 2, 'j2YceRkoOCfegg'), ('B7', 1, 'j2YceRkoOCfegg')]
```

Repare em três coisas:

1. A lista `itens` virou a tabela `pedidos__itens`, ligada ao pedido pelo `_dlt_parent_id` ([Destination tables](https://dlthub.com/docs/general-usage/destination-tables)).
2. O pedido da Carla tinha lista vazia e por isso não gerou linha na tabela filha.
3. A string `updated_at` virou `datetime` com fuso: o dlt detectou o tipo timestamp. A doc diz que, por padrão, o dlt gera timestamps com fuso no DuckDB ([DuckDB](https://dlthub.com/docs/dlt-ecosystem/destinations/duckdb)).

### Passo 4: segunda carga, incremental com merge

```sh
python pedidos_pipeline.py 2
```

Saída obtida no teste:

```text
start_value desta execução: 2026-12-01T12:00:00Z
Pipeline lab_pedidos load step finished in 0.22 seconds
1 load package(s) were loaded to destination duckdb and into dataset loja
...
{'pedidos': 2, 'pedidos__itens': 2, '_dlt_pipeline_state': 1}
[(1, 'Ana', 'novo', ...), (3, 'Carla', 'novo', ...), (2, 'Bruno', 'pago', ...), (4, 'Davi', 'novo', ...)]
```

- O `start_value` agora é o maior `updated_at` da primeira carga. O pedido 1 veio de novo da fonte, mas tem `updated_at` antigo e foi descartado pelo incremental: só 2 linhas foram normalizadas.
- O pedido 2 foi **atualizado** (`novo` virou `pago`) e o pedido 4 foi **inserido**. A tabela tem 4 linhas, não 6.

Rode `python pedidos_pipeline.py 2` uma terceira vez. A saída mostra `Pipeline lab_pedidos load step did not start` e `0 load package(s)`: nada mudou, então nada foi carregado. O incremental também deduplica o registro cujo cursor é igual ao último valor, porque o filtro é inclusivo ([Cursor-based incremental loading](https://dlthub.com/docs/general-usage/incremental/cursor)).

### Passo 5: inspecionar o pipeline pela linha de comando

```sh
dlt pipeline lab_pedidos info
dlt pipeline -v lab_pedidos info
dlt pipeline lab_pedidos trace
```

- `info` mostra o diretório de trabalho: dataset, destino, schemas, resources e pacotes concluídos. Com `-v`, mostra também o state que os resources gravaram ([CLI reference](https://dlthub.com/docs/reference/command-line-interface), [State](https://dlthub.com/docs/general-usage/state)). No teste, o `-v` mostrou `incremental.updated_at` com `last_value: 2026-12-02T09:30:00Z`.
- `trace` mostra o rastro da última execução ([CLI reference](https://dlthub.com/docs/reference/command-line-interface)).

Para navegar nos dados pelo navegador, a doc indica o painel `show`, que exige o marimo instalado ([CLI reference](https://dlthub.com/docs/reference/command-line-interface), [tutorial](https://dlthub.com/docs/tutorial/load-data-from-an-api)):

```sh
uv pip install marimo
dlt pipeline lab_pedidos show
```

Rode o `show` na mesma pasta do script ([CLI reference](https://dlthub.com/docs/reference/command-line-interface)). Este guia não executou o `show`, só o `info` e o script.

### Passo 6 (opcional): a mesma ideia com uma API pública e a REST API source

O tutorial oficial carrega a PokeAPI com a REST API source, deixando `berry` e `location` em `replace` e `pokemon` em `merge` pela chave `name` ([Load data from a REST API](https://dlthub.com/docs/tutorial/rest-api)):

```py
import dlt
from dlt.sources.rest_api import rest_api_source

pokemon_source = rest_api_source(
    {
        "client": {"base_url": "https://pokeapi.co/api/v2/"},
        "resource_defaults": {
            "endpoint": {"params": {"limit": 1000}},
            "write_disposition": "replace",
        },
        "resources": [
            {"name": "pokemon", "primary_key": "name", "write_disposition": "merge"},
            "berry",
            "location",
        ],
    }
)

pipeline = dlt.pipeline(
    pipeline_name="rest_api_pokemon",
    destination="duckdb",
    dataset_name="rest_api_data",
)
load_info = pipeline.run(pokemon_source)
print(load_info)
```

No teste deste guia, a execução carregou `{'location': 1104, 'berry': 68, 'pokemon': 1351, ...}` e emitiu um aviso `Fallback paginator used: SinglePagePaginator ... Please provide paginator manually`. A doc explica que a source tenta detectar a paginação pela primeira resposta e que, em casos especiais, você precisa declarar o `paginator` ([REST API source](https://dlthub.com/docs/dlt-ecosystem/verified-sources/rest_api/basic)).

### Passo 7: limpar

Apague `lab_pedidos.duckdb` e `rest_api_pokemon.duckdb` da pasta do exercício. Para zerar só o pipeline, a doc indica `dlt pipeline <pipeline_name> drop --drop-all`, que apaga o state e as tabelas do schema ([State](https://dlthub.com/docs/general-usage/state)). O diretório de trabalho local fica em `~/.dlt/pipelines/lab_pedidos` ([Pipeline](https://dlthub.com/docs/general-usage/pipeline)).

---

## Erros comuns e confusões no dlt

1. **Rodar duas vezes com o modo padrão e ganhar dados duplicados.** O padrão é `append`: rodar de novo duplica a tabela ([tutorial](https://dlthub.com/docs/tutorial/load-data-from-an-api)). Para dados que mudam, use `merge` com `primary_key`. Para eventos que nunca mudam, `append` com incremental. A pergunta de partida da doc é "meu dado muda ou não?" ([Incremental loading](https://dlthub.com/docs/general-usage/incremental-loading)).
2. **Achar que `replace` combina com incremental do jeito óbvio.** A forma curta `write_disposition="replace"` **zera** o state a cada execução, e o incremental volta ao `initial_value`. A forma de dicionário `{"disposition": "replace"}` **mantém** o state por padrão: a tabela passa a conter só os registros novos daquela execução ([Full loading](https://dlthub.com/docs/general-usage/full-loading)). Para recarregar tudo, a doc recomenda a opção `refresh` (`drop_data`, `drop_resources` ou `drop_sources`) em vez de trocar o modo para `replace` ([Incremental loading](https://dlthub.com/docs/general-usage/incremental-loading)).
3. **Perder o state em ambiente efêmero e achar que o incremental vai recomeçar.** Num ambiente que apaga o disco a cada execução (contêiner, tarefa do Airflow), o dlt tenta restaurar o state da tabela `_dlt_pipeline_state` no destino. Ele identifica o estado pelo nome do pipeline, pelo destino e pelo dataset. Trocar o `pipeline_name` entre execuções quebra essa ligação ([State](https://dlthub.com/docs/general-usage/state)).
4. **Usar o state como banco de dados.** A doc avisa para não usar o state quando ele pode crescer para milhões de elementos, e sugere guardar listas de no máximo ~100 mil itens. Para casos maiores, consulte os próprios dados carregados ([State](https://dlthub.com/docs/general-usage/state)).
5. **Dar ao dataset o mesmo nome do banco DuckDB.** Com `pipeline_name="dummy"` e `dataset_name="dummy"`, o DuckDB não distingue catálogo de schema e lança Binder Error ([DuckDB](https://dlthub.com/docs/dlt-ecosystem/destinations/duckdb)).
6. **Estranhar colunas `__v_text` ou tabelas com `__` no nome.** Não é erro: `__v_<tipo>` é uma variant column, criada quando um valor muda de tipo, e `tabela__lista` é uma tabela filha ([Schema evolution](https://dlthub.com/docs/general-usage/schema-evolution), [Schema](https://dlthub.com/docs/general-usage/schema)). Se isso for indesejado, use schema contracts ou `max_table_nesting` ([Source](https://dlthub.com/docs/general-usage/source)).
7. **Copiar o incremental da REST API pelo jeito antigo.** O tutorial da REST API ainda mostra o incremental declarado dentro de `params` (`"since": {"type": "incremental", ...}`) ([tutorial REST API](https://dlthub.com/docs/tutorial/rest-api)), mas a página de referência marca esse método como **DEPRECATED** e recomenda o placeholder `{incremental.start_value}` com a seção `incremental` ([REST API source](https://dlthub.com/docs/dlt-ecosystem/verified-sources/rest_api/basic)).
8. **Chamar `.df()` e receber `No module named 'numpy'`.** No teste deste guia, a instalação de `dlt[duckdb]` não trouxe numpy nem pandas, e `dataset.tabela.df()` falhou. Use `fetchall()` ou instale o pandas. A doc lista `df()`, `arrow()` e `fetchall()` como formas de leitura ([Dataset access](https://dlthub.com/docs/general-usage/dataset-access/dataset)), mas o requisito de pandas para `df()` **não foi confirmado na doc oficial**: é o que este teste observou.

---

## Como o dlt se conecta com os outros pontos do laboratório

- **01 Singer.** O Singer separa quem extrai de quem carrega. No dlt, extrair, normalizar e carregar ficam na mesma biblioteca e no mesmo processo Python, com o schema inferido pelo próprio dlt ([How dlt works](https://dlthub.com/docs/reference/explainers/how-dlt-works)). Ao estudar o ponto 01, compare onde cada um guarda o estado incremental: no dlt, é o `_dlt_pipeline_state` no destino, além do diretório local ([State](https://dlthub.com/docs/general-usage/state)). A documentação do dlt não faz essa comparação (veja a seção sobre Singer e Meltano acima).
- **02 Meltano.** O Meltano organiza um projeto com vários extratores e carregadores. No dlt, o equivalente mais próximo é o `dlt init <source> <destination>`, que cria o script, o `requirements.txt` e a pasta `.dlt/` com `config.toml` e `secrets.toml` ([tutorial REST API](https://dlthub.com/docs/tutorial/rest-api)), mais as verified sources copiadas para o seu código ([Sources](https://dlthub.com/docs/dlt-ecosystem/verified-sources)). A orquestração fica com você ou com o produto pago ([dlt and dltHub](https://dlthub.com/docs/hub/getting-started/oss-and-dlthub)).
- **04 Kubernetes e OKD.** Um pipeline dlt é um script Python, logo cabe numa imagem de contêiner. Três pontos da doc importam: configuração e segredos podem vir de variáveis de ambiente com seções separadas por `__`, por exemplo `DESTINATION__POSTGRES__CREDENTIALS__PASSWORD`, e as variáveis de ambiente têm prioridade sobre os arquivos TOML ([Credentials setup](https://dlthub.com/docs/general-usage/credentials/setup)); o state é restaurado do destino quando o disco local é limpo ([State](https://dlthub.com/docs/general-usage/state)); e é seguro rodar de novo um load que falhou ([How dlt works](https://dlthub.com/docs/reference/explainers/how-dlt-works)). A lista de guias de deploy da doc cobre GitHub Actions, Airflow/Composer, Cloud Functions, Cloud Run, Dagster, Prefect, Kestra, Modal e Orchestra ([Deploy a pipeline](https://dlthub.com/docs/walkthroughs/deploy-a-pipeline), [llms.txt](https://dlthub.com/docs/llms.txt)). Um guia específico para Kubernetes ou OKD: **não confirmado na doc oficial**.
- **05 GitOps.** O deploy mais simples da doc já é dirigido pelo Git: `pip install "dlt[cli]"` e `dlt deploy pedidos_pipeline.py github-action --schedule "*/30 * * * *"` geram um workflow em `.github/workflows`. O comando exige que o pipeline tenha rodado com sucesso antes, imprime os segredos que você deve cadastrar no GitHub, e depois basta commit e push ([Deploy with GitHub Actions](https://dlthub.com/docs/walkthroughs/deploy-a-pipeline/deploy-with-github-actions), [CLI reference](https://dlthub.com/docs/reference/command-line-interface)). A doc avisa que o cron do GitHub tem precisão de cerca de 30 minutos ([Deploy with GitHub Actions](https://dlthub.com/docs/walkthroughs/deploy-a-pipeline/deploy-with-github-actions)). No ponto 05, o mesmo script vai para o cluster pelo Git.
- **06 CQRS.** O dlt alimenta o lado de **leitura**: copia dados dos sistemas de escrita para um destino analítico. A tabela `_dlt_loads` registra cada carga completa (`status = 0`); dá para encadear transformações por `load_id` e ignorar linhas de cargas ainda incompletas ([Destination tables](https://dlthub.com/docs/general-usage/destination-tables)). É o gancho para discutir, no ponto 06, a defasagem entre escrita e leitura.

---

## Cinco perguntas de revisão sobre o dlt

**1. Quais são as três etapas que o `pipeline.run()` executa, e qual delas cria as tabelas filhas?**

<details>
<summary>Resposta</summary>

Extract (grava os dados brutos num load package), normalize (infere o schema e desmonta listas em tabelas filhas como `pedidos__itens`) e load (migra o schema e carrega no destino). Quem cria as tabelas filhas é o normalize ([How dlt works](https://dlthub.com/docs/reference/explainers/how-dlt-works)).
</details>

**2. No exercício, por que a segunda carga normalizou 2 pedidos e não 3, e por que a tabela ficou com 4 linhas e não 6?**

<details>
<summary>Resposta</summary>

O `dlt.sources.incremental("updated_at")` descartou o pedido 1, cujo `updated_at` era anterior ao `start_value` guardado no state. O `merge` com `primary_key="id"` atualizou o pedido 2 e inseriu o 4, em vez de duplicar ([Cursor-based incremental loading](https://dlthub.com/docs/general-usage/incremental/cursor), [Merge loading](https://dlthub.com/docs/general-usage/merge-loading)).
</details>

**3. Seu pipeline roda num contêiner que perde o disco a cada execução. Como o incremental sabe de onde continuar?**

<details>
<summary>Resposta</summary>

O dlt grava o state no destino, na tabela `_dlt_pipeline_state`, e o restaura quando o diretório de trabalho está vazio. A restauração depende de usar o mesmo nome de pipeline, o mesmo destino e o mesmo dataset ([State](https://dlthub.com/docs/general-usage/state)).
</details>

**4. Qual a diferença entre `write_disposition="replace"` e `{"disposition": "replace"}` num resource com incremental?**

<details>
<summary>Resposta</summary>

A forma curta zera o state a cada execução e recarrega tudo desde o `initial_value`. A forma de dicionário mantém o state por padrão (`exclude_resource_state=True`), então a tabela fica só com os registros novos daquela execução ([Full loading](https://dlthub.com/docs/general-usage/full-loading)).
</details>

**5. Um campo que era inteiro passou a chegar como texto. O que o dlt faz, e onde você vê isso?**

<details>
<summary>Resposta</summary>

Se não conseguir converter, o dlt cria uma variant column, por exemplo `inventory_nr__v_text`, e mantém a coluna original. A mudança aparece no schema e pode ser monitorada pelo `load_info` ([Schema evolution](https://dlthub.com/docs/general-usage/schema-evolution), [Schema](https://dlthub.com/docs/general-usage/schema)). Para impedir isso, use schema contracts.
</details>

---

## Fontes oficiais consultadas (acesso em 2026-12-11)

As páginas da documentação foram lidas na versão Markdown que o próprio site publica (mesmo endereço com `.md` no fim).

Documentação do dlt:

- https://dlthub.com/docs/intro
- https://dlthub.com/docs/llms.txt
- https://dlthub.com/docs/reference/installation
- https://dlthub.com/docs/reference/explainers/how-dlt-works
- https://dlthub.com/docs/tutorial/load-data-from-an-api
- https://dlthub.com/docs/tutorial/rest-api
- https://dlthub.com/docs/general-usage/glossary
- https://dlthub.com/docs/general-usage/source
- https://dlthub.com/docs/general-usage/resource
- https://dlthub.com/docs/general-usage/pipeline
- https://dlthub.com/docs/general-usage/destination
- https://dlthub.com/docs/general-usage/destination-tables
- https://dlthub.com/docs/general-usage/schema
- https://dlthub.com/docs/general-usage/schema-evolution
- https://dlthub.com/docs/general-usage/incremental-loading
- https://dlthub.com/docs/general-usage/incremental/cursor
- https://dlthub.com/docs/general-usage/merge-loading
- https://dlthub.com/docs/general-usage/full-loading
- https://dlthub.com/docs/general-usage/state
- https://dlthub.com/docs/general-usage/dataset-access/dataset
- https://dlthub.com/docs/general-usage/credentials/setup
- https://dlthub.com/docs/dlt-ecosystem/verified-sources
- https://dlthub.com/docs/dlt-ecosystem/verified-sources/rest_api/basic
- https://dlthub.com/docs/dlt-ecosystem/destinations/duckdb
- https://dlthub.com/docs/walkthroughs/deploy-a-pipeline
- https://dlthub.com/docs/walkthroughs/deploy-a-pipeline/deploy-with-github-actions
- https://dlthub.com/docs/running-in-production/running
- https://dlthub.com/docs/reference/command-line-interface
- https://dlthub.com/docs/hub/getting-started/oss-and-dlthub

Blog oficial da dltHub (opinião do fornecedor, não é documentação):

- https://dlthub.com/blog/singer-vs-dlt
