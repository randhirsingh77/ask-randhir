# Standalone page

This folder is the full-screen version of Ask Randhir — the same chat
component that runs as a widget on my portfolio, rendered as its own page
instead. The Worker serves it at `/` and `/chat` (see
[`../worker/README.md`](../worker/README.md)); for the widget side, see
[`../embed/README.md`](../embed/README.md).

## What's here

- `index.html` — the page itself: title "Ask Randhir — AI portfolio
  assistant", a short header linking back to
  [my portfolio](https://randhirsingh77.github.io/portfolio/), and one
  mount point, `#ask-randhir-root`, inside a column at most 860px wide.
  The page is dark (`#0e141d`) and set in Inter, matching the portfolio.
- `chat.js` — the one dependency-free component behind both modes. In
  page mode it mounts into `#ask-randhir-root` (falling back to
  `document.body`) and starts the greeting straight away; there is no
  launcher and no close button, because the page *is* the chat.
- `chat.css` — the component's styles, shared with the widget.
- `avatar.jpg` — my illustrated avatar, used as the poster for the chat
  header video. `avatar-greet-polite.mp4` is the silent clip that plays
  in that header (muted, looping, inline); `avatar.svg` is the page's
  favicon.

Answers are rendered with `textContent` only, never as HTML, so model
output cannot inject markup into the page.

## How the page finds the API

The page loads the component like this:

```html
<script src="chat.js" data-mode="page" data-api="/api/chat"></script>
```

`data-mode="page"` selects the full-screen rendering (the default,
`widget`, is the portfolio popup). The component resolves its API URL in
this order: `window.ASK_RANDHIR_API` first, then the `data-api`
attribute on the script tag, then `/api/chat`. On this page the API is
same-origin — the Worker serves both the page and `POST /api/chat` — so
the relative `/api/chat` is all it needs, and no key ever reaches the
browser.
