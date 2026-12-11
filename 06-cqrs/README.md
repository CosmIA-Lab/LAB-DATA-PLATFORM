# Ponto 6 — CQRS

**Em uma frase:** CQRS (Command Query Responsibility Segregation) é usar um modelo para mudar dados (comandos) e outro modelo, separado, para lê-los (consultas), aceitando que o modelo de leitura pode ficar um pouco atrás do de escrita.

## Que problema o CQRS resolve e de onde ele vem

### O problema: um único modelo tentando servir escrita e leitura

O jeito comum de construir um sistema é tratar o banco como um CRUD: o mesmo modelo cria, lê, atualiza e apaga registros. Martin Fowler descreve esse ponto de partida e mostra como ele se desgasta: na leitura queremos juntar registros e montar visões combinadas; na escrita aparecem regras de validação que só permitem certas combinações de dados. A proposta do CQRS é separar o modelo conceitual em dois, um para atualização e outro para exibição, porque "having the same conceptual model for commands and queries leads to a more complex model that does neither well" ([Fowler, CQRS](https://martinfowler.com/bliki/CQRS.html)).

O Azure Architecture Center lista os sintomas do modelo único: a representação de escrita e a de leitura divergem, operações paralelas disputam locks, as consultas ficam complexas e pesam no banco, e fica difícil controlar quem pode escrever o quê ([Microsoft, padrão CQRS](https://learn.microsoft.com/azure/architecture/patterns/cqrs)). Greg Young acrescenta que, em sistemas web, o lado de consulta costuma processar "2 or more orders of magnitude" mais transações ([CQRS Documents, p. 19](https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf)).

### A origem: de CQS (Bertrand Meyer) a CQRS (Greg Young)

O princípio de origem é o CQS, Command Query Separation. Fowler registra que o termo foi cunhado por Bertrand Meyer no livro *Object Oriented Software Construction* e resume a ideia em duas categorias de método ([Fowler, CommandQuerySeparation](https://martinfowler.com/bliki/CommandQuerySeparation.html)):

- **Queries:** "Return a result and do not change the observable state of the system (are free of side effects)."
- **Commands:** "Change the state of a system but do not return a value."

O CQRS sobe essa ideia do nível de método para o nível de arquitetura. Nos *CQRS Documents*, Greg Young escreve que o CQRS "originated with Bertrand Meyer's Command and Query Separation Principle", que por muito tempo foi discutido como "CQS at a higher level" e depois foi tratado como padrão próprio. A diferença essencial, segundo ele: "in CQRS objects are split into two objects, one containing the Commands one containing the Queries" ([CQRS Documents, p. 17](https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf)). O guia CQRS Journey, da Microsoft, cita a definição curta de Young: "CQRS is simply the creation of two objects where there was previously only one" ([CQRS Journey, Reference 2](https://learn.microsoft.com/previous-versions/msp-n-p/jj591573(v=pandp.10))). Fowler diz que ouviu o padrão descrito pela primeira vez por Greg Young ([Fowler, CQRS](https://martinfowler.com/bliki/CQRS.html)).

## Conceitos centrais do CQRS

- **Command (comando):** pedido para mudar o estado, escrito como tarefa de negócio. O Azure recomenda "Book hotel room" em vez de "Set ReservationStatus to Reserved" ([Microsoft, CQRS](https://learn.microsoft.com/azure/architecture/patterns/cqrs)). Um comando pode ser recusado; quem decide é o write model.
- **Query (consulta):** pedido de leitura que nunca altera dados. No Azure, queries devolvem DTOs "without any domain logic".
- **Write model (modelo de escrita):** onde ficam validação e regras de negócio; otimizado para integridade transacional. Young sugere modelá-lo normalizado, perto da 3ª forma normal ([CQRS Documents, p. 19](https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf)).
- **Read model (modelo de leitura) e projeção:** representação pensada para a consulta, desnormalizada (Young fala em 1ª forma normal). A projeção é o código que transforma mudanças do write model em linhas do read model. Young chama a camada de leitura de "Thin Read Layer": ela "reads directly from the database and projects DTOs", sem passar pelo domínio ([CQRS Documents, p. 21](https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf)).
- **Materialized view (visão materializada):** read model pré-calculado e persistido. O Azure diz que ela é "completely disposable because they can be entirely rebuilt from the source data stores" e que os consumidores não a atualizam diretamente ([Microsoft, Materialized View](https://learn.microsoft.com/azure/architecture/patterns/materialized-view)).
- **Consistência eventual:** com bancos separados, o read model pode não mostrar a última mudança por um tempo, o que gera dado desatualizado ([Microsoft, CQRS](https://learn.microsoft.com/azure/architecture/patterns/cqrs)). Fowler: modelos separados levantam a questão de quão consistentes mantê-los, "which raises the likelihood of using eventual consistency" ([Fowler, CQRS](https://martinfowler.com/bliki/CQRS.html)). Young: "Most systems can be eventually consistent on the Query side" ([CQRS Documents, p. 19](https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf)).
- **Event sourcing:** guardar cada mudança de estado como evento, em vez de só o estado atual. Fowler define: "Event Sourcing ensures that all changes to application state are stored as a sequence of events", o que permite reconstrução completa, consulta temporal e replay ([Fowler, Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)).

### Por que CQRS não exige event sourcing

Os dois aparecem juntos, mas são independentes. O CQRS Journey diz: "Although neither one necessarily implies the other, you will see that they do complement each other", e também que dá para usar event sourcing sem CQRS ([CQRS Journey, Reference 3](https://learn.microsoft.com/previous-versions/msp-n-p/jj591559(v=pandp.10))). O capítulo sobre CQRS afirma que aplicar o padrão "does not mandate that you split the data store", nem exige event store ([CQRS Journey, Reference 2](https://learn.microsoft.com/previous-versions/msp-n-p/jj591573(v=pandp.10))). O Azure descreve um CQRS básico em que os dois modelos compartilham o mesmo banco com lógica distinta, e trata event sourcing como algo que "some implementations" incorporam ([Microsoft, CQRS](https://learn.microsoft.com/azure/architecture/patterns/cqrs)).

Por que combinam bem: se a escrita já produz eventos, o read model pode ser refeito relendo o log. O Azure resume: com o event store como fonte da verdade, "you can easily regenerate materialized views [...] by replaying historical events" ([Microsoft, CQRS](https://learn.microsoft.com/azure/architecture/patterns/cqrs)).

## Como funciona: o caminho de um comando até a consulta

O diagrama mostra o fluxo do exercício prático deste ponto: uma conta bancária com eventos.

```mermaid
flowchart LR
    U["Usuário ou outro sistema"]
    U -->|"comando: Sacar 30 da conta C1"| H["Command handler: valida a regra de negócio"]
    H -->|"1. relê os eventos da conta C1"| W[("Write model: tabela de eventos append-only")]
    H -->|"2. grava o evento ValorSacado"| W
    W -->|"eventos depois do checkpoint"| P["Projeção: aplica cada evento"]
    P -->|"atualiza saldos e checkpoint na mesma transação"| R[("Read model: tabela de saldos desnormalizada")]
    U -->|"query: qual o saldo de C1?"| Q["Query handler: só lê"]
    Q -->|"SELECT"| R
```

1. O command handler reconstrói o estado da conta a partir dos eventos, aplica a regra (não sacar além do saldo) e grava um evento novo ou recusa o comando.
2. A projeção, em outro momento, lê os eventos ainda não processados e atualiza o read model.
3. A query lê só o read model. Entre os passos 1 e 2, a resposta está atrasada: é a consistência eventual.

Quando write model e read model estão em bancos diferentes, o Azure alerta que não dá para pôr o broker e o banco na mesma transação distribuída; recomenda o padrão Transactional Outbox e um consumidor idempotente para tolerar entrega duplicada ([Microsoft, CQRS](https://learn.microsoft.com/azure/architecture/patterns/cqrs)).

## Quando usar CQRS e quando não usar

### O alerta de Fowler

Fowler abre o artigo dizendo que "for most systems CQRS adds risky complexity" e fecha a seção de uso com:

> "Despite these benefits, you should be very cautious about using CQRS. Many information systems fit well with the notion of an information base that is updated in the same way that it's read, adding CQRS to such a system can add significant complexity." — [Martin Fowler, CQRS (2011)](https://martinfowler.com/bliki/CQRS.html)

Ele também relata que, dos casos que viu, "the majority of cases I've run into have not been so good", e recomenda aplicar CQRS só em partes específicas do sistema (um *Bounded Context*, no vocabulário de DDD), não no sistema inteiro ([Fowler, CQRS](https://martinfowler.com/bliki/CQRS.html)). No CQRS Journey, Greg Young concorda: "CQRS is not a top-level architecture" ([CQRS Journey, Reference 2](https://learn.microsoft.com/previous-versions/msp-n-p/jj591573(v=pandp.10))).

### Sinais a favor do CQRS

- **Domínio colaborativo:** muitos usuários alteram os mesmos dados ao mesmo tempo. O CQRS Journey cita Udi Dahan e Greg Young apontando colaboração como o melhor indicador ([CQRS Journey, Reference 2](https://learn.microsoft.com/previous-versions/msp-n-p/jj591573(v=pandp.10))).
- **Leitura e escrita com cargas muito diferentes:** Fowler aponta escalar cada lado de forma independente como o outro benefício principal ([Fowler, CQRS](https://martinfowler.com/bliki/CQRS.html)).
- **Interface orientada a tarefas e regras de negócio complexas** ([Microsoft, CQRS](https://learn.microsoft.com/azure/architecture/patterns/cqrs)).

### Sinais contra o CQRS

- Domínio ou regras simples; um CRUD basta ([Microsoft, CQRS](https://learn.microsoft.com/azure/architecture/patterns/cqrs)).
- Contextos simples, estáticos e fora do núcleo do negócio. O CQRS Journey diz que "the majority of bounded contexts will probably not benefit" ([CQRS Journey, Reference 2](https://learn.microsoft.com/previous-versions/msp-n-p/jj591573(v=pandp.10))).
- Consultas pesadas, mas domínio que não pede CQRS: Fowler sugere um [ReportingDatabase](https://martinfowler.com/bliki/ReportingDatabase.html), que tira só as consultas mais exigentes do sistema principal.
- Para event sourcing, o Azure acrescenta: sistemas que exigem visões em tempo real, MVPs de vida curta e times sem experiência em arquitetura orientada a eventos ([Microsoft, Event Sourcing](https://learn.microsoft.com/azure/architecture/patterns/event-sourcing)).

## Ponte com plataforma de dados: um pipeline ELT que alimenta um banco analítico é um read model?

Cenário: um tap Singer (ponto 01), orquestrado pelo Meltano (ponto 02), ou um pipeline dlt (ponto 03), copia tabelas do banco da aplicação para um banco analítico, onde o time de dados monta tabelas desnormalizadas para BI. Isso é CQRS?

### Onde a analogia vale

- **Separação física de leitura e escrita.** O banco analítico é otimizado para consulta, desnormalizado e não recebe escrita da aplicação. É o que Young descreve para o lado de leitura.
- **Consistência eventual.** O banco analítico está sempre atrás da origem; o atraso é o intervalo do pipeline.
- **Checkpoint.** A mensagem `STATE` do Singer guarda, por stream, "the last data point seen in the extraction" para retomar a replicação de onde parou ([especificação Singer](https://hub.meltano.com/singer/spec)). É o mesmo papel do checkpoint de uma projeção.
- **Idempotência e reconstrução.** No dlt, `merge` mescla por chave e `replace` substitui o destino ([dlt, incremental loading](https://dlthub.com/docs/general-usage/incremental-loading)): lembram a projeção idempotente e o replay.
- **O Azure aceita essa leitura** para materialized views: a projeção pode ser mantida por "a dedicated application component or data pipeline [...] including across store boundaries" ([Microsoft, Materialized View](https://learn.microsoft.com/azure/architecture/patterns/materialized-view)).

### Onde a analogia quebra

- **Latência e quem consome.** No CQRS, o read model faz parte da própria aplicação: o usuário dá o comando e espera ver o resultado em segundos. Um ELT em lote roda de hora em hora ou de madrugada, e quem lê é o BI, não a aplicação. Fowler descreve exatamente isso como Reporting Database, abastecido por "an overnight run", e distingue: "CQRS uses a separate model for all queries. With a reporting database you still use your main system for most queries" ([Fowler, CQRS](https://martinfowler.com/bliki/CQRS.html); [Fowler, ReportingDatabase](https://martinfowler.com/bliki/ReportingDatabase.html)).
- **Quem é dono do esquema.** No CQRS, o mesmo bounded context define o evento, a projeção e o read model; mudar um evento é uma decisão consciente. No ELT, o pipeline lê as tabelas de outro time; a origem não sabe que é observada e pode renomear uma coluna sem avisar. O contrato é implícito.
- **O que é copiado: intenção ou estado.** O Azure recomenda eventos que digam o que aconteceu ("two seats were reserved") e não só o estado resultante ("remaining seats changed to 42") ([Microsoft, Event Sourcing](https://learn.microsoft.com/azure/architecture/patterns/event-sourcing)). Um ELT por cursor copia o estado atual das linhas: perde mudanças intermediárias entre execuções e, sem tratamento, perde deletes.
- **Transacionalidade e replay.** No CQRS com eventos, o fato é gravado na mesma transação da decisão (ou via outbox), e o log permite refazer qualquer projeção do zero. No ELT, a extração acontece depois, fora da transação; se a origem sobrescreveu o passado, não há como reconstruir o histórico. Um `replace` refaz o destino a partir do estado de hoje, não da história.

**Conclusão honesta:** um banco analítico alimentado por ELT é uma materialized view ou um Reporting Database, no sentido de Fowler e do Azure. Chamar isso de CQRS é exagero: falta o read model servir a própria aplicação, falta o contrato de eventos sob o mesmo dono e falta a garantia transacional entre decisão e evento. A analogia fica mais forte quando o pipeline consome um log de eventos ou de mudanças da origem, em vez de copiar tabelas por cursor.

## Mão na massa: CQRS com Python puro e SQLite

Objetivo: write model que grava eventos, projeção que monta o read model, e a demonstração de consistência eventual, idempotência, concorrência otimista e replay. Só biblioteca padrão; testado com Python 3.12.3 no Linux.

`escrita.db` guarda só eventos, com `UNIQUE (conta_id, versao)` para concorrência otimista. `leitura.db` guarda os saldos e o checkpoint da projeção, atualizados na mesma transação.

Salve como `cqrs_lab.py` numa pasta vazia e rode `python3 cqrs_lab.py` (os bancos são recriados a cada execução).

```python
"""Laboratório mínimo de CQRS + event sourcing com Python puro e SQLite.

Dois bancos separados:
  escrita.db -> write model: tabela append-only de eventos (fonte da verdade)
  leitura.db -> read model: tabela de saldos + checkpoint da projeção
"""
import json
import sqlite3
from pathlib import Path

PASTA = Path(__file__).parent
ESCRITA = PASTA / "escrita.db"
LEITURA = PASTA / "leitura.db"


# ---------------------------------------------------------------- write model
class RegraDeNegocioViolada(Exception):
    pass


class ConflitoDeConcorrencia(Exception):
    pass


def abrir_escrita():
    db = sqlite3.connect(ESCRITA)
    db.execute("""
        CREATE TABLE IF NOT EXISTS eventos (
            seq       INTEGER PRIMARY KEY AUTOINCREMENT,  -- ordem global
            conta_id  TEXT    NOT NULL,
            versao    INTEGER NOT NULL,                   -- ordem dentro da conta
            tipo      TEXT    NOT NULL,
            dados     TEXT    NOT NULL,
            UNIQUE (conta_id, versao)                     -- concorrência otimista
        )""")
    return db


def carregar_conta(db, conta_id):
    """Reidrata o estado da conta relendo os eventos dela (event sourcing)."""
    estado = {"aberta": False, "saldo": 0, "versao": 0}
    for tipo, dados in db.execute(
            "SELECT tipo, dados FROM eventos WHERE conta_id = ? ORDER BY versao",
            (conta_id,)):
        d = json.loads(dados)
        if tipo == "ContaAberta":
            estado["aberta"] = True
        elif tipo == "ValorDepositado":
            estado["saldo"] += d["valor"]
        elif tipo == "ValorSacado":
            estado["saldo"] -= d["valor"]
        estado["versao"] += 1
    return estado


def gravar_evento(db, conta_id, versao_lida, tipo, dados):
    try:
        with db:  # transação
            db.execute(
                "INSERT INTO eventos (conta_id, versao, tipo, dados) VALUES (?, ?, ?, ?)",
                (conta_id, versao_lida + 1, tipo, json.dumps(dados, ensure_ascii=False)))
    except sqlite3.IntegrityError:
        raise ConflitoDeConcorrencia(
            f"{conta_id}: outra escrita gravou a versão {versao_lida + 1} antes")


def tratar_comando(db, comando, estado=None):
    """Command handler: valida a regra de negócio e grava UM evento.
    Não devolve dado de leitura (CQS): quem quer ler consulta o read model."""
    tipo, conta_id = comando["tipo"], comando["conta_id"]
    estado = estado or carregar_conta(db, conta_id)
    if tipo == "AbrirConta":
        if estado["aberta"]:
            raise RegraDeNegocioViolada(f"{conta_id} já existe")
        gravar_evento(db, conta_id, estado["versao"], "ContaAberta",
                      {"titular": comando["titular"]})
    elif tipo == "Depositar":
        if not estado["aberta"]:
            raise RegraDeNegocioViolada(f"{conta_id} não existe")
        gravar_evento(db, conta_id, estado["versao"], "ValorDepositado",
                      {"valor": comando["valor"]})
    elif tipo == "Sacar":
        if comando["valor"] > estado["saldo"]:
            raise RegraDeNegocioViolada(
                f"saldo insuficiente em {conta_id}: tem {estado['saldo']}, pediu {comando['valor']}")
        gravar_evento(db, conta_id, estado["versao"], "ValorSacado",
                      {"valor": comando["valor"]})
    else:
        raise ValueError(f"comando desconhecido: {tipo}")


# ----------------------------------------------------------------- read model
def abrir_leitura():
    db = sqlite3.connect(LEITURA)
    db.executescript("""
        CREATE TABLE IF NOT EXISTS saldos (
            conta_id TEXT PRIMARY KEY, titular TEXT, saldo INTEGER, movimentos INTEGER);
        CREATE TABLE IF NOT EXISTS checkpoint (
            projecao TEXT PRIMARY KEY, ultimo_seq INTEGER);
    """)
    return db


def projetar(escrita, leitura, limite=None):
    """Projeção: lê eventos depois do checkpoint e atualiza o read model.
    Read model e checkpoint mudam na MESMA transação: rodar duas vezes não duplica."""
    row = leitura.execute(
        "SELECT ultimo_seq FROM checkpoint WHERE projecao = 'saldos'").fetchone()
    ultimo = row[0] if row else 0
    sql = "SELECT seq, conta_id, tipo, dados FROM eventos WHERE seq > ? ORDER BY seq"
    if limite:
        sql += f" LIMIT {int(limite)}"
    eventos = escrita.execute(sql, (ultimo,)).fetchall()
    with leitura:
        for seq, conta_id, tipo, dados in eventos:
            d = json.loads(dados)
            if tipo == "ContaAberta":
                leitura.execute("INSERT INTO saldos VALUES (?, ?, 0, 0)",
                                (conta_id, d["titular"]))
            else:
                delta = d["valor"] if tipo == "ValorDepositado" else -d["valor"]
                leitura.execute(
                    "UPDATE saldos SET saldo = saldo + ?, movimentos = movimentos + 1 "
                    "WHERE conta_id = ?", (delta, conta_id))
            ultimo = seq
        leitura.execute("INSERT OR REPLACE INTO checkpoint VALUES ('saldos', ?)", (ultimo,))
    return len(eventos)


def reconstruir(escrita, leitura):
    """Replay: joga o read model fora e refaz do evento 1."""
    with leitura:
        leitura.execute("DELETE FROM saldos")
        leitura.execute("DELETE FROM checkpoint")
    return projetar(escrita, leitura)


def consultar_saldos(leitura):
    """Query: só lê, nunca muda estado, não passa pelo write model."""
    return leitura.execute(
        "SELECT conta_id, titular, saldo, movimentos FROM saldos ORDER BY conta_id").fetchall()


# ---------------------------------------------------------------- demonstração
def mostrar(titulo, leitura):
    print(f"\n[{titulo}]")
    linhas = consultar_saldos(leitura)
    if not linhas:
        print("  (read model vazio)")
    for conta_id, titular, saldo, mov in linhas:
        print(f"  {conta_id} {titular:<6} saldo={saldo:>4}  movimentos={mov}")


def main():
    for arquivo in (ESCRITA, LEITURA):
        arquivo.unlink(missing_ok=True)
    escrita, leitura = abrir_escrita(), abrir_leitura()

    print("1) Comandos chegam ao write model")
    comandos = [
        {"tipo": "AbrirConta", "conta_id": "C1", "titular": "Ana"},
        {"tipo": "AbrirConta", "conta_id": "C2", "titular": "Bruno"},
        {"tipo": "Depositar", "conta_id": "C1", "valor": 100},
        {"tipo": "Depositar", "conta_id": "C2", "valor": 50},
        {"tipo": "Sacar", "conta_id": "C1", "valor": 30},
        {"tipo": "Sacar", "conta_id": "C2", "valor": 80},  # viola a regra
    ]
    for c in comandos:
        try:
            tratar_comando(escrita, c)
            print(f"  aceito:    {c}")
        except RegraDeNegocioViolada as erro:
            print(f"  rejeitado: {c} -> {erro}")
    total = escrita.execute("SELECT COUNT(*) FROM eventos").fetchone()[0]
    print(f"  eventos gravados em escrita.db: {total}")

    mostrar("2) Query ANTES da projeção rodar: consistência eventual", leitura)

    n = projetar(escrita, leitura, limite=3)
    mostrar(f"3) Projeção processou só {n} eventos (atraso parcial)", leitura)

    n = projetar(escrita, leitura)
    mostrar(f"4) Projeção alcançou o write model (+{n} eventos)", leitura)

    n = projetar(escrita, leitura)
    print(f"\n5) Rodar a projeção de novo processa {n} eventos: o checkpoint evita contar duas vezes")

    print("\n6) Concorrência otimista: dois handlers leem a mesma versão de C1")
    estado_a = carregar_conta(escrita, "C1")
    estado_b = carregar_conta(escrita, "C1")
    tratar_comando(escrita, {"tipo": "Sacar", "conta_id": "C1", "valor": 60}, estado_a)
    print("  handler A sacou 60 (saldo lido era 70)")
    try:
        tratar_comando(escrita, {"tipo": "Sacar", "conta_id": "C1", "valor": 60}, estado_b)
    except ConflitoDeConcorrencia as erro:
        print(f"  handler B recusado: {erro}")
    try:
        tratar_comando(escrita, {"tipo": "Sacar", "conta_id": "C1", "valor": 60})
    except RegraDeNegocioViolada as erro:
        print(f"  handler B releu e tentou de novo: {erro}")
    projetar(escrita, leitura)
    mostrar("   read model depois do saque de A", leitura)

    print("\n7) Replay: alguém corrompe o read model à mão")
    with leitura:
        leitura.execute("UPDATE saldos SET saldo = 999999 WHERE conta_id = 'C1'")
    mostrar("   read model corrompido", leitura)
    n = reconstruir(escrita, leitura)
    mostrar(f"   read model reconstruído do zero com {n} eventos", leitura)

    print("\n8) Estado de C1 em cada versão (consulta temporal sobre o log):")
    saldo = 0
    for versao, tipo, dados in escrita.execute(
            "SELECT versao, tipo, dados FROM eventos WHERE conta_id='C1' ORDER BY versao"):
        valor = json.loads(dados).get("valor", 0)
        saldo += -valor if tipo == "ValorSacado" else valor
        print(f"  v{versao} {tipo:<16} saldo={saldo}")


if __name__ == "__main__":
    main()
```

Saída real da execução:

```text
1) Comandos chegam ao write model
  aceito:    {'tipo': 'AbrirConta', 'conta_id': 'C1', 'titular': 'Ana'}
  aceito:    {'tipo': 'AbrirConta', 'conta_id': 'C2', 'titular': 'Bruno'}
  aceito:    {'tipo': 'Depositar', 'conta_id': 'C1', 'valor': 100}
  aceito:    {'tipo': 'Depositar', 'conta_id': 'C2', 'valor': 50}
  aceito:    {'tipo': 'Sacar', 'conta_id': 'C1', 'valor': 30}
  rejeitado: {'tipo': 'Sacar', 'conta_id': 'C2', 'valor': 80} -> saldo insuficiente em C2: tem 50, pediu 80
  eventos gravados em escrita.db: 5

[2) Query ANTES da projeção rodar: consistência eventual]
  (read model vazio)

[3) Projeção processou só 3 eventos (atraso parcial)]
  C1 Ana    saldo= 100  movimentos=1
  C2 Bruno  saldo=   0  movimentos=0

[4) Projeção alcançou o write model (+2 eventos)]
  C1 Ana    saldo=  70  movimentos=2
  C2 Bruno  saldo=  50  movimentos=1

5) Rodar a projeção de novo processa 0 eventos: o checkpoint evita contar duas vezes

6) Concorrência otimista: dois handlers leem a mesma versão de C1
  handler A sacou 60 (saldo lido era 70)
  handler B recusado: C1: outra escrita gravou a versão 4 antes
  handler B releu e tentou de novo: saldo insuficiente em C1: tem 10, pediu 60

[   read model depois do saque de A]
  C1 Ana    saldo=  10  movimentos=3
  C2 Bruno  saldo=  50  movimentos=1

7) Replay: alguém corrompe o read model à mão

[   read model corrompido]
  C1 Ana    saldo=999999  movimentos=3
  C2 Bruno  saldo=  50  movimentos=1

[   read model reconstruído do zero com 6 eventos]
  C1 Ana    saldo=  10  movimentos=3
  C2 Bruno  saldo=  50  movimentos=1

8) Estado de C1 em cada versão (consulta temporal sobre o log):
  v1 ContaAberta      saldo=0
  v2 ValorDepositado  saldo=100
  v3 ValorSacado      saldo=70
  v4 ValorSacado      saldo=10
```

Como ler a saída:

- **Passos 2 e 3 (consistência eventual):** com cinco eventos gravados, a query devolve vazio; depois de uma projeção parcial, C1 aparece com 100, sem o saque de 30.
- **Passo 6 (concorrência otimista):** A e B leram saldo 70; sem a restrição de versão, os dois saques de 60 passariam e o saldo ficaria negativo.
- **Passo 7 (replay):** o read model corrompido volta ao valor certo relendo os eventos, porque é descartável.

## Erros comuns e confusões sobre CQRS

- **Achar que CQRS exige event sourcing, fila ou dois bancos.** Nenhum dos três é obrigatório. O Azure diz que mensageria "isn't a requirement for CQRS" ([Microsoft, CQRS](https://learn.microsoft.com/azure/architecture/patterns/cqrs)).
- **Aplicar no sistema inteiro.** Fowler e Young recomendam limitar a um bounded context ([Fowler, CQRS](https://martinfowler.com/bliki/CQRS.html); [CQRS Journey, Reference 2](https://learn.microsoft.com/previous-versions/msp-n-p/jj591573(v=pandp.10))).
- **Ler o read model para validar um comando.** A regra de negócio deve decidir com o write model; o read model pode estar atrasado. No exercício, o saque consulta os eventos, não a tabela `saldos`.
- **Projeção não idempotente.** O Azure lembra que a entrega costuma ser "at least once"; sem checkpoint ou chave, o read model diverge do log ([Microsoft, Event Sourcing](https://learn.microsoft.com/azure/architecture/patterns/event-sourcing)).
- **Efeitos externos durante o replay.** Fowler avisa que, se os eventos disparam mensagens para sistemas externos, "then things will go wrong" no replay, porque esses sistemas não distinguem replay de processamento real ([Fowler, Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)).

## Como o CQRS se conecta com os outros pontos do laboratório

- **Ponto 01 — Singer:** o `STATE` com bookmarks é o primo do checkpoint de projeção; ambos respondem "até onde já processei".
- **Ponto 02 — Meltano:** ao orquestrar taps e targets, faz o papel do processo que roda a projeção periodicamente; o intervalo define a janela de dado desatualizado.
- **Ponto 03 — dlt:** `merge` e `replace` são as duas estratégias do read model: atualização idempotente e reconstrução completa.
- **Ponto 04 — Kubernetes e OKD:** leitura e escrita separadas podem escalar com números de réplicas diferentes, o benefício que Fowler e o Azure apontam.
- **Ponto 05 — GitOps:** a ideia de estado derivado de um log aparece de novo: o Git é o registro declarativo e o cluster é reconciliado a partir dele, assim como o read model é reconstruído a partir dos eventos. É analogia, não equivalência: GitOps guarda o estado desejado, não um histórico de fatos de negócio.

## Perguntas de revisão sobre CQRS

<details>
<summary>1. Qual a diferença entre CQS e CQRS?</summary>

CQS (Bertrand Meyer) separa métodos de um objeto em comandos, que mudam estado e não retornam valor, e queries, que retornam valor sem efeito colateral. CQRS leva a separação para a arquitetura: dois modelos, um para escrita e outro para leitura.
</details>

<details>
<summary>2. CQRS exige event sourcing? Justifique com uma fonte.</summary>

Não. O CQRS Journey diz que nenhum dos dois implica o outro, e o Azure descreve CQRS com um único banco compartilhado. Event sourcing apenas facilita reconstruir read models por replay.
</details>

<details>
<summary>3. No exercício, por que o comando Sacar não consulta a tabela de saldos do read model?</summary>

Porque o read model é eventualmente consistente e pode estar atrasado. A regra de saldo precisa do estado autoritativo, reconstruído a partir dos eventos do write model.
</details>

<details>
<summary>4. Que dois mecanismos do exercício evitam dados errados em situações de concorrência e repetição?</summary>

A restrição `UNIQUE (conta_id, versao)` recusa a segunda escrita feita sobre uma versão desatualizada (concorrência otimista). O checkpoint gravado na mesma transação do read model impede que a projeção aplique o mesmo evento duas vezes.
</details>

<details>
<summary>5. Um ELT com dlt que copia tabelas da aplicação para um banco analítico é CQRS?</summary>

Parcialmente análogo, mas não é CQRS. Parece uma materialized view ou um Reporting Database: separado, desnormalizado e eventualmente consistente. Falta servir a própria aplicação, ter esquema sob o mesmo dono e garantia transacional entre decisão e evento.
</details>

## Fontes consultadas (acesso em 2026-12-11)

- Martin Fowler, "CQRS" (14/07/2011): https://martinfowler.com/bliki/CQRS.html
- Martin Fowler, "CommandQuerySeparation" (05/12/2005): https://martinfowler.com/bliki/CommandQuerySeparation.html
- Martin Fowler, "Event Sourcing" (12/12/2005): https://martinfowler.com/eaaDev/EventSourcing.html
- Martin Fowler, "Reporting Database" (02/04/2014): https://martinfowler.com/bliki/ReportingDatabase.html
- Greg Young, "CQRS Documents" (PDF): https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf (o endereço https://cqrs.files.wordpress.com/2010/11/cqrs_documents.pdf redireciona para ele)
- Microsoft Azure Architecture Center, "CQRS pattern": https://learn.microsoft.com/azure/architecture/patterns/cqrs
- Microsoft Azure Architecture Center, "Event Sourcing pattern": https://learn.microsoft.com/azure/architecture/patterns/event-sourcing
- Microsoft Azure Architecture Center, "Materialized View pattern": https://learn.microsoft.com/azure/architecture/patterns/materialized-view
- Microsoft patterns & practices, "CQRS Journey" (2012): https://learn.microsoft.com/previous-versions/msp-n-p/jj554200(v=pandp.10)
- CQRS Journey, "Reference 2: Introducing the CQRS Pattern": https://learn.microsoft.com/previous-versions/msp-n-p/jj591573(v=pandp.10)
- CQRS Journey, "Reference 3: Introducing Event Sourcing": https://learn.microsoft.com/previous-versions/msp-n-p/jj591559(v=pandp.10)
- Especificação Singer (hospedada pelo Meltano Hub): https://hub.meltano.com/singer/spec
- dlt, "Incremental loading": https://dlthub.com/docs/general-usage/incremental-loading
