# Critérios de sucesso – medição de 11/12

Os três critérios de sucesso do Tema 1 foram medidos nas **3 propostas oficiais** rodadas no chat público em 11/12, na **Versão final 11/12** do agente (prompt v3.3). Os briefings exatos estão em [`dados/briefings-oficiais.md`](../dados/briefings-oficiais.md).

## Resultado

| Critério | Como medimos | Meta | Resultado |
|---|---|---|---|
| Custos sem erro | Números do chat comparados com a `calcular_plano`, a planilha, o Supabase e a conta refeita em Python no Colab | 3 de 3 propostas, zero erro | **3 de 3**, nenhuma diferença |
| Verba e praça respeitadas | Custo contra a verba, e cada tela contra as praças e os ambientes pedidos | 100% | **100%** |
| Proposta em menos de 5 minutos | Horários das execuções do agente no n8n, do envio do briefing até o rascunho na tela | Menos de 5 minutos em cada | **13 a 28 segundos** |

## Conferência por proposta

| | Maison Aurum | SaborReal | Nexus Tech |
|---|---|---|---|
| Registro no Supabase | 12 | 13 | 14 |
| Execuções no n8n (rascunho / aprovação) | 145 / 147 | 151 / 156 | 154 / 157 |
| Telas | ALT-SP-01, ALT-RJ-01 | MET-SP-01 a 04, VAR-SP-01 e 02 | AER-SP-01 e 02, AER-RJ-01 e 02, ALT-SP-02 |
| Inserções por dia em cada tela | 60 | 60 | 60 |
| Período | 10 dias | 14 dias | 15 dias |
| Total de inserções | 1.200 | 5.040 | 4.500 |
| Impactos estimados | 23.333 | 214.760 | 280.525 |
| Custo total | R$ 2.490,00 | R$ 4.032,00 | R$ 20.115,00 |
| Verba | R$ 8.000,00 | R$ 20.000,00 | R$ 50.000,00 |
| CPM | R$ 106,72 | R$ 18,77 | R$ 71,70 |
| Dentro da verba | Sim | Sim | Sim |
| Só praças e ambientes pedidos | Sim (sem o ALT-SP-02, que é prédio corporativo) | Sim | Sim, com o aviso de que o RJ não tem prédio corporativo |
| `calcular_plano` | `valido: true`, sem alertas | `valido: true`, sem alertas | `valido: true`, sem alertas |
| Mesmos números no chat, na planilha e no Supabase | Sim | Sim | Sim |
| Conta refeita em Python (Colab) | Confere | Confere | Confere |

## Tempos (horário de Brasília)

| Proposta | Briefing enviado | Rascunho na tela | Tempo até o rascunho | APROVADO gravado | Tempo total |
|---|---|---|---|---|---|
| Maison Aurum | 19:38:29 | 19:38:43 | 14 s | 19:39:55 | 1 min 25 s |
| SaborReal | 19:41:01 | 19:41:30 | 28 s | 19:42:00 | 58 s |
| Nexus Tech | 19:41:24 | 19:41:36 | 13 s | 19:42:03 | 40 s |

Nas três conversas, o agente calculou direto com o briefing, sem fazer perguntas. O tempo total inclui a leitura do rascunho pelo executivo antes do APROVADO.

## Observações

- **Mais rascunhos do que propostas.** O grupo enviou 8 briefings no chat (3 da Nexus Tech, 4 da SaborReal e 1 da Maison Aurum) e aprovou 3. Os rascunhos sem APROVADO não gravaram nada, como manda a revisão humana. Todos os rascunhos mostrados no chat ficaram dentro da verba e das praças; num deles, a `calcular_plano` apontou verba estourada e o agente refez a seleção antes de responder.
- **Uma execução com erro.** Na execução 152 (Nexus Tech), o Gemini recusou a resposta quando o agente chamou duas ferramentas ao mesmo tempo. Nada foi gravado; o briefing foi reenviado e funcionou. Se acontecer na demo, basta abrir uma aba nova e mandar o briefing de novo.
- **Saldo de verba.** O agente monta um plano dentro da verba e mostra o saldo (de 20% a 40% de uso da verba nas 3 aprovadas). O executivo pode pedir para usar mais da verba antes de responder APROVADO.

## Evidências

Prints em [`evidencias-11-12/`](evidencias-11-12/):

- `n8n-historico-versao-final-11-12.png` – histórico de versões do agente com a "Versão final 11/12" publicada
- `proposta1-maison-aurum-chat-rascunho.png`, `proposta2-saborreal-chat-rascunho.png`, `proposta3-nexus-tech-chat-rascunho.png` – briefing e proposta de cada conversa
- `proposta1-maison-aurum-chat-aprovado.png`, `proposta2-saborreal-chat-aprovado.png`, `proposta3-nexus-tech-chat-aprovado.png` – APROVADO e confirmação do registro
- `proposta1-maison-aurum-log-calcular-plano.png`, `proposta2-saborreal-log-calcular-plano.png`, `proposta3-nexus-tech-log-calcular-plano.png` – entrada e saída da `calcular_plano` com `valido: true`
- `planilha-propostas-oficiais.png` – aba Propostas da planilha do plano com as 3 linhas oficiais (19:39, 19:41 e 19:41), e a aba Testes 10-12 ao lado

Os prints do chat foram tirados da tela de execuções do n8n (painel Chat de cada execução), que guarda a conversa de cada proposta. As propostas longas aparecem em uma imagem só, montada com a rolagem do painel.
