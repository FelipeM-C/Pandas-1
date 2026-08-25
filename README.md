# Introdução a Series com Pandas

Notebook de estudo introdutório sobre a biblioteca [pandas](https://pandas.pydata.org/), focado na estrutura de dados `Series`: criação a partir de listas, arrays NumPy e dicionários, indexação (`loc`/`iloc`), estatísticas descritivas e exportação para Excel.

## Conteúdo

- O que é Pandas (Series vs DataFrame)
- Criando Series a partir de listas, arrays NumPy e dicionários
- Acesso a valores e índices (`loc`, `iloc`, slicing)
- Valor máximo/mínimo (`max`, `min`, `idxmax`, `idxmin`)
- Estatística descritiva (`mean`, `median`, `sum`)
- `head`, `tail`, `sort_index`, `sort_values`
- Exportação para Excel (`to_excel`)
- Dois pequenos desafios práticos com resolução

## Como rodar

1. Clone o repositório:
   ```bash
   git clone <url-do-seu-repositorio>
   cd <nome-do-repositorio>
   ```

2. (Opcional) Crie um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```

3. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

4. Abra o notebook:
   ```bash
   jupyter notebook analise_series_pandas.ipynb
   ```

## Requisitos

- Python 3.10+
- pandas, numpy, openpyxl (para exportar `.xlsx`), jupyter

## Licença

Uso livre para fins de estudo.
