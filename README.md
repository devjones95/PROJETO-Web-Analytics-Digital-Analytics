# PROJETO-Web-Analytics-Digital-Analytics
devjones95/PROJETO-Web-Analytics-Digital-Analytics

E-commerce Web Analytics Dashboard
Projeto de análise de desempenho digital de um e-commerce, com foco em indicadores de aquisição, comportamento, transações, receita e distribuição geográfica.


Visão geral
Este repositório documenta um dashboard de Web Analytics construído para acompanhar resultados de um e-commerce e apoiar a leitura de desempenho sob a perspectiva de negócio.

A proposta é ir além da visualização de números: organizar indicadores em uma visão executiva, identificar padrões, levantar hipóteses e orientar perguntas que podem ser investigadas com dados.

O painel reúne quatro indicadores gerais, uma visão de usuários por mídia/canal, a relação entre transações e receita, transações por cidade, participação da receita por cidade e uma visualização geográfica de visualizações por país.

Importante: os valores abaixo foram transcritos da imagem disponibilizada. O período selecionado, a fonte original dos dados, as regras de atribuição e a definição técnica de cada métrica não estão documentados na imagem. Portanto, as análises são exploratórias e não devem ser tratadas como conclusões causais.
Indicadores apresentados
Indicador	Valor exibido	Leitura
Visualizações	449.680	Volume de visualizações registrado no painel.
Usuários ativos	103.028	Quantidade de usuários ativos apresentada.
Transações	2,6 mil	Volume aproximado de transações.
Receita total	US$ 399.498,81	Receita total exibida no dashboard.
Relações que podem ser investigadas
Com os valores apresentados, é possível construir indicadores derivados para uma primeira leitura:
- Visualizações por usuário ativo: aproximadamente 4,36. Ajuda a observar a intensidade média de visualizações por usuário, desde que as definições e o período das métricas sejam compatíveis.
- Transações por usuário ativo: aproximadamente 2,52%. É uma razão exploratória entre transações e usuários ativos, não necessariamente a taxa oficial de conversão do e-commerce.
- Receita média por transação: aproximadamente US$ 153,65, usando 2.600 como aproximação para as 2,6 mil transações. O resultado é estimado porque o total de transações está arredondado.
Essas razões não substituem métricas oficiais do GA4 ou do sistema transacional. Para uma análise definitiva, é necessário confirmar período, escopo, moeda, deduplicação, eventos considerados e denominadores.
Análises disponíveis no dashboard
1. Mídia online e aquisição
A tabela de mídia apresenta usuários ativos por origem/canal. Os valores legíveis na imagem são:
Mídia / canal exibido	Usuários ativos
organic	9.407
(none)	6.888
referral	2.541
cpc	1.843
Como interpretar:
- organic representa tráfego classificado como orgânico, normalmente associado a resultados não pagos de mecanismos de busca.
- (none) é uma classificação que pode estar relacionada a sessões sem identificação de origem/mídia, frequentemente associada a tráfego direto ou ausência de informação de campanha. A interpretação depende das regras de coleta e atribuição.
- referral identifica acessos atribuídos a referências de outros sites.
- cpc indica tráfego classificado como custo por clique, geralmente relacionado a campanhas pagas.
Perguntas de negócio:
- Quais canais atraem mais usuários?
- O volume de aquisição se transforma em transações e receita?
- Canais com mais usuários também apresentam melhor eficiência?
- Há tráfego sem identificação que poderia ser melhor classificado com uma padronização de UTMs?
Uma quantidade elevada de usuários em determinado canal não significa, isoladamente, que ele seja o canal mais rentável. É necessário cruzar aquisição com conversão, receita, custo e qualidade do tráfego.
2. Transações x receita
O gráfico compara a receita total entre as categorias de mídia/canal exibidas.

Essa visão permite investigar a contribuição de cada canal para o resultado financeiro. A leitura deve considerar que receita atribuída a um canal depende do modelo de atribuição configurado e não representa necessariamente o efeito exclusivo daquele canal na jornada.

Análises recomendadas:
- Comparar participação na receita com participação nos usuários.
- Identificar canais com alto volume de tráfego e baixa contribuição financeira.
- Investigar canais com menor volume, mas maior receita proporcional.
- Cruzar receita com investimento para avaliar eficiência de mídia, quando os dados de custo estiverem disponíveis.
3. Transações por cidade
A tabela apresenta a quantidade de transações por cidade. Os principais registros legíveis são:
Cidade	Transações
(not set)	571
New York	133
San Francisco	104
Mountain View	72
Chicago	68
O valor (not set) merece atenção: indica que a dimensão de cidade não foi preenchida ou não pôde ser determinada para parte dos registros. Isso não significa que as transações sejam inválidas, mas limita a análise geográfica.

Oportunidades de investigação:
- Verificar a proporção de transações sem cidade identificada.
- Comparar volume de transações com usuários por região.
- Investigar diferenças de conversão e receita entre localidades.
- Avaliar se a cobertura geográfica é suficiente para decisões de logística, mídia ou expansão.
4. Receita por cidade
O gráfico de pizza apresenta a distribuição percentual da receita entre cidades.

Esse tipo de visualização ajuda a observar concentração e participação relativa. Uma cidade com maior participação na receita pode merecer uma investigação mais detalhada, mas a participação não explica, sozinha, o motivo do resultado.

Para aprofundar a análise, vale cruzar receita com quantidade de transações e ticket médio por cidade.
5. Visualizações por país
O mapa de calor apresenta a distribuição geográfica de visualizações por país.

A visualização oferece uma leitura espacial do alcance do e-commerce e pode ajudar a levantar perguntas sobre presença internacional, regiões com maior interesse e diferenças entre audiência e geração de receita.

O mapa representa visualizações, não necessariamente compradores, clientes únicos ou receita. Para avaliar desempenho comercial por país, é necessário cruzar a dimensão geográfica com transações, conversões e receita.
Principais conceitos de Web Analytics aplicados
Web Analytics e Digital Analytics
Web Analytics é a prática de coletar, organizar, medir e interpretar dados de interação com sites e plataformas digitais. Digital Analytics amplia essa visão para diferentes pontos de contato digitais, permitindo compreender aquisição, comportamento e resultados de negócio.

O objetivo não é apenas acompanhar acessos, mas responder perguntas relevantes, identificar oportunidades e apoiar decisões.
Métricas e KPIs
- Métrica: medida quantitativa de uma atividade ou resultado, como visualizações, usuários, sessões, transações ou receita.
- KPI (Key Performance Indicator): indicador-chave escolhido para avaliar o progresso em direção a um objetivo.
- KPI estratégico/de negócio: conecta a análise digital a resultados organizacionais, como receita, crescimento e eficiência.
- KPI de marketing: acompanha o desempenho de ações e canais de marketing, como conversões, custo e retorno.
Nem toda métrica é um KPI. Um indicador deve ser escolhido de acordo com o objetivo que se deseja acompanhar.
Conversão e taxa de conversão
Uma conversão é uma ação considerada valiosa para o negócio, como uma compra, envio de formulário ou geração de lead.

Uma fórmula comum para taxa de conversão é:

Taxa de conversão = (conversões / total de oportunidades ou usuários elegíveis) × 100

O denominador precisa ser definido de acordo com a pergunta de negócio. Taxas calculadas sobre usuários, sessões ou eventos respondem a perguntas diferentes.
Métricas de mídia paga
A análise de mídia paga relaciona investimento, exposição, tráfego e resultado. Entre as métricas comumente utilizadas estão:
- Impressões: quantidade de vezes que um anúncio foi exibido.
- Cliques: quantidade de interações de clique.
- CTR (Click-Through Rate): cliques divididos por impressões.
- CPC (Cost per Click): custo dividido pela quantidade de cliques.
- CPA (Cost per Acquisition): custo dividido pela quantidade de aquisições.
- ROAS (Return on Ad Spend): receita atribuída à mídia dividida pelo investimento em anúncios.
Essas métricas devem ser analisadas em conjunto. Um CPC baixo, por exemplo, não garante uma campanha eficiente se o tráfego não gerar resultados relevantes.
Atribuição
A atribuição busca distribuir o crédito por uma conversão entre os pontos de contato da jornada do usuário. O GA4 oferece modelos e relatórios de atribuição, mas a leitura depende da configuração, da disponibilidade de dados e do modelo utilizado.

Por isso, receita associada a um canal não deve ser interpretada automaticamente como receita que não existiria sem aquele canal.
Análise de comportamento e jornada
A análise comportamental procura entender como as pessoas interagem com um site: páginas e telas acessadas, eventos realizados, caminhos percorridos e pontos de abandono.

A jornada pode ser investigada por etapas, por exemplo:
1. Aquisição: como o usuário chega ao site.
2. Engajamento: como interage com o conteúdo e as funcionalidades.
3. Consideração: como avança em direção à oferta.
4. Conversão: se conclui a ação desejada.
5. Pós-conversão: como retorna, recompra ou mantém relacionamento.
Otimização da taxa de conversão (CRO)
CRO (Conversion Rate Optimization) é o processo de identificar barreiras e oportunidades na experiência digital para melhorar a proporção de usuários que concluem uma ação.

O trabalho pode envolver análise de dados, investigação de páginas, identificação de fricções e experimentação. Alterações devem ser avaliadas com critérios claros, em vez de serem consideradas eficazes apenas por intuição.
Conteúdos estudados no curso
Curso: Web Analytics (COMPLETO) - Muito além do Google Analytics — TCW Marketing.

A página pública do curso apresenta uma formação de Web Analytics com GA4, ferramentas de análise, Social Analytics, experimentação, identificação de gaps, plano de ação e construção de dashboard. A organização abaixo reúne os módulos e tópicos publicados na página do curso e no catálogo da Udemy.
1. Origem e conceitos essenciais
Introdução à disciplina de Web Analytics e aos fundamentos da análise de dados digitais. O foco é compreender por que medir interações, organizar informações e interpretar comportamento é importante para avaliar resultados de marketing e negócio.
2. Métricas, KPIs e objetivos de negócios digitais
- O que é medido em Web Analytics.
- Diferença entre métricas e KPIs.
- KPIs estratégicos e de negócio.
- KPIs de Marketing Digital.
- Conversão e taxa de conversão.
- Técnicas e oportunidades para aumentar a taxa de conversão.
- Métricas de mídia paga.
- Métricas do GA4.
- Definição de KPIs a partir dos objetivos do negócio.
O principal aprendizado é selecionar indicadores que respondam a objetivos concretos. A análise precisa conectar ações de marketing a resultados, em vez de se limitar a métricas de volume.
3. Prática com ferramentas de Web Analytics
O curso apresenta seis ferramentas com diferentes perspectivas de análise:
- Comportamento dos clientes na web.
- Comportamento de concorrentes na web.
- Interação das pessoas com um site.
A ementa pública identifica as ferramentas por sua finalidade, mas não apresenta de forma consistente o nome de todas as seis. Por isso, este README não atribui nomes específicos que não estejam confirmados na ementa.

O uso combinado de ferramentas permite enriquecer a análise: observar o próprio desempenho, contextualizar o mercado e entender como as pessoas interagem com experiências digitais.
4. Google Analytics 4 (GA4): do básico ao avançado
- Introdução ao GA4.
- Criação de uma propriedade/conta no GA4.
- Configurações necessárias para utilização da ferramenta.
- Exploração dos relatórios e respostas a perguntas de negócio.
- Análise de dados de uma conta real de e-commerce, conforme a proposta do curso.
- Modelos de atribuição do GA4.
O GA4 permite analisar a atividade digital por meio de eventos, usuários, sessões, dimensões e métricas. A configuração correta é essencial para que os relatórios representem adequadamente as interações que se deseja medir.
5. Social Analytics: Facebook, Instagram e YouTube
- Meta Business Suite Insights.
- Instagram Insights.
- YouTube Analytics.
Social Analytics é a análise de desempenho de canais e conteúdos em redes sociais. Pode apoiar a avaliação de alcance, interação, consumo de conteúdo e comportamento da audiência.

Os indicadores devem ser interpretados considerando as características de cada plataforma e os objetivos da estratégia.
6. Testes A/B e multivariados
Experimentação para comparar versões de uma página, elemento ou experiência.
- Teste A/B: compara duas variantes para avaliar qual apresenta melhor resultado em uma métrica definida.
- Teste multivariado: avalia combinações de diferentes elementos para investigar seus efeitos sobre o resultado.
Uma boa experiência define hipótese, variável, público, métrica principal e critério de avaliação antes do teste. Também é importante evitar conclusões com amostras insuficientes ou testes interrompidos sem critério.
7. Identificação de problemas e gaps na performance digital
Análise de dados para localizar pontos de perda de desempenho e oportunidades de melhoria.

Exemplos de perguntas:
- Em qual etapa da jornada ocorre maior abandono?
- Quais canais geram tráfego, mas poucas conversões?
- Existem páginas com audiência relevante e baixo avanço para a próxima etapa?
- Há diferenças de desempenho por dispositivo, região ou origem?
- Os dados apresentam lacunas de coleta ou classificação?
O objetivo é transformar sinais encontrados nos dados em hipóteses que possam ser investigadas.
8. Metodologia para criação de plano de ação baseado em dados
Organização do processo de análise para conectar problema, evidência e ação.

Uma estrutura prática é:
1. Definir o objetivo de negócio.
2. Formular a pergunta que precisa ser respondida.
3. Selecionar métricas e dimensões relevantes.
4. Verificar qualidade e consistência dos dados.
5. Analisar padrões e identificar possíveis gaps.
6. Formular hipóteses.
7. Priorizar ações por impacto, esforço e viabilidade.
8. Definir como o resultado será medido.
9. Acompanhar os indicadores e revisar a decisão.
9. Criação de dashboards no Looker Studio
Construção de dashboards para consolidar indicadores e facilitar o acompanhamento dos resultados.

Boas práticas de visualização:
- Organizar os indicadores por objetivo de negócio.
- Destacar KPIs prioritários.
- Utilizar gráficos adequados ao tipo de comparação.
- Permitir filtros, como período e dimensões relevantes.
- Manter títulos, unidades e definições claros.
- Evitar excesso de elementos visuais.
- Contextualizar os números com metas, períodos anteriores ou segmentos, quando disponíveis.
O resultado esperado é uma visão que facilite tanto o acompanhamento executivo quanto a investigação analítica.
Insights e hipóteses levantados a partir do painel
Com base exclusivamente no que está visível na imagem, algumas frentes de investigação podem ser priorizadas:
1. Aquisição: organic aparece como o canal com maior número de usuários ativos entre as linhas legíveis. Vale investigar sua contribuição para transações e receita.
2. Classificação de tráfego: o volume em (none) justifica revisar a identificação de origem/mídia e a padronização de UTMs.
3. Geografia: (not set) aparece com 571 transações na tabela por cidade. É importante investigar a ausência de informação geográfica.
4. Concentração de receita: a distribuição por cidade pode revelar dependência de determinadas localidades. A participação precisa ser comparada com usuários e transações.
5. Alcance versus resultado: o mapa de visualizações por país deve ser cruzado com transações e receita para diferenciar audiência de desempenho comercial.
Esses pontos são hipóteses de análise, não afirmações de que existe um problema ou de que um canal/cidade é melhor. Para validá-los, seriam necessários dados detalhados, período de comparação e definições consistentes.
Limitações e cuidados de interpretação
- O período selecionado não está legível na captura.
- O número de transações aparece arredondado como 2,6 mil.
- A imagem não informa a moeda de origem dos dados; o painel exibe o símbolo $.
- A imagem não documenta a definição de visualização, usuário ativo, transação ou receita.
- Não há dados de investimento em mídia para calcular ROAS, CPA ou ROI.
- A presença de (none) e (not set) exige atenção à qualidade e à classificação dos dados.
- Correlação entre canal, cidade, visualizações e receita não comprova causalidade.
- Os números são demonstrativos da captura e não devem ser tratados como dados atuais ou resultados auditados.
Tecnologias e ferramentas
Ferramenta / conceito	Contexto neste repositório
Web Analytics / Digital Analytics	Fundamentos de mensuração e análise de desempenho digital.
Google Analytics 4 (GA4)	Métricas, relatórios, comportamento e atribuição abordados no curso.
Looker Studio	Ferramenta de dashboards abordada no curso.
Meta Business Suite Insights	Social Analytics abordado no curso.
Instagram Insights	Social Analytics abordado no curso.
YouTube Analytics	Social Analytics abordado no curso.
Testes A/B e multivariados	Métodos de experimentação estudados.
KPIs e métricas de marketing	Estruturação e acompanhamento de resultados.
A imagem do dashboard, por si só, não permite confirmar qual ferramenta foi utilizada para produzir o painel. As ferramentas listadas representam o conteúdo documentado da formação, não uma declaração de que todas foram usadas na construção desta captura.
Estrutura do repositório
.
├── README.md
└── assets/
    └── dashboard-ecommerce.png
Como utilizar este repositório
1. Abra a imagem do dashboard na seção inicial para conhecer as visualizações.
2. Consulte os indicadores e as definições para entender o contexto.
3. Leia as análises por canal, cidade e país.
4. Utilize as perguntas de negócio e hipóteses como roteiro para aprofundar uma análise com dados detalhados.
Próximos passos de evolução
- Adicionar a fonte dos dados e o período analisado.
- Documentar a regra de cálculo de cada KPI.
- Incluir evolução temporal de usuários, transações e receita.
- Comparar canais por conversão, receita e custo.
- Investigar registros sem origem/mídia e sem cidade.
- Criar análises de funil e abandono por etapa.
- Adicionar segmentações por dispositivo, campanha e país.
- Documentar a ferramenta utilizada e o processo de atualização do dashboard.
Referência de estudo
- Curso: Web Analytics (COMPLETO) - Muito além do Google Analytics
- Instituição / autoria na plataforma: TCW Marketing.
- Conteúdo relacionado: Web Analytics, KPIs, GA4, ferramentas de análise, Social Analytics, testes A/B e multivariados, plano de ação baseado em dados e Looker Studio.
Objetivo do projeto: demonstrar como dados de aquisição, comportamento e resultados comerciais podem ser organizados em uma visão analítica para apoiar decisões de negócio.
