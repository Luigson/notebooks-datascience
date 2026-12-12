# Ciência de Dados · Notebooks das aulas

Notebooks de estudo da disciplina **IMD1151 – Ciência de Dados** (UFRN), com o professor André Fonseca. Cada aula tem o notebook do professor e uma versão comentada, com as perguntas e o "Para casa" resolvidos, para consulta durante a prática.

> **Autor:** Luigson

## Aulas

| Aula | Tema | Dados usados | O que vem no notebook |
|---|---|---|---|
| 06 | Imputação e normalização de dados | `imoveis_sao_paulo.csv` | Ausência estrutural, imputação (média, mediana, por grupo, moda), MAE, escalonadores (Standard, Robust, MinMax), `log`, Box-Cox, Yeo-Johnson |
| 07 | Inferência estatística | `mtcars`, `imoveis_sao_paulo.csv` (Para casa) | Teste de permutação, *p*-valor, erro-padrão, teste *t*, poder, tamanho do efeito (*d* de Cohen), múltiplos testes |
| 08 | Testes paramétricos | `mtcars`, `sleep`, Titanic, íris, penguins | Normalidade (Q-Q, Shapiro), *t* (uma amostra, Welch, pareado), ANOVA e Tukey, Z de proporções, qui-quadrado |
| 09 | Testes não paramétricos | Exemplo do hospital, `mtcars`, penguins | Postos, Mann-Whitney, δ de Cliff, Wilcoxon, Kruskal-Wallis, Spearman × Pearson |
| 10 | Regressão linear | California Housing | Baseline, MAE/RMSE/R², validação cruzada, teste cego, multicolinearidade, resíduos, Ridge e Lasso |
| 11 | Aprendizado não supervisionado | TCGA-BRCA (expressão gênica) | `StandardScaler`, PCA, UMAP, K-means (inércia e silhueta), ARI, razão d1/d2, árvore substituta, floresta aleatória |

## Organização das pastas

```
aulas/
├── data/                      # CSVs usados nas aulas 
├── notebooks/
├──── Unidade 2
├──── Unidade 3
├── requirementes.txt
```

## Como cada notebook é organizado

1. **Conteúdo da aula**
2. **Perguntas para consolidar**
3. **Para casa**

## Como executar

1. Instale as bibliotecas: `pip install -r requirements.txt`.
2. Coloque os CSVs em `data/`. Os caminhos dentro dos notebooks podem precisar de ajuste (`../data/...` ou o caminho do seu Drive no Colab).
3. Use **Reiniciar kernel e executar tudo** antes de considerar o notebook pronto, como o professor pede.

No **Colab**, suba os CSVs para o Drive, monte o Drive com `from google.colab import drive; drive.mount('/content/drive')` e use o caminho completo nos `pd.read_csv`.

## Fontes e licença

Material de aula do professor André Fonseca (UFRN). Os dados seguem as licenças de suas fontes originais.
