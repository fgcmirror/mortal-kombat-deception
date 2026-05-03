### Site structure

The original site rendered its main menu **server-side** with PHP after the age gate, and the Internet Archive only captures GET responses. The post-age-gate main page (`index.php` after a successful POST) was therefore never preserved by Wayback. To keep the mirror navigable, an `index.html` → `menu.html` flow has been reconstructed:

- `index.html` — the original age gate, with a small JS shim replacing the PHP form. Visitors who pass the date check land on `menu.html`; younger visitors land on the original `restricted.html`.
- `menu.html` — a **curator-built** landing that links to every preserved popup page: trailers, screenshot/arena galleries, walkthrough, order page. This page is not in the original snapshot.
- All other pages (`trailer*.html`, `screens.html`, `arenas.html`, `walkthrough.html`, `order.html`, `restricted.html`) are the original Wayback captures, renamed from `.php` (GitHub Pages serves `.php` as `application/octet-stream`, which would force a download instead of rendering).

### Image gallery picker

The original `screens.php` and `arenas.php` were popup viewers driven by a `?pic=N` query that the server read to choose which screenshot/render to show. Statically that pattern doesn't work, so each page now ships a small inline JS shim that reads `?pic=N` from `location.search`, swaps the `<img src>` to the matching file in `screens/` or `arenas/`, and rewires the Prev/Next links. The numbering follows the on-disk files, so missing-from-archive numbers (e.g. screen08, screen09) are skipped automatically.

### Flash content

The site was heavily Flash-based. The non-trailer SWFs (`MKD_promo.swf` on `promo.html`) play offline via [Ruffle](https://ruffle.rs), vendored at `system/ruffle/` with `autoplay:"on"`.

The trailer pages originally embedded a wrapper SWF that `loadMovie`-d a sub-SWF containing an FLV1 video stream. In modern browsers, the chain `Ruffle → wrapper.swf → loadMovie(sub.swf) → FLV1 decode` is fragile: only the official trailer wrapper actually plays. Rather than rely on Ruffle for trailers, **every trailer page now embeds an HTML5 `<video>` tag** pointing at an H.264/AAC `.mp4` transcoded from the highest-quality source available:

| Trailer page              | Source                                                     |
|---------------------------|------------------------------------------------------------|
| `trailer.html`            | `MKD_Trailer_HIREZ.wmv` from IA `mkd_trailers` → `.mp4`    |
| `trailer_cinema.html`     | `MKD_Cinematic_HIREZ.mov` from IA `mkd_trailers` → `.mp4`  |
| `trailer_chess_puzzle.html` | embedded FLV from `MK_Chess.swf` → `.mp4`               |
| `trailer_konquest.html`   | embedded FLV from `mkd_konquest.swf` → `.mp4`              |
| `trailer_mymk.html`       | embedded FLV from `MKD_MYMK_9030_30_FINAL.swf` → `.mp4`    |
| `e3trailer.html`          | `MKD_e3_HI.mov` from IA `mkd_trailers` → `.mp4`            |
| `trailer_deathtrap.html`  | YouTube re-upload (`mortalkombatlegacyDE` channel: "Feature 'Death Traps'") — original ZIP and embedded SWF were never archived |
| `walkthrough.html`        | YouTube re-upload (`KnIM2uZU59w`: HD Game Presentation by Ed Boon) — `MKD_EdBoon_HIREZ.zip` was never archived |
| `trailer2.html` (new)     | YouTube re-upload (`rywQkO26wog`: "Xbox Trailer 2" from Punidue's demo-disk archive) — second official trailer that was indexed on `ds-servers.com` but never on Wayback |

The transcoded `.mp4` files live in `downloads/web/`. The original wrapper SWFs are kept in the repo root for archival completeness; the case-aliased copies (`MK_E3.swf`, `mkd_cinema.swf`, `MKD_Deathtrap.swf`) and the Ruffle-vendored runtime are kept too — `promo.html` still uses Ruffle, and curators experimenting with the original Flash chain will want them.

The embedded videos (FLV1 streams inside the trailer SWFs) are also extracted as-is to `_assets/video/` for archival access.

### Stripped content

- Webtrends SDC tracking (`SDC/dcs_tag.js`, `SDC/multitrack.js`, `include/dcs_tag.js`, `include/multitrack.js`) — pinged `sdc.midway.com` and would 404 on every page load. Script tags removed; tracking files deleted.
- `confirm.php` outbound-link gateway — rewrote every reference from `confirm.php?url=…` to the underlying URL so the link still works.

### Trailer download ZIPs

The four trailer download ZIPs linked from the trailer pages (`MKD_Cinematic_HIREZ.zip`, `MKD_e3_HI.zip`, `MKD_TV_HIREZ.zip`, `MKD_Trailer_HIREZ.zip`) all live in `downloads/`. Three came back from Wayback during the wildcard sweep; the fourth (`MKD_Trailer_HIREZ.zip`, the official trailer) was not in Wayback and was sourced from Internet Archive item [`mkd_trailers`](https://archive.org/details/mkd_trailers), which preserves all four straight from the original mkdeception.com server. ZIP integrity verified for all four.

### Bonus: promotional Flash menu (separate preservation)

`MKD_promo.swf` (and `promo.html` as its viewer) is a standalone promotional Flash menu for the game, preserved by an unknown archivist as Internet Archive item [`mkd_20220212`](https://archive.org/details/mkd_20220212) in 2022. It is **not** the post-age-gate menu of `mkdeception.com` &mdash; it has a button that opens `http://www.mkdeception.com/` in a new window, indicating it was distributed elsewhere (press kit / CD-ROM / banner ad). Some of its internal links (TV commercial ZIPs, wallpaper popups, terms page) reference files that were never archived and will 404 if clicked. Included here as a related artifact.

### Missing assets

The 14 unrecoverable files listed below are all from the `order.php` retail page and an unidentified "xclusive" (members-only) section that Wayback never captured, presumably because they sat behind login-gated URLs.
