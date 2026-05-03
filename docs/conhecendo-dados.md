# Preparação dos dados

A preparação dos dados é uma fase crítica para garantir que os algoritmos de aprendizado de máquina consigam extrair padrões úteis e confiáveis. Para a nossa base de empréstimos (`Loan_Default.csv`), aplicamos as seguintes técnicas de pré-processamento, visando eliminar ruídos e adequar o formato das variáveis:

* **Limpeza e Tratamento de Valores Ausentes:** Variáveis como `income`, `property_value` e `LTV` possuíam valores nulos. Optamos por preencher os valores ausentes de renda e valor da propriedade utilizando a mediana agrupada por região geográfica (`Region`) e tipo de ocupação (`occupancy_type`), preservando a distribuição regional. Valores nulos em categorias (ex: `loan_limit`) foram preenchidos com a moda.
* **Seleção de Variáveis e Prevenção de Vazamento (Data Leakage):** A coluna `ID` foi descartada do conjunto de treinamento, pois é apenas um identificador categórico. O passo metodológico mais rigoroso foi isolar a variável-alvo `Status` do conjunto de atributos de entrada (X). Durante essa curadoria, **validamos cuidadosamente variáveis comportamentais como o `credit_type` (com destaque para a categoria `EQUI`)**. Concluímos que ela não caracteriza vazamento de informação, pois é um dado apurado estritamente *antes* da concessão do crédito. Trata-se de uma variável de risco legítima e um forte achado de negócio do grupo para a predição.
* **Codificação de Variáveis Categóricas:** Variáveis em formato de texto, como `Gender`, `Region` e o próprio `credit_type`, foram transformadas em formato numérico utilizando a técnica de *One-Hot Encoding* (ou variáveis *dummy*). Isso permite que o algoritmo interprete categorias sem inferir uma ordem hierárquica inexistente.
* **Padronização (Scaling):** Atributos financeiros contínuos com escalas muito distintas (ex: `loan_amount` na casa dos milhares vs. `rate_of_interest` em porcentagem) foram padronizados utilizando o `StandardScaler`, garantindo média zero e desvio padrão igual a um, o que melhora a convergência e o desempenho do modelo.
* **Separação dos Dados:** Dividimos o dataset em conjuntos de Treinamento (80%) e Teste (20%), estratificando pela variável `Status` para manter a proporção original de inadimplentes em ambos os conjuntos.
* **Tratamento de Dados Desbalanceados:** Como a inadimplência é o evento minoritário (a maioria dos clientes paga em dia), aplicamos a técnica **SMOTE** (Synthetic Minority Over-sampling Technique) **apenas no conjunto de treinamento**. Isso cria instâncias sintéticas da classe minoritária, permitindo que o modelo aprenda a identificar os calotes sem ficar enviesado para a classe majoritária.

---

# Descrição do modelo

Para esta primeira iteração, selecionamos o algoritmo **Random Forest Classifier** (Floresta Aleatória). 

* **Princípio de Funcionamento:** O Random Forest é um método de aprendizado supervisionado do tipo *Ensemble*. Ele constrói múltiplas árvores de decisão durante o treinamento, utilizando subconjuntos aleatórios de dados e de variáveis (técnica de *Bagging*). A decisão final do modelo é obtida por votação majoritária entre todas as árvores.
* **Justificativa da Escolha:** No contexto de risco de crédito, as relações entre renda, valor do empréstimo, tipo de agência de crédito e inadimplência raramente são estritamente lineares. O Random Forest foi escolhido porque lida muito bem com não-linearidades, é robusto contra *outliers* remanescentes e capta de forma excelente o peso de variáveis categóricas codificadas (como o impacto de ser do tipo `EQUI`). Além disso, ele oferece a facilidade de extrair a importância dos atributos (*Feature Importance*), o que ajuda a entender quais variáveis de negócio mais pesam na decisão.
* **Ajuste de Parâmetros (Hyperparameter Tuning):** Exploramos parâmetros livres fundamentais. O `n_estimators` (número de árvores) foi testado em 100 e 200, buscando um balanço entre performance e custo computacional. O parâmetro `max_depth` (profundidade máxima das árvores) foi restrito para evitar o *overfitting* (sobreajuste), garantindo que o modelo consiga generalizar bem para novos contratos de empréstimo.

---

# Avaliação dos modelos criados

## Tipagem e Estrutura dos Atributos

A compreensão correta dos tipos de dados é o primeiro passo fundamental para evitar distorções em nossa análise estatística. Durante a exploração, aplicamos os seguintes rigorismos conceituais:

*   **Identificadores são Categóricos:** A coluna `ID` (identificador único do contrato de empréstimo) é carregada pelo sistema como um dado numérico, porém não possui nenhum valor quantitativo real. Ela é tratada estritamente como uma variável categórica (texto), pois não faz sentido calcular médias ou dispersões de um número de registro.
*   **Variáveis Binárias:** A coluna `Status` (nossa variável-alvo, que indica a inadimplência) é registrada numericamente, mas trata-se explicitamente de uma variável categórica binária (0 para adimplente e 1 para inadimplente). O mesmo ocorre para outras marcações da base (como `interest_only`, etc.).

## Tratamento de Outliers (Nota Metodológica)

Para avaliar a variabilidade dos dados e detectar anomalias, utilizamos medidas de dispersão e boxplots baseados no método IQR (Intervalo Interquartil).

*   **Nota metodológica importante:** Devido à natureza binária da variável `Status` e similares, **elas foram explicitamente excluídas da detecção de outliers pelo método IQR**. A aplicação matemática de limites em variáveis de 0 e 1 gera falsos positivos que não representam anomalias reais do negócio. O cálculo de outliers foi aplicado exclusivamente às variáveis quantitativas contínuas, como `loan_amount` (valor do empréstimo), `Credit_Score` (pontuação de crédito), `dtir1` e `LTV`.

---

# Pipeline de pesquisa e análise de dados

Nosso pipeline de experimentação foi estruturado de forma modular e replicável, permitindo futuras melhorias e a inserção de novos algoritmos. Ele é composto pelas seguintes etapas:

1. **Especificação do Problema e Ingestão de Dados:** Leitura da base `Loan_Default.csv` e tipagem correta de identificadores.
2. **Análise Exploratória (EDA):** Extração de medidas estatísticas e identificação de variáveis de risco chave antes da concessão.
3. **Pré-processamento (Pipeline de Dados):**
   * Preenchimento de valores nulos (Imputação de Mediana e Moda).
   * Exclusão da variável-alvo (`Status`) das features preditivas (X).
   * Codificação Dummie/One-Hot para variáveis categóricas (incluindo `credit_type`).
   * Padronização de escala de variáveis contínuas (StandardScaler).
4. **Particionamento e Balanceamento:**
   * `train_test_split` (80/20 com estratificação).
   * Aplicação do SMOTE estritamente no conjunto de Treino.
5. **Modelagem:** Instanciação e treinamento do algoritmo Random Forest Classifier.
6. **Avaliação:** Extração de matriz de confusão e cálculo de métricas (Foco em Recall e AUC), gerando relatórios de classificação.

Este fluxo garante a rastreabilidade do experimento e assegura que não ocorra contaminação de dados (*data leakage*) entre as fases de treino e teste.
