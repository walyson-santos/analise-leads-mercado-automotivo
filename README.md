# Análise de Leads e Comportamento de Usuários em Plataforma de Veículos

Análise de perfil de leads e comportamento de navegação em uma plataforma do mercado automotivo utilizando **SQL (PostgreSQL)** e **Excel**.

---

## Sobre o projeto

Projeto de análise de dados desenvolvido com o objetivo de investigar o perfil dos leads e o comportamento de navegação dos usuários em uma plataforma do mercado automotivo.

A proposta foi transformar dados brutos em informações estratégicas, identificando padrões demográficos, características socioeconômicas e preferências de consumo relacionadas aos veículos visitados.

Por meio de consultas SQL e visualização de dados no Excel, foram explorados indicadores capazes de apoiar a compreensão do público e orientar possíveis decisões de negócio.

## Objetivos da análise

- Identificar o perfil demográfico e socioeconômico dos leads.
- Investigar padrões de interesse e navegação na plataforma.
- Compreender as preferências dos usuários em relação aos veículos.
- Identificar marcas, modelos e características de veículos com maior volume de visitas.
- Transformar os resultados em informações relevantes para análise de negócio.

## Análises realizadas

### Perfil dos leads

- Distribuição dos leads por gênero.
- Situação profissional dos usuários.
- Distribuição por faixa etária.
- Distribuição por faixa salarial.

### Comportamento de navegação

- Classificação dos veículos visitados entre novos e seminovos.
- Identificação da idade dos veículos mais acessados.
- Análise dos modelos mais visitados por marca.

## Principais insights identificados

| Indicador | Principal resultado |
| --- | --- |
| **Gênero** | Maioria feminina: **60%** mulheres (15.106) contra **40%** homens (10.003) |
| **Faixa etária** | Concentração de leads entre **20 e 40 anos (49%)**, seguidos por **40 a 60 anos (30%)** |
| **Situação profissional** | Forte predominância de profissionais **CLT (65%)** |
| **Faixa salarial** | Maior concentração entre **R$ 5 mil e R$ 10 mil (71%)** |
| **Tipo de veículo** | Forte interesse por **seminovos (96% / 29.418 visitas)** frente a **novos (4% / 1.162 visitas)** |
| **Idade dos veículos** | Maior volume de visitas em veículos de **8 a 10 anos (25%)** e **acima de 10 anos (23%)** |
| **Marcas e modelos** | Destaque para **Fiat** (Palio, Uno, Siena), **Volkswagen** (Gol, Fox, Voyage), **Chevrolet** (Celta, Prisma, Onix), **Ford** (Fiesta, Ka) e **Renault** (Sandero, Logan) |

## Tecnologias e ferramentas

- **PostgreSQL:** exploração e análise dos dados.
- **SQL:** consultas, agregações e aplicação de regras de negócio.
- **Excel:** tratamento, organização dos dados e construção do dashboard interativo.

## Técnicas aplicadas

- **CTEs (Common Table Expressions):** organização e modularização das consultas.
- **CASE WHEN:** criação de categorias, como faixas etárias, faixas salariais e classificação dos veículos.
- **Agregações:** consolidação de informações e identificação de padrões.
- **Cálculo de proporções:** análise percentual da distribuição dos leads.
- **Regras de negócio:** classificação dos dados para facilitar a interpretação dos resultados.

## Resultados e visualizações

### Consultas SQL

Registro das 7 consultas utilizadas na exploração e análise dos dados no PostgreSQL:

![Consultas SQL utilizadas na análise](imagens/queries.png)

### Resultados das consultas

Tabelas consolidadas com os resultados obtidos a partir da execução das consultas:

![Resultados consolidados das consultas SQL](imagens/output.png)

### Dashboard interativo

Visualização consolidada dos principais indicadores de perfil dos leads e comportamento de navegação:

![Dashboard interativo de análise de leads](imagens/dashboard.png)

**Arquivo do dashboard:** [dashboard/dashboard.xlsx](dashboard/dashboard.xlsx)

## Estrutura do projeto

```text
analise-leads-mercado-automotivo/
│
├── dashboard/
│   └── dashboard.xlsx
│
├── imagens/
│   ├── dashboard.png
│   ├── output.png
│   └── queries.png
│
└── README.md
```

## Disponibilidade dos dados

A base de dados original utilizada durante o desenvolvimento não está mais disponível. Por esse motivo, este repositório reúne a documentação do projeto, as evidências das consultas e dos resultados, além do dashboard interativo desenvolvido no Excel.

Não estão disponíveis os arquivos necessários para reproduzir integralmente a análise desde a base original.

---

**Projeto desenvolvido com foco em Análise de Dados, SQL e geração de insights para negócios.**
