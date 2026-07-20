    # 📊 Dashboard de Fluxo de Caixa e Inadimplência — Power BI

Painel interativo em Power BI para acompanhamento do **fluxo de caixa** (contas a pagar e a receber) e da **inadimplência** de um grupo com múltiplas empresas, construído a partir de uma base em Excel com quase 200 mil lançamentos financeiros.

> **Stack:** Power BI Desktop · Excel · DAX · modelagem de dados relacional

---

## 🎯 Contexto e objetivo

Em uma operação com muitas empresas e milhares de clientes e fornecedores, acompanhar a saúde financeira em planilhas soltas é lento e sujeito a erro. O objetivo deste projeto foi **centralizar contas a pagar, contas a receber e cadastro de clientes/fornecedores em um único modelo de dados** e transformar esses lançamentos em **indicadores de decisão**: quanto há em caixa, qual o capital de giro, quanto entra por dia e quem está inadimplente.

É um cenário típico de **análise de dados financeiros / governança**, com foco em transformar dado bruto em informação para tomada de decisão.

---

## 🗂️ Sobre os dados

Base em Excel (`BaseCaixa.xlsx`) organizada em três tabelas:

| Tabela | O que é | Volume |
|---|---|---|
| `CONTAS_PAGAR` | Títulos a pagar (fornecedores) | **86.052** lançamentos |
| `CONTAS_RECEBER` | Títulos a receber (clientes) | **109.446** lançamentos |
| `CLIENTEFORNECEDOR` | Cadastro (nome ↔ código) | **1.248** clientes/fornecedores |

**Números da base**
- 📌 **195.498** lançamentos financeiros no total
- 📅 Período: **jan/2023 a dez/2025** (3 anos)
- 🏢 **6 empresas** do grupo (campo `CodEmpresa`)
- ⚠️ **729 títulos em aberto** — R$ 5,5 mi a pagar e R$ 1,7 mi a receber (identificados pelo campo `Baixa`)

Cada lançamento contém: código do cliente/fornecedor, empresa, número do título (nota fiscal), valor, data de vencimento e situação de baixa (liquidado ou em aberto).

---

## 🔗 Modelo de dados

As duas tabelas de fatos (contas a pagar e a receber) se relacionam com a tabela de dimensão de clientes/fornecedores pelo campo **`CodCliente`**, permitindo analisar valores por nome, por empresa e por período.


    CONTAS_PAGAR ─┐
                  ├──(CodCliente)──►  CLIENTEFORNECEDOR
    CONTAS_RECEBER ┘


Esse desenho (duas tabelas de fatos + uma dimensão) é a base de um modelo em **esquema estrela**, o padrão recomendado em projetos de BI.

---

## 📈 Páginas do dashboard

### 1. CAIXA
Visão geral da saúde financeira no período selecionado:
- **Cartões (KPIs):** Caixa Atual, Capital de Giro, Entrada Diária e Títulos a Pagar
- **Gráfico combinado (linha + colunas):** evolução de entradas × saídas ao longo do tempo
- **Tabelas** detalhando os títulos
- **Filtros (slicers):** por empresa e por período

### 2. INADIMPLENTE
Foco em quem está devendo:
- **Cartões (KPIs):** total e composição da inadimplência
- **Gráfico combinado:** inadimplência ao longo do tempo
- **Tabela** de títulos em aberto
- **Busca por cliente** (campo de texto) para localizar rapidamente a situação de um cliente específico

---

## 🧮 Principais métricas (DAX)

| Medida | O que representa |
|---|---|
| **Caixa Atual** | Saldo resultante das entradas (recebimentos) menos as saídas (pagamentos) liquidados |
| **Capital de Giro** | Diferença entre o que há a receber e o que há a pagar |
| **Entrada Diária** | Média/soma de recebimentos por dia no período |
| **Títulos a Pagar** | Total de compromissos com fornecedores |
| **Inadimplência** | Títulos com vencimento passado e ainda em aberto (campo `Baixa` vazio) |

---

## 🛠️ Ferramentas utilizadas
- **Power BI Desktop** — modelagem, medidas e visualização
- **Microsoft Excel** — base de dados de origem
- **DAX** — criação das medidas de negócio
- **Design** — layout do painel a partir de template no Figma

---

## ▶️ Como abrir
1. Baixe o arquivo `Fluxo_Caixa.pbix`.
2. Abra no **Power BI Desktop** (gratuito).
3. Se necessário, atualize o caminho da fonte de dados apontando para `BaseCaixa.xlsx`.

---

## 🖼️ Prévia

> _Screenshots das páginas do dashboard._

| Página CAIXA | Página INADIMPLENTE |
|---|---|
| _(adicionar imagem)_ | _(adicionar imagem)_ |

---

## 💡 Aprendizados
- Modelagem de dados relacional a partir de planilhas (fatos e dimensão)
- Criação de medidas em **DAX** para indicadores financeiros
- Construção de painéis interativos com filtros e busca
- Tradução de ~195 mil lançamentos em **indicadores de decisão** (caixa, capital de giro e inadimplência)






