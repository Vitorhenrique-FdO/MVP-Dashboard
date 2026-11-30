# DASHIDRO · Observatório Hidrológico do Cerrado

Aplicação Streamlit para explorar indicadores hidrológicos das bacias do Cerrado.

## Executar

Ative o ambiente Python do projeto e inicie o Streamlit:

```powershell
.\.venv\Scripts\streamlit.exe run app.py
```

## Estrutura

- `app.py`: identidade global e roteamento das páginas.
- `views/`: painel hidrológico, base/metodologia e contato/equipe.
- `utils/dados.py`: base sintética compartilhada e cache de dados.
- `utils/tema.py`: paleta e identidade visual compartilhada.
- `.streamlit/config.toml`: tema claro e cores do DASHIDRO.

## Dados

Retirados do ANA.
