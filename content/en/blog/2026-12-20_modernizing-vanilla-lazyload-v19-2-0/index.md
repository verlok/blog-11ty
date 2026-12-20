---
title: "How I Modernized vanilla-lazyload Through v19.2.0"
description: "From 19.0 to 19.2.0 with Gemini Neon in Antigravity: ES6 class, WeakMap, Vitest, Playwright, the Lazy anything section, and automated npm OIDC releases."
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
image_alt: "Bright editorial illustration transitioning from a left-hand wireframe blueprint into a modern browser viewport with lazy-loaded cards, a green 99 performance gauge, v19.2.0 and 2.9 kB badges, and the logos of JavaScript, TypeScript, Vitest, Playwright, Rollup, ESLint, GitHub Actions, and npm on the right."
---

<figure>
	{% image "cover.jpg", "Bright editorial illustration transitioning from a left-hand wireframe blueprint into a modern browser viewport with lazy-loaded cards, a green 99 performance gauge, v19.2.0 and 2.9 kB badges, and the logos of JavaScript, TypeScript, Vitest, Playwright, Rollup, ESLint, GitHub Actions, and npm on the right.", [648, 1296], "648px", false %}
	<figcaption>Giving vanilla-lazyload a modern refresh for v19.2.0.</figcaption>
</figure>

My open-source library [vanilla-lazyload](https://github.com/verlok/vanilla-lazyload) has less and less reason to exist, yet there are still a few corner cases where it does its job. I still get the occasional issue and pull request (mostly from Dependabot ^_^, though not only), and the library keeps pulling in its **roughly one billion monthly requests on jsDelivr** along with **70,000 weekly downloads on npm**. So it definitely deserved a nice refresh.

Over the years, old tools like Babel, Jest, and remnants of Bower had piled up around the codebase, alongside manual release scripts and slightly dated docs. With the help of **Gemini Neon in Antigravity**, I finished the modernization that started with 19.0.0 and shipped version 19.2.0.

## From 19.0.0 to 19.2.0

The v19 work had been moving forward for a while, one step at a time:

* New Rollup setup, ES6 modules (ESM) with tree-shaking, an ESM demo (`demos/esm.html`), and removal of the old AMD module and its demos (19.0.0).
* Bundler compatibility fixes (#609), removal of the Babel polyfill for `Object.assign()` (#611), and npm package file cleanup (19.0.1–19.0.5).
* Initial cross-browser end-to-end tests (19.1.0).
* Removal of legacy `image-set` code for older Chromium versions, unobserve fix for `data-bg-multi` and `data-bg-set` when `unobserve_completed` is enabled (#651), ES2015 bundles, and inclusion of `CHANGELOG.md` in the package (19.1.1–19.1.4).
* Internal code refactoring, improved TypeScript definitions, updated toolchain and test suites, refreshed documentation, and automated releases (19.2.0).

## Code and TypeScript Typings in 19.2.0

In 19.2.0 I cleaned up the internals while keeping the public API unchanged. `LazyLoad` is now a real ES6 class with a constructor, instance methods, and static `LazyLoad.load` and `LazyLoad.resetStatus` methods. Instead of hanging a custom `llEvLisnrs` property on DOM nodes, event listeners are now tracked in a `WeakMap`.

I also fixed a few lingering issues: `destroy()` now performs full cleanup and guards against calls on already-destroyed instances, loading counters behave properly with native `loading="lazy"`, and all attribute restoration logic (including `restore_on_error`) has been unified in `restoreAttributes.js`.

Alongside that, I updated the TypeScript definitions in `typings/lazyload.d.ts`, adding the `LazyLoadElements` type, making `container` and `thresholds` nullable, making `settings` optional in `LazyLoad.load`, and adding the `elements` parameter to `loadAll`. I also clarified that `data-bg` and `data-bg-hidpi` expect a raw URL without `url(...)`.

## Build, Linting, and Tests

I removed Babel, Jest, and the remnants of Bower in favor of a current stack. Unit tests now run on **Vitest** (17 files, 114 tests), and for end-to-end coverage I set up a **Playwright** suite of 190 tests running directly against the real demos in `/demos/` across 5 browsers and profiles: Chromium, Firefox, WebKit, Mobile Chrome, and Mobile Safari. For a library that relies on `IntersectionObserver`, scrolling, and viewport behavior, testing the actual demos across every engine before releasing gives much better confidence.

For bundling and code quality I upgraded to ESLint 10 (with flat config), Prettier 3, and Rollup 4 for the IIFE, UMD, and ESM bundles. Even with all the changes, `dist/lazyload.min.js` still weighs in at around 2.9 kB gzipped.

## Updated README and the "Lazy anything" Section

A few years ago I asked on this blog [whether we still need lazy loading libraries and `data-src`](/en/blog/do-we-still-need-lazy-loading-libraries-data-src/). I reworked `README.md` ([#548](https://github.com/verlok/vanilla-lazyload/issues/548)) and added the **"Lazy anything"** section ([#547](https://github.com/verlok/vanilla-lazyload/issues/547)) to spell out clearly when the library makes sense and when it doesn't.

For standard `<img>` and `<iframe>` elements, native `loading="lazy"` is enough today. `vanilla-lazyload` still makes sense for CSS backgrounds (`data-bg`, `data-bg-multi`), `<video>` elements, canceling downloads when an element leaves the viewport (`cancel_on_exit`), custom thresholds or scroll containers, and whenever you need callbacks or CSS classes for loading and error states.

## Automated Releases with GitHub Actions and npm OIDC

The last thing I wanted to fix was the release process, which I was still doing by hand. I added `.github/workflows/release.yml`, triggered on `v*.*.*` tag pushes, running four jobs in sequence.

First, `verify` checks that the tag version matches `package.json`, `package-lock.json`, `README.md`, and `CHANGELOG.md`, then runs lint, build, Vitest, and Playwright. Once that passes, `publish-npm` publishes the package with **npm OIDC Trusted Publishing** and `--provenance`: no `NPM_TOKEN` stored in GitHub secrets and no friction with npmjs.com's strict 2FA policy. Next, `github-release` pulls the release notes from `CHANGELOG.md`, zips `dist/`, and creates the GitHub Release. Finally, `deploy-pages` updates the demos site on GitHub Pages via GitHub Actions (Jekyll + `demos/` + `dist/`): to let it run on tags, all it took was adding `v*.*.*` to the `github-pages` environment protection rules.

For future releases I also added a local skill in `.agents/skills/release/SKILL.md` to walk through the steps.

## 19.2.0 Is Online

The new pipeline went through smoothly on the first run and 19.2.0 is live (here is the [GitHub Actions workflow run](https://github.com/verlok/vanilla-lazyload/actions/runs/50473899651)). I had been putting this cleanup off for a long time, and doing it with Gemini Neon in Antigravity let me wrap it up quickly. As always, the code is on [GitHub](https://github.com/verlok/vanilla-lazyload) and the package is on [npm](https://www.npmjs.com/package/vanilla-lazyload).
