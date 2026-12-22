---
title: "Finalmente ho modernizzato il codice di vanilla-lazyload"
description: "Dopo anni di rinvii ho dato una bella svecchiata a vanilla-lazyload: codice ES6, test con Vitest e Playwright, documentazione aggiornata e rilasci automatici."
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
image_alt: "Illustrazione editoriale che passa da un wireframe a sinistra a una finestra browser moderna con elementi in lazy loading, punteggio di performance 99, badge v19.2.0 e 2.9 kB e i loghi di JavaScript, TypeScript, Vitest, Playwright, Rollup, ESLint, GitHub Actions e npm sulla destra."
---

<figure>
	{% image "cover.jpg", "Illustrazione editoriale che passa da un wireframe a sinistra a una finestra browser moderna con elementi in lazy loading, punteggio di performance 99, badge v19.2.0 e 2.9 kB e i loghi di JavaScript, TypeScript, Vitest, Playwright, Rollup, ESLint, GitHub Actions e npm sulla destra.", [648, 1296], "648px", false %}
	<figcaption>Una bella svecchiata per vanilla-lazyload.</figcaption>
</figure>

La mia libreria open source [vanilla-lazyload](https://github.com/verlok/vanilla-lazyload) ha sempre meno senso di esistere, ma c'è ancora qualche corner case per cui fa il suo. Continuo a ricevere qualche issue, qualche pull request (principalmente da Dependabot ^_^ ma non solo), e la libreria continua ad avere il suo **miliardino di download mensili su jsDelivr** e quei **70.000 download settimanali su npm**. Ci stava quindi una bella svecchiata.

Aprire quel repository, però, era diventato come fare un tuffo nel passato. Nel tempo si erano accumulati vecchi strumenti di build e test (Babel, Jest, persino qualche residuo di Bower), i rilasci erano ancora tutti manuali e certe parti della documentazione sembravano scritte prima ancora che esistesse il lazy loading nativo. Rimandavo questa pulizia da anni, perché non era mai abbastanza stimolante da dedicarci un intero weekend. Farlo insieme a **Gemini Neon in Antigravity** mi ha dato la spinta giusta per togliermi il pensiero.

## Via il vecchio JavaScript

In una libreria con più di dieci anni sulle spalle è inevitabile portarsi dietro parecchi retaggi: moduli AMD, polyfill di Babel per `Object.assign()`, workaround per vecchi bug di Chromium e abitudini pre-ES6 che all'epoca avevano perfettamente senso.

L'obiettivo era riscrivere il codice interno in JavaScript moderno senza rompere le API pubbliche su cui fanno ancora affidamento tantissimi siti. `LazyLoad` ora è una vera classe ES6 al posto del vecchio costruttore con metodi sul `prototype`, e gli event listener vivono in una `WeakMap` invece di essere appesi direttamente ai nodi DOM tramite la proprietà custom `llEvLisnrs`. Oltre ai bundle IIFE e UMD, il pacchetto ora espone veri moduli ES6 compatibili con il tree-shaking, mentre il supporto ad AMD è sparito definitivamente.

Già che c'ero, ho sistemato anche un paio di bug e spigolosità rimaste lì da tempo: `destroy()` ora ripulisce tutto a dovere e non va in errore se viene chiamato su un'istanza già distrutta, i contatori di caricamento funzionano correttamente anche insieme a `loading="lazy"` nativo e tutta la logica di ripristino degli attributi (incluso `restore_on_error`) ora sta in un unico file, `restoreAttributes.js`. Ho anche riallineato i tipi TypeScript in `typings/lazyload.d.ts` al comportamento effettivo della libreria, sistemando opzioni nullable e parametri opzionali e chiarendo che `data-bg` e `data-bg-hidpi` si aspettano un URL diretto, senza `url(...)`.

## Test più affidabili

Sostituire Babel, Jest e i vecchi file di Bower con Rollup, ESLint in flat config, Prettier e **Vitest** ha reso subito il progetto molto più piacevole su cui lavorare. E nonostante tutto il refactoring, `dist/lazyload.min.js` resta intorno ai 2.9 kB gzipped.

A fare davvero la differenza, però, sono i test end-to-end. Testare a fondo una libreria di lazy loading è sempre stato complicato: tutto ruota attorno a `IntersectionObserver`, scroll e viewport, meccanismi che gli unit test riescono a simulare solo fino a un certo punto. Così, accanto ai 114 unit test in Vitest, ho aggiunto una suite **Playwright** da 190 test che gira direttamente sulle pagine reali in `/demos/` su Chromium, Firefox, WebKit, Mobile Chrome e Mobile Safari. Sapere che le demo vere scrollano e caricano correttamente su tutti e cinque i browser prima di ogni rilascio fa lavorare decisamente più tranquilli.

## Casi in cui è ancora utile

Qualche anno fa mi ero già chiesto su questo blog se [abbiamo ancora bisogno delle librerie di lazy loading e di `data-src`](/it/blog/do-we-still-need-lazy-loading-libraries-data-src/). Volevo che anche il `README.md` del repository ([#548](https://github.com/verlok/vanilla-lazyload/issues/548)) fosse altrettanto chiaro, così l'ho rivisto e ho aggiunto la sezione **"Lazy anything"** ([#547](https://github.com/verlok/vanilla-lazyload/issues/547)).

Se oggi ti serve il lazy loading solo per normali `<img>` e `<iframe>`, usa il `loading="lazy"` nativo: della mia libreria non hai bisogno. `vanilla-lazyload` resta utile per tutto quello che il supporto nativo non copre: immagini di sfondo CSS (`data-bg`, `data-bg-multi`), elementi `<video>`, cancellazione dei download in corso quando un elemento esce dalla viewport (`cancel_on_exit`), soglie o container di scroll personalizzati e tutti quei casi in cui ti servono callback o classi CSS per reagire a caricamenti ed errori.

## Addio rilasci manuali

Diciamoci la verità: uno dei motivi principali per cui i piccoli progetti open source finiscono nel dimenticatoio è quanto è noioso fare un rilascio. Controllare che il numero di versione coincida in tutti i file, lanciare build e test a mano, zippare `dist/`, litigare con la 2FA di npm o con i token `NPM_TOKEN`, incollare le note nella Release su GitHub e ricordarsi di aggiornare le demo... basta questo a trasformare anche un fix di una riga in una scocciatura.

Adesso `.github/workflows/release.yml` fa tutto da solo non appena pusho un tag `v*.*.*`: verifica che la versione sia allineata tra `package.json`, `package-lock.json`, `README.md` e `CHANGELOG.md`, esegue lint, build, Vitest e Playwright, pubblica su npm tramite OIDC Trusted Publishing con `--provenance` (niente token nei secret e niente grane con la 2FA), crea la Release su GitHub prendendo le note da `CHANGELOG.md` e allegando lo zip di `dist/`, e infine aggiorna le demo su GitHub Pages. Ho anche aggiunto una skill locale in `.agents/skills/release/SKILL.md`, così tra sei mesi non dovrò ricordarmi a memoria tutta la procedura.

## Sono soddisfazioni!

La nuova pipeline è andata liscia al primo colpo e la versione 19.2.0 è già online (qui trovi il [workflow run su GitHub Actions](https://github.com/verlok/vanilla-lazyload/actions/runs/50473899651)). Smaltire una manutenzione rimandata per anni insieme a Gemini Neon in Antigravity è stato rapido e persino divertente. Come sempre, il codice è su [GitHub](https://github.com/verlok/vanilla-lazyload) e il pacchetto su [npm](https://www.npmjs.com/package/vanilla-lazyload).
