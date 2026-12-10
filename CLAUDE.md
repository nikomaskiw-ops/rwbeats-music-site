# RWbeats music site – instructions for Claude

Static site for the owner's music project RWbeats at https://rwbeats4u.com, hosted on GitHub Pages from `main` (root). Managed by Claude.

- Independent of the store: the Shopify store lives on `shop.rwbeats4u.com` (CNAME `shop` in Namecheap DNS). Never touch the `shop` record or the store from here.
- DNS (Namecheap, Advanced DNS): A `@` → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; CNAME `www` → nikomaskiw-ops.github.io. The `CNAME` file in this repo must stay `rwbeats4u.com`.
- One self-contained `index.html` (inline CSS/JS). Keep it fast and mobile-first.
- Honest content only: no invented releases, streams, quotes or links. Use only links and facts the owner gives.
- Talk to the owner in Polish; site copy in English unless the owner says otherwise.
- After each push, check https://rwbeats4u.com loads.
