# IA.md — Relatório de uso de IA no desenvolvimento do projeto

Este documento analisa, de forma honesta, como a IA (Claude) foi utilizada ao longo de todo o desenvolvimento deste projeto de análise de séries temporais (CDI, IPCA, Dólar PTAX venda, Ibovespa), desde o planejamento até a finalização dos dashboards e da documentação.

## 1. Como fui direcionada

O trabalho foi conduzido de forma **incremental e supervisionada**, quase sempre em blocos pequenos de código ou configuração por vez — raramente mais de uma etapa foi pedida de uma só vez.

- **Plano antes do código**: o projeto começou com um pedido explícito de "plan mode" antes de qualquer linha de código, incluindo uma dúvida metodológica própria (se o ETL deveria ser feito série por série ou de forma paralela) que moldou a estrutura de fases do restante do projeto.
- **Contexto de negócio foi buscado ativamente**: antes de começar a codar, foi pedido que a IA explicasse como assessores de investimento usam esses dados no dia a dia e como costumam apresentá-los — isso influenciou decisões posteriores (ex: priorizar rentabilidade acumulada e IPCA em 12 meses como métricas centrais).
- **Restrições e preferências foram declaradas ao longo do processo, não todas de uma vez**: por exemplo, a preferência por `sgs.get()` com dicionário nomeado, o formato de armazenamento (CSV), e a mudança de ferramenta de dashboard (de Matplotlib para Power BI Desktop) foram comunicadas em momentos distintos, conforme a necessidade ficava clara.
- **Ritmo controlado**: em vários pontos foi pedido explicitamente para não avançar mais de um bloco de código por vez ("vamos por etapas"), e cada bloco só era seguido do próximo depois de confirmação de que o resultado anterior estava correto.
- **Nível de detalhe das instruções**: era geralmente baixo/médio em termos técnicos (ex: "quero essa transformação", "vamos para o dolar primeiro") — as decisões técnicas de implementação (fórmulas, nomes de função, estrutura DAX) foram majoritariamente propostas pela IA e validadas ou ajustadas por mim a partir do resultado observado, não especificadas de antemão.
- **Depuração colaborativa**: quando surgiam erros (e surgiram muitos, especialmente na parte de Power BI), o padrão foi eu reportar o sintoma exato (prints, mensagens de erro completas, screenshots) e a IA propor diagnóstico e correção — em alguns casos eu mesma cheguei a levantar hipóteses antes da IA confirmar ou refutar.

## 2. Pedidos principais

Os cinco pedidos mais importantes/estruturantes da conversa, em ordem cronológica:

1. **Plano do projeto em "plan mode"**, com uma dúvida específica sobre a ordem de execução do ETL (série por série vs. paralelo) — definiu a metodologia usada em todo o resto do projeto.
2. **Contexto de uso real dos dados por assessores de investimento** e como esses dados costumam ser apresentados — usado para direcionar quais métricas priorizar nos dashboards.
3. **Construção incremental do pipeline do CDI** (extração → tratamento → carga → visualização), pedida explicitamente em etapas separadas, servindo de modelo para as demais séries.
4. **Esclarecimento e execução guiada da prática de commits incrementais no Git**, incluindo depuração de vários problemas reais de configuração (nome de arquivo, working directory, kernel Python incorreto).
5. **Migração de Matplotlib para Power BI Desktop** para os dashboards, incluindo modelagem de dados (esquema estrela), criação de medidas DAX reativas e montagem dos 4 dashboards individuais + 1 comparativo.

## 3. Correções e questionamentos

Momentos em que houve correção, questionamento ou rejeição de algo sugerido pela IA:

- **Divergência da cardinalidade padrão do Power BI**: ao relacionar a primeira tabela (`cdi_acumulado`) com `Calendario`, o Power BI sugeriu automaticamente cardinalidade 1:1 com direção "Ambos" — eu identifiquei e trouxe isso antes mesmo de a IA mencionar, o que levou à correção para 1:muitos/Único em todas as relações.
- **Hipótese própria sobre causa de bug**: durante a depuração de um problema de filtro que não propagava (medida de rentabilidade do CDI sempre retornando o mesmo valor), eu levantei a hipótese de que o tipo da coluna `Date` da tabela `Calendario` pudesse ser a causa, antes de a IA sugerir esse caminho. A hipótese não era exatamente a causa raiz (que era uma relação totalmente ausente entre `cdi` e `Calendario`), mas ajudou a eliminar possibilidades.
- **Questionamento da ordem de exibição em um relacionamento** ("não deveria ser ao contrário?"): pedi confirmação sobre por que o texto de um relacionamento aparecia como `cdi *-<-1 calendario` em vez do padrão que eu esperava ver — a IA explicou que era apenas uma questão de exibição textual, não de configuração real.
- **Rejeição temporária da prática de commits incrementais**: depois de várias rodadas de depuração cansativas no Power BI, sugeri fazer "um único commit quando finalizarmos todo o processo no BI" — o que contrariava diretamente uma instrução do próprio enunciado do projeto ("um único commit com tudo pronto conta pontos contra"). A IA discordou dessa decisão, explicou o motivo e propôs um meio-termo (commit por marco funcional, não por cada clique), que eu aceitei e segui dali em diante.
- **Escolha de abordagem alternativa para ordenação de datas**: a IA sugeriu criar uma coluna auxiliar numérica (`MesAnoOrdenacao`) e usar "Classificar por Coluna" para corrigir a ordem cronológica da coluna `MesAno`. Eu resolvi o problema de um jeito diferente (mudando o tipo da própria coluna `MesAno` para Data), e, mesmo depois de a IA explicar a diferença entre as duas abordagens (e um efeito colateral: a exibição passou a mostrar `01/05/2022` em vez de `mai/2022`), optei por manter minha solução em vez de adotar a sugerida.
- **Questionamentos de plausibilidade de dados**: em diversos momentos (rentabilidade negativa do Dólar, do Ibovespa, do IPCA; card "(Em branco)" no dashboard do IPCA) eu questionei se os valores estavam errados antes de aceitar a explicação da IA de que eram resultados esperados/corretos dado o comportamento real dessas séries — não foram correções de erro, mas validações ativas que exigiram justificativa antes de eu aceitar o resultado.
- **Recusa de implementar uma correção mais robusta**: a IA ofereceu duas soluções para o card "(Em branco)" do IPCA 12M quando o filtro incluía meses futuros sem dado — uma mais simples (eu ajustar o filtro manualmente) e outra mais robusta (alterar a fórmula DAX). Optei explicitamente pela mais simples, sabendo da limitação.

## 4. Divisão das decisões

**Decidido por mim:**
- Escopo do projeto (ETL completo das 4 séries + dashboard individual para cada uma)
- Critério de análise deixado em aberto, com exemplos de pergunta fornecidos por mim (vindos de orientação externa ao projeto)
- Formato de armazenamento dos dados tratados (CSV)
- Ferramenta de dashboard: inicialmente Jupyter + Matplotlib, depois migrado para Power BI Desktop (mudança de escopo feita no meio do projeto)
- Biblioteca de extração (`python-bcb`) e stack de bibliotecas (numpy, pandas, matplotlib)
- Preferência de sintaxe (`sgs.get()` com dicionário nomeado em vez de código puro)
- Fonte de dados do Ibovespa (`yfinance`, ticker `^BVSP`) — definida por orientação externa ao projeto, não sugestão original da IA
- Abordagem híbrida Python/Power BI para cálculo de métricas (aceita entre as opções apresentadas pela IA)
- Manter a coluna `MesAno` como tipo Data (formato `dd/mm/aaaa`) em vez da abordagem de coluna auxiliar sugerida pela IA
- Não implementar a correção mais robusta do card "(Em branco)" do IPCA — optou por ajuste manual de filtro
- Não incluir um segundo gráfico (taxa anualizada rolante) no dashboard do CDI, mantendo apenas o gráfico de crescimento acumulado
- Cadência final de commits (aceitando o meio-termo proposto pela IA após propor inicialmente um único commit final)
- Conteúdo de `requirements.txt` gerado manualmente (em vez de `pip freeze` completo)

**Sugerido pela IA e aceito sem alteração:**
- Estrutura de fases do projeto (Fase 0 a Fase 6)
- As funções reutilizáveis de ETL (`extrair_serie_sgs`, `checar_qualidade`, `salvar_csv`, `plotar_serie`)
- As fórmulas de cálculo das métricas (rentabilidade acumulada base 100, IPCA acumulado em 12 meses, rentabilidade real do CDI)
- Modelo estrela no Power BI, com tabela `Calendario` central gerada via `CALENDARAUTO()`
- Estrutura de pastas do projeto (`data/`, `notebooks/`, `powerbi/`)
- Estrutura padrão dos dashboards individuais (slicer de data, cards, gráfico de área, tabela mensal)
- Escolha de gráfico de colunas (em vez de área) especificamente para o dashboard do IPCA
- Estilo diferenciado (cor neutra, tracejado) para a linha do IPCA no dashboard comparativo, como "linha de referência"
- Todas as travas de validação nas medidas DAX de janela móvel (evitar cálculo com histórico incompleto ou datas futuras sem dado)

## 5. Pontos de atenção

Coisas que a IA pode ter errado, presumido, ou que merecem verificação humana antes da entrega final:

- **Uma função de localização de raiz do projeto (`encontrar_raiz_projeto`, baseada em buscar a pasta `.git` subindo diretórios) foi proposta com uma premissa errada** — assumia que o notebook rodava de dentro da árvore do projeto, mas na prática o kernel estava iniciando em `Downloads` (pasta-mãe do projeto, não uma subpasta dele). A função falhou e precisou ser abandonada em favor de uma solução diferente (abrir a pasta correta como workspace no VS Code). Vale conferir se não sobrou nenhum resquício dessa lógica em algum lugar do notebook.
- **O problema de relacionamento quebrado no Power BI se repetiu três vezes** (nas tabelas `cdi`, `dolar_ptax_venda` e `ibovespa`), sempre após alteração do tipo da coluna `Date`. A IA só passou a alertar proativamente sobre esse risco depois da primeira ocorrência — as instruções iniciais de "mude o tipo da coluna" não vieram acompanhadas desse aviso preventivo, o que gerou ciclos de depuração evitáveis. **Vale revisar manualmente todas as 8 relações do modelo de dados final**, uma a uma, em "Gerenciar Relacionamentos", conferindo cardinalidade e status ativo, antes de considerar o modelo definitivo.
- **As fórmulas DAX foram escritas com base em conhecimento geral da linguagem, não testadas diretamente pela IA em um Power BI real** — a validação só aconteceu através dos resultados que eu reportei em cada etapa. Isso significa que erros sutis de lógica DAX (não apenas erros de sintaxe/execução, que já foram capturados) podem não ter sido identificados se não geraram um sintoma visível nos dados testados.
- **Julgamentos de "plausibilidade" de valores financeiros** (ex: "CDI em ~14,7% ao ano é plausível", "queda de -11% no Ibovespa em um mês é plausível historicamente") foram feitos com base em conhecimento geral de contexto macroeconômico brasileiro, não em consulta direta a uma fonte oficial (BCB, IBGE, B3) para os períodos exatos analisados. **Vale conferir os números finais contra uma fonte oficial**, especialmente se os resultados forem citados como precisos em uma apresentação.
- **Vários diagnósticos de causa raiz de bugs (separador decimal na importação, cardinalidade invertida ao recriar relacionamento) foram feitos por inferência a partir do padrão do sintoma reportado**, não por inspeção direta do arquivo `.pbix` ou do ambiente — nesse projeto, todos se confirmaram corretos pelos resultados subsequentes, mas é importante registrar que o método foi dedução a distância, não observação direta.
- **O `requirements.txt` foi escrito de memória do que foi usado ao longo da conversa**, não gerado via `pip freeze` no ambiente real — pode haver alguma dependência transitiva não listada, ou (menos provável) alguma biblioteca usada que não foi capturada na lista.
- **O conteúdo do `README.md` foi majoritariamente redigido pela IA**, com apenas confirmações pontuais da minha parte (ex: confirmação de que `data/raw/` está vazia) — recomendo releitura completa e cuidadosa antes de considerar definitivo, para garantir que reflete fielmente as decisões tomadas e não apenas a reconstrução da IA sobre a conversa.
- **Este próprio arquivo (`IA.md`) foi gerado pela IA a partir da sua leitura de todo o histórico da conversa** — por mais que o esforço tenha sido de fidelidade total aos fatos, reconstruções desse tipo estão sujeitas a viés de seleção (o que foi considerado "importante" o suficiente para entrar no relatório) e a pequenas imprecisões de sequência ou detalhe. Como o objetivo declarado deste documento é justamente avaliar honestidade e precisão no uso de IA, **recomenda-se fortemente que eu revise este arquivo linha por linha contra minha própria lembrança da conversa antes de submetê-lo**.
