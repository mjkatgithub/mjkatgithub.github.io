# mjk @ web

My personal blog and developer portfolio, built with Nuxt and Vue. I use it to share articles about software development, showcase personal projects and collect useful links.

**Live website:** [www.mjkatweb.de](https://www.mjkatweb.de/)

## Features

- Markdown-based blog with publication dates, categories, tags and excerpts.
- Dedicated project, links and about pages.
- Syntax highlighting for code examples and configurable page metadata.
- Static site generation for deployment to GitHub Pages.
- A pre-deployment check for invalid or missing publication dates.

## Tech stack

| Technology | Purpose |
| --- | --- |
| Nuxt 4 / Vue 3 | Application framework and UI components |
| TypeScript | Typed configuration and development scripts |
| Nuxt Content 3 | Markdown content and schema-based collections |
| Tailwind CSS | Styling and typography |
| Zod | Content schema definition |
| Nitro / GitHub Pages | Static generation and hosting |

## Project structure

```text
app/
  components/   Reusable Vue components
  pages/        Application routes
content/
  blog/         Markdown blog posts
  *.md          Standalone content pages
  *.json        Structured content data
public/         Static assets
scripts/        Content checks and thumbnail tooling
server/         Nuxt server routes
```

## Local development

The project uses Node.js and npm. The current dependencies support Node.js 20.19.x and later 20.x releases, or Node.js 22.12.x and later 22.x releases. Node.js 22 LTS is recommended.

For authorized local development:

```sh
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000/) in your browser.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Build the application |
| `npm run generate` | Generate the static website |
| `npm run preview` | Preview the built application |
| `npm run check-dates` | Validate publication dates in non-draft blog posts |
| `npm run deploy` | Validate dates, generate the site and publish to GitHub Pages |

The deploy script is intended for the repository owner.

## Author

Melchior Jascha Kannengießer — Full-stack software developer.

- [Website](https://www.mjkatweb.de/)
- [GitHub profile](https://github.com/mjkatgithub)

## Copyright and usage

Copyright © 2026 Melchior Jascha Kannengießer. All rights reserved.

This repository is publicly available for informational and portfolio review purposes. No additional permission is granted to reuse, modify, distribute or incorporate my original code or content into other projects without my prior written consent.

Rights granted under GitHub's Terms of Service and applicable law remain unaffected. Third-party components retain their respective licenses.

For details, see [LICENSE](LICENSE).
