# Desafio de Projeto: Dashboard de Vendas no Excel

Este projeto, desenvolvido como parte do bootcamp da DIO, consiste na criação de um dashboard de vendas interativo no Microsoft Excel. O objetivo é transformar uma base de dados bruta em um painel visual coeso, permitindo a análise de performance de vendas e auxiliando na tomada de decisões estratégicas.

## 📁 Sobre o Projeto

O dashboard foi construído a partir de uma base de dados de vendas de produtos (focada no universo Xbox, como sugerido no material de apoio). O processo envolveu as seguintes etapas:

1.  **ETL (Extração, Transformação e Carga):** Os dados foram tratados e limpos utilizando o **Power Query** para garantir a consistência e a qualidade das informações.
2.  **Modelagem de Dados:** Os dados tratados foram carregados no **Modelo de Dados do Excel (Power Pivot)** para otimizar a performance das análises.
3.  **Análise e Agregação:** As métricas principais foram calculadas utilizando **Tabelas Dinâmicas**.
4.  **Visualização de Dados:** Gráficos Dinâmicos foram criados para apresentar as informações de forma visual e intuitiva.
5.  **Interatividade:** Foram adicionadas **Segmentações de Dados (Slicers)** para permitir a filtragem dinâmica do dashboard por Ano, Região e Produto.

## 📊 Indicadores Analisados (KPIs)

O dashboard foca nos seguintes indicadores de desempenho:

* **Faturamento Total:** A receita total gerada no período.
* **Faturamento por Região:** Análise de desempenho de vendas em diferentes localidades.
* **Faturamento por Produto:** Identificação dos produtos mais e menos vendidos.
* **Evolução do Faturamento:** Acompanhamento das vendas ao longo do tempo.

## 🛠️ Ferramentas Utilizadas

* **Microsoft Excel**
    * Power Query (para ETL)
    * Tabelas Dinâmicas e Gráficos Dinâmicos
    * Segmentação de Dados

## 🚀 Como Utilizar

1.  Faça o download do arquivo `.xlsx` deste repositório.
2.  Abra o arquivo no Microsoft Excel.
3.  Utilize os filtros (segmentações de dados) nas laterais para explorar os dados de forma interativa.
4.  Para atualizar o dashboard com novos dados, basta atualizar a fonte de dados original (`base.xlsx`) e, no Excel, ir na aba **Dados > Atualizar Tudo**.
