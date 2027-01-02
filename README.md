# lumine-code.github.io

Website and documentation for the Lumine text editor.

A modern, extensible text editor built on the Pulsar and Atom legacy.

This site documents **[Lumine](https://github.com/lumine-code/lumine)**.

Served via GitHub Pages at **https://lumine-code.github.io**.

## Structure

The layout comes from [Site Kit](https://github.com/lumine-code/site-kit), pinned in `package.json`. Run `npm ci`, edit `site.json` or the HTML fragments in `content/`, then run `npm run build` and `npm run build:check`. Commit the generated pages with their sources. The build reuses the checked-in API data, so it works without an editor checkout. Regenerate those data separately when the editor API changes.

```text
site.json       # product copy, navigation, brand and page definitions
content/        # page-specific HTML for Docs, Packages and Gallery
index.html      # generated landing page
packages.html   # generated page for the live package catalog
api/            # generated API reference and its presentation stylesheet
docs/           # Markdown documentation rendered by docs.html
styles.css      # generated themes, typography, landing page and manual styles
script/site.js  # generated theme switcher and shared keyboard navigation
assets/         # editor logo, icons and local fonts
```

The manual has seven pages in six chapters: Getting started, Workspace, Customization, Packages and themes, Troubleshooting, and Extending Lumine. Detailed guides live in the editor's or owning package's `docs/`. `docs/manifest.json` declares the pages and redirects from retired routes, including heading-specific redirects when a section moved separately.

Run `npm run test:docs` to check navigation, legacy redirects and links in the manual. External GitHub documentation links stay external; relative Markdown links and heading links are routed inside the manual.

The theme button cycles through System, Light and Dark and shows the current preference. System follows live operating-system changes. The browser remembers an explicit choice across pages. Edit shared colors and typography in Site Kit and API-specific presentation in `api/styles.css`. Edit the API markup in `script/generate-api-docs.js`, then regenerate the reference. Run `npm run test:site` to check theme selection, storage fallback and keyboard navigation.

The API search finds classes, methods and properties by name or description. Qualified names such as `TextEditor.getText` work too. Search results open the matching contract, and the index scrolls with the page. The manual provides an on-page contents list and a direct link to each guide's source.

Documentation uses proportional columns and rules spanning the page and its content column. While a guide loads, the current article stays visible and a thin progress bar overlays the header border. Heading links reuse the displayed article. Overview tiles open their referenced API, or the source declaration when no documented API target exists.

The API initializes its route before displaying the reference layout, so opening the page or a direct member link does not briefly show another class. Its initial-state script runs before styles; the router then selects the section, prepares the index and scrolls before revealing the content.

## Regenerating the API reference

Install the website's small documentation toolchain and run the generator:

```sh
npm install
npm run docs:api -- --editor /path/to/lumine
```

The generator uses the canonical JSDoc extractor and source registry from the selected editor checkout, then rewrites `api/index.html` and `api/api.json`. Registered dependency sources are resolved from sibling repositories first and the editor's `node_modules` second, so a full workspace keeps `event-kit` beside `lumine`. `LUMINE_CORE_ROOT` may be set instead of passing `--editor`.

A standalone `/** @category Layout */` comment in a class or object body starts a section for following API members. An `@category` tag inside a member's own JSDoc overrides only that member's category. Place it after the description and other tags, preserving the `@public`, `@status`, blank-line header. Public members cannot appear under a category starting with `Private`.

Run `npm run check:api-docs` and `npm run test:api-extractor` in the editor checkout before regenerating. Public methods need a description and typed parameters, including nested options and callback payloads; asynchronous methods declare their Promise result. Typed properties may omit descriptions when the type already explains them. Use `@throws {ErrorType}` for failure conditions. The reference includes documented class fields, typed failure contracts, section links and a consistent heading hierarchy.

## Package catalog

`packages.html` reads `lumine-code/packages`'s `master/index.json` directly on each visit, with HTTP cache revalidation. Catalog updates need no website rebuild. Both resolved snapshots and source-only entries are supported; source-only entries link to their repository until the catalog supplies metadata. Search covers names, descriptions and keywords, with category and bundled/optional filters saved in the URL. Featured entries lead only an empty search.

The editor's current `master/package.json` supplies dependency origins for bundled classification. If that request fails, the catalog remains usable without distribution labels or filtering. If the catalog itself is unavailable, the page offers a retry and a GitHub link. Install links use `lumine://settings-view/install?source=<encoded-source>` to open the selected repository in the editor’s Install panel; installation is confirmed there. Private maintainer packages remain excluded. `npm run test:site` also checks catalog normalization, safe sources, filtering and shared navigation.

Clicking a package name opens its details without losing list filters or position. The version selector uses the catalog's tags and default branch; changing it updates the README, manifest details and Install URI together. Branch previews follow the branch head, while tagged previews use their recorded commit. Detail links include the source and selected ref in the URL. README HTML is rendered with markdown-it and sanitized with DOMPurify; relative images and links resolve against the selected revision. Browser distributions of those libraries live in `script/vendor/`, with their licenses recorded in `THIRD_PARTY_NOTICES`.

## Screenshot gallery

`gallery.html` displays authentic editor and package screenshots loaded directly from public repositories. Search and category filters can be shared through the URL; package names open their catalog detail pages, including from enlarged previews. Previews support keyboard navigation and retain links to their original repository images. The website keeps no duplicate screenshot binaries.

Packages installed separately carry a subtle `optional` label in the gallery and enlarged preview. The generator derives this label from the editor's committed dependency pins and each package's `engines.lumine` marker; `editorRevision` records which editor commit was used.

Images and their source links follow each repository's `master` branch. Replacing an existing image at the same path and pushing it updates the gallery automatically after GitHub's image cache expires; no website regeneration is needed. Keep filenames stable. New images, removed images, captions and package classifications still require refreshing the catalogue.

Run `npm run gallery:generate -- /path/to/workspace` to refresh `gallery.json` from committed `.github/demo.json` metadata and README image references on the sibling repositories' `origin/master` refs. The generator checks the public GitHub repository list and includes only normal-mode captures with default fonts. Private repositories, npm libraries and packages without published screenshots are omitted. The editor contributes its four original captures without the decorative backgrounds and captions used in its README.

## Local preview

Serve the folder over HTTP and open the printed URL:

```sh
npm start
# serves http://127.0.0.1:8000 (pass a port with `npm start -- 8080`)
```

The manual loads its manifest and Markdown with `fetch()`, so preview the site over HTTP instead of opening `docs.html` directly from `file://`. Serve the whole site so the manual and generated API can load their shared styles and theme script.

## Deploying

This repo is named `lumine-code.github.io`, so GitHub Pages serves it at the org root automatically. In the repo's **Settings -> Pages**, set the source to the `master` branch root folder.

## Contributing

Got ideas to make this package better, found a bug, or want to help add new features? Just drop your thoughts on GitHub. Any feedback is welcome!
