# peacearcadegames.com — web sitesi

Bağımlılıksız statik site (GitHub Pages, özel alan adı `peacearcadegames.com`).

| Yol | İçerik |
|---|---|
| `/` (`index.html`) | Stüdyo sayfası: oyunlar ve iletişim |
| `/feasttrail/` (`feasttrail/index.html`) | FeastTrail: tanıtım, veri silme, gizlilik politikası, destek |
| `CNAME` | GitHub Pages özel alan adı (`peacearcadegames.com`) |

Yeni bir oyun gelirse kendi klasörünü alır (`/oyunadi/`) ve ana sayfaya bir kart eklenir.

## Google Play'e girilecek adresler

| Play Console alanı | Adres |
|---|---|
| Gizlilik politikası (Uygulama içeriği › Gizlilik politikası) | `https://peacearcadegames.com/feasttrail/#privacy` |
| Hesap/veri silme URL'si (Data safety › Veri silme) | `https://peacearcadegames.com/feasttrail/#delete-data` |
| Geliştirici web sitesi (mağaza kaydı › iletişim) | `https://peacearcadegames.com` |
| İletişim e-postası | `information@peacearcadegames.com` |
| İngilizce doğrudan bağlantı | `…/feasttrail/?lang=en#privacy` |

## Yayımlamadan önce doldur

`feasttrail/index.html` içinde bul-değiştir (tüm geçişler):

| Yer tutucu | Ne yazılır |
|---|---|
| `{{DEVELOPER}}` | Şirketse ticari unvan, şahıssa ad-soyad (L1) |
| `{{ADDRESS}}` | Yazışma adresi (KVKK aydınlatma şartı) |
| `{{DATE}}` | Yürürlük tarihi, ör. `15.11.2026` / `15 November 2026` |

E-posta (`information@peacearcadegames.com`) işlendi. Doldurulmamış yer tutucular sayfada sarı vurguyla görünür.

Aynı değerler oyundaki `Assets/_Project/Scripts/Runtime/Platform/LegalConfig.cs` dosyasına da girer.

## Yayımlama (GitHub Pages + Cloudflare DNS)

Oyunun deposu private olduğu için site **ayrı, public** bir depoda yayımlanır (ücretsiz planda Pages yalnız public depolarda çalışır).

1. **Depo:** GitHub Desktop › *File › Add local repository* › bu klasör → “create a repository” → *Publish repository* (**Keep this code private işaretini kaldır**, ad ör. `peacearcadegames-site`).
2. **Pages:** github.com › depo › *Settings › Pages* › *Source: Deploy from a branch* › `main` / `/ (root)` › Save. *Custom domain* kutusunda `peacearcadegames.com` görünmeli (`CNAME` dosyasından gelir).
3. **Alan adını doğrula (önerilir, başkasının alan adını ele geçirmesini önler):** github.com › profil *Settings › Pages › Add a domain* › `peacearcadegames.com`. GitHub bir TXT kaydı verir; Cloudflare'e ekle, sonra *Verify*.
4. **Cloudflare › peacearcadegames.com › DNS › Records** — aşağıdakileri ekle, hepsinde **Proxy status: DNS only (gri bulut)**:

   | Tür | Ad | Değer |
   |---|---|---|
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | AAAA | `@` | `2606:50c0:8000::153` |
   | AAAA | `@` | `2606:50c0:8001::153` |
   | AAAA | `@` | `2606:50c0:8002::153` |
   | AAAA | `@` | `2606:50c0:8003::153` |
   | CNAME | `www` | `barisbozbas.github.io` |
   | TXT | (GitHub'ın verdiği ad) | (GitHub'ın verdiği değer) — 3. adım |

   **MX ve `v=spf1` TXT kayıtlarına dokunma:** e-posta (Cloudflare Email Routing) onlarla çalışıyor.
5. DNS yayılınca (genelde birkaç dakika) depo *Settings › Pages* sayfasında “DNS check successful” görünür; sertifika hazır olunca **Enforce HTTPS** kutusunu işaretle.
6. Kontrol: `https://peacearcadegames.com/`, `https://www.peacearcadegames.com/` (ana adrese yönlenir), `https://peacearcadegames.com/feasttrail/#delete-data`.

## Güncel tutma

Oyunun veri akışı değişirse (bulut yedekleme, bildirim, reklam) FeastTrail sayfası oyundaki aydınlatma metni ve Play Data safety beyanıyla **birlikte** güncellenir (`FeastTrail-Unity-Mobile/CLAUDE.md`, docs/05). Metnin kaynağı: `FeastTrail-Unity-Mobile/docs/legal/privacy-policy.*.md` (bu sayfa onların “A — yalnız cihaz” bölümleridir).
