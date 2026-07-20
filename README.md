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




