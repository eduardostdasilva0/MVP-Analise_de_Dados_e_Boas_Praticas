# Análise de Dados de Vendas de Video Games
MVP para a disciplina "Análise de Dados e Boa Práticas" do curso de especialização "Pós-Graduação em Ciência de Dados e Analytics" da PUC-Rio.

# Objetivo
O trabalho busca padrões e tendências na base de vendas de video games e discute por que alguns títulos vendem mais que outros, por meio de uma análise descritiva das relações entre as variáveis.

# Tecnologias utilizadas
  - Python
  - Pandas
  - Numpy
  - Matplotlib
  - Scikit-learn

# Hipóteses da pesquisa
  - H1: Uma distribuidora tem mais sucesso nas vendas de um video game na região onde fica sua sede?
  - H2: Algum gênero faz mais sucesso em uma região do que nas outras?
  - H3: Qual o peso da nota dos críticos e da nota dos usuários nas vendas de um video game?

# Dados
  - Dataset: https://www.kaggle.com/datasets/ghassenkhaled/video-games-data
  - Período: 1980 a 2016
  - Dimensões originais: 16.719 linhas x 16 colunas

# Metodologia
  - Carga e conferência
  - Limpeza
  - Estatísticas descritivas
  - Normalização Min-Max
  - Visualizações

# Principais resultados
  - H1: Distribuidoras japonesas vendem consideravelmente mais no Japão. Distribuidoras norte-americanas e europeias têm desempenho relativo semelhante entre as regiões.
  - H2: América do Norte, Europa e a região "Outras" seguem padrão parecido (Ação, Esportes e Tiro no pódio). No Japão, RPG lidera e Tiro é o menos vendido.
  - H3: A nota dos críticos mostra correlação observável com as vendas; a nota dos usuários tem correlação mais fraca. Nota alta não garante vendas altas, mas os jogos mais vendidos tendem a ter notas altas.

# Como reproduzir
Além do arquivo Jupyter Notebook disponível neste repositório, o trabalho também está disponível no Google Colab no seguinte link: https://colab.research.google.com/drive/1WG2nOMEO16tSazqLJhricIFXXqnN8hrp?usp=sharing

Ambas as formas acessão a base de dados "Video_Games.csv" carregada neste repositório.
