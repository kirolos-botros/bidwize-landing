# BidWize site

Marketing site for bidwize.co. Astro 5, plain CSS, no framework.

```
npm install
npm run dev      # http://localhost:4321
npm run build    # outputs to dist/
```

- Page: `src/pages/index.astro`
- Layout/header/footer: `src/layouts/Base.astro`
- Styles and color tokens (light + dark): `src/styles/global.css`
- Design partner form posts to the "BidWize design partners" Google Form (field IDs mapped in the page script). Override with `PUBLIC_WAITLIST_ENDPOINT`.
