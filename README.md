
<div align="center">

# LOGISTICS ANALYTICS

### E-commerce Olist | Business Intelligence & Analytics

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&amp;logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iIzIwMjAyMCIgZD0iTTIxIDF2MjJhMSAxIDAgMCAxLTEgMWgtMy41VjdjMC0uODI3LS42NzMtMS41LTEuNS0xLjVoLTJWMWExIDEgMCAwIDEgMS0xaDZhMSAxIDAgMCAxIDEgMXptLTYgNUg5YTEgMSAwIDAgMC0xIDF2NC41aDJjLjgyNyAwIDEuNS42NzMgMS41IDEuNXYxMUgxNlY3YTEgMSAwIDAgMC0xLTF6bS01IDZINGExIDEgMCAwIDAtMSAxdjEwYTEgMSAwIDAgMCAxIDFoN1YxM2ExIDEgMCAwIDAtMS0xeiIvPjwvc3ZnPg==" alt="Power BI" />
</p>

<img src="https://img.shields.io/badge/ESCOPO-MVP%20Analytics%20Descritivo-14B8A6?style=flat-square" alt="MVP de Analytics Descritivo" />

</div>

<p align="center">
  Projeto de análise de dados voltado à avaliação do desempenho logístico, dos custos de frete, das categorias de produtos e da satisfação dos clientes em uma operação de e-commerce.
</p>

<p align="center">
  Integração de <strong>Python, PostgreSQL e Power BI</strong> em um fluxo analítico que parte dos arquivos CSV, passa pela preparação e validação dos dados e termina em um relatório interativo.
</p>

> **Escopo:** MVP de Analytics descritivo. Não fazem parte desta versão API, Docker, Machine Learning ou automações de CI/CD.

## Objetivos de negócio

O projeto foi desenvolvido para responder a questões relacionadas ao desempenho logístico, à experiência do cliente e aos custos de frete:

- Qual é a proporção de pedidos entregues no prazo e quantos foram entregues com atraso?
- Qual é o atraso médio dos pedidos e quanto tempo transcorre entre a entrega à transportadora e o recebimento pelo cliente?
- Quais estados apresentam os maiores volumes e taxas de atraso?
- Como as avaliações dos clientes se distribuem de acordo com o prazo de entrega?
- Quais categorias concentram o maior volume de itens e o maior valor total de frete?
- Em quais categorias o frete representa a maior proporção do valor dos produtos?


## Fonte de dados

**Dataset:** [Brazilian E-Commerce Public Dataset by Olist — Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

O conjunto de dados reúne aproximadamente **100 mil pedidos realizados entre 2016 e 2018**, com informações sobre pedidos, clientes, itens, pagamentos, avaliações, produtos, vendedores e geolocalização.

O dataset é disponibilizado sob a licença **CC BY-NC-SA 4.0** (Atribuição–NãoComercial–CompartilhaIgual). Consulte os termos da licença antes de reutilizar ou redistribuir os dados.

Foram utilizados **nove arquivos CSV**, com os seguintes quantitativos:

| Arquivo de origem | Registros carregados |
|---|---:|
| `olist_customers_dataset.csv` | 99.441 |
| `olist_geolocation_dataset.csv` | 1.000.163 |
| `olist_order_items_dataset.csv` | 112.650 |
| `olist_order_payments_dataset.csv` | 103.886 |
| `olist_order_reviews_dataset.csv` | 99.224 |
| `olist_orders_dataset.csv` | 99.441 |
| `olist_products_dataset.csv` | 32.951 |
| `olist_sellers_dataset.csv` | 3.095 |
| `product_category_name_translation.csv` | 71 |

Os quantitativos correspondem aos registros carregados e utilizados neste projeto.

Os arquivos CSV originais não são versionados neste repositório. Para consultar a fonte, as informações de atribuição e as instruções de disponibilização local dos arquivos, acesse [`data/README.md`](data/README.md).

## Tecnologias utilizadas

- **Python 3.12** — exploração, preparação, validação e transformação dos dados.
- **Pandas** — manipulação e análise tabular.
- **JupyterLab** — ambiente de desenvolvimento e documentação das análises.
- **PostgreSQL 18.1** — armazenamento relacional das tabelas preparadas e execução de consultas SQL.
- **SQLAlchemy 2.1.6 e psycopg 3.3.6** — conexão e carga de dados no PostgreSQL.
- **Power BI Desktop** — modelagem, medidas DAX, indicadores e relatório interativo.


## Arquitetura e fluxo de dados

```text
Arquivos CSV (Olist)
        │
        ▼
Python + Pandas
Exploração, preparação, validação e criação de indicadores auxiliares
        │
        ▼
PostgreSQL
Armazenamento das tabelas preparadas e criação de views analíticas
        │
        ▼
Power BI (Import)
Relacionamentos, medidas DAX, filtros e visualizações
        │
        ▼
Relatório interativo de Logistics Analytics
```

### Preparação e modelagem dos dados

Os arquivos originais foram carregados e explorados em Python. A etapa de preparação incluiu:

- Criação de campos derivados para classificação do status das entregas e cálculo de dias de atraso.
- Cálculo do tempo entre a entrega à transportadora e o recebimento pelo cliente.
- Consolidação das avaliações por pedido para permitir análises conjuntas entre prazo de entrega e satisfação do cliente.

Após a preparação, as tabelas foram carregadas no PostgreSQL e submetidas a validações de registros, chaves e relacionamentos.

Também foram criadas e verificadas três views analíticas, com scripts disponíveis na pasta `sql/`:

- `vw_resumo_entrega_estado` — indicadores de entrega agrupados por estado.
- `vw_resumo_categoria_frete` — volume de itens, valores de produtos e indicadores de frete por categoria.
- `vw_satisfacao_por_prazo` — distribuição das avaliações por status de entrega.

### Modelo analítico no Power BI

O relatório utiliza cinco tabelas principais, organizadas em dimensões e fatos:

| Tabela | Registros | Papel |
|---|---:|---|
| `dim_customer` | 99.441 | Dimensão de clientes e localização |
| `dim_product` | 32.951 | Dimensão de produtos e categorias |
| `dim_seller` | 3.095 | Dimensão de vendedores e localização |
| `fact_order_delivery` | 99.441 | Fato de pedidos, entregas e avaliações consolidadas |
| `fact_order_item` | 112.650 | Fato de itens, preços e fretes |

**Relacionamentos principais:**

- `dim_customer` → `fact_order_delivery` (1:1).
- `dim_customer` → `fact_order_item` (1:N).
- `dim_product` → `fact_order_item` (1:N).
- `dim_seller` → `fact_order_item` (1:N).

Não foram estabelecidos relacionamentos diretos entre tabelas fato.

O modelo foi desenvolvido no modo **Import**, utilizando as cinco tabelas principais carregadas do PostgreSQL para o Power BI.



## Relatório Power BI

O arquivo [`powerbi/Logistics_Analytics.pbix`](powerbi/Logistics_Analytics.pbix) reúne quatro páginas interativas, com navegação entre elas:

| Página | Conteúdo |
|---|---|
| **Visão Geral** | Indicadores gerais de pedidos e entregas, além da evolução mensal dos pedidos. |
| **Desempenho das Entregas** | Taxa e volume de atrasos e atraso médio por estado, com filtros de período e localização. |
| **Produtos e Frete** | Volume de itens, valor dos produtos, frete total e participação do frete por categoria. |
| **Experiência do Cliente** | Notas médias por prazo de entrega, distribuição das faixas de satisfação e indicadores de baixa satisfação por estado. |

### Prévia do dashboard

<p align="center">
  <strong>01 — Visão Geral</strong><br/>
  <a href="images/01-visao-geral.png">
    <img src="images/01-visao-geral.png" width="85%" alt="Página Visão Geral do relatório Logistics Analytics" />
  </a>
</p>

<table align="center" width="100%" border="0">
  <tr>
    <td align="center" width="50%">
      <strong>02 — Desempenho das Entregas</strong>
      <br/><br/>
      <a href="images/02-desempenho-entregas.png">
        <img src="images/02-desempenho-entregas.png" width="100%" alt="Desempenho das Entregas" />
      </a>
    </td>
    <td align="center" width="50%">
      <strong>03 — Produtos e Frete</strong>
      <br/><br/>
      <a href="images/03-produtos-frete.png">
        <img src="images/03-produtos-frete.png" width="100%" alt="Produtos e Frete" />
      </a>
    </td>
  </tr>
</table>

<p align="center">
  <strong>04 — Experiência do Cliente</strong>
  <br/>
  <a href="images/04-experiencia-cliente.png">
    <img src="images/04-experiencia-cliente.png" width="65%" alt="Experiência do Cliente" />
  </a>
</p>

O relatório também conta com **tooltips personalizados** para contextualizar informações específicas, incluindo a baixa quantidade de pedidos nos últimos meses da série temporal.


## Principais indicadores e resultados

Os resultados abaixo representam o conjunto completo de dados, sem filtros de página, salvo quando a regra de cada indicador estabelece um universo específico.

### Principais achados

- **93,23% das entregas no prazo**, considerando os pedidos com classificação válida.
- **10,62 dias de atraso médio**, considerando somente os pedidos atrasados.
- **4,29 de nota média** para pedidos no prazo, contra 2,27 para pedidos atrasados.
- **16,57% de participação do frete** sobre o valor total dos produtos.
- **50,73% dos pedidos atrasados** estão concentrados em São Paulo e Rio de Janeiro.

### Entregas

| Indicador | Resultado | Regra de cálculo |
|---|---:|---|
| Total de pedidos | 99.441 | Pedidos distintos |
| Pedidos classificados | 96.470 | Pedidos com status de entrega válido: no prazo ou atrasado |
| Entregas no prazo | 89.936 (93,23%) | Pedidos no prazo / pedidos classificados |
| Pedidos atrasados | 6.534 (6,77%) | Pedidos atrasados / pedidos classificados |
| Atraso médio | 10,62 dias | Média dos dias de atraso somente entre pedidos atrasados |
| Mediana do atraso | 7 dias | Mediana dos dias de atraso entre pedidos atrasados |
| Tempo médio transportadora–cliente | 8,88 dias | Média do intervalo válido para pedidos entregues (96.446 observações válidas) |

> **Atenção à classificação:** 2.971 pedidos não receberam classificação de entrega válida. Eles permanecem na base, mas não entram no denominador das taxas de entrega no prazo e de atraso.

### Satisfação do cliente

| Indicador | Resultado |
|---|---:|
| Pedidos avaliados com classificação de entrega | 95.824 |
| Nota média geral | 4,16 |
| Nota média dos pedidos no prazo | 4,29 |
| Nota média dos pedidos atrasados | 2,27 |

**Classificação das avaliações:**

- **Baixa:** nota média do pedido menor ou igual a 2.
- **Intermediária:** nota maior que 2 e menor que 4.
- **Alta:** nota igual ou superior a 4.

Distribuição das avaliações por situação de entrega (percentual dentro de cada grupo de pedidos avaliados):

| Situação | Baixa | Intermediária | Alta |
|---|---:|---:|---:|
| No prazo | 9,23% | 8,13% | 82,64% |
| Atrasado | 62,36% | 10,91% | 26,74% |

*Pequenas diferenças na soma dos percentuais podem ocorrer devido ao arredondamento.*

Os resultados mostram uma associação descritiva entre atraso e avaliações mais baixas. Eles não demonstram, por si só, uma relação causal.

### Produtos e frete

| Indicador | Resultado |
|---|---:|
| Itens vendidos | 112.650 |
| Valor total dos produtos | R$ 13.591.643,70 |
| Frete total | R$ 2.251.909,54 |
| Frete sobre o valor dos produtos | 16,57% |

**Categorias com maior volume de itens:**

| Categoria | Itens |
|---|---:|
| Bed Bath Table | 11.115 |
| Health Beauty | 9.670 |
| Sports Leisure | 8.641 |
| Furniture Decor | 8.334 |

**Categorias com maior valor absoluto de frete:**

| Categoria | Frete total |
|---|---:|
| Bed Bath Table | R$ 204.693,04 |
| Health Beauty | R$ 182.566,73 |
| Furniture Decor | R$ 172.749,30 |
| Sports Leisure | R$ 168.607,51 |
| Computers Accessories | R$ 147.318,08 |

**Categorias com maior relação entre frete e valor dos produtos:**

Considerando apenas categorias com pelo menos 100 itens:

| Categoria | Frete / valor dos produtos |
|---|---:|
| Christmas Supplies | 36,69% |
| Signaling Security (`signaling_security`) | 30,26% |
| Food Drink | 29,70% |
| Electronics | 29,07% |
| Living Room Furniture | 26,07% |

### Análise regional de atrasos

Para evitar destacar taxas calculadas sobre volumes muito pequenos, os rankings de taxa de atraso e atraso médio por estado consideram estados com pelo menos **500 pedidos classificados**.

**Estados com maiores taxas de atraso:**

| Estado | Taxa de atraso |
|---|---:|
| Maranhão (MA) | 17,43% |
| Ceará (CE) | 13,76% |
| Bahia (BA) | 12,16% |
| Rio de Janeiro (RJ) | 12,11% |

**Estados com maior volume absoluto de pedidos atrasados:**

| Estado | Pedidos atrasados | Pedidos classificados | Taxa de atraso | Participação no total de atrasos |
|---|---:|---:|---:|---:|
| São Paulo (SP) | 1.820 | 40.494 | 4,49% | 27,85% |
| Rio de Janeiro (RJ) | 1.495 | 12.350 | 12,11% | 22,88% |
| Minas Gerais (MG) | 519 | 11.354 | 4,57% | 7,94% |
| Bahia (BA) | 396 | 3.256 | 12,16% | 6,06% |
| Rio Grande do Sul (RS) | 325 | 5.344 | 6,08% | 4,97% |

São Paulo e Rio de Janeiro, juntos, concentram 50,73% dos pedidos atrasados.

A comparação evidencia a importância de interpretar volume e taxa em conjunto: São Paulo lidera em quantidade absoluta, enquanto Maranhão apresenta a maior taxa de atraso entre os estados considerados.

<details>
<summary><strong>Qualidade dos dados e decisões metodológicas</strong></summary>

Uma parte importante do projeto foi investigar inconsistências sem remover registros apenas para melhorar a aparência dos indicadores.

#### Meses finais da série temporal

A base contém somente 16 pedidos em setembro de 2018 e 4 em outubro de 2018. O último pedido foi registrado em **17/10/2018**.

Entre esses 20 pedidos, 19 estavam cancelados e 1 estava enviado, sem pedidos entregues.

Esses registros foram mantidos. A baixa movimentação dos meses finais é contextualizada por um tooltip no relatório, evitando interpretar a queda como uma redução operacional sem ressalvas.

#### Avaliações e identificadores repetidos

A tabela de avaliações possui 99.224 linhas e 98.410 valores distintos de `review_id`.

Foram identificados 789 identificadores de avaliação associados a mais de um pedido, abrangendo 1.603 linhas e 1.412 pedidos distintos.

Também foram encontradas 64 linhas em que a data de criação da avaliação antecede a data de compra, considerando a comparação por data. A investigação não forneceu evidência suficiente para reconstruir com segurança todos os vínculos corretos entre avaliações e pedidos.

**Decisão adotada:** as avaliações foram consolidadas por `order_id`, sem tratar `review_id` como chave única, sem realocar avaliações automaticamente e sem excluir registros da base principal.

Foram feitos testes de sensibilidade. A remoção isolada das 64 linhas temporalmente inconsistentes alterou muito pouco as médias. A exclusão conservadora de todas as 1.603 linhas associadas a `review_id` repetidos também produziu mudanças pequenas nas médias, mas reduziu a quantidade de avaliações consideradas.

Por isso, a análise principal preserva os registros e documenta a limitação.

Essas decisões tornam explícito que os indicadores de satisfação dependem da qualidade dos vínculos presentes na fonte original.

</details>

<details>
<summary><strong>Critérios de apresentação dos rankings</strong></summary>

Alguns visuais utilizam limites mínimos de observações para evitar rankings pouco representativos:

- **500 pedidos classificados:** taxa de atraso e atraso médio por estado.
- **100 pedidos avaliados:** taxa de baixa satisfação por estado.
- **100 itens:** relação entre frete e valor dos produtos por categoria.

Os limites afetam somente a exibição dos rankings. Não removem registros das tabelas nem alteram os indicadores gerais.

</details>



## Como reproduzir

**Ambiente utilizado no desenvolvimento:** Python 3.14.2 (64 bits), Pandas e JupyterLab.

**Pré-requisitos:** PostgreSQL em execução e ambiente Python com Pandas e JupyterLab disponíveis. O notebook instala SQLAlchemy e Psycopg na seção de conexão com o banco.

1. Baixe o [dataset da Olist no Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) e consulte a licença e as condições de uso.

2. Extraia os nove arquivos CSV para `data/raw/`, preservando os nomes originais. Consulte `data/README.md` para a lista completa.

3. Crie o banco `logistics_analytics` no PostgreSQL e verifique se o serviço está em execução.

4. Abra o notebook `notebooks/01_exploracao_dados.ipynb` no JupyterLab e execute as células em sequência. O processo realiza a exploração, preparação e validação dos dados, solicita as credenciais do PostgreSQL e carrega as cinco tabelas analíticas no banco.

5. Após a carga das tabelas, execute os scripts da pasta `sql/` para criar as três views analíticas.

6. Abra `powerbi/Logistics_Analytics.pbix`, ajuste os parâmetros de conexão PostgreSQL para o ambiente local e atualize os dados.

> **Importante:** a etapa de carga verifica se as tabelas de destino já possuem registros e interrompe a inserção para evitar duplicações. Para executar uma nova carga completa, utilize um banco de dados vazio, com as tabelas de destino ainda não carregadas.

Caminhos de arquivos e parâmetros de conexão podem precisar de ajustes conforme o ambiente de execução. Não publique senhas, tokens ou outras credenciais no repositório.


## Limitações

- O dataset representa o período de 2016 a 2018; os resultados não devem ser interpretados como retrato do e-commerce brasileiro atual.
- Os últimos meses da série temporal têm volume muito reduzido.
- Foram identificadas inconsistências nos identificadores e nas datas das avaliações, documentadas na seção de qualidade dos dados.
- A análise é descritiva. Relações entre atraso e satisfação não devem ser interpretadas como causalidade.
- Os indicadores dependem dos registros e das definições operacionais da fonte original.

## Estrutura do repositório

O repositório está organizado em cinco áreas: documentação dos dados, imagens do relatório, exploração e preparação em Python, consultas SQL e relatório interativo em Power BI.

```text
logistics-analytics-olist/
├── data/
│   └── README.md
├── images/
│   ├── 01-visao-geral.png
│   ├── 02-desempenho-entregas.png
│   ├── 03-produtos-frete.png
│   └── 04-experiencia-cliente.png
├── notebooks/
│   └── 01_exploracao_dados.ipynb
├── powerbi/
│   └── Logistics_Analytics.pbix
├── sql/
│   ├── 01_vw_resumo_entrega_estado.sql
│   ├── 02_vw_resumo_categoria_frete.sql
│   └── 03_vw_satisfacao_por_prazo.sql
├── .gitattributes
├── .gitignore
└── README.md
```

## Sobre o autor

Olá! Me chamo **Lucas Ferreira da Silva**. 🧑‍💻

Sou estudante de Tecnologia para Negócios na FATEC Mauá e venho direcionando minha formação para **Dados, BI & Analytics**. Tenho interesse em transformar dados em informações que apoiem a tomada de decisão, por meio de análise, modelagem e visualização.

<p align="left">
  <a href="https://www.linkedin.com/in/luuucasferreira/">
    <img src="https://img.shields.io/badge/LinkedIn-Conecte--se-0A66C2?style=for-the-badge&amp;logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYTIuMDYgMi4wNiAwIDAgMS0yLjA2My0yLjA2NSAyLjA2NCAyLjA2NCAwIDEgMSAyLjA2MyAyLjA2NW0xLjc4MiAxMy4wMTlIMy41NTVWOWgzLjU2NHoiLz48L3N2Zz4=" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Lucassilva00">
    <img src="https://img.shields.io/badge/GitHub-Ver%20projetos-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub — Ver projetos" />
  </a>
  <a href="mailto:luuucas.ferreirasilva@gmail.com">
    <img src="https://img.shields.io/badge/E--mail-Contato-0F766E?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="E-mail — Contato" />
  </a>
</p>
