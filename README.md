# Streamlit com Arquivo CSV

Este repositório contém um pequeno aplicativo Streamlit que carrega e exibe dados de um arquivo CSV localizado em `src/arquivo_dados.csv`.

## Visão geral

- Arquivo principal do app: `src/app.py`
- Dados de exemplo: `src/arquivo_dados.csv`

O objetivo é demonstrar como usar o Streamlit para visualizar e interagir com um conjunto de dados CSV de forma simples.

## Requisitos

- Python 3.8+ (recomendado)
- pip

## Instalação rápida

1. (Opcional) Crie e ative um ambiente virtual:

```bash
python -m venv .venv
source .venv/bin/activate
```

2. Instale as dependências necessárias:

```bash
pip install streamlit pandas
```

Se você quiser travar dependências, gere um `requirements.txt` com:

```bash
pip freeze > requirements.txt
```

## Executando o aplicativo

No diretório raiz do repositório, rode:

```bash
streamlit run src/app.py
```

Isso abrirá o app no navegador (normalmente em `http://localhost:8501`).

## Estrutura do projeto

```
src/
  app.py            # Aplicativo Streamlit
  arquivo_dados.csv # Exemplo de dados CSV
```

## Dicas

- Se o arquivo CSV for grande, considere usar `pandas.read_csv(..., chunksize=...)` para leitura em pedaços.
- Garanta que o `app.py` aponte para o caminho correto do CSV (relativo ou absoluto).

## Contribuições

Contribuições são bem-vindas. Abra uma issue ou envie um pull request com melhorias, correções ou novas funcionalidades.

## Licença

Adicione aqui a licença do projeto, por exemplo `MIT` ou outra de sua escolha.
