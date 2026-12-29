# Análise de Planos e Comportamento de Uso — ConnectaTel

Este projeto apresenta uma análise exploratória de dados (EDA) completa sobre o perfil dos clientes, planos contratados e comportamento de uso dos serviços da **ConnectaTel** no Brasil. O objetivo é diagnosticar a qualidade dos dados, segmentar a base de usuários e gerar recomendações estratégicas acionáveis para retenção e *upsell*.

---

## 🎯 Objetivo do Projeto

* Avaliar a qualidade dos dados cadastrais e de consumo (valores ausentes, *sentinels* e datas inconsistentes).
* Investigar padrões de uso de chamadas e mensagens entre os planos **Básico** e **Premium**.
* Identificar *outliers* reais (*heavy users*) pelo método **IQR**.
* Segmentar os clientes por **nível de uso** e **faixa etária** para subsidiar decisões comerciais e de produto.

---

## 📂 Datasets Utilizados

Os dados utilizados nesta análise estão divididos em três arquivos CSV:

* **`plans.csv`**: informações sobre os planos disponíveis (**Básico** e **Premium**).
* **`users_brasil.csv`**: dados cadastrais dos clientes (4.000 registros), incluindo `user_id`, `age`, `city`, `reg_date`, `plan` e `churn_date`.
* **`usage.csv`**: registros de eventos de consumo (`call` e `text`), incluindo `date`, `duration` (minutos de chamada) e `length` (tamanho da mensagem).

---

## 🛠️ Etapas da Análise

1. **Carregamento e Exploração Inicial**: importação das bibliotecas (`pandas`, `numpy`, `seaborn`, `matplotlib`) e inspeção estrutural dos três datasets.
2. **Qualidade dos Dados**:
   * Identificação de valores ausentes e proporções (`city`: 11,72%; `churn_date`: 88,35%; `date`: 0,12%; `duration`: 55,19%; `length`: 44,74%).
   * Detecção de códigos *sentinel* (`-999` em `age` e `?` em `city`) e datas futuras em `reg_date` (40 registros no ano de 2026).
3. **Limpeza e Tratamento**:
   * Substituição de `-999` pela mediana das idades válidas (~48 anos), `?` por `pd.NA` e datas de 2026 por `pd.NaT`.
   * Validação de ausências estruturais (*Missing At Random — MAR*) em `duration` e `length`, mantendo-as sem imputação.
4. **Agregação e Estatísticas Descritivas**: agrupamento do uso por cliente e união (`merge`) com os dados cadastrais para construir a tabela consolidada `user_profile`.
5. **Visualização e Detecção de Outliers**:
   * Histogramas comparativos entre planos para `age`, `quant_mensagens`, `quant_chamadas` e `quant_minutos_chamada`.
   * Boxplots e cálculo de limites superiores pelo método **IQR** (identificando 46 *outliers* em mensagens, 30 em chamadas e 109 em minutos de chamada — todos mantidos por representarem *heavy users* reais).
6. **Segmentação de Clientes**:
   * **`grupo_uso`**: *Baixo uso*, *Uso médio* e *Alto uso* com base na quantidade de chamadas e mensagens.
   * **`grupo_idade`**: *Jovem* (< 30 anos), *Adulto* (30–59 anos) e *Idoso* (≥ 60 anos).   
