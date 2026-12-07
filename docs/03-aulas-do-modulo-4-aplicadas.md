# O que as aulas do Módulo 4 trazem para o Planejador DOOH

Resumo próprio do grupo, feito a partir dos materiais das aulas 16 a 20. Os materiais originais ficam no Classroom.

| Aula | Assunto | Onde entra no nosso agente |
|---|---|---|
| 16 | Agente no n8n com Gemini e Supabase (CRUD) | Base do agente: Chat Trigger → AI Agent → Gemini + Simple Memory. As Supabase Tools com `$fromAI()` viram `consultar_inventario` (Get Many com filtros) e a gravação em `propostas` (Create). Credencial do Supabase com Project URL + chave service_role, só no n8n. |
| 17 | RAG com n8n e Gemini | Guia de ambientes e cases no RAG. Fluxo 1 (ingestão): Google Drive → Vector Store Insert, com Embeddings Gemini, Default Data Loader e Recursive Character Text Splitter (pedaços de 1000 com sobreposição de 200). Fluxo 2: Vector Store Tool ligada ao agente. O modelo de embeddings tem de ser o mesmo nos dois fluxos. |
| 18 | Multiagentes | Opcional para nós. Se der tempo, um agente revisor confere se cada número citado na proposta veio da `calcular_plano`. Dicas úteis: temperatura baixa (0 a 0,2) para tarefas de cálculo e classificação; usar a aba de execuções do n8n para depurar. |
| 19 | MCP | Não é a técnica principal do Tema 1. Fica como ideia para a versão 2 (expor o inventário como MCP Server para outros sistemas). |
| 20 | Skills | Coração do tema: `calcular_plano` como Code Tool. Boas práticas: nome sem espaço, descrição que diz quando usar e o que devolve, uma responsabilidade por Skill e prompt reforçando "sempre use a ferramenta em vez de adivinhar". |

## Regras do tema que vêm dessas aulas

- O agente precisa ser um nó **AI Agent** com prompt de sistema, memória e pelo menos duas ferramentas que ele decide quando usar. Uma automação que chama o LLM uma única vez não vale.
- Modelo: Gemini. Orquestração: n8n (Make só para fluxos auxiliares). Base: Sheets ou Supabase. Colab para análises e testes de prompt.

## Aproveitamento de trabalhos anteriores do Tiago

- **Aula 14 (Pata do Bairro)**: agente de briefing no n8n que pergunta no máximo duas coisas por vez e mantém o status "Em revisão humana". O mesmo padrão serve para a entrevista do briefing DOOH.
- **Repositório `agente-n8n-supabase-alunos`** (GitHub do Tiago, da época da aula 16): conferir se o fluxo serve de ponto de partida para o agente com Supabase.
