# statement-importer

[![ci](https://github.com/YudiKojima/statement-importer/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/YudiKojima/statement-importer/actions/workflows/ci.yml)

**Português** | [English](README.en.md)

Pipeline assíncrono de importação de extratos bancários em CSV: um projeto de portfólio de Docker em .NET 10.

## O problema

Importar um CSV grande dentro da requisição HTTP dá timeout, duplica dados quando o usuário reenvia e não mostra progresso. Este projeto resolve isso com um pipeline assíncrono: a API grava o arquivo e responde na hora, e workers processam o CSV em blocos idempotentes.

Cada conceito de Docker aqui (imagem, build, volume, rede, compose) existe porque o sistema precisa dele, e as principais afirmações abaixo são verificadas por provas executáveis no CI.

## Demo

![Upload de um CSV de 1 milhão de linhas, acompanhamento do progresso e navegação pelas linhas rejeitadas e transações](docs/assets/demo.gif)

Um milhão de linhas, três workers, acelerado 2×.

## Arquitetura

```mermaid
flowchart LR
    browser([navegador]) -- ":8080" --> proxy
    subgraph public [rede public]
        proxy[proxy<br/>nginx + Blazor WASM]
    end
    subgraph internal [rede internal]
        api[api<br/>Native AOT]
        worker[worker<br/>EF Core]
        migrator[migrator<br/>one-shot]
        postgres[(postgres)]
        rabbitmq[[rabbitmq]]
        uploads[(volume uploads)]
    end
    proxy -- "/api" --> api
    api -- grava CSV --> uploads
    uploads -- lê CSV --> worker
    api -- ImportRequested --> rabbitmq
    rabbitmq -- ImportRequested / ProcessChunk --> worker
    api --> postgres
    worker --> postgres
    migrator -- schema --> postgres
```

- **proxy**: nginx sem root. Serve o frontend Blazor WebAssembly e repassa `/api`. Única porta publicada (8080).
- **api**: Minimal API em Native AOT, numa imagem chiseled sem shell. Grava o upload em disco em streaming, calcula o SHA-256 e publica na fila.
- **worker**: EF Core. Processa blocos de 10.000 linhas e só dá ack depois do commit, então um worker morto nunca duplica dados.
- **migrator**: bundle de migrations do EF Core. Roda uma vez e sai antes de `api` e `worker` subirem.
- **postgres 17** e **rabbitmq 4** (quorum queues), só na rede interna.

## Como rodar

Requisitos: Docker com Compose. O SDK do .NET 10 só é necessário para o gerador de CSV.

```bash
for s in postgres_password db_owner_password db_app_password; do cp secrets/$s.txt.example secrets/$s.txt; done
docker compose up -d --wait
```

Abra `http://localhost:8080` para enviar um arquivo e acompanhar o progresso, as linhas rejeitadas e as transações importadas. A documentação interativa da API fica em `http://localhost:8080/api/docs`.

Para gerar um CSV de 1 milhão de linhas e enviá-lo com `curl`:

```bash
dotnet run tools/generate-csv.cs -- --lines 1000000 --seed 42 --out data/1m.csv
curl -X POST --data-binary @data/1m.csv -H "Content-Type: text/csv" "localhost:8080/api/imports?fileName=1m.csv"
```

A resposta `202` traz o `id`; o progresso fica em `GET localhost:8080/api/imports/{id}`.

Para comparar 1 e 3 workers: `docker compose up -d --wait --scale worker=3`.

## Medições verificadas

Feitas no stack real, com o `compose.yml` deste repositório. Os tempos são de uma máquina local; nos runners do CI, mais lentos, ficam em ~67 s com 1 worker e ~28 s com 3.

| Cenário | Resultado |
|---|---|
| Upload de 1M de linhas (~50 MB) | `202` em ~0,25 s |
| Processamento com 1 worker | ~36 s |
| Processamento com 3 workers | ~15 s |
| `docker kill` num worker no meio da importação | contagem exata, zero duplicatas |
| RabbitMQ parado | `api` e `worker` reiniciam pelo restart policy e voltam `healthy` |
| Fila `process-chunk` esvaziada à força | o reconciliador republica os 81 blocos pendentes |
| Upload acima de 200 MiB | `413`, sem deixar arquivo para trás |
| Tamanho comprimido das imagens (CI) | `api` 17,3 MB · `worker` 44,5 MB · `migrator` 49,4 MB · `proxy` 32,0 MB |
| Usuário dos containers | UID 1654 (não root); UID 101 no proxy |

Em todo pull request e push na `master`, as provas falham o build se um worker morto quebrar a contagem exata, se o `413` não vier, se uma imagem passar da meta de tamanho ou se um container rodar como root. Os tempos de 1 × 3 workers são reportados pelo CI, mas não reprovam o build. O tempo de upload, a ausência de arquivos sobrando e as linhas de RabbitMQ e do reconciliador foram medidos à mão. O job summary de cada execução traz os tamanhos, os tempos e uma comparação de CVEs entre as imagens chiseled e as padrão.

## Decisões de arquitetura

Cada registro explica o contexto e as alternativas.

- [**API em Native AOT, worker com EF Core**](docs/architecture/decisions/0001-api-aot-worker-ef-core.md): imagem da API pequena e de startup rápido, com Dapper.AOT; o worker fica com o EF Core, cujo suporte a AOT é experimental, pelas migrations e transações.
- [**Healthcheck pelo próprio binário**](docs/architecture/decisions/0002-healthcheck-pelo-proprio-binario.md): imagens sem shell não têm `curl`, então a aplicação verifica a si mesma.
- [**Blocos idempotentes, ack após o commit**](docs/architecture/decisions/0003-processamento-em-blocos-idempotente.md): uma queda significa reprocessar, nunca duplicar.
- [**Limite de CPU e memória no worker**](docs/architecture/decisions/0004-limite-de-recursos-no-worker.md): 0,5 CPU e 256 MB tornam a escala mensurável e protegem o host.
- [**Migrator one-shot**](docs/architecture/decisions/0005-schema-do-ef-core-aplicado-por-migrator.md): o schema é aplicado por um container dedicado, não pelas aplicações ao subir.
- [**Papéis de banco com privilégio mínimo**](docs/architecture/decisions/0006-papeis-de-banco-com-privilegio-minimo.md): `api` e `worker` só leem e gravam dados; o `migrator` é dono do schema.
- [**Provas executáveis contra o stack real**](docs/architecture/decisions/0007-provas-executaveis-contra-o-stack-real.md): as principais afirmações sobre os containers são verificadas no CI, não só declaradas.
- [**Proxy como única borda**](docs/architecture/decisions/0008-proxy-como-unica-borda.md): um único nginx serve o frontend e `/api`, e a API fica na rede interna.
- [**Exceções do Trivy com prazo**](docs/architecture/decisions/0009-excecoes-do-trivy-com-prazo.md): uma CVE que não se aplica a esta configuração só pode ser ignorada no gate com justificativa escrita e data de expiração.

## Provas

Com o stack em pé:

```bash
bash proofs/run-all.sh
```

Leva alguns minutos e inclui três importações de 1M de linhas. Cada prova também roda sozinha, por exemplo `bash proofs/resilience.sh`. Se a sua máquina já usa as portas 5432, 5672 ou 15672, rode `IGNORE_HOST_PORTS=5432 bash proofs/run-all.sh`; o CI nunca define essa variável.

| Prova | O que verifica |
|---|---|
| `healthy.sh` | Todos os serviços ficam healthy em até 60 s e o migrator sai com código 0 |
| `network.sh` | Só o proxy publica porta; a API fica só na rede interna |
| `proxy.sh` | Fallback do SPA, repasse de `/api` e o limite de upload de 200 MiB |
| `security.sh` | Nenhuma imagem de app roda como root; sem shell em `api` e `worker`; papel de banco com privilégio mínimo |
| `image-size.sh` | Tamanho comprimido das imagens dentro da meta |
| `volume.sh` | Os dados sobrevivem a `compose down` + `up` |
| `scale.sh` | Mede 1 × 3 workers numa importação de 1M de linhas |
| `resilience.sh` | Matar um worker no meio da importação ainda dá a contagem exata |

O CI também roda 39 testes unitários e 21 de integração com Testcontainers (Postgres e RabbitMQ reais), escaneia as imagens com o Trivy e as publica no GHCR.

## Como regravar a demo

`bash tools/demo/record.sh` regera o `docs/assets/demo.gif` com Playwright e ffmpeg num container. Ele reconstrói as imagens e apaga os volumes do stack, para a demo partir de um banco vazio.

## Documentação

- [System design](docs/architecture/system-design.md): serviços, fluxo de dados, imagens, testes e CI.
- [Decisões de arquitetura (ADRs)](docs/architecture/decisions/).
- [Visão do projeto e fases](docs/project-overview.md).
