# 📊 Pipeline de Dados: Tratamento e Visualização de Vendas

Este projeto é um pipeline de dados simples, construído em Python, que simula o recebimento de dados desestruturados (brutos) de um sistema legado, realiza a limpeza, transformação e, por fim, gera uma visualização focada no objetivo de negócio.

## 🎯 Objetivo de Negócio
O objetivo principal é gerar um relatório visual (gráfico de barras) mostrando o **total de vendas apenas para clientes com status "ATIVO"**.

## 🛠️ Tecnologias Utilizadas
*   **Python**: Linguagem principal.
*   **Pandas**: Ingestão, exploração, limpeza e transformação dos dados.
*   **Plotly Express**: Criação do gráfico interativo final.
*   **Jupyter Notebook**: Ambiente de desenvolvimento interativo.

## 🚰 Arquitetura do Pipeline

O fluxo de dados foi dividido em três camadas lógicas principais:

### 1. Ingestão (Raw Data)
Os dados iniciais são recebidos como uma lista de dicionários contendo inconsistências comuns do mundo real:
*   Valores numéricos formatados como texto.
*   Valores nulos (`None`).
*   Erros de digitação em campos numéricos (`"erro_digitação"`).
*   Inconsistências de formatação de texto (espaços em branco sobrando e mistura de maiúsculas/minúsculas).

### 2. Transformação e Limpeza (Data Prep)
Nesta etapa, utilizamos o **Pandas** para tratar os dados e prepará-los para análise:
*   **Conversão de Tipos:** A coluna de valores foi forçada para o formato numérico (`pd.to_numeric`). Valores inválidos foram convertidos em `NaN` utilizando o parâmetro `errors="coerce"`.
*   **Tratamento de Nulos:** Remoção das linhas que continham `NaN` na coluna de valores de compra (`dropna`).
*   **Padronização de Strings:** Limpeza de espaços em branco (trimming via `.str.strip()`) e padronização de capitalização (maiúsculas/minúsculas) nas colunas de texto para garantir a integridade dos filtros.
*   **Filtragem de Negócio:** Filtro aplicado para manter na tabela apenas os registros onde o status do cliente é "ATIVO".

### 3. Visualização (Data Presentation)
Com os dados limpos e modelados (`df_filtrado`), utilizamos o **Plotly Express** para gerar um gráfico de barras.
*   **Eixo X:** Nome do Cliente.
*   **Eixo Y:** Valor da Compra.
*   Esta etapa foca exclusivamente na apresentação, recebendo os dados já limpos da camada anterior.

## 🚀 Como Executar

1.  Certifique-se de ter o Python instalado.
2.  Instale as dependências executando:
    ```bash
    pip install pandas plotly
    ```
3.  Abra o arquivo `.ipynb` no Jupyter Notebook ou execute as células no VS Code.

---
*Projeto desenvolvido como parte do aprendizado prático em Engenharia e Análise de Dados.*
