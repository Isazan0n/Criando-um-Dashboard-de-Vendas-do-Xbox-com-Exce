# Dashboard de Vendas de Assinaturas do Xbox Game Pass

Este repositório contém o arquivo principal do dashboard de vendas de assinaturas do Xbox Game Pass, desenvolvido em Microsoft Excel. O objetivo do projeto é fornecer uma visão clara e concisa sobre as métricas de vendas e assinantes, permitindo a análise de diferentes planos, tipos de assinatura e valores agregados.

## 1. Dados Utilizados

O dashboard é alimentado por uma base de dados estruturada contida na aba `B̳ases` do arquivo `Dashboard.xlsx`. Esta base simula um registro de assinantes e suas respectivas transações.

### 1.1. Estrutura da Base de Dados (`B̳ases`)

A tabela a seguir detalha as colunas principais da base de dados:

| Coluna | Tipo de Dado | Descrição |
| :--- | :--- | :--- |
| **Subscriber ID** | Numérico (Inteiro) | Identificador único do assinante. |
| **Name** | Texto | Nome do assinante. |
| **Plan** | Texto | Plano de assinatura (e.g., Ultimate, Core, Standard). |
| **Start Date** | Data/Hora | Data de início da assinatura. |
| **Auto Renewal** | Texto | Indica se a renovação automática está ativa (Yes/No). |
| **Subscription Price** | Numérico (Inteiro) | Preço base da assinatura. |
| **Subscription Type** | Texto | Frequência da assinatura (e.g., Monthly, Annual, Quarterly). |
| **EA Play Season Pass** | Texto | Indica se o add-on EA Play está incluído (Yes/No). |
| **EA Play Season Pass Price** | Texto/Numérico | Preço do add-on EA Play. |
| **Minecraft Season Pass** | Texto | Indica se o add-on Minecraft está incluído (Yes/No). |
| **Minecraft Season Pass Price** | Numérico (Inteiro) | Preço do add-on Minecraft. |
| **Coupon Value** | Numérico (Inteiro) | Valor do cupom de desconto aplicado. |
| **Total Value** | Numérico (Inteiro) | Valor total da transação após descontos e inclusão de add-ons. |

A base de dados contém **295 registros** simulados, representando as transações de assinaturas.

## 2. Estrutura do Arquivo `Dashboard.xlsx`

O arquivo Excel está organizado em quatro abas principais, cada uma com uma função específica no projeto:

| Aba | Conteúdo Principal | Finalidade |
| :--- | :--- | :--- |
| **D̳ashboard** | Visualizações e Gráficos | Apresentação final das métricas e KPIs de vendas. |
| **B̳ases** | Dados Brutos | Contém a base de dados de assinaturas utilizada para os cálculos. |
| **C̳álculos** | Fórmulas e Métricas | Contém as perguntas de negócio e os cálculos intermediários que alimentam o dashboard. |
| **A̳ssets** | Elementos de Design | Contém a paleta de cores e outros elementos visuais utilizados no dashboard. |

## 3. Instruções para Reprodução e Visualização

Para visualizar e reproduzir o dashboard, siga os passos abaixo:

1.  **Requisito:** É necessário ter o Microsoft Excel (ou um software compatível, como Google Sheets ou LibreOffice Calc) instalado em seu computador.
2.  **Download:** Baixe o arquivo `Dashboard.xlsx`.
3.  **Abertura:** Abra o arquivo no Microsoft Excel.
4.  **Visualização:** Navegue até a aba **D̳ashboard** para visualizar o painel interativo.
5.  **Análise de Dados:** Para entender a origem dos dados, acesse a aba **B̳ases**.
6.  **Verificação de Cálculos:** Para inspecionar as métricas e fórmulas utilizadas, consulte a aba **C̳álculos**.

### 3.1. Como Replicar a Estrutura de Dados

Caso deseje replicar a estrutura de dados em outra ferramenta (e.g., Power BI, Tableau, SQL Database), você pode exportar o conteúdo da aba **B̳ases** para um formato CSV ou TXT.

1.  Abra a aba **B̳ases** no Excel.
2.  Selecione todos os dados (incluindo o cabeçalho).
3.  Copie e cole em um novo arquivo de texto ou utilize a função "Salvar Como" e escolha o formato CSV.

### 3.2. Observações sobre o Dashboard

*   O dashboard na aba **D̳ashboard** é a representação visual final.
*   As células na aba **C̳álculos** contêm as fórmulas que transformam os dados brutos da aba **B̳ases** em métricas de negócio.
*   A aba **A̳ssets** contém a paleta de cores primária e secundária utilizada no design, o que é útil para manter a consistência visual em futuras atualizações ou expansões.

---

**Autor:** Manus AI
**Data:** Dezembro de 2025
