# DASHIDRO · Observatório Hidrológico do Cerrado

Aplicação Streamlit para explorar indicadores hidrológicos das bacias do Cerrado.

## Executar

Ative o ambiente Python do projeto e inicie o Streamlit:

```powershell
.\.venv\Scripts\streamlit.exe run app.py
```

## Estrutura

- `app.py`: configuração geral e navegação entre páginas.
- `paginas/`: painel hidrológico, base de dados e metodologia, e contato/equipe.
- `utilitarios/carregamento_dados.py`: carregamento, preparação e cache dos dados.
- `utilitarios/identidade_visual.py`: paleta de cores e estilos compartilhados.
- `dados/processados/`: conjuntos de dados preparados para a aplicação.
- `dados/originais/`: arquivos de origem usados como alternativa de carregamento.
- `imagens/logotipo_dashidro.png`: logotipo exibido na navegação.
- `.streamlit/config.toml`: tema claro e cores do DASHIDRO.

## Dados

O painel utiliza dados climatológicos das estações pluviométricas do Cerrado,
organizados em `dados/processados/` e `dados/originais/`.
