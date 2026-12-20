---
title: "Come ho modernizzato vanilla-lazyload fino alla 19.2.0"
description: "Dalla 19.0 alla 19.2.0 con Gemini Neon in Antigravity: codice ES6, WeakMap, Vitest, Playwright, sezione Lazy anything e rilasci automatici con npm OIDC."
date: 2026-12-20
tags:
  - vanilla-lazyload
  - lazy loading
  - web performance
  - open source
  - ai
layout: layouts/post.njk
translationKey: "2026-12-20_modernizing-vanilla-lazyload-v19-2-0"
image: ./cover.jpg
image_alt: "Illustrazione editoriale luminosa che passa da un wireframe a sinistra a una finestra browser moderna con viewport in lazy loading, indicatore di performance 99, badge v19.2.0 e 2.9 kB e i loghi di JavaScript, TypeScript, Vitest, Playwright, Rollup, ESLint, GitHub Actions e npm sulla destra."
---

<figure>
	{% image "cover.jpg", "Illustrazione editoriale luminosa che passa da un wireframe a sinistra a una finestra browser moderna con viewport in lazy loading, indicatore di performance 99, badge v19.2.0 e 2.9 kB e i loghi di JavaScript, TypeScript, Vitest, Playwright, Rollup, ESLint, GitHub Actions e npm sulla destra.", [648, 1296], "648px", false %}
	<figcaption>Il restyling di vanilla-lazyload per la 19.2.0.</figcaption>
</figure>

La mia libreria open source [vanilla-lazyload](https://github.com/verlok/vanilla-lazyload) ha sempre meno senso di esistere, ma c'è ancora qualche corner case per cui fa il suo. Continuo a ricevere qualche issue, qualche pull request (principalmente da Dependabot ^_^ ma non solo), e la libreria continua ad avere il suo **miliardino di download mensili su jsDelivr** e quei **70.000 download settimanali su npm**. Ci stava quindi una bella svecchiata.

Negli anni attorno al codice si erano accumulati vecchi strumenti come Babel, Jest e tracce di Bower, oltre a script di rilascio manuali e una documentazione un po' datata. Con l'aiuto di **Gemini Neon in Antigravity** ho completato la modernizzazione iniziata con la 19.0.0 e ho rilasciato la versione 19.2.0.

## Dalla 19.0.0 alla 19.2.0

Il lavoro sulla v19 era iniziato già da qualche mese, un passo alla volta:

* Nuovo setup Rollup, moduli ES6 (ESM) con tree-shaking, demo ESM (`demos/esm.html`) e rimozione del vecchio modulo AMD con le relative demo (19.0.0).
* Fix di compatibilità per i bundler (#609), rimozione del polyfill Babel per `Object.assign()` (#611) e pulizia dei file nel pacchetto npm (19.0.1–19.0.5).
* Primi test end-to-end cross-browser (19.1.0).
* Rimozione del codice legacy per `image-set` sui vecchi Chromium, fix sull'unobserve per `data-bg-multi` e `data-bg-set` con `unobserve_completed` attivo (#651), bundle distribuiti in ES2015 e inclusione di `CHANGELOG.md` nel pacchetto (19.1.1–19.1.4).
* Refactoring interno del codice, nuovi tipi TypeScript, toolchain e test aggiornati, documentazione rivista e rilasci automatizzati (19.2.0).

## Codice e tipi TypeScript nella 19.2.0

Nella 19.2.0 ho ripulito il codice interno lasciando intatte le API pubbliche. `LazyLoad` è ora una vera classe ES6, con costruttore, metodi d'istanza e i metodi statici `LazyLoad.load` e `LazyLoad.resetStatus`. Al posto della vecchia proprietà `llEvLisnrs` appesa ai nodi DOM, gli event listener vengono ora gestiti con una `WeakMap`.

Ho anche sistemato alcuni dettagli che si trascinavano da tempo: `destroy()` ora fa un cleanup completo e protegge da eventuali chiamate su istanze già distrutte, i contatori di caricamento funzionano correttamente anche con `loading="lazy"` nativo e tutta la logica di ripristino degli attributi (incluso `restore_on_error`) è stata riunita in `restoreAttributes.js`.

In parallelo ho aggiornato le definizioni TypeScript in `typings/lazyload.d.ts`, introducendo il tipo `LazyLoadElements`, rendendo nullable `container` e `thresholds`, rendendo opzionale `settings` in `LazyLoad.load` e aggiungendo il parametro `elements` a `loadAll`. Ne ho approfittato anche per chiarire che `data-bg` e `data-bg-hidpi` vogliono l'URL diretto, senza `url(...)`.

## Build, linting e test

Ho tolto di mezzo Babel, Jest e i residui di Bower, passando a uno stack attuale. Gli unit test ora girano su **Vitest** (17 file, 114 test), mentre per gli E2E ho messo in piedi una suite **Playwright** da 190 test eseguiti sulle demo reali in `/demos/` attraverso 5 browser e profili: Chromium, Firefox, WebKit, Mobile Chrome e Mobile Safari. Con una libreria che dipende da `IntersectionObserver`, scroll e viewport, testare direttamente le demo su tutti i motori prima di rilasciare dà tutta un'altra sicurezza.

Lato build e qualità del codice ho aggiornato a ESLint 10 (con flat config), Prettier 3 e Rollup 4 per i bundle IIFE, UMD ed ESM. Nonostante tutto, `dist/lazyload.min.js` resta intorno ai 2.9 kB gzipped.

## README aggiornato e sezione "Lazy anything"

Qualche anno fa mi ero già chiesto su questo blog se [abbiamo ancora bisogno delle librerie di lazy loading e di `data-src`](/it/blog/do-we-still-need-lazy-loading-libraries-data-src/). Ho rimesso mano al `README.md` ([#548](https://github.com/verlok/vanilla-lazyload/issues/548)) e aggiunto la sezione **"Lazy anything"** ([#547](https://github.com/verlok/vanilla-lazyload/issues/547)) proprio per spiegare bene quando serve la libreria e quando no.

Per immagini `<img>` e `<iframe>` standard oggi basta `loading="lazy"` nativo. `vanilla-lazyload` continua invece ad avere senso per i background CSS (`data-bg`, `data-bg-multi`), i `<video>`, l'annullamento dei download quando un elemento esce dalla viewport (`cancel_on_exit`), soglie o container di scroll personalizzati, e quando servono callback o classi CSS per gestire caricamento ed errori.

## Rilasci automatici con GitHub Actions e npm OIDC

L'ultima cosa che volevo sistemare era il rilascio, che facevo ancora a mano. Ho aggiunto `.github/workflows/release.yml`: si avvia al push di un tag `v*.*.*` ed esegue quattro job in sequenza.

Il primo (`verify`) controlla che la versione del tag coincida con `package.json`, `package-lock.json`, `README.md` e `CHANGELOG.md`, poi lancia lint, build, Vitest e Playwright. Se passa tutto, `publish-npm` pubblica il pacchetto con **npm OIDC Trusted Publishing** e `--provenance`: niente più `NPM_TOKEN` nei secrets di GitHub e nessun attrito con la policy 2FA restrittiva di npmjs.com. Poi `github-release` estrae le note da `CHANGELOG.md`, crea lo zip di `dist/` e apre la Release su GitHub. Infine `deploy-pages` aggiorna le demo su GitHub Pages via GitHub Actions (Jekyll + `demos/` + `dist/`): per farlo girare sui tag è bastato aggiungere `v*.*.*` nelle environment protection rules di `github-pages`.

Per i prossimi rilasci ho preparato anche una skill locale in `.agents/skills/release/SKILL.md` che mi guida passo dopo passo.

## La 19.2.0 è online

La nuova pipeline è andata liscia al primo giro e la 19.2.0 è pubblicata (qui trovi il [workflow run su GitHub Actions](https://github.com/verlok/vanilla-lazyload/actions/runs/50473899651)). Rimandavo questa pulizia da parecchio e farla insieme a Gemini Neon in Antigravity mi ha permesso di chiuderla in pochissimo tempo. Il codice è come sempre su [GitHub](https://github.com/verlok/vanilla-lazyload) e il pacchetto su [npm](https://www.npmjs.com/package/vanilla-lazyload).
