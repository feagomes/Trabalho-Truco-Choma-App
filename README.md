# Trabalho Truco Choma

Base da aplicação web para uma partida de truco paulista adaptado em duplas. A [documentação do projeto](https://github.com/feagomes/Trabalho-Truco-Choma) contém regras, requisitos e diagramas. O [contrato HTTP](docs/api.md) orienta a integração.

## Estrutura

- **frontend/** — React, Vite e TypeScript.
- **backend/** — Express e TypeScript.
- **docs/** — Contrato da API e pasta de evidências da integração.

## Como executar

Requisitos: Node.js 22.12 ou superior e npm. Na raiz do projeto:

1. Instale as dependências:
   ```sh
   npm --prefix frontend ci
   npm --prefix backend ci
   ```
2. Inicie frontend e backend em terminais separados:
   ```sh
   npm --prefix frontend run dev
   ```
   ```sh
   npm --prefix backend run dev
   ```
3. Abra [http://localhost:5173](http://localhost:5173) no navegador. A API fica disponível em [http://localhost:3000/health](http://localhost:3000/health).

## TTC Sprint 1

| Tarefa | Responsável | Sequência sugerida de commits |
| --- | --- | --- |
| [TTC-1 · Front Web](https://fealgo.atlassian.net/browse/TTC-1) | Felipe Almeida Gomes | Lobby e navegação → mesa e ações → integração e evidências. |
| [TTC-2 · Back](https://fealgo.atlassian.net/browse/TTC-2) | Diego Suárez | Salas, sessões e API → regras da partida → integração e testes. |

Felipe pode montar as telas com dados locais seguindo o contrato enquanto Diego implementa a API. Para validar a entrega, abram quatro abas independentes, criem uma sala, joguem até 12 pontos e confiram o truco, a privacidade das cartas e a recuperação da tela ao recarregar.
