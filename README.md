<div align="center">

# E-commerce Web Analytics Dashboard

### Análise de Performance Digital | Aquisição, Conversão e Receita

Projeto de análise de dados voltado ao monitoramento de indicadores de desempenho de um e-commerce, com foco em aquisição de usuários, comportamento digital, transações, receita e distribuição geográfica.

<br>

![Web Analytics](https://img.shields.io/badge/Web_Analytics-Data_Analysis-2563EB?style=for-the-badge)
![GA4](https://img.shields.io/badge/Google_Analytics_4-Analytics-E37400?style=for-the-badge)
![Looker Studio](https://img.shields.io/badge/Looker_Studio-Dashboard-4285F4?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business_Intelligence-Insights-059669?style=for-the-badge)

<br>

**Transformando dados de comportamento digital em informações para decisões de negócio.**

</div>

---

## Navegação

- [01. Sobre o Projeto](#01-sobre-o-projeto)
- [02. Dashboard Executivo](#02-dashboard-executivo)
- [03. Indicadores de Performance](#03-indicadores-de-performance)
- [04. Análises Exploratórias](#04-análises-exploratórias)
- [05. Insights e Oportunidades](#05-insights-e-oportunidades)
- [06. Fundamentos de Web Analytics](#06-fundamentos-de-web-analytics)
- [07. Formação e Conhecimentos Aplicados](#07-formação-e-conhecimentos-aplicados)
- [08. Tecnologias e Ferramentas](#08-tecnologias-e-ferramentas)
- [09. Qualidade e Limitações dos Dados](#09-qualidade-e-limitações-dos-dados)
- [10. Estrutura do Repositório](#10-estrutura-do-repositório)
- [11. Roadmap do Projeto](#11-roadmap-do-projeto)
- [12. Referências](#12-referências)

---

# 01. Sobre o Projeto

## Contexto

O acompanhamento de indicadores digitais é fundamental para compreender o desempenho de operações de e-commerce.

Entretanto, visualizar métricas isoladas não é suficiente para identificar oportunidades de crescimento ou orientar decisões estratégicas.

Este projeto apresenta uma abordagem de **Web Analytics orientada a negócios**, organizando dados de aquisição, comportamento e resultados comerciais em um dashboard executivo.

A proposta é transformar indicadores em informações relevantes, permitindo identificar padrões, levantar hipóteses e direcionar investigações analíticas.

### Objetivos

- Consolidar indicadores relevantes de desempenho digital.
- Analisar a distribuição de usuários por mídia e canal.
- Investigar a relação entre aquisição, transações e receita.
- Explorar a distribuição geográfica dos resultados.
- Identificar possíveis inconsistências na classificação dos dados.
- Desenvolver hipóteses para otimização da performance.
- Aplicar conceitos de Web Analytics e Business Intelligence.

### Escopo analítico

| Dimensão | Objetivo da análise |
|:---|:---|
| Aquisição | Identificar os canais responsáveis pela entrada de usuários. |
| Comportamento | Observar o volume de interações digitais. |
| Conversão | Investigar a relação entre usuários e transações. |
| Receita | Avaliar o desempenho financeiro apresentado. |
| Geografia | Analisar a distribuição dos resultados por cidade e país. |
| Qualidade dos dados | Identificar classificações ausentes ou incompletas. |

> **Nota metodológica:** este projeto utiliza indicadores transcritos de uma captura do dashboard. As análises possuem caráter exploratório, pois o período, a origem dos dados e as regras de mensuração não estão integralmente documentados.

---

# 02. Dashboard Executivo

O dashboard reúne indicadores e visualizações que permitem acompanhar diferentes dimensões da performance de um e-commerce.

A estrutura prioriza uma leitura executiva, começando pelos principais KPIs e avançando para análises de aquisição, receita e distribuição geográfica.

<div align="center">

### E-commerce Performance Overview

<br>

<img width="598" height="447" alt="dashboard-ecommerce" src="https://github.com/user-attachments/assets/1828e24e-facf-4ea8-bbe2-8adf5a309b58" />

<br>

<sub>Figura 1. Dashboard de Web Analytics com indicadores de aquisição, transações, receita e distribuição geográfica.</sub>

</div>

<br>

### Componentes do dashboard

| Visualização | Dimensão analisada | Finalidade |
|:---|:---|:---|
| KPI Cards | Performance geral | Monitorar os principais indicadores. |
| Tabela de mídia | Aquisição | Comparar usuários por canal. |
| Gráfico de transações e receita | Resultado comercial | Investigar a contribuição financeira dos canais. |
| Tabela de transações por cidade | Geografia | Identificar localidades com maior volume de transações. |
| Gráfico de receita por cidade | Distribuição financeira | Observar a concentração geográfica da receita. |
| Mapa de calor por país | Alcance geográfico | Visualizar a distribuição internacional das visualizações. |

### Como interpretar o painel

A análise está organizada em três níveis:

1. **Visão executiva:** acompanhamento dos indicadores gerais.
2. **Visão diagnóstica:** identificação de padrões por canal e localização.
3. **Visão investigativa:** formulação de hipóteses para análises mais aprofundadas.

---

# 03. Indicadores de Performance

## 3.1. Principais KPIs

Os indicadores abaixo representam os valores apresentados na captura do dashboard.

| Indicador | Valor | Interpretação |
|:---|---:|:---|
| **Visualizações** | **449.680** | Volume de visualizações registrado. |
| **Usuários ativos** | **103.028** | Quantidade de usuários ativos apresentada. |
| **Transações** | **2,6 mil** | Volume aproximado de transações. |
| **Receita total** | **US$ 399.498,81** | Receita exibida no dashboard. |

> Os valores representam a captura analisada e não devem ser interpretados como indicadores atualizados em tempo real.

## 3.2. Indicadores derivados

Além dos KPIs apresentados, é possível calcular relações exploratórias para ampliar a interpretação dos dados.

| Indicador derivado | Resultado aproximado | Objetivo |
|:---|---:|:---|
| Visualizações por usuário ativo | 4,36 | Observar a intensidade média de visualizações. |
| Transações por usuário ativo | 2,52% | Investigar a relação entre transações e usuários. |
| Receita média por transação | US$ 153,65 | Estimar o valor médio associado às transações. |

### Fórmulas utilizadas

**Visualizações por usuário ativo**

```text
Visualizações / Usuários ativos

449.680 / 103.028 = 4,36
```

**Relação entre transações e usuários ativos**

```text
(Transações / Usuários ativos) × 100

(2.600 / 103.028) × 100 = 2,52%
```

**Receita média estimada por transação**

```text
Receita total / Transações

399.498,81 / 2.600 = US$ 153,65
```

### Considerações analíticas

- O indicador de visualizações por usuário ajuda a contextualizar o volume de interações.
- A relação entre transações e usuários ativos não equivale necessariamente à taxa oficial de conversão.
- A receita média por transação é estimada, pois o volume de transações está arredondado.
- A validade dessas relações depende da compatibilidade entre períodos, definições e escopos das métricas.

**Importante:** os indicadores derivados não substituem as métricas oficiais do GA4 ou os dados do sistema transacional.

---

# 04. Análises Exploratórias

Esta seção apresenta as principais análises disponíveis no dashboard, organizadas por dimensão de negócio.

## 4.1. Aquisição de Usuários por Mídia

**Objetivo:** compreender a distribuição dos usuários ativos entre os canais de aquisição apresentados.

### Dados observados

| Mídia / Canal | Usuários ativos |
|:---|---:|
| **organic** | **9.407** |
| (none) | 6.888 |
| referral | 2.541 |
| cpc | 1.843 |

*Valores correspondentes às linhas legíveis da captura.*

### Interpretação dos canais

| Canal | Descrição |
|:---|:---|
| organic | Tráfego classificado como orgânico, normalmente associado a resultados não pagos de mecanismos de busca. |
| (none) | Classificação que pode indicar ausência de informação de mídia ou campanha, dependendo da dimensão e da configuração. |
| referral | Acessos atribuídos a referências de outros sites. |
| cpc | Tráfego classificado como custo por clique, geralmente relacionado a campanhas pagas. |

### Principais observações

**1. Destaque do tráfego orgânico**

O canal `organic` apresenta o maior número de usuários ativos entre os registros legíveis.

Esse comportamento justifica investigar sua contribuição para transações e receita.

**2. Presença de tráfego classificado como `(none)`**

O volume observado sugere a necessidade de compreender as regras de classificação utilizadas.

A investigação pode envolver a análise de origem/mídia e a padronização de parâmetros UTM.

**3. Comparação entre canais**

O volume de usuários, isoladamente, não permite determinar qual canal possui maior eficiência comercial.

Para isso, seria necessário considerar:

- Taxa de conversão.
- Receita atribuída.
- Custo de aquisição.
- Qualidade do tráfego.
- Retorno sobre investimento.

### Perguntas de negócio

- Quais canais apresentam maior participação na aquisição?
- Os canais com mais usuários também geram mais transações?
- Existe diferença relevante de receita entre tráfego orgânico e pago?
- Há oportunidades de melhoria na classificação das campanhas?

---

## 4.2. Transações e Receita por Canal

**Objetivo:** investigar a contribuição dos canais de aquisição para os resultados comerciais.

O dashboard apresenta uma visualização que permite comparar resultados financeiros associados às categorias de mídia.

### Abordagem analítica

| Análise | Pergunta de negócio |
|:---|:---|
| Participação na receita | Quais canais concentram maior receita atribuída? |
| Eficiência comercial | Quais canais geram mais receita em relação ao volume de usuários? |
| Conversão | O tráfego adquirido está contribuindo para transações? |
| Investimento | A receita atribuída justifica o custo de aquisição? |
| Atribuição | Como o modelo utilizado influencia a distribuição da receita? |

### Indicadores recomendados

Para aprofundar essa análise, seria interessante incluir:

- Receita por canal.
- Transações por canal.
- Taxa de conversão por canal.
- Receita por usuário.
- Custo por aquisição (CPA).
- Retorno sobre investimento em anúncios (ROAS).

### Insight analítico

Um canal com elevado volume de usuários não necessariamente apresenta a maior contribuição financeira.

Da mesma forma, canais com menor participação no tráfego podem apresentar maior receita proporcional.

> A receita atribuída a um canal depende do modelo de atribuição e não deve ser interpretada automaticamente como resultado causado exclusivamente por ele.

---

## 4.3. Distribuição de Transações por Cidade

**Objetivo:** analisar a distribuição geográfica das transações e identificar oportunidades de investigação regional.

### Dados observados

| Cidade | Transações |
|:---|---:|
| **(not set)** | **571** |
| New York | 133 |
| San Francisco | 104 |
| Mountain View | 72 |
| Chicago | 68 |

*Valores correspondentes aos registros legíveis da captura.*

### Principais observações

**1. Registros sem identificação geográfica**

A categoria `(not set)` apresenta 571 transações.

Essa classificação indica que a dimensão de cidade não foi preenchida ou não pôde ser determinada para parte dos registros.

Isso não significa necessariamente que as transações sejam inválidas, mas limita a análise regional.

**2. Distribuição entre cidades identificadas**

New York apresenta o maior volume de transações entre as cidades nomeadas e legíveis na captura.

San Francisco, Mountain View e Chicago também aparecem entre os registros destacados.

### Oportunidades de investigação

| Frente | Análise recomendada |
|:---|:---|
| Qualidade dos dados | Investigar a origem dos registros `(not set)`. |
| Performance regional | Comparar transações e usuários por cidade. |
| Receita | Calcular receita e ticket médio por localização. |
| Conversão | Identificar diferenças de desempenho entre regiões. |
| Expansão | Avaliar o potencial comercial das localidades. |

---

## 4.4. Distribuição de Receita por Cidade

**Objetivo:** observar a participação relativa das cidades na composição da receita.

O dashboard utiliza um gráfico de pizza para apresentar a distribuição percentual da receita entre localidades.

### Possibilidades de análise

- Identificar concentração de receita.
- Comparar a participação financeira das cidades.
- Investigar localidades com maior relevância comercial.
- Avaliar diferenças entre volume de transações e receita.
- Identificar oportunidades de segmentação regional.

### Métricas complementares

| Métrica | Aplicação |
|:---|:---|
| Receita por cidade | Mensurar a contribuição financeira regional. |
| Transações por cidade | Comparar o volume de compras. |
| Ticket médio | Investigar diferenças no valor das transações. |
| Usuários por cidade | Contextualizar a dimensão da audiência. |
| Taxa de conversão | Avaliar a eficiência comercial regional. |

### Insight analítico

A concentração de receita em determinadas cidades pode indicar oportunidades para análises comerciais mais específicas.

Entretanto, a participação percentual não explica, isoladamente, os fatores responsáveis pelo resultado.

---

## 4.5. Distribuição Geográfica de Visualizações

**Objetivo:** compreender a distribuição internacional das visualizações registradas.

O dashboard apresenta um mapa de calor com a distribuição de visualizações por país.

### Aplicações da análise

| Dimensão | Possibilidade de investigação |
|:---|:---|
| Alcance internacional | Identificar países com maior volume de visualizações. |
| Interesse regional | Observar diferenças na distribuição da audiência. |
| Performance comercial | Comparar visualizações com transações e receita. |
| Segmentação | Investigar oportunidades por localização. |
| Expansão | Apoiar estudos sobre mercados potenciais. |

### Ponto de atenção

O mapa representa **visualizações**, não necessariamente compradores ou clientes únicos.

Um país com elevado volume de visualizações pode não apresentar participação proporcional na receita.

Para avaliar desempenho comercial por país, seria necessário cruzar:

```text
País
  |
  +-- Usuários ativos
  |
  +-- Visualizações
  |
  +-- Transações
  |
  +-- Receita
  |
  +-- Taxa de conversão
```

---

# 05. Insights e Oportunidades

A partir dos indicadores apresentados, foram identificadas cinco frentes prioritárias para aprofundamento analítico.

## 5.1. Matriz de Insights

| ID | Dimensão | Evidência observada | Hipótese / Investigação |
|:---|:---|:---|:---|
| 01 | Aquisição | `organic` possui 9.407 usuários ativos. | Investigar sua contribuição para conversões e receita. |
| 02 | Classificação | `(none)` apresenta 6.888 usuários ativos. | Revisar a identificação de origem/mídia e o uso de UTMs. |
| 03 | Geografia | `(not set)` registra 571 transações. | Investigar a ausência de identificação da cidade. |
| 04 | Receita | O painel apresenta participação da receita por cidade. | Avaliar a concentração financeira entre localidades. |
| 05 | Alcance | O mapa apresenta visualizações por país. | Comparar alcance geográfico com desempenho comercial. |

## 5.2. Priorização das Investigações

| Prioridade sugerida | Investigação | Resultado esperado |
|:---|:---|:---|
| Alta | Qualidade da classificação de tráfego | Melhor compreensão das origens de aquisição. |
| Alta | Identificação geográfica | Maior confiabilidade nas análises regionais. |
| Média | Conversão e receita por canal | Identificação de diferenças de eficiência comercial. |
| Média | Receita por cidade | Compreensão da concentração geográfica. |
| Média | Visualizações versus transações por país | Diferenciação entre audiência e resultado comercial. |

*As prioridades são propostas de investigação e não representam problemas confirmados.*

## 5.3. Da Análise à Decisão

Uma abordagem orientada a dados deve conectar observações a hipóteses e ações mensuráveis.

| Etapa | Aplicação |
|:---|:---|
| **01. Observar** | Identificar padrões ou comportamentos relevantes. |
| **02. Investigar** | Verificar dados, definições e possíveis explicações. |
| **03. Formular hipóteses** | Propor causas que possam ser testadas. |
| **04. Priorizar** | Avaliar impacto, esforço e viabilidade. |
| **05. Executar** | Implementar ações ou experimentos. |
| **06. Mensurar** | Comparar resultados com critérios definidos. |

**Princípio do projeto:** indicadores devem apoiar decisões, mas hipóteses precisam ser validadas antes de se tornarem conclusões.

---

# 06. Fundamentos de Web Analytics

Esta seção reúne os principais conceitos utilizados para interpretar indicadores de desempenho digital.

## 6.1. Web Analytics e Digital Analytics

| Conceito | Definição |
|:---|:---|
| Web Analytics | Coleta, organização, mensuração e interpretação de interações em sites e plataformas web. |
| Digital Analytics | Análise de dados de diferentes pontos de contato digitais para compreender comportamento e resultados de negócio. |

O objetivo dessas disciplinas não é apenas monitorar acessos, mas gerar informações relevantes para decisões.

## 6.2. Métricas e KPIs

| Conceito | Definição | Exemplo |
|:---|:---|:---|
| Métrica | Medida quantitativa de uma atividade. | Visualizações e sessões. |
| KPI | Indicador-chave associado a um objetivo. | Taxa de conversão. |
| KPI estratégico | Indicador relacionado ao resultado do negócio. | Receita e crescimento. |
| KPI de marketing | Indicador utilizado para avaliar ações de marketing. | CPA e ROAS. |

> Nem toda métrica é um KPI. A escolha dos indicadores depende dos objetivos que precisam ser acompanhados.

## 6.3. Conversão e Taxa de Conversão

Uma conversão representa uma ação considerada valiosa para o negócio.

Exemplos:

- Compra realizada.
- Cadastro concluído.
- Formulário enviado.
- Lead gerado.
- Assinatura Contagem de cliques |
| CTR | Taxa de cliques sobre impressões. | Cliques / Impressões × 100 |
| CPC | Custo médio por clique. | Investimento / Cliques |
| CPA | Custo médio por aquisição. | Investimento / Aquisições |
| ROAS | Retorno em receita atribuída por investimento em anúncios. | Receita atribuída / Investimento |

### Exemplo de interpretação

Um CPC reduzido não garante eficiência comercial.

Para avaliar o desempenho de uma campanha, é necessário considerar a qualidade do tráfego, as conversões geradas e o retorno financeiro.

## 6.5. Modelos de Atribuição

A atribuição procura distribuir o crédito de uma conversão entre os pontos de contato da jornada do usuário.

A interpretação depende de fatores como:

- Modelo de atribuição.
- Configuração da ferramenta.
- Disponibilidade de dados.
- Janela de atribuição.
- Regras de mensuração.

A receita atribuída a um canal não representa necessariamente o impacto causal exclusivo desse canal.

## 6.6. Jornada do Usuário

| Etapa | Objetivo | Possíveis indicadores |
|:---|:---|:---|
| Aquisição | Atrair usuários. | Usuários, sessões e canais. |
| Engajamento | Estimular interações. | Eventos e visualizações. |
| Consideração | Aproximar o usuário da oferta. | Visualizações de produto e eventos relevantes. |
| Conversão | Gerar resultados de negócio. | Compras e receita. |
| Pós-conversão | Desenvolver relacionamento e recorrência. | Recompras e retenção. |

## 6.7. Conversion Rate Optimization (CRO)

CRO é o processo de investigar e otimizar experiências digitais para melhorar a proporção de usuários que realizam ações desejadas.

O processo pode envolver:

1. Análise de dados comportamentais.
2. Identificação de pontos de fricção.
3. Formulação de hipóteses.
4. Priorização de oportunidades.
5. Realização de experimentos.
6. Mensuração dos resultados.

---

# 07. Formação e Conhecimentos Aplicados

## Web Analytics: Muito Além do Google Analytics

**Formação:** Web Analytics (COMPLETO) - Muito além do Google Analytics  
**Instituição / Autoria:** TCW Marketing  
**Área:** Marketing Analytics, Digital Analytics e Business Intelligence

A formação aborda conceitos, ferramentas e metodologias para analisar o desempenho digital e desenvolver estratégias orientadas por dados.

Os conteúdos estão organizados abaixo em módulos expansíveis para facilitar a navegação.

<br>

<details>
<summary><strong>Módulo 01 | Origem e Fundamentos de Web Analytics</strong></summary>

<br>

### Conteúdos

- Introdução à disciplina de Web Analytics.
- Fundamentos da análise de dados digitais.
- Importância da mensuração.
- Interpretação do comportamento digital.
- Relação entre dados, marketing e negócio.

### Competência desenvolvida

Compreender como a análise de dados digitais pode apoiar a avaliação de desempenho e a tomada de decisão.

</details>

<details>
<summary><strong>Módulo 02 | Métricas, KPIs e Objetivos de Negócio</strong></summary>

<br>

### Conteúdos

- Fundamentos de métricas digitais.
- Diferenças entre métricas e KPIs.
- Indicadores estratégicos e de negócio.
- KPIs de Marketing Digital.
- Conversão e taxa de conversão.
- Otimização da taxa de conversão.
- Métricas de mídia paga.
- Métricas do Google Analytics 4.
- Definição de KPIs conforme os objetivos do negócio.

### Competência desenvolvida

Selecionar indicadores relevantes e conectar ações digitais a resultados mensuráveis.

</details>

<details>
<summary><strong>Módulo 03 | Ferramentas de Web Analytics</strong></summary>

<br>

### Conteúdos

Estudo de ferramentas voltadas a diferentes perspectivas da análise digital:

- Comportamento dos clientes na web.
- Análise do comportamento de concorrentes.
- Investigação da interação dos usuários com sites.
- Comparação de perspectivas analíticas.
- Utilização de ferramentas complementares.

### Competência desenvolvida

Compreender como diferentes ferramentas podem contribuir para uma análise mais abrangente do ambiente digital.

**Observação:** a ementa pública menciona seis ferramentas, mas não identifica de maneira consistente todos os seus nomes.

</details>

<details>
<summary><strong>Módulo 04 | Google Analytics 4: Do Básico ao Avançado</strong></summary>

<br>

### Conteúdos

- Introdução ao Google Analytics 4.
- Criação de contas e propriedades.
- Configurações iniciais.
- Estrutura de eventos.
- Dimensões e métricas.
- Exploração de relatórios.
- Análise de dados de e-commerce.
- Modelos de atribuição.
- Investigação de perguntas de negócio.

### Competência desenvolvida

Interpretar dados do GA4 e utilizar seus recursos para investigar aquisição, comportamento e conversão.

</details>

<details>
<summary><strong>Módulo 05 | Social Analytics</strong></summary>

<br>

### Plataformas abordadas

| Ferramenta | Aplicação |
|:---|:---|
| Meta Business Suite Insights | Análise de desempenho em canais Meta. |
| Instagram Insights | Acompanhamento de audiência e interações. |
| YouTube Analytics | Análise de consumo e desempenho de conteúdo. |

### Conteúdos

- Indicadores de alcance.
- Engajamento.
- Consumo de conteúdo.
- Comportamento da audiência.
- Avaliação de performance em redes sociais.

### Competência desenvolvida

Interpretar indicadores de plataformas sociais considerando seus objetivos e particularidades.

</details>

<details>
<summary><strong>Módulo 06 | Testes A/B e Multivariados</strong></summary>

<br>

### Testes A/B

Experimentos que comparam duas variantes para avaliar diferenças de desempenho em uma métrica previamente definida.

### Testes multivariados

Experimentos que analisam combinações de diferentes elementos de uma experiência digital.

### Boas práticas

- Definir hipóteses.
- Selecionar a métrica principal.
- Estabelecer o público.
- Determinar critérios de avaliação.
- Considerar o tamanho da amostra.
- Evitar interrupções sem critérios definidos.
- Interpretar os resultados com rigor.

### Competência desenvolvida

Estruturar experimentos para avaliar oportunidades de otimização de experiências digitais.

</details>

<details>
<summary><strong>Módulo 07 | Identificação de Gaps de Performance</strong></summary>

<br>

### Conteúdos

- Identificação de pontos de abandono.
- Investigação de canais com baixa conversão.
- Análise de páginas com baixo desempenho.
- Comparações entre dispositivos e regiões.
- Identificação de lacunas de coleta.
- Análise de inconsistências na classificação de dados.

### Perguntas orientadoras

- Onde ocorrem as maiores perdas na jornada?
- Quais canais apresentam menor eficiência?
- Existem diferenças relevantes entre segmentos?
- A coleta de dados é suficientemente confiável?

### Competência desenvolvida

Transformar sinais identificados nos dados em hipóteses investigáveis.

</details>

<details>
<summary><strong>Módulo 08 | Plano de Ação Orientado por Dados</strong></summary>

<br>

### Metodologia

1. Definir o objetivo de negócio.
2. Formular a pergunta analítica.
3. Selecionar métricas e dimensões.
4. Verificar a qualidade dos dados.
5. Identificar padrões e possíveis gaps.
6. Desenvolver hipóteses.
7. Priorizar ações por impacto e esforço.
8. Definir critérios de mensuração.
9. Monitorar os resultados.

### Competência desenvolvida

Estruturar planos de ação baseados em evidências e objetivos mensuráveis.

</details>

<details>
<summary><strong>Módulo 09 | Construção de Dashboards no Looker Studio</strong></summary>

<br>

### Conteúdos

- Organização de indicadores.
- Estruturação de dashboards.
- Seleção de visualizações.
- Apresentação de KPIs.
- Utilização de filtros.
- Segmentação por dimensões.
- Boas práticas de visualização.
- Construção de relatórios executivos.

### Princípios de visualização

- Clareza.
- Consistência.
- Hierarquia da informação.
- Contextualização dos indicadores.
- Facilidade de navegação.
- Foco nas perguntas de negócio.

### Competência desenvolvida

Organizar informações em dashboards que facilitem o acompanhamento de indicadores e a investigação analítica.

</details>

---

# 08. Tecnologias e Ferramentas

As ferramentas e metodologias abaixo fazem parte do contexto técnico e dos conhecimentos documentados neste projeto.

| Tecnologia / Ferramenta | Categoria | Aplicação |
|:---|:---|:---|
| Web Analytics | Metodologia | Mensuração e análise de desempenho digital. |
| Digital Analytics | Metodologia | Análise de diferentes pontos de contato digitais. |
| Google Analytics 4 | Analytics | Eventos, usuários, sessões, relatórios e atribuição. |
| Looker Studio | Business Intelligence | Construção e apresentação de dashboards. |
| Meta Business Suite Insights | Social Analytics | Análise de desempenho de canais Meta. |
| Instagram Insights | Social Analytics | Acompanhamento de indicadores do Instagram. |
| YouTube Analytics | Social Analytics | Análise de audiência e conteúdo. |
| Testes A/B | Experimentação | Comparação de variantes. |
| Testes multivariados | Experimentação | Avaliação de combinações de elementos. |
| KPIs de Marketing | Mensuração | Monitoramento de objetivos e resultados. |

### Observação sobre as ferramentas

A captura do dashboard não permite confirmar qual ferramenta foi utilizada para construir o painel.

As tecnologias apresentadas representam o conteúdo técnico documentado na formação e as metodologias relacionadas ao projeto.

Não se presume que todas tenham sido utilizadas diretamente na produção do dashboard.

---

# 09. Qualidade e Limitações dos Dados

A confiabilidade de uma análise depende da qualidade dos dados e da clareza das definições utilizadas.

Por esse motivo, as limitações identificadas foram documentadas explicitamente.

## 9.1. Limitações Conhecidas

| Limitação | Impacto na análise |
|:---|:---|
| Período não identificado | Impede comparações temporais confiáveis. |
| Fonte original não documentada | Limita a rastreabilidade dos indicadores. |
| Transações arredondadas | Torna aproximados os indicadores derivados. |
| Definições de métricas ausentes | Dificulta a validação dos cálculos. |
| Regras de atribuição desconhecidas | Limita a interpretação de receita por canal. |
| Ausência de custos de mídia | Impede o cálculo confiável de CPA, ROAS e ROI. |
| Registros `(none)` | Exigem investigação da classificação de tráfego. |
| Registros `(not set)` | Reduzem a completude da análise geográfica. |
| Ausência de série temporal | Impede avaliar tendências e sazonalidade. |

## 9.2. Cuidados de Interpretação

- Os valores foram transcritos da captura disponibilizada.
- O período selecionado não está legível.
- O volume de transações está arredondado.
- A captura apresenta o símbolo `$`, mas não documenta a moeda de origem.
- As definições técnicas dos indicadores não estão disponíveis.
- As relações calculadas possuem caráter exploratório.
- A correlação entre indicadores não comprova causalidade.
- Os dados não devem ser interpretados como resultados atuais ou auditados.

## 9.3. Requisitos para uma Análise Definitiva

Para aprofundar o projeto, seria necessário documentar:

1. Fonte e origem dos dados.
2. Período analisado.
3. Definição de cada métrica.
4. Escopo e granularidade.
5. Moeda utilizada.
6. Regras de atribuição.
7. Tratamento de duplicidades.
8. Eventos considerados.
9. Critérios de segmentação.
10. Processo de atualização.

> **Compromisso analítico:** separar observações, hipóteses e conclusões é essencial para evitar interpretações que os dados disponíveis não sustentam.

---

# 10. Estrutura do Repositório

```text
ecommerce-web-analytics/
|
|-- README.md
|
`-- assets/
    |
    `-- dashboard-ecommerce.png
```

### Organização

| Arquivo / Diretório | Descrição |
|:---|:---|
| `README.md` | Documentação, indicadores, análises e metodologia do projeto. |
| `assets/` | Diretório destinado aos recursos visuais. |
| `dashboard-ecommerce.png` | Captura do dashboard analisado. |

## Como Explorar o Projeto

**Passo 1:** consulte o dashboard executivo para compreender a estrutura das visualizações.

**Passo 2:** analise os KPIs e os indicadores derivados.

**Passo 3:** explore as análises por canal, cidade e país.

**Passo 4:** consulte a matriz de insights e as hipóteses levantadas.

**Passo 5:** utilize as perguntas de negócio como ponto de partida para análises mais aprofundadas.

---

# 11. Roadmap do Projeto

O projeto poderá evoluir com a inclusão de dados detalhados, documentação técnica e novas análises.

## 11.1. Evoluções Planejadas

- [ ] Documentar a fonte original dos dados.
- [ ] Identificar e registrar o período analisado.
- [ ] Criar um dicionário de métricas e KPIs.
- [ ] Documentar a ferramenta utilizada na construção do dashboard.
- [ ] Incluir análises de evolução temporal.
- [ ] Comparar aquisição, conversão e receita por canal.
- [ ] Incorporar custos de mídia para análises de eficiência.
- [ ] Investigar registros classificados como `(none)`.
- [ ] Investigar transações com cidade `(not set)`.
- [ ] Desenvolver análises de funil de conversão.
- [ ] Adicionar segmentações por dispositivo e campanha.
- [ ] Aprofundar análises de desempenho por país.
- [ ] Documentar o processo de atualização do dashboard.

## 11.2. Possíveis Indicadores Futuros

| Indicador | Objetivo |
|:---|:---|
| Taxa de conversão por canal | Comparar eficiência de aquisição. |
| Receita por usuário | Avaliar monetização da audiência. |
| Ticket médio por cidade | Investigar diferenças regionais. |
| CPA | Mensurar custo de aquisição. |
| ROAS | Avaliar retorno da mídia paga. |
| Abandono de funil | Identificar pontos de perda na jornada. |
| Receita por dispositivo | Comparar desempenho entre plataformas. |
| Evolução mensal da receita | Identificar tendências e sazonalidade. |

---

# 12. Referências

## Formação de Referência

**Curso:** Web Analytics (COMPLETO) - Muito além do Google Analytics

**Instituição / Autoria:** TCW Marketing

**Plataforma relacionada:** Udemy

### Temas abordados

- Web Analytics e Digital Analytics.
- Métricas e KPIs.
- Google Analytics 4.
- Aquisição e comportamento digital.
- Social Analytics.
- Testes A/B e multivariados.
- Identificação de gaps de performance.
- Planos de ação orientados por dados.
- Construção de dashboards no Looker Studio.

---

## Considerações Finais

Este projeto demonstra uma abordagem estruturada para transformar indicadores de desempenho digital em informações relevantes para a análise de negócios.

A organização dos dados permite explorar diferentes dimensões da operação de e-commerce, incluindo aquisição de usuários, comportamento, transações, receita e distribuição geográfica.

Mais do que apresentar métricas, o trabalho busca demonstrar competências em:

- **Análise de dados:** interpretação de indicadores e identificação de padrões.
- **Business Intelligence:** organização de informações para acompanhamento executivo.
- **Web Analytics:** compreensão de aquisição, comportamento e conversão.
- **Pensamento analítico:** formulação de hipóteses e perguntas de negócio.
- **Data Storytelling:** comunicação objetiva de resultados e oportunidades.
- **Qualidade dos dados:** reconhecimento de limitações e cuidados metodológicos.

O principal objetivo é demonstrar como uma abordagem orientada por dados pode contribuir para a compreensão da performance digital e apoiar decisões de negócio.

---

## Acesse o Dashboard Interativo

Explore os indicadores, gráficos e análises de desempenho do e-commerce diretamente no Looker Studio.

<div align="center">

### E-commerce Web Analytics Dashboard

[![Acessar Dashboard](https://img.shields.io/badge/ACESSAR_DASHBOARD_INTERATIVO-4285F4?style=for-the-badge&logo=looker&logoColor=white)](https://datastudio.google.com/reporting/f128dea2-e210-482a-84d0-41be0ae6d940)

<sub>Clique no botão acima para visualizar o dashboard completo.</sub>

</div>

<div align="center">

### E-commerce Web Analytics Dashboard

**Data Analytics | Business Intelligence | Digital Performance**

Projeto de portfólio desenvolvido com foco em análise de desempenho digital, interpretação de indicadores e geração de insights de negócio.

</div>
