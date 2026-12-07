# Checkpoint 1 (seg 07/12) – Canvas do problema, arquitetura e ferramentas

**Grupo 2** · Tema 1 – Planejador de propostas DOOH · Rascunho para o grupo revisar

O que o Checkpoint 1 pede: tema escolhido, canvas do problema (persona, dor, objetivo e métrica de sucesso), fluxograma da arquitetura e lista de ferramentas e Skills do agente.

---

## 1. Nome do agente (sugestões para o grupo escolher)

| Nome | Frase de valor |
|---|---|
| **Circuito IA** | Do briefing à proposta DOOH em minutos, com cada tela justificada. |
| **PlanoTela** | A proposta de mídia exterior digital que antes levava dias, pronta antes do café esfriar. |
| **Rota DOOH** | O caminho mais curto entre o público do anunciante e a tela certa. |

---

## 2. Canvas do problema

| Campo | Conteúdo |
|---|---|
| **Empresa** | Exibidora fictícia de mídia exterior digital (DOOH) com telas em aeroportos, parques, metrô, terminais, shoppings e varejo, vendidas também por programática. |
| **Persona principal** | Executivo comercial da exibidora, que monta e envia a proposta. |
| **Persona secundária** | Planejador de mídia da agência, que pede a proposta e a apresenta ao anunciante. |
| **Dor** | Montar uma proposta DOOH leva dias. O executivo cruza à mão o público do anunciante com ambiente, praça, fluxo de pessoas e preço de cada circuito de telas. Contas manuais geram erro de custo e a demora faz perder vendas. |
| **Quanto custa hoje** | *O grupo define um número para a empresa fictícia.* Sugestão: cerca de 2 dias úteis de um executivo por proposta. |
| **Objetivo** | Gerar em minutos uma proposta com circuitos recomendados (aeroporto, parque, metrô, shopping, varejo, alta renda), período, inserções, impactos estimados e custo, com a justificativa de cada escolha. |
| **O que o agente faz (1 frase)** | Entrevista o pedido, consulta o inventário, calcula impactos e custo com uma ferramenta de cálculo e devolve o plano justificado, que só segue para a agência depois da aprovação do executivo. |
| **Fora do escopo** | Fechar venda, negociar desconto, prometer resultado de vendas, enviar proposta ao cliente sem aprovação humana. |
| **Métricas de sucesso (do tema)** | 1. Custos sem erro, conferidos pela Code Tool e pelo Colab. 2. 100% das restrições de verba e praça respeitadas. 3. Proposta pronta em menos de 5 minutos. |
| **Entregáveis do tema** | Propostas para 3 briefings (marca B2B, varejo e alto padrão), planilha do plano e justificativa por circuito. |

---

## 3. Fluxograma da arquitetura

```mermaid
flowchart TD
    U["Executivo comercial ou planejador da agência"] -->|envia o briefing no chat| CT["Chat Trigger do n8n"]
    CT --> AG["AI Agent: Planejador DOOH<br/>Gemini + memória + prompt de sistema"]
    AG -->|1. busca telas por praça, circuito e público| T1[("consultar_inventario<br/>Supabase: inventario_telas")]
    AG -->|2. busca o perfil de cada ambiente| T2[("buscar_guia_ambientes<br/>RAG: Supabase pgvector")]
    AG -->|3. calcula e confere verba e praça| T3["calcular_plano<br/>Code Tool"]
    AG -->|4. grava a proposta| T4[("salvar_proposta<br/>Google Sheets + Supabase: propostas")]
    T4 --> R{"Revisão humana:<br/>o executivo aprova?"}
    R -->|Aprovada| E["Proposta segue para a agência"]
    R -->|Pede ajuste| AG

    subgraph ING["Fluxo de ingestão do RAG (roda uma vez)"]
        D["Guia de ambientes e cases<br/>no Google Drive"] --> V["Vector Store: inserir documentos<br/>Embeddings Gemini, pedaços de 1000 com 200 de sobreposição"]
    end
    V -.-> T2
```

### Passo a passo de uma conversa

1. O usuário escreve o pedido no chat.
2. O agente identifica o que falta entre **público, objetivo, praças, verba, período e formato do criativo** e pergunta no máximo duas coisas por vez.
3. Com o briefing completo, chama `consultar_inventario` para listar só as telas das praças pedidas.
4. Chama `buscar_guia_ambientes` para escolher os circuitos que combinam com o público (ex.: aeroporto executivo para B2B, parque para marcas de bem-estar).
5. Chama `calcular_plano`, que devolve inserções, impactos, custo e CPM e avisa se a verba ou as praças foram desrespeitadas. Se estourar a verba, o agente refaz a seleção.
6. Mostra o plano com a justificativa de cada circuito e chama `salvar_proposta`, que grava a planilha e o registro com status **"Em revisão humana"**.
7. O executivo confere e muda o status para **"Aprovada"**. Só então a proposta segue para a agência.

---

## 4. Ferramentas e Skills do agente

O tema exige pelo menos duas ferramentas acionadas pelo próprio agente. O desenho abaixo usa quatro.

| Skill | Tipo de nó no n8n | Quando o agente usa | Entrada | Saída |
|---|---|---|---|---|
| `consultar_inventario` | Supabase Tool (Get Many com filtros) | Depois de saber as praças e o público | praça(s), circuito(s), perfil de público | Lista de telas com fluxo diário, preço por inserção e formato |
| `buscar_guia_ambientes` | Vector Store Tool (Supabase pgvector) | Para escolher e justificar os circuitos | Pergunta sobre público ou ambiente | Trechos do guia de ambientes e cases |
| `calcular_plano` | Code Tool (JavaScript) | Sempre que houver número: nunca calcular "de cabeça" | Telas escolhidas, dias, inserções por dia, verba, praças pedidas | Inserções, impactos estimados, custo, CPM e alertas de verba e praça |
| `salvar_proposta` | Google Sheets Tool + Supabase Tool (Create) | Depois de mostrar o plano ao usuário | Plano final | Linha na planilha do plano e registro na tabela `propostas` com status "Em revisão humana" |

### Regra de cálculo proposta para a `calcular_plano` (o grupo valida)

- **Inserções totais por tela** = inserções por dia × dias de campanha
- **Custo por tela** = inserções totais × preço por inserção
- **Impactos estimados por tela** = fluxo diário × dias × participação no loop × taxa de atenção
  - participação no loop = inserções contratadas por dia ÷ capacidade de inserções por dia da tela
  - taxa de atenção = número fixo definido no guia de ambientes (ex.: 0,30)
- **CPM** = custo total ÷ impactos totais × 1.000
- **Validação**: custo total ≤ verba; toda tela pertence a uma praça pedida. Se falhar, a ferramenta devolve o alerta e o agente refaz.

O mesmo cálculo é repetido no Colab para provar que os números batem (critério de sucesso 1).

---

## 5. Dados (todos fictícios)

**Supabase – tabela `inventario_telas` (40 a 60 telas)**

| Coluna | Exemplo |
|---|---|
| codigo_tela | AER-SP-01 |
| circuito | aeroporto, parque, metrô, terminal, shopping, varejo |
| praca | São Paulo |
| local | Aeroporto de Congonhas – sala de embarque |
| formato_tela | vertical 9:16 |
| duracao_spot_seg | 15 |
| fluxo_diario | 45000 |
| perfil_publico | executivo, viajante a negócios |
| classe_predominante | A/B |
| preco_insercao | 12,50 |
| capacidade_insercoes_dia | 240 |
| programatica | sim |

**Supabase – tabela `propostas`**: data, anunciante, resumo do briefing, verba, praças, período, total de inserções, impactos, custo, CPM, status (Em revisão humana / Aprovada / Ajustar), link da planilha.

**Google Drive – guia de ambientes e cases (RAG)**: perfil de público de cada circuito, horários de pico, que tipo de marca combina com cada ambiente, taxa de atenção usada no cálculo e 3 a 5 cases fictícios.

**Google Sheets – planilha do plano**: uma linha por tela com circuito, praça, inserções, impactos, custo e justificativa.

---

## 6. Segurança, LGPD e revisão humana

- **Revisão humana**: nenhuma proposta sai sem o executivo mudar o status para "Aprovada".
- **Dados mínimos**: o agente guarda empresa, briefing e verba. Não pede CPF nem dados pessoais do planejador além do necessário para o contato.
- **Proteção do prompt**: o agente se recusa a mostrar ou resumir as próprias instruções.
- **Fora do escopo**: perguntas que não sejam de proposta DOOH recebem uma resposta curta que traz a conversa de volta ao tema.
- **Sem invenção**: só recomenda telas que existem no inventário e só cita preço vindo da ferramenta.

---

## 7. Briefings de teste (para os entregáveis)

| # | Perfil | Exemplo fictício |
|---|---|---|
| 1 | Marca B2B | Software de gestão financeira para empresas, público executivo, São Paulo e Rio, 2 semanas |
| 2 | Varejo | Rede de supermercados, público popular e famílias, metrô, terminais e varejo, 4 semanas |
| 3 | Alto padrão | Incorporadora de imóveis de luxo, público classe A, shoppings de alto padrão e aeroporto, 3 semanas |

Os valores de verba de cada briefing o grupo define junto com o inventário.
