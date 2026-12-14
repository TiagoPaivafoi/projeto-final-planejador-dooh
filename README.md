# Projeto final – Planejador de propostas DOOH com agente de IA

> **Versão final congelada em 11/12.** O agente publicado no n8n como "Versão final 11/12" (prompt v3.3) é o mesmo das 3 propostas oficiais e da banca. Depois dela, ninguém altera fluxo, prompt, ferramentas nem inventário.

Bootcamp **Martech e IA** (SoulCode / NEOOH) · **Grupo 2**: Flávio, Janaína, Tiago e Rosilene
Tema sorteado: **Tema 1 – Planejador de propostas DOOH** (área: venda de mídia; técnica principal: RAG + Skills)

## Em uma frase

Um agente de IA que recebe o briefing do anunciante pelo chat, consulta o inventário de telas, calcula impactos e custo com precisão e devolve, em menos de 5 minutos, uma proposta DOOH com circuitos recomendados e a justificativa de cada escolha. A proposta passa por revisão humana antes de ir para o cliente.

## Critérios de sucesso (medidos em 11/12)

| Critério | Meta | Resultado nas 3 propostas oficiais |
|---|---|---|
| Custos sem erro (chat = `calcular_plano` = planilha = Supabase = Colab) | 3 de 3, zero erro | **3 de 3** |
| Verba e praça respeitadas | 100% | **100%** |
| Proposta em menos de 5 minutos | Menos de 5 min em cada | **13 a 28 segundos** do briefing ao rascunho |

Medição completa em [`testes/criterio-de-sucesso-11-12.md`](testes/criterio-de-sucesso-11-12.md) e conta refeita em Python em [`colab/conferencia-calculos.ipynb`](colab/conferencia-calculos.ipynb).

## As 3 propostas oficiais

| Proposta | Praças e telas | Custo / verba | Impactos estimados | CPM | Registro no Supabase |
|---|---|---|---|---|---|
| Alto padrão · Maison Aurum | SP e RJ · 2 telas de shopping premium | R$ 2.490,00 / R$ 8.000,00 | 23.333 | R$ 106,72 | 12 |
| Varejo · SaborReal | SP · 4 telas de metrô e 2 de varejo | R$ 4.032,00 / R$ 20.000,00 | 214.760 | R$ 18,77 | 13 |
| B2B · Nexus Tech | SP e RJ · 4 aeroportos e 1 prédio corporativo (com aviso de que o RJ não tem prédio corporativo) | R$ 20.115,00 / R$ 50.000,00 | 280.525 | R$ 71,70 | 14 |

Os briefings exatos estão em [`dados/briefings-oficiais.md`](dados/briefings-oficiais.md).

> **Sobre os registros de teste:** os IDs 3 a 11 da tabela `dooh_propostas` no Supabase são as propostas do dia de testes (10/12). As propostas oficiais são os IDs 12, 13 e 14. O ID 15 (Nexus Tech, 11/12 às 22:46) e a 4ª linha da aba "Propostas" são da gravação do vídeo da demo. Na planilha do plano, as linhas de teste foram movidas para a aba "Testes 10-12".

## Empresa de exemplo (dados fictícios)

Exibidora de mídia exterior digital com telas em aeroportos, parques, metrô, terminais, shoppings e pontos de varejo, vendidas também por programática.

## Ferramentas

| Função | Ferramenta |
|---|---|
| Modelo de IA | Google Gemini 2.5 Flash |
| Orquestração do agente | n8n (nó AI Agent com memória) |
| Inventário de telas e propostas | Supabase |
| Guia de ambientes e cases (RAG) | Supabase pgvector + Embeddings Gemini |
| Saída do plano | Google Sheets |
| Conferência dos cálculos | Colab Python |

## Estrutura do repositório

| Pasta / arquivo | Conteúdo |
|---|---|
| `docs/` – PDF "Checkpoint 1 – Planejador de Propostas DOOH" | **Versão oficial do Checkpoint 1** (entrega de 07/12), enviada pelo Flávio |
| `docs/01-checkpoint1-canvas-e-arquitetura.md` | Rascunho de apoio: canvas, fluxograma e regra de cálculo de impactos sugerida |
| `docs/02-cronograma-e-entregas.md` | Datas do Módulo 5, entregáveis e checklist do grupo |
| `docs/03-aulas-do-modulo-4-aplicadas.md` | O que cada aula do Módulo 4 traz para o nosso agente |
| `docs/04-como-o-grupo-colabora.md` | Colaboradores, como subir arquivos pelo site e rodízio de quem sobe cada entrega |
| `docs/05-versao-final.md` | O que mudou da primeira versão para a final (base do slide de Otimização) e limitações conhecidas |
| `n8n/` | Os 4 fluxos da versão final exportados do n8n (JSON, sem chaves): o agente, a `calcular_plano`, a criação da planilha do plano e a carga do guia no RAG |
| `dados/` | Inventário simulado de 50 telas, guia de ambientes e cases (RAG), script das tabelas do Supabase e os 3 briefings oficiais |
| `prompts/` | Prompt de sistema: v3 (08/12), v3.1 do MVP (09/12), v3.2 (10/12) e **`prompt-sistema-final.md` (v3.3, congelado em 11/12)** |
| `testes/` | Tabela com 12 cenários e registro do dia de testes (10/12), medição dos critérios de sucesso (11/12) e prints de cada dia |
| `colab/` | Notebook que refaz em Python as contas das 3 propostas oficiais |
| `apresentacao/` | Slides e [vídeo da demo](apresentacao/demo-fluxo-ponta-a-ponta.mp4) (fluxo ponta a ponta, 1 min 34 s, sem áudio) |

## Links do projeto

- Planilha do plano (propostas aprovadas): https://docs.google.com/spreadsheets/d/1pibbTzs2T6feFlP6BMdNz8r5DNSSmvmtKZha0JVbeTg/edit
- Chat do agente (público, para testes): https://tiagopaiva93.app.n8n.cloud/webhook/838eaef8-b8b5-456d-b025-d2bbc25b3dfe/chat
- Vídeo da demo do fluxo, do briefing ao registro gravado: [`apresentacao/demo-fluxo-ponta-a-ponta.mp4`](apresentacao/demo-fluxo-ponta-a-ponta.mp4)

## Status

- [x] Tema definido (planilha de grupos)
- [x] Checkpoint 1 – canvas, fluxograma e ferramentas (07/12) – PDF em `docs/`, enviado pelo Flávio
- [x] Prompt de sistema e base de conhecimento (08/12)
- [x] Checkpoint 2 – MVP ponta a ponta (09/12)
- [x] Tabela de testes (10/12) – 12 cenários em `testes/`, enviado pela Rosilene
- [x] Versão final congelada e critérios de sucesso medidos (11/12) – enviado pelo Tiago
- [x] Documento, slides e vídeo da demo (14/12)
- [ ] Apresentação (16/12)

> Credenciais (chaves do Gemini, Supabase, Google) **nunca** entram neste repositório. Ao exportar um fluxo do n8n, confira se o JSON não traz chave nenhuma antes de subir.
