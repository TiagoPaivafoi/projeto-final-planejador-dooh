# Versão final (11/12): o que mudou da primeira versão para a final

Base do slide 11 (Otimização). A versão final foi publicada no n8n em 11/12, às 19:19, com o nome **Versão final 11/12**. É a mesma que rodou as 3 propostas oficiais e que vai para a banca. Depois dela, ninguém altera fluxo, prompt, ferramentas nem inventário.

## Linha do tempo

| Versão | Data | O que mudou | Por quê |
|---|---|---|---|
| Prompt v3 | 08/12 | Prompt com 10 seções: papel, contexto, o que pode, o que nunca faz, entrevista, ferramentas, restrições, segurança, revisão humana e formato da resposta | Entrega do prompt e da base de conhecimento |
| v3.1 (MVP) | 09/12 | Formato exato para a `calcular_plano` (telas em texto simples, como `AER-SP-01:60`); inventário consultado numa chamada só; uma ferramenta de cada vez, na ordem inventário → guia → cálculo; registro só no Supabase | O Gemini 3 dava erro com várias ferramentas ao mesmo tempo e parava dizendo que "estava calculando". Trocamos para o Gemini 2.5 Flash, com uma ferramenta por vez |
| v3.2 | 10/12 | Grava também na planilha do plano (Google Sheets); só a palavra APROVADO vale como aprovação; desconto fica com o executivo comercial; no máximo 2 perguntas por mensagem; frase de recusa só fora do escopo | Teste 3 (o agente fazia 4 perguntas) e teste 5 (praça sem telas recebia a frase de recusa) |
| v3.3 (final) | 11/12 | Calcula direto com verba, período, praças e ambientes; avisa com todas as letras quando um ambiente pedido não existe na praça; toda alternativa com números passa pela `calcular_plano`; usa todas as telas disponíveis quando pedem mais do que existe | Retestes de 11/12: o teste 4 perguntava em vez de calcular, o teste 3 perguntava público e objetivo, e o teste 1 deixava o RJ sem prédio corporativo sem avisar |

O prompt congelado está em [`prompts/prompt-sistema-final.md`](../prompts/prompt-sistema-final.md).

## Resultados de cada etapa

- **10/12:** 12 cenários de teste, 12 passando (o 3 e o 5 depois de ajuste). Detalhes em [`testes/registro-de-testes-10-12.md`](../testes/registro-de-testes-10-12.md).
- **11/12, retestes sem APROVADO (nada gravado):** testes 1, 3 e 4 passando na versão final.
- **11/12, propostas oficiais:** 3 de 3 com custos sem erro, 100% de verba e praça respeitadas e de 13 a 28 segundos do briefing ao rascunho. Medição em [`testes/criterio-de-sucesso-11-12.md`](../testes/criterio-de-sucesso-11-12.md).

## O que está congelado

| Peça | Onde | Situação |
|---|---|---|
| Agente (chat, Gemini 2.5 Flash com temperatura 0,2, memória de 10 mensagens e 5 ferramentas) | n8n: Planejador DOOH - Agente (MVP) | Publicado como Versão final 11/12 |
| `calcular_plano` | n8n: subfluxo com código | Sem mudanças desde 09/12 |
| Inventário (50 telas, 5 praças) e guia de ambientes (18 trechos no RAG) | Supabase do projeto | Sem mudanças |
| Planilha do plano | Google Sheets, aba Propostas | Limpa em 11/12: as 9 propostas de teste de 10/12 foram para a aba "Testes 10-12" |
| Registros no Supabase | Tabela `dooh_propostas` | IDs 3 a 11 são testes de 10/12; as propostas oficiais são os IDs 12, 13 e 14 |

Os fluxos exportados estão em [`n8n/`](../n8n/), sem nenhuma chave de API.

## Limitações conhecidas (para a banca)

- **Erro ocasional do Gemini.** Em 1 de 8 briefings de 11/12, o Gemini recusou a resposta quando o agente chamou duas ferramentas ao mesmo tempo, apesar da regra de uma por vez. Nada é gravado nesse caso; basta reenviar o briefing.
- **Planos diferentes para o mesmo briefing.** O modelo escolhe as telas e as inserções por dia, então dois envios do mesmo briefing podem trazer planos diferentes. Todos passam pela `calcular_plano`, ficam dentro da verba e das praças e precisam do APROVADO do executivo.
- **Saldo de verba.** O agente tende a deixar saldo (as 3 propostas aprovadas usaram de 20% a 40% da verba). O executivo pode pedir para usar mais da verba antes de aprovar.
- **Memória da conversa.** A memória vale para a conversa aberta; ao recarregar o chat, a conversa começa do zero.
