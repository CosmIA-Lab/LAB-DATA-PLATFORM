# Mapa do estudo — como as seis peças formam uma plataforma de dados

**Em uma frase.** Extratores leem dados de sistemas de origem e carregadores gravam num banco de leitura (Singer, Meltano ou dlt); esses pipelines rodam como jobs agendados num cluster (Kubernetes ou OKD); o que roda no cluster é declarado num repositório Git e aplicado por um agente (GitOps); e o banco que recebe os dados é uma cópia separada só para leitura. O ponto 06 mostra até onde isso se parece com o modelo de leitura do CQRS e onde a comparação quebra: uma cópia feita por ELT é um banco de relatórios (o *Reporting Database* de Martin Fowler), não CQRS completo.

## O desenho inteiro

```mermaid
flowchart LR
    subgraph Origem["Sistemas de origem (onde os dados são escritos)"]
        API[API de terceiros]
        DB[(Banco transacional)]
    end

    subgraph Pipeline["Pipeline de dados (pontos 01, 02 e 03)"]
        TAP[Extrator<br/>tap Singer ou source dlt]
        TGT[Carregador<br/>target Singer ou destination dlt]
        TAP --> TGT
    end

    subgraph Cluster["Cluster (ponto 04)"]
        CJ[CronJob que roda o pipeline]
    end

    subgraph Git["Repositório Git (ponto 05)"]
        MAN[Manifestos YAML do CronJob]
    end

    AGENTE[Agente GitOps<br/>Argo CD ou Flux]
    LEITURA[(Banco de análise<br/>cópia só para leitura, ponto 06)]

    API --> TAP
    DB --> TAP
    TGT --> LEITURA
    MAN -->|o agente puxa| AGENTE
    AGENTE -->|aplica e corrige desvios| CJ
    CJ -->|executa| Pipeline
```

## O papel de cada peça

| Peça | Camada | O que ela resolve | Alternativa direta no estudo |
|---|---|---|---|
| Singer | Protocolo de dados | Extrator e carregador falam JSON pelo stdout, então qualquer extrator funciona com qualquer carregador | dlt dispensa o protocolo |
| Meltano | Gestão de pipelines | Instala, configura, guarda o estado incremental e roda extratores e carregadores Singer | dlt, que faz isso em código Python |
| dlt | Biblioteca de pipelines | Pipeline escrito em Python, com schema inferido e dados aninhados normalizados | Singer com Meltano |
| Kubernetes e OKD | Execução | Roda o pipeline como job agendado, reinicia quando falha, isola configuração e segredos | OKD é um Kubernetes com mais coisas embutidas |
| GitOps | Entrega | O estado do cluster é o que está no Git; o agente corrige qualquer mudança feita à mão | Pipeline de CI que executa `kubectl apply` (modelo push) |
| CQRS | Arquitetura | Escrita e leitura com modelos separados dentro do mesmo sistema, ligados por eventos, aceitando atraso na leitura. O banco de análise alimentado por ELT lembra o modelo de leitura, mas é um banco de relatórios, não CQRS completo | Um modelo único para ler e escrever |

## Três ideias que atravessam todos os pontos

1. **Estado declarado e reconciliado.** O `state.json` do Singer, o estado incremental do dlt, o `spec` de um objeto Kubernetes e o repositório Git do GitOps são a mesma ideia: registrar onde se quer estar e deixar um processo levar o sistema até lá.
2. **Consistência eventual.** A cópia feita pelo pipeline e o modelo de leitura do CQRS chegam atrasados em relação à origem. Saber quanto atraso o negócio aceita é uma decisão de projeto, não um detalhe técnico.
3. **Contrato entre peças.** Mensagens SCHEMA e RECORD no Singer, schema inferido no dlt, manifesto YAML no Kubernetes e eventos no CQRS. Quem quebra o contrato quebra quem está do outro lado.

## Ordem sugerida e tempo estimado

| Ordem | Ponto | Leitura | Exercício |
|---|---|---|---|
| 1 | 01 Singer | 40 min | 30 min |
| 2 | 02 Meltano | 40 min | 40 min |
| 3 | 03 dlt | 40 min | 40 min |
| 4 | 04 Kubernetes e OKD | 60 min | 60 min |
| 5 | 05 GitOps | 40 min | 60 min |
| 6 | 06 CQRS | 40 min | 30 min |

Total aproximado: 9 horas, divididas em 6 sessões de 1h30.
