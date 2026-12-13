# Arcana

**Tek anahtar, tüm kapılar.**

Arcana; sosyal medya, e-posta, web sitesi ve uygulama hesaplarının kullanıcı adı ve parolalarını saklayan kişisel bir parola kasasıdır.

- Tüm kayıtlar **yalnızca cihazında**, ana parolanla AES-256 kullanılarak şifrelenir. Hiçbir sunucuya gönderilmez.
- Ana parolayı unutursan, e-postana gönderdiğin **kurtarma anahtarıyla** kasanı açabilirsin.
- Telefona uygulama olarak kurulabilir ve internet olmadan da çalışır.

## Dosyalar

| Dosya | Görevi |
|---|---|
| `index.html` | Uygulamanın kendisi |
| `manifest.webmanifest` | Ana ekrana kurulum bilgileri |
| `sw.js` | Çevrimdışı çalışma |
| `icon-*.png`, `apple-touch-icon.png` | Uygulama simgeleri |
| `.nojekyll` | GitHub Pages'in dosyaları olduğu gibi yayınlaması için |

## GitHub Pages'te yayınlama

1. Bu dosyaların hepsi deponun **ana dizininde** olmalı, bir klasörün içinde olmamalı.
2. **Settings → Pages → Branch: `main` / `(root)` → Save**
3. Adres: `https://KULLANICIADI.github.io/DEPOADI/`

Not: Depo herkese açık olsa da içinde yalnızca uygulamanın kodu bulunur. Parolalar hiçbir zaman GitHub'a yüklenmez.
