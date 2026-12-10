# Voter Abstention Comparison

## Project overview

Comparative electoral abstention patterns.

## Research or development question

How does abstention vary across places and elections?

## Objectives and proposed methodology

Harmonize electorate denominators and election types; compare contextual associations.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Documented project scope — implementation and reproducibility not independently verified in this editorial pass.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.


# 🗳️ Voter Abstention Comparison

[![Licença MIT](https://img.shields.io/badge/Licença-MIT-green)](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/downloads/)
[![GeoPandas](https://img.shields.io/badge/GeoPandas-Geospatial_analysis-blue)](https://geopandas.org/)

## 📌 Sumário
1. [Visão Geral](#-visão-geral)  
2. [Indicadores-Chave](#-indicadores-chave)
3. [Fontes de Dados](#-fontes-de-dados)
4. [Metodologia](#-metodologia)
5. [Instalação](#-instalação)
6. [Como Usar](#-como-usar)
7. [Exemplos](#-exemplos)
8. [Casos de Estudo](#-casos-de-estudo)
9. [Contribuição](#-contribuição)
10. [Contato](#-contato)

---

## 🌐 Visão Geral

Plataforma de análise comparativa de abstenção eleitoral que permite:

- 📊 **Comparar municípios** em eleições recentes (2018-2022)
- 🏙️ **Identificar correlatos socioeconômicos** da abstenção
- 📉 **Detectar tendências temporais** (evolução histórica)
- 🗺️ **Visualizar padrões geográficos** de participação

**Aplicações:**
- Formulação de políticas de engajamento cívico
- Previsão de participação eleitoral
- Estudos de democracia e desigualdade
- Jornalismo de dados eleitorais

---

## 📊 Indicadores-Chave

### Métricas Principais
| Indicador | Fórmula | Fonte | Periodicidade |
|-----------|---------|-------|---------------|
| Taxa de Abstenção | `(Não-votantes)/Eleitores aptos` | TSE | Eleitoral |
| Delta Abstenção | `Abstenção atual - Média histórica` | TSE | Eleitoral |
| Índice de Engajamento | `1 - (Abstenção normalizada)` | TSE + IBGE | Eleitoral |
| Disparidade Municipal | `Max(Abstenção) - Min(Abstenção)` | TSE | Por eleição |

```python
from electoral_analysis import calculate_abstention

abstention = calculate_abstention(
    election_year=2022,
    agg_level='municipal'
)
```

---

## 📂 Fontes de Dados

| Fonte | Variáveis | Cobertura | Atualização |
|-------|-----------|-----------|-------------|
| TSE | Resultados eleitorais | Seção eleitoral | Pós-eleição |
| IBGE | Indicadores socioeconômicos | Municipal | Anual |
| Atlas do Desenvolvimento Humano | IDH-M | Municipal | Decenal |
| PNAD Contínua | Perfil demográfico | Estadual | Trimestral |

**Estrutura Básica:**
```python
import pandas as pd

df = pd.read_csv('tse_abstention_2022.csv')
print(df.groupby('UF')['abstention_rate'].mean())
```

---

## 🔍 Metodologia

1. **Padronização de Dados**:
   - Harmonização de códigos municipais (TSE vs IBGE)
   - Tratamento de municípios criados recentemente

2. **Análise Multivariada**:
   ```python
   from electoral_analysis import run_correlation_study

   results = run_correlation_study(
       target='abstention_rate',
       features=['IDHM', 'income_per_capita', 'education_index'],
       year=2022
   )
   ```

3. **Modelos Preditivos**:
   - Regressão espacial da abstenção
   - Clusterização de perfis municipais

---

## ⚙️ Instalação

### Via pip
```bash
pip install electoral-analysis
```

### Com dependências geoespaciais
```bash
pip install electoral-analysis[geo]
```

### Docker
```bash
docker pull democracialab/abstention-analysis:latest
```

---

## 🚀 Como Usar

### 1. Análise Comparativa Básica
```python
from electoral_analysis import compare_municipalities

comparison = compare_municipalities(
    municipalities=['São Paulo', 'Rio de Janeiro', 'Belo Horizonte'],
    years=[2018, 2020, 2022]
)
```

### 2. Painel Interativo
```bash
streamlit run app/abstention_dashboard.py --server.port 8501
```

### 3. Linha de Comando
```bash
abstention-analysis --estado SP --tendencia --saida abstencao_sp.html
```

---

## 📈 Exemplos Práticos

### Caso 1: Correlação com IDH
```python
from electoral_viz import plot_abstention_idh

plot_abstention_idh(
    year=2022,
    state='BA',
    save_path='abstencao_idh_ba.png'
)
```

### Caso 2: Análise de Tendência
```python
trends = analyze_abstention_trends(
    state='AM',
    election_types=['presidential', 'municipal'],
    period=(2000, 2022)
)
```

---

## 🏙️ Casos de Estudo

### Municípios com Maior Abstenção (2022)
| Posição | Município | UF | Abstenção (%) | IDH-M |
|---------|-----------|----|--------------|-------|
| 1 | Alvarães | AM | 42.1 | 0.587 |
| 2 | Maraã | AM | 41.8 | 0.541 |
| ... | ... | ... | ... | ... |

**Principais Achados:**
- 80% dos municípios com abstenção >30% têm IDH-M abaixo da média nacional
- Correlação negativa significativa (-0.62) entre escolaridade e abstenção

---

## 🗂 Estrutura do Projeto

```
electoral-analysis/
├── data/
│   ├── raw/              # Microdados do TSE
│   ├── processed/        # Dados tratados
├── notebooks/
│   ├── socioeconomic_factors.ipynb 
├── electoral_analysis/
│   ├── preprocessing/    # Limpeza de dados
│   ├── modeling/         # Análises estatísticas
│   ├── visualization/    # Mapas temáticos
├── docs/
│   ├── methodology.pdf   # Documentação técnica
└── docker-compose.yml
```

---

## 🤝 Contribuição

1. **Adicionar Fontes de Dados**:
   ```python
   class NewDataSource(ElectionData):
       def __init__(self):
           self.name = "PNAD Eleitoral"
           self.variables = ['voter_turnout', 'political_engagement']
   ```

2. **Padrões de Código**:
   ```python
   def normalize_abstention(raw_rate: float) -> float:
       """Ajusta para faixa 0-1 considerando turno eleitoral"""
       return (raw_rate - MIN_ABSTENTION) / (MAX_ABSTENTION - MIN_ABSTENTION)
   ```

3. **Testes**:
   ```bash
   pytest tests/test_correlation_analysis.py -v
   ```

---

## 📧 Contato

**Laboratório de Análise Eleitoral**  
[pesquisa.eleitoral@tse.jus.br](mailto:pesquisa.eleitoral@tse.jus.br)

**Parcerias Acadêmicas**  
[parcerias@democracialab.org.br](mailto:parcerias@democracialab.org.br)

**Acesso aos Dados**  
[![Portal TSE](https://img.shields.io/badge/Dados_Eleitorais-Acesse_Aqui-blue)](https://dadosabertos.tse.jus.br)

---

💡 **Para Pesquisadores:**  
Baixe nosso paper metodológico:  
[📘 Determinantes da Abstenção no Brasil (2023)](docs/determinantes_abstencao.pdf)

> **Nota Técnica:** Abstenção calculada como 1 - (comparecimento/eleitores aptos), excluídos votos brancos e nulos.
```

### Destaques Específicos:

1. **Integração TSE-IBGE**: Cruzamento preciso de dados eleitorais e socioeconômicos
2. **Análise Multinível**: Comparações entre municípios, estados e regiões
3. **Fatores Contextuais**: Correlação com IDH, renda e educação
4. **Visualização Geográfica**: Mapas de hotspots de abstenção
5. **Pronto para Ação**: Identificação de áreas prioritárias para campanhas de mobilização

### Para Implementação:

1. Baixar microdados do TSE (Repositório de Dados Eleitorais)
2. Cruzar com indicadores municipais do IBGE
3. Adicionar camadas de infraestrutura urbana
4. Implementar modelos preditivos para eleições futuras
