# Nuxt 3 Minimal Starter

Look at the [Nuxt 3 documentation](https://nuxt.com/docs/getting-started/introduction) to learn more.

## Setup

Make sure to install the dependencies:

```bash
# yarn
yarn install

# npm
npm install

# pnpm
pnpm install --shamefully-hoist
```

## Development Server

Start the development server on http://localhost:3000

```bash
npm run dev
```

## Production

Build the application for production:

```bash
npm run build
```

Locally preview production build:

```bash
npm run preview
```

Check out the [deployment documentation](https://nuxt.com/docs/getting-started/deployment) for more information.

## Deploy on Cloudflare Pages

The site is fully static: `npm run generate` prerenders every page into `dist/` and nothing runs on a server.
Cloudflare Pages builds it from the Git repository with these settings:

| Setting                | Value              |
| ---------------------- | ------------------ |
| Framework preset       | Nuxt.js            |
| Build command          | `npm run generate` |
| Build output directory | `dist`             |
| Root directory         | `/`                |

No environment variables are required. The Node.js version comes from `.node-version` and the response
headers (caching and security) from `public/_headers`.

To serve the generated site locally the same way Cloudflare does:

```bash
npm run generate
npx wrangler pages dev dist
```
