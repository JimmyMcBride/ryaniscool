# ryaniscool

Minimal SvelteKit app bootstrapped with Bun and configured for Vercel.

## Requirements

- Bun 1.3+

## Development

Install dependencies:

```sh
bun install
```

Start the dev server:

```sh
bun run dev
```

## Local CI

Run the same validation flow before pushing:

```sh
bun run ci
```

That command runs:

- `bun run check`
- `bun run build`

## Deployment

The project uses `@sveltejs/adapter-vercel`, so Vercel can build it directly after the GitHub repo is connected.

Useful commands:

```sh
bun run build
bun run preview
```
