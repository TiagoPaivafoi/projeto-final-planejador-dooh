# Projeto final – Planejador de propostas DOOH com agente de IA

Bootcamp **Martech e IA** (SoulCode / NEOOH) · **Grupo 2**: Flávio, Janaina, Tiago e Rosilene
Tema sorteado: **Tema 1 – Planejador de propostas DOOH** (área: venda de mídia; técnica principal: RAG + Skills)

## Em uma frase

Um agente de IA que recebe o briefing do anunciante pelo chat, consulta o inventário de telas, calcula impactos e custo com precisão e devolve, em menos de 5 minutos, uma proposta DOOH com circuitos recomendados e a justificativa de cada escolha. A proposta passa por revisão humana antes de ir para o cliente.

## Empresa de exemplo (dados fictícios)

Exibidora de mídia exterior digital com telas em aeroportos, parques, metrô, terminais, shoppings e pontos de varejo, vendidas também por programática.

## Ferramentas

| Função | Ferramenta |
|---|---|
| Modelo de IA | Google Gemini |
| Orquestração do agente | n8n (nó AI Agent com memória) |
| Inventário de telas e propostas | Supabase |
| Guia de ambientes e cases (RAG) | Supabase pgvector + Embeddings Gemini |
| Saída do plano | Google Sheets |
| Conferência dos cálculos | Colab Python |

## Estrutura do repositório

| Pasta / arquivo | Conteúdo |
|---|---|
| `docs/` – PDF "Checkpoint 1 – Planejador de Propostas DOOH" | **Versão oficial do Checkpoint 1** (entrega de 07/12), subida pela colega que fez |
| `docs/01-checkpoint1-canvas-e-arquitetura.md` | Rascunho de apoio: canvas, fluxograma e regra de cálculo de impactos sugerida |
| `docs/02-cronograma-e-entregas.md` | Datas do Módulo 5, entregáveis e checklist do grupo |
| `docs/03-aulas-do-modulo-4-aplicadas.md` | O que cada aula do Módulo 4 traz para o nosso agente |
| `docs/04-como-o-grupo-colabora.md` | Colaboradores, como subir arquivos pelo site e rodízio de quem sobe cada entrega |
| `n8n/` | Fluxos exportados do n8n (JSON) – a partir de 09/12 |
| `dados/` | Inventário simulado de telas e briefings de teste |
| `prompts/` | Prompt de sistema do agente – entrega de 08/12 |
| `testes/` | Tabela de testes (mínimo 10 cenários) – entrega de 10/12 |
| `colab/` | Notebook que confere os cálculos |
| `apresentacao/` | Roteiro dos 14 slides e link do vídeo da demo |

## Status

- [x] Tema definido (planilha de grupos)
- [x] Checkpoint 1 – canvas, fluxograma e ferramentas (07/12) – PDF em `docs/`, enviado pelo Flávio
- [ ] Prompt de sistema e base de conhecimento (08/12)
- [ ] Checkpoint 2 – MVP ponta a ponta (09/12)
- [ ] Tabela de testes (10/12)
- [ ] Versão final congelada (11/12)
- [ ] Documento, slides e vídeo da demo (14/12)
- [ ] Apresentação (16/12)

> Credenciais (chaves do Gemini, Supabase, Google) **nunca** entram neste repositório. Ao exportar um fluxo do n8n, confira se o JSON não traz chave nenhuma antes de subir.
