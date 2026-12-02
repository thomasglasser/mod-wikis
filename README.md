# Mineraculous Web Wiki

The official, automatically generated web wiki for **Mineraculous** and its expansions, rendering in-game **Modonomicon** documentation in a fast, searchable browser interface.

[![Available on GitHub](https://rawcdn.githack.com/intergrav/devins-badges/1aec26abb75544baec37249f42008b2fcc0e731f/assets/cozy/available/github_vector.svg)](https://github.com/thomasglasser/mod-wikis)
[![Read the Documentation](https://rawcdn.githack.com/intergrav/devins-badges/1aec26abb75544baec37249f42008b2fcc0e731f/assets/cozy/documentation/ghpages_vector.svg)](https://mineraculous.wiki.thomasglasser.dev/)
[![Discord](https://rawcdn.githack.com/intergrav/devins-badges/1aec26abb75544baec37249f42008b2fcc0e731f/assets/cozy/social/discord-singular_vector.svg)](https://discord.gg/Vd6yX2ngWX)

---

## 📁 Repository Overview

```
mod-wikis/
├── scripts/
│   └── package-zips.js             # Packages Modonomicon data, lang files, & textures into static/*.zip
├── src/
│   ├── lib/
│   │   ├── components/
│   │   │   ├── addonMenu/          # Addon toggle menu & selection modal
│   │   │   ├── header/             # Top navigation header bar
│   │   │   ├── modonomicon/        # Page & recipe renderers (Text, Spotlight, Image, Crafting, Custom)
│   │   │   ├── navigation/         # Category & entry sidebar navigation
│   │   │   └── search/             # Fuzzy search dropdown & smart search UI
│   │   ├── setup/                  # Zip unpacking, Modonomicon parsing, & store initialization
│   │   ├── stores/                 # Svelte stores (addons, files, languages, search, UI state)
│   │   └── utils/
│   │       └── modInformations.ts  # Registered mod/addon metadata, version, & file predicates
│   └── routes/                     # SvelteKit pages (+page.svelte, category/, entry/)
├── static/
│   ├── mineraculous.zip            # Packaged Mineraculous wiki data, lang, & textures
│   ├── mineraculouskamikotizations.zip # Packaged Kamikotizations expansion wiki data
│   └── minecraft/                  # Vanilla fallback lang files & item textures
├── tests-e2e/                      # Playwright end-to-end tests
├── package.json                    # Dependencies and npm scripts
└── svelte.config.js                # SvelteKit configuration (Vercel Node 22 adapter)
```

---

## 🛠 Features

* **Automated Modonomicon Rendering**: Parses Modonomicon book categories, entries, formatted text, spotlight pages, images, and shaped/shapeless crafting recipes directly from mod assets and datagen outputs.
* **Addon Integration**: Supports toggling official expansions (such as **Mineraculous Expansion: Kamikotizations**) to browse combined documentation seamlessly.
* **Fuzzy Search & Localization**: Includes client-side `fast-fuzzy` search across categories and entries, plus multi-language support backed by mod and vanilla language files.
* **Static Zip Packaging**: Bundles generated wiki JSONs, translations, and textures from local mod checkouts via `scripts/package-zips.js` with path and structure validation.

---

## 🚀 Development & Setup

### Prerequisites
* [Node.js](https://nodejs.org/) `>=22.x` and `npm`
* *(Optional, for updating wiki data)* Local checkouts of `Mineraculous` and `Mineraculous-Expansion-Kamikotizations`

### Local Development
1. Clone the repository and install dependencies:
   ```bash
   npm install
   ```
2. Start the SvelteKit development server:
   ```bash
   npm run dev
   ```

### Updating Wiki Archives (`package-zips`)
To rebuild `static/mineraculous.zip` and `static/mineraculouskamikotizations.zip` from local mod builds (run `./gradlew runData` in each mod repo first):
```bash
npm run package-zips
```
By default, `scripts/package-zips.js` looks for `../../IdeaProjects/Mineraculous` and `../../IdeaProjects/Mineraculous-Expansion-Kamikotizations` relative to the repository root. You can override these paths with the `MINERACULOUS_DIR` and `EXPANSION_DIR` environment variables.

### Common Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Starts the Vite/SvelteKit development server |
| `npm run build` | Builds the production SvelteKit app |
| `npm run preview` | Previews the production build locally |
| `npm run package-zips` | Packages & validates static mod wiki `.zip` archives |
| `npm run check` | Runs `svelte-kit sync` and `svelte-check` type verification |
| `npm run lint` | Checks formatting and linting (`prettier --check` & `eslint`) |
| `npm run format` | Formats files with Prettier |
| `npm run test` | Runs Vitest unit tests |
| `npm run test:e2e` | Runs Playwright end-to-end tests |

---

## 🔗 Links

* 🌐 [Live Mineraculous Wiki](https://mineraculous.wiki.thomasglasser.dev/)
* 🧱 [Mineraculous](https://github.com/Mineraculous/Mineraculous)
* 🧩 [Addon-MDK](https://github.com/Mineraculous/Addon-MDK)
* 🛠️ [Tommy's JSON Generator](https://github.com/thomasglasser/Tommys-Json-Generator)
* 💬 [Discord Community](https://discord.gg/Vd6yX2ngWX)

---

## 📄 License

Licensed under the [MIT License](LICENSE.md) (originally based on [OnlineWiki](https://github.com/domi1819/OnlineWiki) by Dominik).
