# 📊 Churn Streaming

> **Análise de retenção e cancelamento de assinantes**  
> Exploramos qualidade dos dados, comportamento dos clientes e principais sinais associados ao churn.

## 📌 Visão Geral

Este projeto analisa a base de clientes de um serviço de streaming por assinatura para entender **quem cancela, por quê e em que momento da vida do cliente o cancelamento (churn) acontece**.

Utilizamos análise exploratória de dados — limpeza, análise univariada e bivariada — e frameworks de negócio — cohort, RFM e Pareto — para transformar uma base bruta em **hipóteses acionáveis sobre retenção**.

### 📄 Análise completa

- **Notebook:** [`Estatística I`](https://github.com/beafranco93/streaming_churn/blob/main/notebooks/Estat%C3%ADstica_I.ipynb)

---

## 💼 Entendimento do Negócio

Em um serviço de assinatura, **reter um cliente custa muito menos do que adquirir um novo**. Por isso, entender o churn é uma das análises de maior impacto financeiro.

A empresa deste caso desconfia que vem perdendo assinantes, mas não sabe:

- quem cancela;
- por que cancela;
- em que momento da relação o cancelamento acontece.

Este projeto explora os dados para responder a essas perguntas antes de qualquer modelo preditivo.

### Tipos de análise realizados

- **Análise univariada:** limpeza e tratamento dos dados.
- **Análise bivariada:** relação de cada variável com o churn.
- **Análise de retenção por cohort:** acompanhamento das safras de assinatura.
- **Segmentação RFM adaptada:** versão para serviços por assinatura.
- **Análise de Pareto:** concentração dos motivos de cancelamento.

### Principais indicadores

- Taxa de churn geral e por segmento.
- Retenção por safra de assinatura — **cohort**.
- NPS por grupo de churn.
- Tempo de vida do cliente em meses de assinatura.

---

## 📊 Análise do Modelo Atual

A base bruta chegou com diversos problemas típicos de um extrato exportado às pressas de múltiplos sistemas:

- valores em escalas misturadas;
- categorias escritas de várias formas;
- ausências disfarçadas;
- datas armazenadas como texto.

A primeira etapa foi diagnosticar e tratar esses problemas, porque **nenhuma conclusão é confiável sobre dados sujos**.

> **Importante — viés de maturação**  
> Clientes muito recentes podem aparecer como “não churn” apenas porque ainda não tiveram tempo suficiente para cancelar. Para comparar os grupos de forma justa, a análise considerou somente clientes com **pelo menos 220 dias de assinatura**, premissa registrada e aplicada explicitamente.

---

## 🛠️ Pré-processamento

O pré-processamento foi conduzido em Python, tratando cada problema de qualidade de forma justificada — corrigir, remover, manter ou imputar — e criando as variáveis necessárias para os frameworks.

### ⚠️ Considerações importantes

- Variáveis de engajamento — dias ativos, recência e horas assistidas — são contaminadas pelo próprio churn, caracterizando possível vazamento de target.
- Quem cancelou deixou de usar o serviço porque saiu, e não o contrário.
- Por esse motivo, essas variáveis não foram usadas para explicar o churn.

### Etapas do pré-processamento

- Remoção de clientes duplicados (`cliente_id` repetido).
- Conversão das colunas de data para o tipo `datetime`.
- Padronização de categorias (`plano`, `canal_aquisicao`) e tratamento de ausências disfarçadas — por exemplo, `"?"` na região.
- Correção da escala de `valor_mensal`, dividindo valores em centavos por `100`.
- Tratamento de valores impossíveis em idade.
- **Feature engineering:** `recencia`, `meses_assinatura` e `receita_acumulada`.

---

## 🤖 Frameworks e Avaliação

Este projeto aplica frameworks de análise de negócio para extrair valor estatístico dos dados:

### 🔹 Cohort

Matriz de retenção por safra de assinatura, analisada por linha, coluna e diagonal.

### 🔹 RFM adaptado

Como não há compra repetida, adaptamos as três dimensões:

- **Recência:** dias desde o último acesso.
- **Frequência:** uso no último mês.
- **Monetário:** valor do plano.

A segmentação foi validada pela taxa de churn de cada grupo.

### 🔹 Pareto

Análise da concentração dos motivos de cancelamento para identificar os poucos motivos responsáveis pela maioria das saídas.

---

## 📈 Insights e Conclusões

### Principais descobertas

1. **O NPS é o sinal mais forte de churn:**
   - Clientes que cancelaram tiveram NPS médio de **4,1**.
   - Clientes que permaneceram tiveram NPS médio de **7,4**.

2. **A retenção piorou nas safras mais recentes:**
   - Comparando o mesmo mês de vida entre coortes, as safras de **2023 retêm menos** que as de 2022.
   - Isso pode indicar mudanças na qualidade da aquisição ou na experiência ao longo do tempo.

3. **O plano Básico apresenta a maior taxa de cancelamento:**
   - Idade, região e ciclo mensal/anual praticamente não separaram os grupos.

4. **Poucos motivos concentram a maioria dos cancelamentos:**
   - A análise de Pareto indica foco em **Preço** ou **Conteúdos Novos**.
   - Essas hipóteses devem ser confirmadas com análises de custo e benchmarking com concorrentes.

> **Nota importante:** todas as conclusões são hipóteses embasadas, não relações causais provadas. Confirmar causa exigiria experimentação, como testes A/B.

---

## 📁 Estrutura do Projeto

```text
.
├── README.md
├── requirements.txt
├── data/
├── notebooks/
│   └── Estatística_I.ipynb
├── reports/
│   └── figures/
└── src/
```

---

## 🚧 Próximos Passos

- [ ] Investigar a causa da piora de retenção nas safras recentes — o que mudou na aquisição ou no produto ao longo de 2023.
- [ ] Validar as hipóteses de churn com um teste A/B, por exemplo, uma ação de retenção direcionada aos clientes nos primeiros meses de vida.
- [ ] Construir um modelo preditivo de churn usando apenas variáveis limpas e não contaminadas, com o NPS como principal preditor.
- [ ] Aprofundar a análise do funil de onboarding para reduzir o gargalo de conversão inicial.
