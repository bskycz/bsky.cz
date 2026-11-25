# bsky.cz

Český web o Bluesky


https://bsky.cz

## Vývoj

Projekt používá pnpm 12.23.0 (viz `packageManager` v `package.json`).

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm build
```

TypeScript zůstává na nejnovější řadě 6, protože `astro check` zatím
nepodporuje TypeScript 7.
