# Data Pilot — Análise Inteligente de Dados com Agentes de IA

Uma aplicação de análise de dados desenvolvida em Python que combina um dashboard interativo de vendas com um assistente de IA capaz de responder perguntas em linguagem natural utilizando ferramentas de cálculo.

O **Data Pilot** transforma dados de vendas em informações relevantes para análise de negócios. Por meio de um painel interativo, é possível acompanhar indicadores de desempenho, visualizar a evolução mensal da receita e explorar os resultados por categoria. Além disso, um agente de IA permite consultar os dados por meio de perguntas em português.

O princípio central do projeto é: **Python calcula, a IA explica.**

## Funcionalidades

### Dashboard de Vendas

- Receita total de pedidos concluídos.
- Quantidade de pedidos concluídos.
- Ticket médio.
- Taxa de cancelamento.
- Gráfico de receita mensal.
- Filtro interativo por categoria.
- Visualização dos dados de vendas.

### Assistente de IA

- Interação por meio de perguntas em linguagem natural.
- Seleção automática de ferramentas pelo modelo de IA.
- Integração com OpenRouter.
- Execução de cálculos reais em Python.
- Respostas baseadas nos resultados obtidos diretamente dos dados.

## Demonstração

### Dashboard

<!-- Insira aqui um print do dashboard -->
![Dashboard Data Pilot](docs/images/dashboard.png)

### Assistente de IA

<!-- Insira aqui um print da conversa com o agente -->
![Assistente de IA](docs/images/ai-assistant.png)

## Ferramentas disponíveis para o agente

O agente utiliza Function Calling para identificar qual função Python deve executar de acordo com a pergunta realizada.

| Função | Descrição |
|---|---|
| `calcular_receita_total` | Calcula a receita total dos pedidos concluídos. |
| `calcular_total_pedidos` | Retorna a quantidade de pedidos concluídos. |
| `calcular_ticket_medio` | Calcula o valor médio por pedido concluído. |
| `calcular_clientes_unicos` | Identifica a quantidade de clientes únicos com pedidos concluídos. |
| `calcular_taxa_cancelamento` | Calcula o percentual de pedidos cancelados. |

O modelo seleciona a ferramenta adequada, o Python executa o cálculo e o resultado é utilizado pela IA para construir uma resposta em linguagem natural.

## Tecnologias utilizadas

- **Python:** lógica da aplicação e cálculos.
- **Pandas:** tratamento e análise dos dados.
- **NumPy:** operações numéricas.
- **Streamlit:** construção do dashboard e interface de conversação.
- **Plotly:** visualização gráfica dos dados.
- **OpenRouter:** integração com modelos de linguagem.
- **OpenAI Python SDK:** comunicação com a API compatível do OpenRouter.
- **Google Colab:** ambiente de desenvolvimento e execução.

## Fonte de dados

O projeto utiliza uma base de dados de vendas disponibilizada no próprio repositório:

[`data/sales.csv`](data/sales.csv)

A base contém 500 registros de vendas, com informações sobre pedidos, datas, produtos, categorias, clientes, cidades, canais de venda, quantidades, preços e status dos pedidos.

O processamento é realizado com Pandas, incluindo:

1. Leitura da base original em CSV.
2. Padronização dos campos de texto e dos status dos pedidos.
3. Conversão de datas e valores numéricos.
4. Criação de uma coluna de referência mensal.
5. Cálculo da receita com base na quantidade e no preço unitário.
6. Consideração da receita somente para pedidos concluídos.
7. Exportação dos dados tratados em CSV, utilizando ponto e vírgula como separador e vírgula como separador decimal.

O arquivo processado é salvo em:

`data/data_processed/sales_clean.csv`

## Arquitetura do agente

A aplicação utiliza uma abordagem baseada em ferramentas (Tool Calling), sem depender de frameworks específicos de agentes.

O fluxo de funcionamento é:

1. O usuário realiza uma pergunta no chat.
2. O modelo de IA interpreta a intenção e seleciona a ferramenta adequada.
3. A aplicação executa a função Python correspondente.
4. O resultado do cálculo é enviado de volta ao modelo.
5. A IA apresenta uma resposta em linguagem natural com base no resultado obtido.

Dessa forma, os cálculos permanecem sob responsabilidade do Python, enquanto o modelo de linguagem atua na interpretação das perguntas e na comunicação dos resultados.

## Resultados dos testes

Durante os testes da aplicação, foram obtidos os seguintes indicadores:

| Indicador | Resultado |
|---|---:|
| Receita total | R$ 653.416,96 |
| Pedidos concluídos | 295 |
| Ticket médio | R$ 2.214,97 |
| Clientes únicos | 94 |
| Taxa de cancelamento | 41,00% |

As respostas fornecidas pelo assistente foram comparadas com os resultados calculados diretamente pelas funções Python, apresentando consistência nos testes realizados.

## Execução

A primeira versão do Data Pilot foi desenvolvida e executada no **Google Colab**.

O notebook contém as etapas de configuração do ambiente, carregamento e tratamento dos dados, cálculo das métricas, criação da aplicação Streamlit e integração com o OpenRouter.

A chave de API é configurada por meio do recurso Secrets do Google Colab, utilizando a variável `OPENROUTER_API_KEY`.

O dashboard e o assistente são executados em conjunto por meio do Streamlit.

## Melhorias futuras

- Implementação de novas ferramentas para consultas mais específicas.
- Análise de receita por categoria, cidade e produto.
- Consultas baseadas em períodos personalizados.
- Expansão dos indicadores e visualizações.
- Execução local da aplicação, além do ambiente Google Colab.

## Executar no Google Colab 

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1LnRyhuE75kiD5IYG5YuhKPok3RLLNOUv)
