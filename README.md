# Análise Exploratória de Dados e PCA — Wine Dataset

Projeto desenvolvido para a disciplina **Introdução ao Aprendizado de Máquina (ENGG67)** do Departamento de Engenharia Elétrica e de Computação da **Universidade Federal da Bahia (UFBA)**, ministrada pelo Prof. Antônio C. L. Fernandes Jr.

O objetivo do trabalho é aplicar técnicas de Análise Exploratória de Dados (EDA), pré-processamento e redução de dimensionalidade com Análise de Componentes Principais (PCA) sobre a base de dados **Wine**, acompanhadas de análise crítica dos resultados obtidos.

---

## Conjunto de Dados

- **Nome:** Wine Dataset
- **Fonte:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/109/wine)
- **Descrição:** Resultados de análises químicas de vinhos produzidos na mesma região da Itália, derivados de três cultivares diferentes (classes alvo), descritos por 13 atributos físico-químicos contínuos.

---

## Etapas Desenvolvidas

1. **Caracterização do Dataset:** identificação do caráter multivariado, quantidade de atributos preditivos e atributo alvo, além da classificação quanto ao tipo e escala de medição.
2. **Balanceamento e Estatística Descritiva:** avaliação da distribuição das classes e cálculo de medidas univariadas (frequência, moda, média, mediana, desvio-padrão, Q1, Q3, obliquidade e curtose).
3. **Qualidade dos Dados:** verificação de incompletude (valores ausentes), inconsistências, redundâncias e presença de ruído.
4. **Análise Multivariada:** cálculo e interpretação das matrizes de covariância e correlação entre os atributos quantitativos.
5. **Detecção de Outliers:** construção e análise de *boxplots* para os atributos preditivos.
6. **Distribuição dos Atributos:** plotagem de histogramas comparados às estatísticas descritivas, considerando a separação por classes.
7. **Transformação de Dados:** aplicação de pré-processamento/padronização consistente com as características da base.
8. **Redução de Dimensionalidade (PCA):** projeção dos dados no espaço de componentes principais e visualização gráfica da separabilidade entre as classes.

---

## Tecnologias Utilizadas

- **Python 3**
- **Jupyter Notebook** (Google Colab / VS Code)
- **Pandas** e **NumPy** — manipulação e cálculos estatísticos
- **Matplotlib** e **Seaborn** — visualização de dados
- **Scikit-learn** — pré-processamento e PCA

---

## Estrutura do Repositório

```text
.
├── SEU_ARQUIVO.ipynb   # Notebook completo com código, gráficos e análises críticas
├── .gitignore
└── README.md
```

---

## Como Executar

1. Clone o repositório:
   ```bash
   git clone [https://github.com/dev-andrecaldas/analysis_data_set_wine.git](https://github.com/dev-andrecaldas/analysis_data_set_wine.git)
   cd analysis_data_set_wine
   ```
2. Crie e ative um ambiente virtual (opcional):
   ```bash
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
3. Instale as dependências:
   ```bash
   pip install jupyter pandas numpy matplotlib seaborn scikit-learn ucimlrepo
   ```
4. Abra o arquivo `.ipynb` no **VS Code** (com a extensão Jupyter) ou carregue diretamente no **Google Colab**.

---

## Autor

- **André da Silva Caldas Chagas** — [GitHub](https://github.com/dev-andrecaldas)
