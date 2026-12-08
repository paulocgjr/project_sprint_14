# Projeto da Sprint 14 — Aprendizado Automático para Textos (Film Junky Union, resenhas IMDB)

Projeto do bootcamp de Cientista de Dados da TripleTen.

## O projeto

Desenvolver um sistema para filtrar e categorizar resenhas de filmes: treinar um modelo para detectar automaticamente resenhas negativas, classificando as resenhas do IMDB como positivas ou negativas, com F1 de pelo menos 0,85.

Dados: `imdb_reviews.tsv` (texto da resenha e polaridade) — disponível no repositório como `imdb_reviews.tsv.gz` (compactado; descompacte antes de usar ou leia direto com `pd.read_csv('imdb_reviews.tsv.gz', sep='\t')`).

## O que foi feito

1. Carregamento e pré-processamento dos dados.
2. Análise exploratória e conclusão sobre o desequilíbrio de classe.
3. Transformação do texto em vetores (saco de palavras, TF-IDF e lematização).
4. Treinamento de pelo menos 3 modelos diferentes e teste no conjunto de teste.
5. Classificação de resenhas escritas à mão com todos os modelos e comparação dos resultados.

## Resultado

Projeto aprovado na revisão. F1 no conjunto de teste: 0,88 (NLTK + TF-IDF + Regressão Logística), 0,8788 (spaCy + TF-IDF + Regressão Logística) e 0,8573 (LGBM) — todos acima da meta de 0,85. Tecnologias: Python, pandas, scikit-learn, NLTK, spaCy, LightGBM, Jupyter Notebook.
