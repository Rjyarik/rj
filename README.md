# rj.erre-jota.com

Personal link-in-bio site of **Yaroslav Raspopov** — CEO of ERE JOTA & PlanVIA, HeyGen Technology Ambassador.

- Single static file: `index.html` (no build step, no dependencies besides Google Fonts).
- Scroll animation: bento cards start scattered and rotated, then assemble into the grid as you scroll (vanilla JS, `requestAnimationFrame`, respects `prefers-reduced-motion`).
- Responsive: 4-column bento on desktop with a sticky profile column, 2-column square grid on phones.
- Hosted on GitHub Pages with the custom domain from `CNAME`.

## Edit

Every card is an `<a class="card ...">` inside `#grid`. Change the text and `href`, and the `data-from="x,y,rotation"` attribute to set where the card flies in from. Card sizes: `c2x1`, `c1x2`, `c2x2`, `c1x4`, `c4x2`.

## Deploy

GitHub Pages → Settings → Pages → Deploy from branch `main` / root. DNS: `CNAME rj → rjyarik.github.io`.
