# cientistaDadosProjeto4
Projeto criado na formação de cientista de dados da EBAC

# 💳 Projeto de Credit Score: Engenharia de Recursos e Pré-processamento

Este repositório contém a primeira etapa de desenvolvimento de um modelo preditivo de **Credit Score** (Pontuação de Crédito), focada inteiramente em **Análise Exploratória de Dados (EDA)**, **Tratamento de Dados Ausentes**, **Codificação de Variáveis Categóricas** e **Balanceamento de Classes** com o algoritmo SMOTE.

> ⚠️ **Nota de Transparência:** Este projeto utiliza um conjunto de **dados fictícios** com fins estritamente didáticos e demonstrativos para simulação de cenários de concessão de crédito.

---

## 📌 Sumário Executivo

*   [📋 Contexto e Objetivo](#-contexto-e-objetivo)
*   [📊 Estrutura dos Dados](#-estrutura-dos-dados)
*   [⚙️ Etapas de Desenvolvimento](#%EF%B8%8F-etapas-de-desenvolvimento)
    *   [Etapa 1: Limpeza e Tratamento](#etapa-1-limpeza-e-tratamento)
    *   [Etapa 2: Análise Exploratória (EDA)](#etapa-2-análise-exploratória-eda)
    *   [Etapa 3: Preparação para Modelagem](#etapa-3-preparação-para-modelagem)
*   [🚀 Como Reprodutor este Projeto](#-como-reprodutor-este-projeto)
*   [🛠️ Tecnologias Utilizadas](#%EF%B8%8F-tecnologias-utilizadas)

---

## 📋 Contexto e Objetivo

No setor financeiro, a capacidade de prever o risco de inadimplência de um cliente é fundamental para a saúde econômica das instituições bancárias. Este projeto simula um ambiente de análise de risco cujo objetivo é preparar uma base histórica de clientes de forma robusta e livre de vieses estruturais para treinar um classificador capaz de estimar três níveis de risco de crédito (*Low*, *Average* e *High*).

---

## 📊 Estrutura dos Dados

A base de dados contém as seguintes variáveis:

*   `Age` *(Idade)*: Idade do cliente (numérica discreta).
*   `Income` *(Renda Anual)*: Salário anual (numérica contínua).
*   `Gender` *(Gênero)*: Gênero do cliente (categórica nominal).
*   `Education` *(Escolaridade)*: Nível acadêmico (categórica ordinal).
*   `Marital Status` *(Estado Civil)*: Estado civil do cliente (categórica nominal).
*   `Number of Children` *(Nº de Filhos)*: Quantidade de filhos (numérica discreta).
*   `Home Ownership` *(Propriedade de Imóvel)*: Situação da moradia (categórica nominal).
*   `Credit Score` *(Variável Alvo)*: Classificação do score de crédito (categórica ordinal).

---

## ⚙️ Etapas de Desenvolvimento

### Etapa 1: Limpeza e Tratamento
1.  **Ajuste de Tipos:** Conversão da variável `Age` de `float64` para o formato de inteiros nativo do Pandas `Int64` (que suporta valores nulos), após validação de que nenhum registro possuía frações decimais.
2.  **Imputação Robustas:** Preenchimento de 20,7% de valores ausentes em `Age` utilizando a **mediana** amostral para mitigar o impacto de possíveis *outliers*.
3.  **Padronização Textual:** Simplificação dos termos da variável `Education` para reduzir redundâncias estruturais (ex: *Bachelor's Degree* $\rightarrow$ *Bachelor*).

### Etapa 2: Análise Exploratória (EDA)
*   **Estudo de Outliers:** Identificação de que a ocorrência de 3 filhos (tratado matematicamente pelo método IQR como outlier) consistia na verdade em comportamento legítimo do negócio (5 registros), optando-se por sua preservação.
*   **Storytelling Visual:** Geração de gráficos bivariados mantendo uma **paleta semântica estrita** (vermelho para *Low Risk*, laranja para *Average Risk*, verde para *High Risk*).
*   **Insights de Destaque:** 
    *   Relação linear forte e positiva entre Idade e Renda Anual.
    *   Maiores níveis de escolaridade e posse de residência própria apresentaram fortíssima associação estatística com as maiores pontuações de crédito (*High Credit Score*).

### Etapa 3: Preparação para Modelagem
1.  **Codificação de Atributos:**
    *   `OrdinalEncoder` aplicado em `Education` e `Credit Score` para preservar as ordens de grandeza lógicas das categorias.
    *   `LabelEncoder` aplicado nas colunas binárias (`Gender`, `Marital Status`, `Home Ownership`) atuando de forma análoga ao One-Hot Encoding com descarte da primeira coluna (`drop_first=True`), evitando **multicolinearidade**.
2.  **Tratamento de Desbalanceamento de Classes (SMOTE):** Devido ao desbalanceamento crítico original (68,7% de classe majoritária 'High'), aplicou-se a técnica de sobreamostragem de minorias **SMOTE** exclusivamente na partição de treino ($X_{train}$), gerando uma base simétrica com 90 exemplos por classe.

---

## 🚀 Como Reproduzir este Projeto

Para facilitar a execução deste código por recrutadores e potenciais parceiros técnicos, este repositório foi construído de forma totalmente autocontida. Siga os passos abaixo:

### Opção 1: Executando no Google Colab (Recomendado)
1. Clique no botão de compartilhamento do notebook no topo ou acesse o link do Colab diretamente.
2. Altere o caminho do arquivo `data_path` na célula de carregamento para apontar para a sua pasta do Google Drive ou envie o arquivo CSV diretamente para a sessão ativa do Colab.

### Opção 2: Executando Localmente (Anaconda / VS Code)
1.  **Clone este Repositório:**
    ```bash
    git clone https://github.com/SEU_USUARIO/NOME_DO_REPOSITORIO.git
    cd NOME_DO_REPOSITORIO
    ```
2.  **Crie um Ambiente Virtual Isolado:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # No Windows use: venv\Scripts\activate
    ```
3.  **Instale as Dependências Obrigatórias:**
    ```bash
    pip install pandas numpy scikit-learn imbalanced-learn matplotlib seaborn plotly
    ```
4.  Execute o Jupyter Notebook:
    ```bash
    jupyter notebook
    ```

---

## 🛠️ Tecnologias Utilizadas

*   **Python 3** - Linguagem principal.
*   **Pandas & NumPy** - Manipulação analítica de tabelas e vetores.
*   **Matplotlib & Seaborn** - Criação de gráficos estáticos e customização visual.
*   **Scikit-Learn** - Engenharia de recursos e ferramentas estatísticas.
*   **Imbalanced-Learn (SMOTE)** - Algoritmo de geração de amostras sintéticas.

--- 

*Desenvolvido como projeto prático para Portfólio de Ciência de Dados.*  
💬 *Sinta-se à vontade para se conectar comigo no [LinkedIn](https://linkedin.com) ou abrir uma Pull Request!*
