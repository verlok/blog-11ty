---
name: translate-post-en-to-it
description: Automatically localizes a new English blog post into Italian, copying assets and setting up the front matter correctly.
---

When the user requests to translate a new blog post to Italian, or when a new post is added under `content/en/blog/` that is not yet present under `content/it/blog/`:

1. Identify the English post folder name (e.g., `YYYY-MM-DD_en-post-slug`) under `content/en/blog/`.
2. Translate the `en-post-slug` part into a URL-friendly Italian slug (`it-post-slug`) and create the corresponding folder under `content/it/blog/YYYY-MM-DD_it-post-slug/`.
3. Copy all non-markdown files (images, screenshots, slides, etc.) from the English path to the Italian path.
4. Read the file `content/en/blog/<en_folder_name>/index.md`.
5. Localize the front matter (`title`, `description`, `image_alt`) and markdown body into natural, idiomatic Italian (as if originally written in Italian, not translated from English):
   - **Adapt rather than translate literally**: Recast English sentence structures, idioms, and adverb placement into natural Italian matching the blog's friendly, direct, developer-to-developer tone.
   - **Rethink titles and headings from scratch**: Avoid literal calques of English gerunds, infinitives, or word order in `title` and `##`/`###` headings; prefer short, punchy Italian headings. Examples:
     - `"I finally modernized..."` → `"Finalmente ho modernizzato..."` (not `"Ho finalmente modernizzato..."`)
     - `"Tests I can actually trust"` → `"Test più affidabili"` (not `"Test di cui mi posso davvero fidare"`)
     - `"Being honest about when you still need it"` → `"Casi in cui è ancora utile"` (not `"Essere sinceri su quando serve ancora"`)
     - `"Never doing a manual release again"` → `"Addio rilasci manuali"` (not `"Mai più un rilascio a mano"`)
     - `"Worth the cleanup"` → `"Sono soddisfazioni!"` (not `"Ne è valsa la pena"`)
   - **Avoid English calques ("translationese")**: Watch out for literalisms such as *"attraverso [browsers]"* (use *"su"*), *"attrito"* for *"friction"* (use *"grane"*, *"rogne"*, or rephrase), *"documentazione sincera"* for *"honest docs"*, or unnatural adverb positions. Keep established English dev terms where Italian developers naturally use them (`build`, `repository`, `corner case`, `bug`, `tree-shaking`).
   - **Update internal blog links**: Point internal `/en/blog/...` links to their `/it/blog/...` equivalent when it exists.
   - Keep shortcode tags and parameters unchanged (e.g., `{% image %}`), translating only the alt text inside the shortcode to match `image_alt`.
   - Always enclose the YAML front matter `title` and `description` fields in double quotes (`"`) to prevent syntax errors with colons (`:`).
   - Ensure `translationKey` (e.g., `"YYYY-MM-DD_topic-identifier"`) is included in the front matter to link localized URL versions across languages.
6. Write the translated post to `content/it/blog/<it_folder_name>/index.md`.
7. Run `npm run build` to verify that the build succeeds.
