# Sipply — smoothie flavour slider

A single-screen landing hero for a fictional smoothie brand. Four flavours (Berry, Kiwi, Banana, Strawberry), each with its own backdrop colour, a giant flavour word behind the bottle, floating fruit at different depths and a panel-wipe transition with parallax.

- Plain HTML, CSS and vanilla JS in `public/index.html`. No build step.
- Images and fonts are self-hosted in `public/assets` and `public/fonts`.
- Controls: tabs, arrows, ← / → keys, swipe or drag. Autoplay every 2.6 s, paused for 6 s after any interaction.

## Run locally

```sh
cd public && python3 -m http.server 8000
```

## Deploy (Cloudflare Workers static assets)

```sh
npx wrangler deploy
```
