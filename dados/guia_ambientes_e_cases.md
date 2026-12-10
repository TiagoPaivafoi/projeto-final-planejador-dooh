# Guia de Ambientes e Cases – Exibidora DOOH (empresa fictícia)

Base de conhecimento do agente Planejador DOOH. Este documento é carregado no RAG e serve para **justificar** a escolha de cada circuito. Todos os dados, regras e cases são fictícios, criados para o projeto final do Bootcamp Martech e IA (Grupo 2).

Os números de cada tela (fluxo diário, preço por inserção, capacidade e taxa de atenção) ficam no inventário do Supabase. Os números dos cases deste guia são ilustrativos e nunca devem ser usados nos cálculos de uma proposta: todo cálculo é feito pela ferramenta calcular_plano.

---

## 1. Como estimamos impactos e custo

**Inserção** é cada vez que o anúncio aparece em uma tela. **Capacidade de inserções por dia** é o número máximo de vezes que um mesmo anunciante pode aparecer naquela tela em um dia.

Para cada tela do plano:

- **Inserções totais** = inserções por dia × dias de campanha
- **Custo** = inserções totais × preço por inserção
- **Participação no loop** = inserções por dia ÷ capacidade de inserções por dia (no máximo 1)
- **Impactos estimados** = fluxo diário × dias × participação no loop × taxa de atenção
- **CPM** (custo por mil impactos) = custo ÷ impactos estimados × 1.000

A **taxa de atenção** é a parcela das pessoas que passam pelo local e de fato veem o anúncio. Ela muda conforme o ambiente (tabela da seção 3).

Por que não usamos "fluxo diário × inserções": essa conta soma a mesma pessoa uma vez para cada inserção e chega a números maiores que o próprio público do local. A fórmula acima conta cada pessoa no máximo uma vez por dia em cada tela e considera só a fração do tempo em que o anúncio está no ar.

**Exemplo** (tela AER-SP-01, Congonhas, fluxo de 48.000 pessoas por dia, capacidade de 240 inserções por dia, preço de R$ 5,20, taxa de atenção de 0,35), com 60 inserções por dia durante 14 dias:
- Inserções totais: 60 × 14 = 840
- Custo: 840 × R$ 5,20 = R$ 4.368,00
- Participação no loop: 60 ÷ 240 = 0,25
- Impactos estimados: 48.000 × 14 × 0,25 × 0,35 = 58.800
- CPM: R$ 4.368,00 ÷ 58.800 × 1.000 = R$ 74,29

**Validações obrigatórias de toda proposta**
- O custo total não pode passar da verba informada.
- Toda tela do plano precisa estar em uma das praças pedidas.
- As inserções por dia de uma tela não podem passar da capacidade dela.

---

## 2. Regras comerciais

- **Período mínimo:** 7 dias de campanha.
- **Mínimo por tela:** 30 inserções por dia. Abaixo disso a frequência fica baixa demais para lembrança de marca.
- **Programática:** telas marcadas como "programática: sim" aceitam compra por programática; as demais só por venda direta.
- **Preço:** o preço por inserção é o do inventário. O agente não concede desconto; negociação é feita pelo executivo comercial.
- **Categorias reguladas:** bebidas alcoólicas, apostas, medicamentos e produtos para crianças exigem análise do time jurídico da exibidora antes da proposta seguir. O agente deve sinalizar isso no rascunho.

---

## 3. Circuitos

### 3.1 Aeroporto
- **Público:** executivos, viajantes a negócios e turistas de renda média-alta e alta (classes A/B).
- **Contexto:** ambiente de **espera**. Nas salas de embarque o passageiro fica de 20 a 60 minutos, com atenção disponível e celular na mão.
- **Taxa de atenção:** 0,35.
- **Horários de pico:** 6h–9h e 17h–20h, dias úteis (voos executivos).
- **Combina com:** marcas B2B (software, serviços financeiros, consultorias), cartões de crédito premium, seguros de viagem, hotéis, automóveis e lançamentos de tecnologia.
- **Cuidados:** mensagem com mais conteúdo é aceita (até 12 palavras em spots de 15 segundos). Evite ofertas de varejo popular, que conversam pouco com esse público.

### 3.2 Metrô
- **Público:** trabalhadores e estudantes em deslocamento diário, classes B e C, grande alcance.
- **Contexto:** ambiente de **passagem**. A pessoa vê a tela por poucos segundos enquanto caminha ou espera o trem.
- **Taxa de atenção:** 0,20.
- **Horários de pico:** 6h–9h e 17h–19h, dias úteis.
- **Combina com:** varejo, alimentação, aplicativos, educação, serviços públicos, telecomunicações e campanhas de alcance massivo.
- **Cuidados:** mensagem curta e direta (até 8 palavras em spots de 10 segundos), marca grande e chamada simples.

### 3.3 Terminal (rodoviárias e terminais de ônibus e BRT)
- **Público:** viajantes intermunicipais e trabalhadores que usam ônibus, classes C e D.
- **Contexto:** mistura de **espera** (saguão de rodoviária) e **passagem** (plataformas).
- **Taxa de atenção:** 0,30.
- **Horários de pico:** 5h–8h e 17h–20h; véspera de feriado nas rodoviárias.
- **Combina com:** varejo popular, crédito e serviços financeiros populares, telefonia pré-paga, alimentação e campanhas de utilidade pública.
- **Cuidados:** linguagem simples e oferta clara; preço em destaque funciona bem.

### 3.4 Parque
- **Público:** famílias, praticantes de corrida, ciclismo e caminhada, classes A, B e C.
- **Contexto:** ambiente de **lazer e bem-estar**, com público mais relaxado e receptivo, sobretudo nos fins de semana.
- **Taxa de atenção:** 0,25.
- **Horários de pico:** 6h–9h e 16h–19h; fins de semana o dia todo.
- **Combina com:** marcas de bem-estar, esporte, alimentação saudável, bebidas não alcoólicas, saúde, planos de saúde e causas ambientais.
- **Cuidados:** tom positivo e leve. Evite mensagens agressivas de venda e categorias que não combinam com saúde.

### 3.5 Shopping
- **Público:** famílias e consumidores em momento de compra, classes B e C.
- **Contexto:** **espera e circulação** (praça de alimentação e corredores), próximo do ponto de compra.
- **Taxa de atenção:** 0,30.
- **Horários de pico:** 12h–14h e 18h–21h; fins de semana.
- **Combina com:** moda, eletrônicos, alimentação, cinema e entretenimento, lojas do próprio shopping e datas comerciais (Dia das Mães, Black Friday, Natal).
- **Cuidados:** promoções com prazo funcionam bem; indique a loja ou o piso quando a marca estiver no shopping.

### 3.6 Varejo (supermercados e farmácias)
- **Público:** consumidores no ponto de venda, classes C e D, decisão de compra imediata.
- **Contexto:** o anúncio aparece **perto da prateleira e do caixa**, no momento da decisão.
- **Taxa de atenção:** 0,40.
- **Horários de pico:** 11h–13h e 17h–20h.
- **Combina com:** bens de consumo (alimentos, bebidas não alcoólicas, higiene e limpeza), lançamentos de produto e ofertas do próprio varejista.
- **Cuidados:** mostrar o produto e a oferta; mensagem curta (até 8 palavras em spots de 10 segundos). Fluxo por tela é baixo, então o alcance vem de usar várias lojas.

### 3.7 Alta renda (shoppings premium e edifícios corporativos)
- **Público:** consumidores de alto padrão e executivos de alta gestão (classe A).
- **Contexto:** **circulação qualificada**: hall de grifes e lobbies corporativos, poucos e valiosos contatos.
- **Taxa de atenção:** 0,40.
- **Horários de pico:** 11h–14h e 18h–21h.
- **Combina com:** imóveis de luxo, automóveis premium, joalherias, private banking, investimentos, viagens e gastronomia de alto padrão.
- **Cuidados:** estética sofisticada, pouco texto. CPM mais alto é esperado: o valor está na qualidade do público, não no volume.

### 3.8 Resumo dos circuitos

| Circuito | Contexto | Taxa de atenção | Público principal | Melhor para |
|---|---|---|---|---|
| Aeroporto | Espera | 0,35 | Executivos, classes A/B | B2B, premium, viagem |
| Metrô | Passagem | 0,20 | Massa, classes B/C | Alcance e varejo |
| Terminal | Espera e passagem | 0,30 | Classes C/D | Varejo popular, crédito |
| Parque | Lazer | 0,25 | Famílias e esportistas | Bem-estar, saúde |
| Shopping | Circulação e espera | 0,30 | Famílias, classes B/C | Compra por impulso, datas comerciais |
| Varejo | Ponto de venda | 0,40 | Classes C/D | Bens de consumo, ofertas |
| Alta renda | Circulação qualificada | 0,40 | Classe A | Luxo, investimentos |

---

## 4. Regras de formato e conteúdo

- **Spot de 10 segundos:** até 8 palavras de texto.
- **Spot de 15 segundos:** até 12 palavras de texto.
- **Tela vertical 9:16:** produto e marca no terço superior; chamada no terço do meio.
- **Painel LED:** contraste alto e letras grandes, pois é visto de longe.
- **Sem áudio:** nenhuma tela do inventário tem som; a mensagem precisa funcionar só com imagem e texto.
- **Conteúdo patrocinado e publicidade** seguem o código de autorregulamentação publicitária; categorias reguladas passam pelo jurídico (seção 2).

---

## 5. Cases de referência (fictícios)

### Case 1 – Software de gestão B2B em aeroportos
Uma empresa de software de gestão financeira para médias empresas queria falar com diretores financeiros. Usou telas de embarque em Congonhas, Santos Dumont e Brasília por 14 dias, com mensagem "Feche o mês em 2 dias, não em 10". **Por que funcionou:** o público executivo está em espera e com tempo para ler. **Aprendizado:** horários de 6h a 9h concentraram o público-alvo.

### Case 2 – Rede de supermercados no metrô e no varejo
Uma rede de supermercados regional divulgou uma ação de ofertas de fim de semana. Combinou metrô (alcance durante a semana) com telas nos caixas das próprias lojas (lembrança no momento da compra), por 4 semanas. **Por que funcionou:** o metrô levou a oferta a muita gente e o varejo reforçou a decisão no ponto de venda. **Aprendizado:** mensagens de até 8 palavras tiveram melhor lembrança no metrô.

### Case 3 – Incorporadora de alto padrão
Uma incorporadora lançou apartamentos de luxo em São Paulo. Usou o circuito alta renda e o embarque internacional de Guarulhos por 3 semanas. **Por que funcionou:** poucas telas, mas com o público certo; o CPM mais alto foi compensado pela qualidade dos contatos. **Aprendizado:** imagem do imóvel com pouco texto teve melhor resposta que listas de diferenciais.

### Case 4 – Marca de bebida isotônica em parques
Uma marca de bebida isotônica fez campanha de verão em parques de São Paulo, Rio e Curitiba nos fins de semana. **Por que funcionou:** o público estava praticando esporte, exatamente o momento de consumo da categoria. **Aprendizado:** concentrar as inserções entre 6h e 9h aproveitou o pico de corredores.

### Case 5 – Aplicativo de transporte em terminais
Um aplicativo de transporte divulgou desconto na primeira corrida em rodoviárias e terminais de ônibus. **Por que funcionou:** quem chega de viagem precisa de transporte naquele momento. **Aprendizado:** QR code na tela funcionou melhor no saguão (espera) do que na plataforma (passagem).

---

## 6. Perguntas frequentes

**Posso misturar circuitos em uma mesma proposta?** Sim. É comum combinar um circuito de alcance (metrô, terminal) com um de qualidade (aeroporto, alta renda) ou de ponto de venda (varejo).

**O que fazer quando a verba não cabe?** Reduzir inserções por dia (respeitando o mínimo de 30), reduzir o número de telas, tirar uma praça ou encurtar o período (respeitando o mínimo de 7 dias). A ferramenta calcular_plano mostra se o plano cabe.

**O que fazer quando não há tela na praça pedida?** Informar que o inventário não tem telas naquela praça e sugerir as praças disponíveis: São Paulo, Rio de Janeiro, Belo Horizonte, Brasília e Curitiba.

**Os impactos são garantidos?** Não. Impactos são estimativas feitas com a fórmula da seção 1 e devem ser apresentados como estimados.
