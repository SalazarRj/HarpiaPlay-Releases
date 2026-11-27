# 🦅 HarpiaPlay — Catálogo, Releases & Automação

Repositório público de distribuição de APKs, catálogo pré-indexado (`catalog.db.gz`, `instant_bundle.json`, `live_ready.m3u`, `epg.xml.gz`) e automações de atualização contínua do **HarpiaPlay**.

## Automações Incluídas (Minutos Ilimitados)

- **Construtor de Catálogo (`update-catalog.yml`):** valida canais ao vivo, monta `catalog.db.gz` e `instant_bundle.json` ordenados por ano real e volume (com **Doramas** em 1º, **Ficção Científica** em 2º e **Kids** preservado com subcategorias).
- **Sentinela de Canais (`channel-sentinel.yml`):** deduplica canais e faz hot-swap automático de backups online.
- **Curador YouTube (`youtube-curator.yml`):** importa fontes, desenhos Kids e séries com filtro anti-Shorts gratuito.
- **Classificador Noturno TMDB (`catalog-genre-classifier.yml`):** classifica 400 filmes/noite para zerar `Outros`.
- **Testador de Vitrine VOD (`vod-vitrine-check.yml`):** valida links da Home e Kids e oculta URLs mortas.
- **Guia EPG Brasil (`update-epg.yml`)** e **Central de Jogos ao Vivo (`match-channel-linker.yml`)**.
- **Migração 1-Clique (`migrate-catalog-from-old.yml`):** copia a pasta `catalog/` de `SalazarRj/TvAbertaBrasil-Releases` atualizando URLs automaticamente.
