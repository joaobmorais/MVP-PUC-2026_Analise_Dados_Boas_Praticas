# MVP — Análise de Dados e Boas Práticas

## Previsão de cancelamentos em reservas de hotéis

Projeto desenvolvido como trabalho da sprint **Análise de Dados e Boas Práticas**, da **Pós-Graduação em Ciência de Dados e Analytics da PUC-Rio**.

O MVP tem como foco a análise exploratória do conjunto *Hotel Booking Demand* e a preparação dos dados para um possível modelo de classificação capaz de identificar reservas com propensão ao cancelamento. Esta entrega contempla a investigação dos dados, a validação de hipóteses e o pré-processamento. **Não faz parte do escopo desta etapa o treinamento ou a avaliação de modelos preditivos.**

---

## 📁 Estrutura do repositório

```text
MVP-PUC-2026_Analise_Dados_Boas_Praticas/
│
├── notebook/
│   └── MVP_2026_PUC_João_Bruno_A_M_Analise_Dados_e_Boas_Práticas.ipynb
│
├── dataset/
│   └── hotel_bookings.csv
│
└── README.md
```

## 🎯 Objetivo

Cancelamentos de reservas podem provocar subutilização da capacidade dos hotéis e impactos financeiros, especialmente em um setor sujeito à sazonalidade da demanda.

O objetivo deste trabalho é explorar os dados de reservas de hotéis, identificar padrões associados aos cancelamentos e preparar uma base consistente para o desenvolvimento futuro de um modelo preditivo de classificação.

A variável-alvo analisada é `is_canceled`, que indica se uma reserva foi cancelada. O trabalho busca, portanto:

- compreender a estrutura, a qualidade e as distribuições dos dados;
- investigar relações entre as características das reservas e a ocorrência de cancelamentos;
- formular e avaliar hipóteses com apoio de análises estatísticas;
- documentar decisões de limpeza, transformação e seleção de atributos;
- preparar conjuntos de treino e teste, prevenindo vazamento de informações.

## 🗃️ Dataset utilizado

Foi utilizado o conjunto **[Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)**, obtido no Kaggle em 29/11/2026.

Os dados têm origem no estudo de **Antonio, Almeida e Nunes (2019)** e representam reservas reais e anonimizadas de dois estabelecimentos em Portugal:

- `City Hotel`: hotel urbano;
- `Resort Hotel`: resort.

O conjunto reúne registros de reservas com datas previstas de chegada entre **1º de julho de 2015 e 31 de agosto de 2017**. Cada linha representa uma reserva. A versão utilizada consolida as bases originais dos dois hotéis em um único arquivo CSV e inclui o atributo `hotel` para identificar o tipo de estabelecimento.

| Característica | Descrição |
|---|---|
| Arquivo utilizado | `dataset/hotel_bookings.csv` |
| Registros originais | 119.390 |
| Atributos originais | 32, incluindo a variável-alvo |
| Unidade de análise | Reserva |
| Variável-alvo | `is_canceled` |
| Período de chegada | 01/07/2015 a 31/08/2017 |
| Fonte de acesso | [Kaggle: Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) |

### Licença e atribuição

Segundo a página do dataset no Kaggle, os dados estão disponibilizados sob a licença **[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)**.

Essa licença permite compartilhar e adaptar o material, inclusive para fins comerciais, desde que seja fornecida a devida atribuição ao autor. A autoria original do conjunto é atribuída a:

> ANTONIO, N.; ALMEIDA, A.; NUNES, L. *Hotel booking demand datasets*. Data in Brief, v. 22, p. 41–49, fev. 2019. DOI: [10.1016/j.dib.2018.11.126](https://doi.org/10.1016/j.dib.2018.11.126).

Este repositório mantém a atribuição à fonte original e identifica o Kaggle como fonte de obtenção da versão consolidada utilizada no trabalho.

## 🔎 O que foi realizado

O notebook foi organizado em etapas, cobrindo desde a compreensão inicial da base até a preparação dos dados para uma etapa futura de modelagem.

1. **Carregamento e compreensão dos dados:** importação do CSV, inspeção das dimensões, tipos de dados e dicionário de variáveis.
2. **Análise da qualidade:** investigação de valores ausentes, categorias indefinidas, inconsistências, valores extremos e registros duplicados.
3. **Análise exploratória e estatística descritiva:** avaliação das distribuições numéricas, categóricas e temporais.
4. **Análise de relações entre variáveis:** correlação de Spearman para variáveis numéricas e ordinais, teste qui-quadrado e V de Cramér para variáveis categóricas.
5. **Validação de hipóteses:** comparação de taxas de cancelamento e investigação de possíveis associações entre atributos e a variável-alvo.
6. **Pré-processamento:** aplicação e documentação das decisões D1 a D6, com comparação entre a base original e a versão sem duplicidades quando pertinente.
7. **Preparação dos conjuntos:** separação estratificada entre treino e teste e transformação dos atributos, evitando ajustar a normalização com informações do conjunto de teste.

## 📊 Principais achados

- A base original contém **119.390 reservas e 32 atributos**, incluindo a variável-alvo.
- Foram identificados valores ausentes em `country`, `agent`, `company` e `children`, além de categorias `Undefined` em alguns campos.
- Foram encontradas **31.994 linhas duplicadas** (desconsiderando a primeira ocorrência de cada combinação), distribuídas entre 8.171 combinações distintas de atributos.
- A proporção de cancelamentos mudou de **37,04% na base original para 27,49% na base desduplicada**. Esse resultado evidencia que a decisão sobre duplicidades afeta a distribuição da variável-alvo e as análises de associação.
- A classe `is_canceled` é desbalanceada: aproximadamente **37% de cancelamentos na base original** e **27,5% na base desduplicada**.
- A taxa de cancelamento foi maior no `City Hotel` do que no `Resort Hotel`, tanto na base original (41,73% contra 27,76%) quanto na desduplicada (29,81% contra 23,29%). A força associativa, entretanto, foi baixa na versão desduplicada (V de Cramér = 0,071).
- Entre as variáveis numéricas, `lead_time` e `previous_cancellations` se destacaram pelas correlações positivas com o alvo. `total_of_special_requests`, `required_car_parking_spaces` e `booking_changes` apresentaram correlações negativas.
- Entre as variáveis categóricas, `deposit_type`, `country`, `agent` e atributos relacionados ao quarto apresentaram associações relevantes. A intensidade dessas associações variou após a desduplicação.
- `reservation_status` e `reservation_status_date` contêm informações do desfecho da reserva e foram identificadas como fontes de vazamento de dados para o problema preditivo proposto.
- Clientes domésticos (`country = PRT`) apresentaram taxas de cancelamento superiores às dos clientes estrangeiros, tanto na base original quanto na desduplicada. A análise não permite inferir causalidade nem controlar possíveis fatores de confusão.

## 🧹 Decisões de pré-processamento

As decisões foram documentadas no notebook como D1 a D6, incluindo motivação, alternativas consideradas, escolha, resultado e limitações.

| Decisão | Tratamento aplicado |
|---|---|
| **D1 — Duplicidades** | Remoção de registros com combinações integralmente duplicadas de atributos, mantendo a primeira ocorrência. |
| **D2 — Vazamento de dados** | Remoção de `reservation_status` e `reservation_status_date`, por conterem informações posteriores ou diretamente relacionadas ao desfecho da reserva. |
| **D3 — Qualidade e valores extremos** | Tratamento de registros sem hóspedes, valores ausentes em `country` e valores considerados inválidos de `adr` (negativo e 5.400). |
| **D4 — Engenharia e simplificação de atributos** | Criação de `total_guests` e `total_nights`; consolidação de informações de quarto e país; transformação de `agent` e `company` em indicadores de presença ou ausência. |
| **D5 — Seleção de atributos** | Remoção de variáveis consideradas de baixa associação com o alvo, conforme as análises exploratórias e estatísticas. |
| **D6 — Codificação e normalização** | Aplicação de dummy encoding às variáveis categóricas e normalização das variáveis numéricas, após a separação entre treino e teste. |

### Resultado do pré-processamento

Ao final das decisões e transformações, foram obtidos:

| Conjunto | Registros | Proporção |
|---|---:|---:|
| Treino | 69.249 | 80% |
| Teste | 17.313 | 20% |
| **Total** | **86.562** | **100%** |

Os dois subconjuntos possuem **30 atributos previsores**, além da variável-alvo. A divisão foi estratificada por `is_canceled`, preservando a proporção das classes. A normalização foi ajustada no conjunto de treino e aplicada ao conjunto de teste, de modo a evitar vazamento de informações entre os subconjuntos.

## ✅ Hipóteses investigadas

O notebook documenta 13 hipóteses relacionadas à qualidade dos dados, à distribuição dos cancelamentos e às relações entre atributos.

| Hipótese | Resultado |
|---|---|
| **H1** — Ausências somente em `agent` e `company` | ❌ Não confirmada. Também foram encontrados valores ausentes em `country` e `children`. |
| **H2** — A classe `is_canceled` é desbalanceada | ✅ Confirmada. |
| **H3** — A prevalência de cancelamentos difere entre os hotéis | ✅ Confirmada. |
| **H4** — Existem campos com variância zero | ❌ Não confirmada. Foram identificadas variáveis quase constantes, mas não constantes. |
| **H5** — `is_canceled` não distingue cancelamentos de `No Show` | ✅ Confirmada. Ambos os status são classificados como positivos. |
| **H6** — Há mais eventos `Canceled` do que `No Show` | ✅ Confirmada. |
| **H7** — Clientes domésticos e estrangeiros apresentam proporções diferentes de cancelamento | ✅ Confirmada. Clientes domésticos apresentaram maior taxa de cancelamento. |
| **H8** — Nem todas as variáveis possuem associação forte com o alvo | ✅ Confirmada. |
| **H9** — Reservas canceladas apresentam maior proporção de alteração de quarto | ❌ Não confirmada. A incidência de alteração foi menor entre as reservas canceladas. |
| **H10** — Reservas canceladas possuem mais dias em lista de espera | ❌ Não confirmada nos termos propostos. A variável apresentou baixa associação com o alvo, especialmente após a desduplicação. |
| **H11** — As variáveis numéricas não apresentam distribuição normal | ✅ Confirmada por inspeção gráfica. |
| **H12** — `reservation_status` e `reservation_status_date` geram vazamento de dados | ✅ Confirmada. |
| **H13** — Reservas `No Deposit` concentram os cancelamentos | ✅ Confirmada conforme os resultados apresentados no notebook. |

> **Nota:** os resultados representam associações observadas no conjunto analisado. Não devem ser interpretados como evidência de causalidade. A avaliação de normalidade foi realizada por inspeção gráfica, e não por testes formais.

## 🧾 Conclusão e próximos passos

A análise exploratória permitiu identificar problemas de qualidade, compreender a distribuição dos cancelamentos e observar associações entre características das reservas e a variável-alvo. Também demonstrou que a presença de registros duplicados tem impacto relevante sobre a proporção de cancelamentos e sobre a intensidade das associações estatísticas.

As decisões D1 a D6 produziram uma base preparada para uma futura etapa de modelagem, com tratamento de inconsistências, redução de cardinalidade, engenharia e seleção de atributos, codificação de variáveis categóricas e normalização. A remoção de campos que carregam informações do desfecho foi especialmente importante para manter o problema alinhado ao objetivo de prever cancelamentos antes que ocorram.

Como continuidade, recomenda-se treinar e comparar modelos classificatórios, avaliar métricas adequadas ao desbalanceamento das classes e medir o impacto das decisões de pré-processamento sobre o desempenho. Também permanecem como pontos de investigação a seleção automatizada de atributos, o efeito da engenharia de variáveis e a possível aplicação de técnicas de redução de dimensionalidade, como PCA.

**Esta entrega encerra-se na preparação dos dados. Nenhum modelo preditivo foi treinado ou avaliado neste MVP.**

## 🔗 Acesso ao projeto

- **Notebook executável no Google Colab:** [Abrir notebook](https://colab.research.google.com/drive/1D71Saz3wzB8mBvfymlWPxeQfYGbrZlco?usp=sharing)
- **Dataset no Kaggle:** [Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- **Dataset neste repositório:** [`dataset/hotel_bookings.csv`](https://github.com/joaobmorais/MVP-PUC-2026_Analise_Dados_Boas_Praticas/blob/main/dataset/hotel_bookings.csv)
- **Repositório GitHub:** [MVP-PUC-2026_Analise_Dados_Boas_Praticas](https://github.com/joaobmorais/MVP-PUC-2026_Analise_Dados_Boas_Praticas)

## 📚 Referência principal

ANTONIO, N.; ALMEIDA, A.; NUNES, L. Hotel booking demand datasets. *Data in Brief*, v. 22, p. 41–49, fev. 2019. [https://doi.org/10.1016/j.dib.2018.11.126](https://doi.org/10.1016/j.dib.2018.11.126).

---

*Trabalho desenvolvido para a sprint Análise de Dados e Boas Práticas, da PUC-Rio. Versão 1.0 · 20/12/2026.*
