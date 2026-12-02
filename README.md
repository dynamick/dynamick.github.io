# dynamick.it — sito personale

Sito statico in Hugo, italiano, pubblicato su GitHub Pages.

## Avvio in locale

```bash
brew install hugo
hugo server
```

Poi apri http://localhost:1313/.

## Struttura

- `content/`: testi e pagine in Markdown (`progetti/` contiene una pagina per progetto)
- `layouts/`: template Hugo (`progetti/` per la sezione progetti)
- `static/css/style.css`: stile unico, con tema chiaro e scuro
- `hugo.toml`: configurazione e menu
- `.github/workflows/hugo.yml`: build e deploy su GitHub Pages

## Aggiungere un progetto

Crea un file in `content/progetti/` con questo front matter:

```yaml
---
title: "Nome progetto"
description: "Una frase di descrizione."
weight: 7
tech: ["Tecnologia"]
links:
  - label: "Demo"
    url: "https://..."
---
```

## Dominio

Il dominio `dynamick.it` non è ancora collegato. Prima del passaggio DNS va deciso cosa fare del blog WordPress attuale (vedi `PIANO.md`). Quando sarà il momento, aggiungi un file `static/CNAME` con `dynamick.it` e configura il dominio nelle impostazioni Pages del repository.
