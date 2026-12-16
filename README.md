# akgul.tr

Mustafa Akgül (1948–2017) anma sayfası ve akgul e-posta listesinin evi.

Statik site `public/` altında; Cloudflare Worker (yalnız statik dosyalar) olarak yayınlanır.
`main`'e her push'ta `.github/workflows/deploy.yml` `wrangler deploy` çalıştırır.

- Alan adı: şimdilik `akgul-duyuru.tr` (+ www). `akgul.tr` Cloudflare'e taşınınca `wrangler.jsonc`'ye eklenecek.
- Gerekenler: route'lardaki zone'lar Cloudflare'de; repo secret'ları `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
- Yerelde bakmak: `python3 -m http.server -d public 8765`
- Elle yayınlamak: `npx wrangler deploy`
