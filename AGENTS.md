# PKBOSS13 BACKCOM

Static, single-file site for a CFD introducing broker that shares commission back with traders. Audience: Vietnamese traders first, English second.

## Layout

- `public/index.html`: the whole site (markup, CSS, JS, base64 Zalo QR image). Supplied complete by the owner.
- `netlify.toml`: publishes `public/`. No build step, functions or database.

## How the page works

- `CONFIG` (first script in `<body>`) holds all editable content. Change content there, not in the rendering code. `tat: true` on a broker hides it everywhere.
- Hash routing: `VIEWS` lists full-page views (`#cong-cu`, `#nhat-ky`, `#bieu-do`, `#lich-kinh-te`, `#huong-dan`, `#kien-thuc`, `#ve-pkboss13`), with sub-pages such as `#cong-cu/lot`. Other hashes scroll on the home view.
- Text is written in Vietnamese. English comes from the `EN` dictionary and the `PAT` regex list; new or edited Vietnamese text needs a matching entry. `data-raw` opts an element out of translation.
- Trade journal data stays in `localStorage`. The page tells visitors so; do not send it to a server without changing that text.
- Dated items (`chuongTrinh`, `thongBao`, `tinLon`) hide themselves after they expire.
- TradingView widgets load only when their section is opened or approached.

## Conventions

- Variable names and comments are mostly Vietnamese; keep that style.
- Keep the risk warnings, the commission disclosure and the confirmation dialog shown before broker links.
- Line 655 holds the QR image as a very long base64 string: cut lines when searching or printing the file. If `lienHe` changes, replace the QR image too.
