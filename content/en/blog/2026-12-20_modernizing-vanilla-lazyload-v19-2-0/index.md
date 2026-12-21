---
title: "I finally modernized the code of vanilla-lazyload"
description: "After years of putting it off, I finally refreshed vanilla-lazyload: modern ES6 code, Vitest and Playwright tests, honest docs, and automated releases."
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
	<figcaption>A long-overdue refresh for vanilla-lazyload.</figcaption>
</figure>

My open-source library [vanilla-lazyload](https://github.com/verlok/vanilla-lazyload) has less and less reason to exist, yet there are still a few corner cases where it does its job. I still get the occasional issue and pull request (mostly from Dependabot ^_^, though not only), and the library keeps pulling in its **roughly one billion monthly requests on jsDelivr** along with **70,000 weekly downloads on npm**. So it definitely deserved a nice refresh.

The problem was that opening the repo had started to feel like stepping into a time capsule. Years of old tooling had piled up around the codebase (Babel, Jest, even lingering traces of Bower), releases were still completely manual, and parts of the documentation still read like native lazy loading didn't exist yet. I had been putting off a proper cleanup for ages because it was never exciting enough to spend a whole weekend on. Pairing with **Gemini Neon in Antigravity** finally gave me the push to get it all done.

## Leaving old JavaScript behind

When a library has been around for more than a decade, fossils accumulate everywhere. You find old AMD wrappers, Babel polyfills for `Object.assign()`, workarounds for long-gone Chromium quirks, and pre-ES6 habits that made sense back in the day.

My goal was to bring the internals into modern JavaScript without breaking the public API that so many sites still depend on. `LazyLoad` is now a proper ES6 class instead of a constructor-and-prototype setup, and instead of attaching a custom `llEvLisnrs` property directly to DOM nodes, event listeners live cleanly inside a `WeakMap`. The package also ships real ES modules with tree-shaking alongside the IIFE and UMD bundles, with AMD finally gone for good.

While my hands were already in the code, I also cleared out a few bugs and rough edges that had been sitting there for a while. Calling `destroy()` now cleans up everything properly and won't choke if called on an already-destroyed instance, loading counters stay accurate when paired with native `loading="lazy"`, and all the attribute restoration logic (including `restore_on_error`) now lives in one place inside `restoreAttributes.js`. I also brought the TypeScript definitions in `typings/lazyload.d.ts` back in line with how the library actually behaves, fixing nullable options, optional parameters, and clarifying that `data-bg` and `data-bg-hidpi` expect a plain URL rather than `url(...)`.

## Tests I can actually trust

Replacing Babel, Jest, and those Bower remnants with Rollup, ESLint flat config, Prettier, and **Vitest** already made the project much nicer to work on. Even after all the refactoring, `dist/lazyload.min.js` still sits right around 2.9 kB gzipped.

What really changed my confidence, though, is end-to-end testing. Testing a lazy-loading library properly has always been awkward, because everything hinges on `IntersectionObserver`, scroll behavior, and viewport timing, which unit tests can only simulate up to a point. Alongside the 114 unit tests in Vitest, I set up a **Playwright** suite of 190 tests that runs directly against the real pages in `/demos/` across Chromium, Firefox, WebKit, Mobile Chrome, and Mobile Safari. Seeing the actual demos scroll and load across all five browser profiles before shipping takes away a lot of guesswork.

## Being honest about when you still need it

A few years ago I wrote a post here asking [whether we still need lazy loading libraries and `data-src`](/en/blog/do-we-still-need-lazy-loading-libraries-data-src/). I wanted the repository's own `README.md` ([#548](https://github.com/verlok/vanilla-lazyload/issues/548)) to be just as straightforward, so I reworked it and added a **"Lazy anything"** section ([#547](https://github.com/verlok/vanilla-lazyload/issues/547)).

If you only need to lazy-load regular `<img>` and `<iframe>` tags today, native `loading="lazy"` is enough and you don't need my library. Where `vanilla-lazyload` still earns its keep is everything native lazy loading doesn't cover: CSS background images (`data-bg`, `data-bg-multi`), `<video>` elements, canceling in-flight downloads when an element leaves the viewport (`cancel_on_exit`), custom thresholds or scroll containers, and situations where you need callbacks or CSS classes to react to loading and error states.

## Never doing a manual release again

Honestly, one of the biggest reasons small open-source projects stall is release friction. Having to verify version strings across several files, run builds and tests by hand, zip `dist/`, fight npm's 2FA policy or rotate `NPM_TOKEN` secrets, paste notes into a GitHub Release, and remember to redeploy the demos turns even a one-line fix into a chore.

Now `.github/workflows/release.yml` handles the whole thing as soon as I push a `v*.*.*` tag. It checks that the version matches across `package.json`, `package-lock.json`, `README.md`, and `CHANGELOG.md`, runs lint, build, Vitest, and Playwright, publishes to npm using OIDC Trusted Publishing with `--provenance` (no stored npm tokens, no 2FA friction), creates the GitHub Release from `CHANGELOG.md` with the zipped `dist/` folder, and updates the live demos on GitHub Pages. I also added a local skill in `.agents/skills/release/SKILL.md` so future-me doesn't have to remember the release checklist six months from now.

## Worth the cleanup

The new pipeline went through smoothly on the first try, and version 19.2.0 is now live (here is the [GitHub Actions run](https://github.com/verlok/vanilla-lazyload/actions/runs/50473899651)). Doing this kind of long-overdue maintenance with Gemini Neon in Antigravity turned a chore I had been dreading into something quick and genuinely satisfying. As always, the code is on [GitHub](https://github.com/verlok/vanilla-lazyload) and the package is on [npm](https://www.npmjs.com/package/vanilla-lazyload).
