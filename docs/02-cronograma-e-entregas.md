# Cronograma do Módulo 5 e entregas do Grupo 2

Fonte: PDF "Temas do projeto final: Agente de IA para Marketing" (Classroom do bootcamp).

## Datas

| Data | Entrega comum a todos os grupos | O que significa para o nosso tema |
|---|---|---|
| **Seg 07/12** | Tema escolhido e canvas do problema. **Checkpoint 1**: fluxograma da arquitetura e lista de ferramentas e Skills | `docs/01-checkpoint1-canvas-e-arquitetura.md` |
| **Ter 08/12** | Prompt de sistema com papel, regras, o que pode e o que nunca faz; base de conhecimento carregada | Prompt em `prompts/`; inventário no Supabase; guia de ambientes no RAG |
| **Qua 09/12** | **Checkpoint 2**: MVP de ponta a ponta, com conversa, ação de uma ferramenta e registro na base | Um briefing no chat gerando a planilha do plano |
| **Qui 10/12** | Tabela de testes com no mínimo 10 cenários: caminho feliz, erro, fora do escopo e tentativa de extrair ou burlar o prompt (troca entre grupos) | `testes/tabela-de-testes` |
| **Sex 11/12** | Versão final congelada, com o critério de sucesso medido | Custos iguais ao Colab, 100% de verba e praça respeitadas, menos de 5 minutos |
| **Seg 14/12** | Documento do projeto, slides nos 14 itens e vídeo da demo de backup | `apresentacao/` |
| **Ter 15/12** | Prazo para gravar a demo completa (plano B) | Vídeo da demo |
| **Qua 16/12** | Apresentação de 15 minutos e 8 minutos de banca | Cronômetro visível, aviso aos 12 minutos |

## Requisitos técnicos mínimos (checklist)

- [ ] Nó AI Agent com prompt de sistema estruturado (papel, contexto, regras, formato de saída) e memória de conversa
- [ ] Pelo menos duas ferramentas acionadas pelo próprio agente
- [ ] Uma fonte de dados real do projeto (Sheets ou Supabase) lida e gravada pelo agente
- [ ] Proteção contra extração do prompt e contra pedidos fora do escopo, testada na troca entre grupos de 10/12
- [ ] Ponto de revisão humana antes de qualquer saída para cliente
- [ ] Dados pessoais limitados ao necessário (LGPD)

## O que a demo precisa mostrar (Tema 1)

Um briefing entrando no chat e a planilha do plano saindo com telas, impactos e custo.

## Os 14 slides (15 minutos, cada integrante apresenta um bloco)

| Bloco | Slides | O que não pode faltar |
|---|---|---|
| Abertura | 1 Capa · 2 Problema · 3 Objetivo e solução | Nome do agente com frase de valor; a dor, quem sofre e quanto custa hoje; o que o agente faz em uma frase e a meta medida |
| Solução | 4 Arquitetura · 5 O agente por dentro · 6 Fluxos e integrações · 7 Dados | Fluxograma ponta a ponta; prompt resumido com "pode" e "nunca faz"; cada fluxo com gatilho, ação e resultado; onde os dados ficam |
| Demo | 8 Demo | Um caso real do início ao fim, terminando com o registro aparecendo na planilha ou tabela |
| Qualidade | 9 Testes · 10 Segurança, LGPD e revisão humana · 11 Otimização | Tabela de cenários com status; dados mínimos e onde um humano decide; o que mudou da primeira versão para a final |
| Fechamento | 12 Resultados · 13 Próximos passos · 14 Encerramento | Antes e depois com número; o que a versão 2 faria; contato e abertura para perguntas |

Cuidados: no máximo seis linhas por slide, fonte grande, identidade visual própria do agente.

## Sugestão de divisão do trabalho (o grupo ajusta)

São 4 integrantes e 5 blocos de slides; quem fizer a parte menor apresenta dois blocos.

| Frente | Tarefas |
|---|---|
| Dados e RAG | Inventário de 40 a 60 telas no Supabase, guia de ambientes e cases, fluxo de ingestão |
| Agente e prompt | AI Agent no n8n, prompt de sistema, memória, ligação das ferramentas |
| Cálculo e conferência | Code Tool `calcular_plano` e notebook do Colab que confere os números |
| Testes e apresentação | Tabela de 10+ cenários, documento do projeto, slides e vídeo da demo |
