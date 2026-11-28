# Crate

自分専用の音楽プレーヤー。画面は `docs/`。

- 本番の住所: https://crate.nagi-life-5s.workers.dev （Cloudflare。Safari のアイコンがほかのアプリと混ざらないよう、専用の住所にした）
- 画面の更新: `web/` で `npx wrangler deploy`（`wrangler.jsonc` が `docs/` をそのまま公開する）。git push だけでは本番に出ない
- GitHub Pages（https://nagilife5s.github.io/crate/ ）にも残っているが、予備扱い

今はダミーデータと合成音だけで動く。曲名・アーティストは架空、音は `docs/media/` の合成音。
