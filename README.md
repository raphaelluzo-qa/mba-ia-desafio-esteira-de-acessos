# Esteira de acessos da Nimbus

API em Python para processar pedidos de admissão e desligamento em texto livre. O Gemini interpreta o pedido, a política determina os acessos e o código garante aprovação, paralelismo, retentativa, idempotência e auditoria.

## Visão geral

| Componente | Tecnologia |
|---|---|
| Agente e workflow | Google ADK `2.15.1` |
| Modelo | Gemini, configurável por `ESTEIRA_MODELO` |
| API | FastAPI + Uvicorn |
| Chamadas externas | `httpx` assíncrono |
| Diretório | MCP Streamable HTTP |
| Persistência | SQLite + `SqliteSessionService` |
| Ambiente | Python 3.12+ e `uv` |

O modelo recebe apenas a conversa do RH e devolve um `PedidoExtraido`. Ele não escolhe permissões, não conhece a política e não chama os sistemas.

## Arquitetura

```mermaid
flowchart TD
    START --> carregar_diretorio --> interpretar --> validar
    validar -- incompleto --> perguntar_rh --> registrar_resposta --> interpretar
    validar -- admissão --> calcular_acessos
    calcular_acessos --> provisionar_email --> juntar_admissao
    calcular_acessos --> provisionar_github --> juntar_admissao
    calcular_acessos --> provisionar_chat --> juntar_admissao
    calcular_acessos --> provisionar_nuvem --> juntar_admissao
    calcular_acessos --> aprovar_sensiveis --> provisionar_sensiveis --> juntar_admissao
    juntar_admissao --> concluir
    validar -- desligamento --> planejar_revogacao
    planejar_revogacao --> revogar_email --> juntar_desligamento
    planejar_revogacao --> revogar_github --> juntar_desligamento
    planejar_revogacao --> revogar_chat --> juntar_desligamento
    planejar_revogacao --> revogar_nuvem --> juntar_desligamento
    juntar_desligamento --> concluir
```

### Componentes

| Arquivo | Responsabilidade |
|---|---|
| `esteira/interpretacao.py` | Agente `interpretar`, schema de saída e validação contra o texto e o diretório |
| `esteira/diretorio.py` | Cliente MCP das ferramentas `listar_times`, `consultar_time`, `listar_cargos` e `consultar_colaborador` |
| `esteira/politica.py` | Cálculo de acessos, plano de revogação e geração do e-mail |
| `esteira/workflow.py` | Grafo ADK, pendências humanas, paralelismo, retentativas e retomada |
| `esteira/sistemas.py` | Criação e revogação idempotentes nos quatro sistemas |
| `esteira/persistencia.py` | Estado da API, pendências, acessos e trilha em SQLite |
| `esteira/trilha.py` | Plugin do ADK para registrar execuções e nós |
| `esteira/api.py` | Rotas HTTP e ciclo de vida da aplicação |

### Decisões principais

- **O agente apenas extrai dados.** A política e as escritas ficam em código determinístico.
- **A validação acontece antes de qualquer acesso.** Dados faltantes ou inexistentes geram uma pendência para o RH.
- **A aprovação não bloqueia os acessos comuns.** O ramo de aprovação fica em paralelo com os quatro sistemas; a junção espera todos.
- **Cada cliente pode ser repetido.** A operação consulta o estado real quando necessário e reconcilia escritas que podem ter sido aplicadas antes do erro.
- **A pausa sobrevive ao reinício.** As sessões ADK ficam em `var/sessoes.db`; pedidos, pendências e trilha ficam em `var/esteira.db`.

## Garantias

### 1. A política decide os acessos

`esteira/politica.py:calcular_acessos` soma `todos`, `por_time[time]` e `por_nivel[nivel]`, remove repetições e separa os acessos sensíveis. O workflow só usa a lista calculada por `esteira/workflow.py:calcular_acessos_no`.

O modelo não recebe `dados/politica.json` nem escolhe acesso. `esteira/interpretacao.py:validar` também confere os valores extraídos contra o texto do RH e o catálogo MCP antes de liberar o workflow.

### 2. Nada sensível é criado sem aprovação

`esteira/workflow.py:aprovar_sensiveis` cria uma `RequestInput` com gestor e recursos sensíveis. `provisionar_sensiveis` executa somente quando a resposta contém exatamente `aprovado: true`; `false` conclui sem erro.

A pendência e a decisão são persistidas. `Esteira.responder` fecha a pendência de forma condicional e retoma a mesma sessão ADK, por isso uma resposta repetida recebe `409`.

### 3. Cada acesso acontece uma vez

`esteira/sistemas.py:_garantir` verifica o estado, reconcilia erros transitórios e registra o resultado. O chat usa `Idempotency-Key`; e-mail e GitHub usam a idempotência nativa; a nuvem lê antes de cada criação, pois não possui chave de idempotência.

`RETRY_SISTEMAS` repete apenas falhas transitórias. A lista de recursos já vem fixada pela política.

### 4. Os quatro sistemas são provisionados em paralelo

`esteira/workflow.py:montar_workflow` cria um ramo assíncrono para e-mail, GitHub, chat e nuvem. `juntar_admissao` e `juntar_desligamento` esperam todos os ramos terminarem.

O paralelismo está no grafo e no `httpx` assíncrono, não depende de decisão do modelo.

### 5. O desligamento não deixa acesso residual

`esteira/politica.py:planejar_revogacao` reúne todos os times e canais da política, inclusive os sensíveis. Na nuvem, `revogar_nuvem` lista e remove todas as atribuições do e-mail.

As revogações usam o e-mail validado pelo diretório MCP e confinam cada operação ao recurso da pessoa. A repetição consulta o estado, portanto uma remoção já aplicada não é executada novamente.

## Como rodar

### Pré-requisitos

- Python 3.12+
- `uv`
- Chave de API do Google AI Studio

### Configuração

```bash
cp .env.example .env
# Preencha GOOGLE_API_KEY no arquivo .env
uv sync
```

Variáveis disponíveis:

| Variável | Obrigatória | Padrão |
|---|---|---|
| `GOOGLE_API_KEY` | sim | — |
| `ESTEIRA_MODELO` | não | `gemini-3.8-flash` |
| `NIMBUS_SISTEMAS_URL` | não | `http://localhost:8100` |
| `NIMBUS_DIRETORIO_URL` | não | `http://localhost:8765/mcp` |
| `ESTEIRA_BANCO` | não | `var/esteira.db` |

O `.env` é ignorado pelo Git; `.env.example` contém somente os nomes das variáveis.

### Iniciar os serviços

Em três terminais, na raiz:

```bash
uv run nimbus-sistemas
uv run nimbus-diretorio
uv run esteira-api
```

A API fica em `http://localhost:8000`.

### Usar a API

| Método | Rota | Resultado |
|---|---|---|
| `POST` | `/pedidos` | Abre o pedido; `201` |
| `POST` | `/pedidos/{pedido_id}/respostas` | Responde pendência; `200` ou `409` |
| `GET` | `/pedidos/{pedido_id}` | Consulta o pedido |
| `GET` | `/pedidos/{pedido_id}/trilha` | Consulta a trilha cronológica |

Abrir pedido:

```bash
curl -X POST http://localhost:8000/pedidos \
  -H 'Content-Type: application/json' \
  -d '{"texto":"Admissão da Carla Mendes, engenheira de software plena no time de Risco"}'
```

Responder pendência de dado:

```bash
curl -X POST http://localhost:8000/pedidos/PEDIDO_ID/respostas \
  -H 'Content-Type: application/json' \
  -d '{"pendencia_id":"PENDENCIA_ID","resposta":{"texto":"É do time de Dados"}}'
```

Responder aprovação:

```bash
curl -X POST http://localhost:8000/pedidos/PEDIDO_ID/respostas \
  -H 'Content-Type: application/json' \
  -d '{"pendencia_id":"PENDENCIA_ID","resposta":{"aprovado":true}}'
```

`GET /pedidos/{pedido_id}` e as duas rotas que terminam um fluxo devolvem sempre:

```json
{
  "pedido_id": "...",
  "situacao": "aguardando_resposta",
  "pendencia": {"id": "...", "tipo": "dado_faltante", "mensagem": "..."},
  "pedido": {"tipo": "admissao", "pessoa": "...", "time": null, "cargo": "...", "nivel": "..."},
  "acessos": {"criados": [], "revogados": []}
}
```

`situacao` pode ser `aguardando_resposta`, `concluido` ou `falhou`. Pedido inexistente retorna `404`; pendência fechada ou desconhecida retorna `409`.

## Validação

Executar a suíte sem chamar o Gemini:

```bash
uv run pytest
```

Executar o fluxo completo do avaliador, com os serviços Nimbus ativos:

```bash
uv run python scripts/roteiro_avaliador.py --subir-api
```

O roteiro cobre pedidos incompletos, aprovação e recusa, reinício da API, falhas de escrita, paralelismo, desligamento, trilha e ausência de duplicados. Ele usa a cota do Gemini e pode levar alguns minutos.

Para conferir um resultado diretamente:

```bash
uv run nimbus-verificar \
  --pessoa carla.mendes@nimbus.dev \
  --time risco \
  --cargo engenheiro-de-software \
  --nivel pleno
```

## Limitações conhecidas

- As chamadas da API são síncronas e só devolvem quando o pedido conclui, falha ou aguarda uma resposta humana.
- A disponibilidade e a cota do Gemini variam por projeto; use `ESTEIRA_MODELO` para trocar o modelo.
- O reinício foi projetado para pedidos pausados em uma pendência humana, que é o cenário requerido pelo desafio.
- Algumas APIs de pausa/resposta usadas pelo ADK são internas. A versão exata do ADK está fixada para manter esse contrato estável.
- Os detalhes técnicos das decisões e limitações do framework estão em `docs/`.

## Estrutura de documentação

- `docs/INDEX.md`: índice das especificações
- `docs/specs/`: arquitetura e decisões de implementação
- `docs/pontos-em-aberto.md`: limites conhecidos e histórico de validação

Este projeto parte do repositório [devfullcycle/mba-ia-desafio-esteira-de-acessos](https://github.com/devfullcycle/mba-ia-desafio-esteira-de-acessos).
