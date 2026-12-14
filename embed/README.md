# Portfolio embed

This folder holds one file, `embed-snippet.html` — the three lines I paste
just before `</body>` on my portfolio page to add the Ask Randhir widget.
I keep the snippet here so the embed is documented next to the component
it loads, instead of only existing inside the portfolio's HTML.

## The three lines

```html
<script>window.ASK_RANDHIR_API = "https://ask-randhir.YOUR-CLOUDFLARE-SUBDOMAIN.workers.dev/api/chat";</script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/randhirsingh77/ask-randhir@main/public/chat.css" />
<script src="https://cdn.jsdelivr.net/gh/randhirsingh77/ask-randhir@main/public/chat.js" data-mode="widget" defer></script>
```

1. **The API URL.** `window.ASK_RANDHIR_API` tells the widget where my
   deployed Worker's `/api/chat` endpoint lives. The snippet ships with a
   placeholder — `YOUR-CLOUDFLARE-SUBDOMAIN` — so I replace that one line
   with the real Worker URL when I deploy. Nothing else in the snippet
   changes.
2. **The styles.** `chat.css` is loaded from this repo through jsDelivr,
   so the portfolio always runs the same component as the standalone page.
3. **The component.** `chat.js` is loaded the same way, with
   `data-mode="widget"` so it renders as a launcher button that opens a
   popup panel instead of a full page.

## Widget vs standalone page

It is one dependency-free component (`public/chat.js`) with two modes:

- **Widget mode** (`data-mode="widget"`, this embed) — a launcher on the
  portfolio opens the chat as a popup panel. The portfolio itself never
  navigates away.
- **Page mode** (`data-mode="page"`) — the same component full-screen in
  `public/index.html`, served by the Worker at `/` and `/chat`, with
  `data-api="/api/chat"` because the page and the API share an origin.

The component resolves its API URL in this order: `window.ASK_RANDHIR_API`
first, then the `data-api` attribute on the script tag, then `/api/chat`.
That is why the embed only needs the first line — the portfolio is a
different origin from the Worker, so the full URL has to be stated.

## No key in the browser

The API key is not in the snippet and must never be. The browser only
talks to the Worker's `/api/chat` endpoint; the key lives in Worker
secrets, and the Worker enforces the origin allow-list, rate limits and
the guardrail before any model call. Putting a key in a page anyone can
view-source would hand it to everyone.

## Updating the widget

The jsDelivr URLs in the snippet point at `@main`, so the portfolio loads
`chat.js` and `chat.css` from the latest `main` of this repo — a widget
fix pushed here reaches the portfolio without editing the portfolio page.
If I ever want the portfolio frozen on a known version instead, I replace
`main` in both URLs with a commit SHA, and then I have to update that SHA
in the portfolio on every widget change I want it to pick up.
