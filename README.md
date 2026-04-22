# Case Técnico — Ciência de Dados
# Sistema de Recomendação de Produtos Financeiros III

---

## Contexto

Um grande banco digital brasileiro possui uma base de **~50.000 clientes pessoa física** e oferece **20 produtos financeiros** exibidos no aplicativo em um **carrossel horizontal**.

O carrossel exibe produtos em uma fila horizontal. Apenas as **5 primeiras posições** são visíveis sem scroll — para ver os demais, o cliente precisa rolar horizontalmente. Atualmente a ordem segue regras estáticas baseadas no segmento do cliente. O banco deseja migrar para um **sistema de recomendação inteligente** que personalize a ordem para cada cliente, maximizando **contratação** e **receita**.

### Produtos

| # | Produto | Categoria | Descrição |
|---|---------|-----------|-----------|
| 1 | `cartao_platinum` | cartao | Cartão Platinum com sala VIP |
| 2 | `cartao_black` | cartao | Cartão Black com concierge |
| 3 | `credito_pessoal` | credito | Empréstimo pessoal pré-aprovado |
| 4 | `credito_consignado` | credito | Crédito consignado |
| 5 | `cheque_especial` | credito | Cheque especial |
| 6 | `uso_lastro_limite` | credito | Usar investimentos como lastro para limite do cartão |
| 7 | `pix_parcelado` | credito | PIX parcelado |
| 8 | `investimento_cdb` | investimento | CDB progressivo |
| 9 | `investimento_lci_lca` | investimento | LCI/LCA (isento de IR) |
| 10 | `previdencia` | investimento | Previdência privada |
| 11 | `tesouro_direto` | investimento | Tesouro Direto pelo app |
| 12 | `seguro_vida` | seguro | Seguro de vida |
| 13 | `seguro_residencial` | seguro | Seguro residencial |
| 14 | `seguro_auto` | seguro | Seguro automotivo |
| 15 | `seguro_viagem` | seguro | Seguro viagem |
| 16 | `consorcio_auto` | consorcio | Consórcio de automóvel |
| 17 | `consorcio_imovel` | consorcio | Consórcio de imóvel |
| 18 | `conta_digital_plus` | conta | Conta digital com cashback |
| 19 | `titulo_capitalizacao` | capitalizacao | Título de capitalização com sorteios |
| 20 | `portabilidade_salario` | conta | Portabilidade de salário |

---

## Dados Fornecidos

Os dados estão disponíveis na pasta `data/` em formato CSV, compostos por quatro arquivos descritos abaixo.

### `clientes.csv` — Perfil dos Clientes (~50.000 registros)

| Feature | Tipo | Descrição |
|---------|------|-----------|
| `id_cliente` | int | Identificador único |
| `idade` | int | Idade (18-80) |
| `genero` | cat | M / F / Outro |
| `uf` | cat | Estado (UF) |
| `segmento` | cat | básico / intermediário / premium |
| `score_credito` | float | Score de crédito (0-1000) |
| `renda_mensal` | float | Renda mensal estimada (R$) |
| `saldo_medio_conta` | float | Saldo médio em conta corrente (R$) |
| `qtd_meses_cliente` | int | Tempo de relacionamento em meses |
| `qtd_produtos_ativos` | int | Quantidade de produtos já contratados |
| `qtd_transacoes_pix_6m` | int | Transações PIX nos últimos 6 meses |
| `vlr_total_investimentos` | float | Volume total em investimentos (R$) |
| `vlr_medio_gasto_cartao` | float | Gasto médio mensal no cartão (R$) |
| `vlr_medio_gasto_alimentacao` | float | Gasto médio com alimentação (R$) |
| `vlr_medio_gasto_transporte` | float | Gasto médio com transporte (R$) |
| `vlr_medio_gasto_saude` | float | Gasto médio com saúde (R$) |
| `vlr_medio_gasto_educacao` | float | Gasto médio com educação (R$) |
| `vlr_medio_gasto_lazer` | float | Gasto médio com lazer (R$) |
| `ind_debito_automatico` | int (0/1) | Possui débito automático ativo |
| `qtd_dias_inatividade` | int | Dias desde a última transação |
| `vlr_limite_credito` | float | Limite do cartão de crédito (R$) |
| `pct_utilizacao_limite` | float | Percentual de utilização do limite (0-1) |
| `canal_preferencial` | cat | app / web / agencia / telefone |

### `interacoes.csv` — Histórico de Interações (~500.000 registros)

Registra todas as vezes que um produto foi exibido para um cliente no carrossel:

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id_interacao` | int | Identificador único |
| `id_cliente` | int | Identificador do cliente |
| `produto` | str | Produto exibido |
| `posicao_exibicao` | int | Posição no carrossel (1-20) |
| `canal` | str | Canal da interação (app_home / push_notification / app_busca / email / web_banking) |
| `clicou` | int (0/1) | Se o cliente clicou para ver detalhes |
| `contratou` | int (0/1) | Se o cliente contratou o produto |
| `receita_gerada` | float | Receita gerada (0 se não contratou) |
| `timestamp` | datetime | Data e hora da interação |
| `safra` | str | Período (AAAAMM), de 202401 a 202512 |

### `produtos.csv` — Metadados dos Produtos (20 registros)

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `produto` | str | Nome do produto |
| `categoria` | str | Categoria |
| `receita_media` | float | Receita média por contratação (R$) |
| `custo_aquisicao` | float | Custo médio de aquisição (R$) |
| `margem` | float | Margem de contribuição |
| `publico_alvo` | str | Descrição do público-alvo |

### `contratos_ativos.csv` — Produtos já Contratados (~62.000 registros)

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id_cliente` | int | Identificador do cliente |
| `produto` | str | Produto contratado |
| `data_contratacao` | date | Data da contratação |
| `status` | str | ativo / cancelado / vencido |
| `canal_contratacao` | str | Canal (app / web / agencia / telemarketing) |

### Observações sobre os dados

**Atenção aos campos de canal** — existem três campos distintos com domínios diferentes, cada um com semântica própria:

| Campo | Tabela | Valores possíveis | Semântica |
|-------|--------|-------------------|-----------|
| `canal_preferencial` | `clientes.csv` | `app`, `web`, `agencia`, `telefone` | Canal que o cliente mais usa para se relacionar com o banco |
| `canal` | `interacoes.csv` | `app_home`, `push_notification`, `app_busca`, `email`, `web_banking` | Canal/contexto em que a interação com o carrossel ocorreu |
| `canal_contratacao` | `contratos_ativos.csv` | `app`, `web`, `agencia`, `telemarketing` | Canal onde a contratação foi efetivada |

Os três campos **não são equivalentes** e não devem ser unificados sem um mapeamento cuidadoso.

---

## Objetivo

Construir um **sistema de recomendação** que, dado um cliente, retorne uma **lista ordenada dos 20 produtos** para exibição no carrossel, maximizando a probabilidade de contratação e a receita esperada.

O carrossel exibe 20 produtos, mas apenas os **5 primeiros são visíveis sem scroll**. A ordem importa.

### Regras de recomendação

- **Produtos já contratados devem ser excluídos do ranking.** Um cliente não deve receber no carrossel um produto cujo contrato esteja com status `ativo` em `contratos_ativos.csv`. Produtos com status `cancelado` ou `vencido` podem ser recomendados novamente.
- **Formato de saída esperado:** para cada cliente, uma lista ordenada contendo os produtos elegíveis (ou seja, os 20 produtos menos os já ativos), do mais relevante para o menos relevante.
- **Métricas primárias sugeridas:** `Precision@5` e `NDCG@5`, uma vez que apenas as 5 primeiras posições são visíveis sem scroll. Métricas secundárias (`Recall@K`, `Hit Rate@K`, `MAP@K`, `MRR`, cobertura de catálogo) devem ser usadas para análise complementar e comparação entre abordagens.

---

## Entregas

### 1. Análise Exploratória dos Dados

- Distribuições das features dos clientes (por segmento, faixa etária, etc.)
- Análise do histórico de interações: taxa de clique e contratação por produto, por canal, por posição no carrossel
- Análise da distribuição de contratações por produto
- Análise de co-contratação: quais produtos são contratados juntos? Quais raramente coexistem?
- Identificação de cold-start: produtos com poucas contratações e clientes novos sem histórico
- Análise temporal: há padrões sazonais? Tendências ao longo das safras?
- Tratamento de dados: missing values, outliers, features correlacionadas
- Feature engineering relevante

### 2. Modelagem

Implementar **pelo menos 2 abordagens distintas** de recomendação. Para cada uma:
- Justificar a escolha da técnica e sua adequação ao problema
- Descrever o pipeline de dados (transformações, encoding, split temporal)
- Treinar e otimizar hiperparâmetros
- Documentar limitações e premissas

Exemplos de abordagens possíveis (não limitado a):
- Filtragem Colaborativa (User-Based, Item-Based)
- Fatoração de Matrizes (SVD, ALS, NMF)
- Content-Based Filtering
- Modelos de Classificação/Regressão (LightGBM, XGBoost)
- Multi-Armed Bandits / Contextual Bandits
- Deep Learning (Autoencoders, NCF, Wide & Deep)
- Modelos Híbridos
- Learning to Rank (LambdaMART, ListNet)
- Sistemas baseados em Grafos
- Regras de Associação (Apriori, FP-Growth)

> **Importante:** Utilizar **split temporal**: treino nas safras mais antigas, teste nas **2 a 4 safras mais recentes** (equivalente a ~10-20% dos dados). O candidato deve justificar o corte escolhido considerando o trade-off entre volume de treino e robustez estatística da avaliação. **Não** usar split aleatório.

### 3. Avaliação e Comparação

- Definir e calcular métricas adequadas para recomendação (ex: NDCG@K, MAP@K, MRR, Hit Rate@K, Precision@K, Recall@K, AUC-ROC, cobertura de catálogo)
- Comparar as abordagens entre si e contra baselines:
    - Popularidade (produtos mais contratados)
    - Aleatório
    - Regra de negócio baseada em segmento
- Análise de performance por segmento/perfil de cliente
- Interpretabilidade: explicar por que o modelo recomenda determinado produto para um dado cliente

### 4. Proposta de Produção

- Arquitetura para servir o modelo (batch vs real-time vs híbrido)
- Estratégia de retreino e atualização
- Cold-start de novos clientes e novos produtos
- Estratégia de A/B test e métricas de sucesso
- Monitoramento e detecção de degradação/drift
- Roadmap de evolução (curto, médio e longo prazo)

### 5. Entregáveis finais

O candidato deve submeter:

1. **Jupyter Notebook (`.ipynb`)** contendo todo o código — EDA, tratamento de dados, feature engineering, modelagem, avaliação, comparação entre abordagens e conclusões — executável de ponta a ponta e devidamente comentado.
2. **Arquivo `recomendacoes.csv`** contendo o ranking gerado pela abordagem final escolhida para **todos os clientes** da base (`clientes.csv`), com as seguintes colunas:

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `id_cliente` | int | Identificador do cliente |
| `produto` | str | Produto recomendado |
| `posicao` | int | Posição no ranking (1 = mais relevante) |
| `score` | float | Score/probabilidade gerado pelo modelo |

> O arquivo deve conter apenas produtos **elegíveis** (ou seja, excluindo os que o cliente já possui com status `ativo`). Se um cliente tem N produtos ativos, espera-se (20 − N) linhas para ele no CSV. O notebook deve deixar claro qual abordagem foi escolhida como final e por que.

3. **Report executivo (`.md`)** — um documento em Markdown de **no máximo uma página** com o overview da solução, contemplando:
     - Abordagens exploradas e qual foi a escolhida como final (com justificativa resumida)
     - Principais descobertas do EDA
     - Resultados alcançados (métricas-chave vs baselines)
     - Limitações, trade-offs e próximos passos
     
     O objetivo deste report é permitir que um stakeholder não-técnico entenda a solução em poucos minutos.

---

## Regras

- Os dados são **sintéticos** e não representam clientes reais
- O candidato pode utilizar **qualquer biblioteca open-source** em Python
- O código deve ser **reproduzível** (requirements.txt + seeds fixas)
- Plágio ou uso de soluções prontas da internet será eliminatório
- O candidato pode usar **LLMs como ferramenta auxiliar**, mas deve entender e explicar todo o código gerado

