# Previsão de Preços de Imóveis 





## Visão do Projeto

Projeto completo de ciência de dados para previsão de preços de imóveis usando machine learning. Este projeto demonstra todo o pipeline de data science, desde a análise exploratória até o modelo preditivo.



## Problema de Negócio



Prever preços de propriedades residenciais em Ames, Iowa para auxiliar proprietários, compradores e corretores na tomada de decisões informadas sobre precificação.



Resultados Principais

R² Score: 0.79



RMSE: $38.014



MAE: $25.127



## Insights Principais



OverallQual é o fator mais importante (correlação de 0.79)



GrLivArea mostra forte relação positiva com o preço



GarageCars impacta significativamente o valor da propriedade



TotalBsmtSF consistentemente agrega valor aos imóveis



## Tecnologias Utilizadas



Python - Análise de dados e modelagem



Pandas \& NumPy - Manipulação de dados



Scikit-learn - Machine Learning



Matplotlib \& Seaborn - Visualização de dados



## Como Executar



#### Pré-requisitos





pip install -r requirements.txt



#### Executar a Análise



python Analise.ipynb



#### Estrutura do Projeto





house-price-prediction-ml/

├── Analise.ipynb

├── requirements.txt

├── README.md

└── .gitignore



#### Metodologia



Análise Exploratória - Análise de correlação e visualização



Seleção de Features - Identificação das 4 melhores variáveis preditivas



Treinamento do Modelo - Regressão linear com padronização



Avaliação - Métricas abrangentes e análise de resíduos



#### Dataset



Fonte: Kaggle House Prices Competition



Amostras: 1.460 propriedades residenciais



Período: Transações de 2006-2010



#### Autor

Matheus Beuren Carvalho



