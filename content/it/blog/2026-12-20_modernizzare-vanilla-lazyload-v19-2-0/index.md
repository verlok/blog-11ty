---
title: "Ho finalmente modernizzato il codice di vanilla-lazyload"
description: "Dopo anni di rinvii ho finalmente dato una ripulita a vanilla-lazyload: codice ES6, test con Vitest e Playwright, documentazione sincera e rilasci automatici."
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
	<figcaption>Una bella svecchiata per vanilla-lazyload.</figcaption>
</figure>

La mia libreria open source [vanilla-lazyload](https://github.com/verlok/vanilla-lazyload) ha sempre meno senso di esistere, ma c'è ancora qualche corner case per cui fa il suo. Continuo a ricevere qualche issue, qualche pull request (principalmente da Dependabot ^_^ ma non solo), e la libreria continua ad avere il suo **miliardino di download mensili su jsDelivr** e quei **70.000 download settimanali su npm**. Ci stava quindi una bella svecchiata.

Il problema è che aprire quel repository era diventato come fare un salto nel passato. Attorno al codice si erano accumulati anni di vecchi strumenti (Babel, Jest, persino residui di Bower), i rilasci erano ancora completamente manuali e la documentazione in alcuni punti sembrava scritta prima dell'arrivo del lazy loading nativo. Rimandavo questa pulizia da parecchio tempo, perché non era mai abbastanza stimolante da dedicarci un intero weekend. Lavorarci insieme a **Gemini Neon in Antigravity** mi ha finalmente dato la spinta per chiuderla.

## Lasciarsi alle spalle il vecchio JavaScript

Quando una libreria ha più di dieci anni sulle spalle, i fossili si accumulano ovunque: moduli AMD, polyfill di Babel per `Object.assign()`, workaround per vecchie versioni di Chromium e abitudini pre-ES6 che all'epoca avevano perfettamente senso.

L'obiettivo era portare il codice interno nel JavaScript moderno senza toccare le API pubbliche da cui dipendono ancora tantissimi siti. `LazyLoad` è ora una vera classe ES6 al posto del vecchio costruttore con metodi sul prototype e, invece di appendere la proprietà `llEvLisnrs` direttamente ai nodi DOM, gli event listener sono gestiti in una `WeakMap`. Il pacchetto distribuisce anche veri moduli ES6 con tree-shaking insieme ai bundle IIFE e UMD, mentre AMD è sparito definitivamente.

Già che avevo le mani in pasta, ho tolto di mezzo anche un paio di spigoli che si trascinavano da tempo: `destroy()` ora fa una pulizia completa senza rompersi se viene richiamato su un'istanza già distrutta, i contatori di caricamento si comportano bene anche con `loading="lazy"` nativo e tutta la logica di ripristino degli attributi (compreso `restore_on_error`) sta finalmente in un solo posto, dentro `restoreAttributes.js`. Ho anche riallineato le definizioni TypeScript in `typings/lazyload.d.ts` al comportamento reale della libreria, sistemando opzioni nullable, parametri opzionali e chiarendo che `data-bg` e `data-bg-hidpi` vogliono un URL diretto senza `url(...)`.

## Test di cui mi posso davvero fidare

Sostituire Babel, Jest e le tracce di Bower con Rollup, ESLint con flat config, Prettier e **Vitest** ha già reso il progetto molto più piacevole da aprire. E nonostante tutta la riscrittura, `dist/lazyload.min.js` resta intorno ai 2.9 kB gzipped.

Quello che mi ha dato davvero tranquillità, però, sono i test end-to-end. Testare bene una libreria di lazy loading è sempre stato scomodo, perché tutto ruota attorno a `IntersectionObserver`, allo scroll e alla viewport, cose che gli unit test riescono a simulare solo fino a un certo punto. Oltre ai 114 unit test in Vitest, ho messo in piedi una suite **Playwright** da 190 test che girano direttamente sulle demo reali in `/demos/` attraverso Chromium, Firefox, WebKit, Mobile Chrome e Mobile Safari. Vedere le demo vere scorrere e caricare su tutti e cinque i profili browser prima di pubblicare toglie un bel po' di ansia.

## Essere sinceri su quando serve ancora

Qualche anno fa mi ero già chiesto su questo blog se [abbiamo ancora bisogno delle librerie di lazy loading e di `data-src`](/it/blog/do-we-still-need-lazy-loading-libraries-data-src/). Volevo che il `README.md` del repository ([#548](https://github.com/verlok/vanilla-lazyload/issues/548)) fosse altrettanto diretto, così ci ho rimesso mano e ho aggiunto la sezione **"Lazy anything"** ([#547](https://github.com/verlok/vanilla-lazyload/issues/547)).

Se oggi devi fare lazy loading di normali `<img>` e `<iframe>`, ti basta `loading="lazy"` nativo e non hai bisogno della mia libreria. `vanilla-lazyload` continua invece ad avere senso per tutto ciò che il lazy loading nativo non copre: immagini di sfondo CSS (`data-bg`, `data-bg-multi`), elementi `<video>`, l'annullamento dei download quando un elemento esce dalla viewport (`cancel_on_exit`), soglie o container di scroll personalizzati e quei casi in cui servono callback o classi CSS per gestire caricamento ed errori.

## Mai più un rilascio a mano

A dirla tutta, uno dei motivi principali per cui i piccoli progetti open source finiscono a prendere polvere è la fatica del rilascio. Controllare che il numero di versione coincida in diversi file, lanciare build e test a mano, zippare `dist/`, litigare con la policy 2FA di npm o con i token `NPM_TOKEN`, copiare le note nella Release su GitHub e ricordarsi di aggiornare le demo trasforma anche un fix di una riga in una seccatura.

Ora `.github/workflows/release.yml` fa tutto in automatico appena faccio push di un tag `v*.*.*`. Verifica che la versione sia allineata tra `package.json`, `package-lock.json`, `README.md` e `CHANGELOG.md`, lancia lint, build, Vitest e Playwright, pubblica su npm con OIDC Trusted Publishing e `--provenance` (niente token salvati nei secret e nessun attrito con la 2FA), apre la Release su GitHub estraendo le note da `CHANGELOG.md` con lo zip di `dist/` e aggiorna le demo su GitHub Pages. Ho anche lasciato una skill locale in `.agents/skills/release/SKILL.md`, così tra sei mesi non dovrò ricordarmi a memoria i passaggi.

## Ne è valsa la pena

La nuova pipeline è andata liscia al primo giro e la versione 19.2.0 è online (qui c'è il [workflow run su GitHub Actions](https://github.com/verlok/vanilla-lazyload/actions/runs/50473899651)). Affrontare questo tipo di manutenzione rimandata da anni insieme a Gemini Neon in Antigravity ha trasformato una seccatura in un lavoro veloce e davvero soddisfacente. Come sempre, trovi il codice su [GitHub](https://github.com/verlok/vanilla-lazyload) e il pacchetto su [npm](https://www.npmjs.com/package/vanilla-lazyload).
