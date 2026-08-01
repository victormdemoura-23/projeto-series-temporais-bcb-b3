# Projeto de Análise de Séries Temporais — CDI, IPCA, Dólar PTAX e Ibovespa

Pipeline de ETL (Extração, Tratamento e Carga) de séries temporais financeiras do Banco Central do Brasil (BCB) e da B3, com métricas calculadas em Python e dashboards interativos em Power BI.

## O que o pipeline faz

O projeto extrai, trata e disponibiliza para análise quatro séries temporais:

| Série | Frequência | Fonte | Código/Ticker |
|---|---|---|---|
| CDI | Diária | BCB (SGS) | 12 |
| IPCA | Mensal | BCB (SGS) | 433 |
| Dólar PTAX venda | Diária | BCB (SGS) | 1 |
| Ibovespa | Diária | B3 (via yfinance) | ^BVSP |

Para cada série, o pipeline:
1. **Extrai** os dados brutos da fonte (API do BCB via biblioteca `python-bcb`, ou Yahoo Finance via `yfinance`)
2. **Trata** os dados: checa duplicatas, valores nulos, tipo de dado, e datas faltantes no período; aplica a conversão de unidade correta quando necessário (CDI e IPCA vêm em % e são convertidos para decimal; Dólar e Ibovespa já vêm em sua unidade nativa)
3. **Calcula métricas derivadas**: rentabilidade acumulada (índice base 100), IPCA acumulado em 12 meses (janela móvel), e rentabilidade real do CDI (CDI descontado da inflação)
4. **Carrega** os dados tratados e as métricas em arquivos CSV (`data/processed/`)
5. **Disponibiliza** os dados em um modelo do Power BI, com dashboards individuais por série e um dashboard comparativo

## Estrutura do projeto

```
projeto_veneto/
├── README.md
├── IA.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/                              (reservado para dados brutos, se necessário)
│   └── processed/                        (saídas do pipeline: CSVs tratados e métricas)
│       ├── cdi.csv
│       ├── ipca.csv
│       ├── dolar_ptax_venda.csv
│       ├── ibovespa.csv
│       ├── cdi_acumulado.csv
│       ├── dolar_acumulado.csv
│       ├── ibovespa_acumulado.csv
│       └── cdi_vs_ipca_rentabilidade_real.csv
├── notebooks/
│   └── projeto_series_temporais.ipynb    (todo o código de ETL e cálculo de métricas)
└── powerbi/
    └── dashboard_series_temporais.pbix   (modelo de dados e dashboards)
```

> Este projeto usa um notebook Jupyter como ambiente principal de desenvolvimento (em vez de scripts `.py` em uma pasta `src/`), já que o fluxo de trabalho foi construído e validado célula a célula, de forma incremental.

## Como executar do zero

### 1. Pré-requisitos
- Python 3.10+ instalado
- Jupyter Notebook (ou VS Code com extensão Jupyter)
- Power BI Desktop (para abrir os dashboards)

### 2. Instalar dependências

Na raiz do projeto, com o ambiente Python desejado ativo:

```bash
pip install -r requirements.txt
```

### 3. Rodar o pipeline

1. Abra `notebooks/projeto_series_temporais.ipynb`
2. **Importante**: certifique-se de que o kernel do Jupyter está rodando a partir da pasta `notebooks/` (ou ajuste os caminhos de leitura/escrita de arquivo conforme necessário — o notebook usa `Path.cwd().parent` para localizar a pasta `data/`)
3. Execute todas as células em ordem ("Run All"). O notebook irá:
   - Extrair as 4 séries (últimos 5 anos, a partir da data de execução)
   - Tratar e validar os dados
   - Calcular as métricas derivadas
   - Salvar todos os CSVs em `data/processed/`

### 4. Abrir os dashboards

Abra `powerbi/dashboard_series_temporais.pbix` no Power BI Desktop. O modelo já está configurado com:
- Tabela `Calendario` central (modelo estrela), conectada às 8 tabelas de dados/métricas
- Medidas DAX para rentabilidade reativa ao filtro de período selecionado
- 5 páginas: um dashboard individual por série (CDI, Dólar, Ibovespa, IPCA) e um dashboard comparativo

Se quiser atualizar os dados exibidos no Power BI após rodar o notebook novamente, use **Página Inicial → Atualizar** no Power BI Desktop.

## Decisões técnicas e por quê

**1. Construção incremental, uma série por vez**
Em vez de construir extração/tratamento genéricos para as 4 séries de uma vez, o pipeline foi construído com o CDI primeiro, ponta a ponta (extração → tratamento → carga → visualização), validando cada etapa antes de generalizar. Isso permitiu identificar e corrigir problemas cedo (ex: unidade de medida, caminhos de arquivo) com um escopo pequeno, em vez de depurar um pipeline inteiro de uma vez.

**2. `python-bcb` para as séries do BCB, `yfinance` para o Ibovespa**
CDI, IPCA e Dólar PTAX venda são todas séries do SGS (Sistema Gerenciador de Séries Temporais) do BCB, então a mesma biblioteca e a mesma função de extração servem para as três — apenas o código da série muda. O Ibovespa não está disponível nessa API (é dado da B3, não do BCB), por isso foi extraído separadamente via `yfinance`.

**3. Funções reutilizáveis para extração, checagem de qualidade, carga e visualização**
Como três das quatro séries compartilham a mesma fonte (SGS), foram criadas funções genéricas (`extrair_serie_sgs`, `checar_qualidade`, `salvar_csv`, `plotar_serie`) para evitar duplicação de código. A conversão de unidade (ex: % → decimal) foi mantida como um passo explícito e separado por série, já que essa lógica difere entre elas (CDI/IPCA são taxas percentuais; Dólar/Ibovespa já vêm em sua unidade nativa) e generalizá-la incorretamente poderia introduzir erros silenciosos.

**4. Abordagem híbrida entre Python e Power BI para as métricas**
Métricas mais "fixas" (rentabilidade acumulada base 100, IPCA acumulado em 12 meses, rentabilidade real do CDI) foram calculadas em Python e exportadas já prontas. Métricas que precisam reagir dinamicamente ao filtro de período escolhido pelo usuário no dashboard (ex: "rentabilidade no período selecionado") foram implementadas como medidas DAX no Power BI. Essa divisão aproveita o ponto forte de cada ferramenta: Python para cálculo determinístico e validável célula a célula; DAX para interatividade em tempo real no dashboard.

**5. Modelo estrela no Power BI**
Uma tabela `Calendario` central (gerada via `CALENDARAUTO()`) foi conectada a todas as 8 tabelas de dados/métricas, em vez de relacionar as tabelas diretamente entre si. Isso resolve a diferença de granularidade entre as séries diárias (CDI, Dólar, Ibovespa) e a mensal (IPCA), permitindo um único filtro de data controlar todos os visuais do dashboard de forma consistente.

## Limitações reconhecidas

- **Defasagem de divulgação do IPCA**: o IBGE divulga o IPCA do mês com atraso, então a série sempre está "faltando" o mês mais recente em relação à data de execução do pipeline. Isso é esperado e não indica erro de extração.
- **Datas faltantes nas séries diárias refletem feriados, não falhas de dado**: CDI e Dólar PTAX seguem o calendário de feriados nacionais; o Ibovespa (via B3) também é afetado por feriados estaduais/municipais de São Paulo, resultando em uma contagem de dias sem pregão ligeiramente maior que as demais séries diárias.
- **Dependência de uma fonte não oficial para o Ibovespa**: como a B3 não oferece uma API pública simples para o índice, os dados são obtidos via `yfinance`, que consulta o Yahoo Finance. Essa fonte está sujeita a instabilidades e mudanças de formato de resposta (ex: durante o desenvolvimento, uma alteração no formato de colunas retornadas pela biblioteca exigiu tratamento adicional no código).
- **A tabela `Calendario` cobre anos completos**, incluindo datas futuras sem nenhum dado real disponível (comportamento padrão do `CALENDARAUTO()`). As medidas DAX de janela móvel (ex: `CDI Acumulado 12M`) incluem validações explícitas para retornar vazio nesses casos, evitando cálculos parciais ou enganosos — mas outros visuais que não tiverem essa mesma validação podem, em teoria, exibir comportamento inesperado se filtrados para datas futuras.
- **O período de extração é relativo à data de execução** (últimos 5 anos a partir de "hoje"), não fixo. Isso significa que rodar o notebook em datas diferentes produz janelas de dados diferentes — uma escolha deliberada para manter o pipeline sempre atualizado, mas que também significa que os resultados não são estritamente reprodutíveis byte-a-byte entre execuções em dias diferentes.
