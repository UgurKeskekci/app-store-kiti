# App Store Yayın Kiti

Uygulamanızı ya da oyununuzu App Store'a yüklemek için gereken her şeyi yapay zekaya hazırlatan tek bir dosya.

[`APP-STORE-YAYIN.md`](APP-STORE-YAYIN.md) dosyasını projenizin klasörüne koyun ve kullandığınız yapay zeka kodlama ajanına
(Kimi Code, Claude Code, Codex, Cursor) şunu yazın:

```text
APP-STORE-YAYIN.md dosyasını oku ve baştan sona uygula. Önce bana sorularını sor.
```

Ajan önce projenizi tarar ve eksik bilgileri sorar, sonra `app-store/` klasörüne şunları hazırlar:

| Ne | Nerede |
| --- | --- |
| Teknik kontrol: simge, sürüm, izinler, şifreleme beyanı, gizlilik bildirimi | `teknik.md` |
| Her dilde ad, alt başlık, anahtar kelime, açıklama, tanıtım metni | `metinler.md` |
| Apple'ın istediği ölçülerde ekran görüntüleri | `ekran/` |
| 15-30 saniyelik tanıtım videosu (App Preview) | `video/` |
| Gizlilik politikası ve App Privacy cevapları | `gizlilik-politikasi.md`, `app-privacy.md` |
| Yaş sınırı anketi önerisi | `yas-siniri.md` |
| Abonelik ve satın alma ürünleri, satın alma ekranı denetimi | `abonelik.md` |
| İnceleme notu ve sık red sebeplerine karşı kontrol | `inceleme-notu.md` |
| Son kontrol listesi | `KONTROL.md` |

Apple hesabına giriş, ödeme, sözleşme onayı ve "Submit for Review" düğmesi sizde kalır; ajan bunları yapmaz.

Ölçüler ve kurallar 22 Kasım 2026'da Apple'ın kendi sayfalarından kontrol edildi, kaynak linkleri dosyanın sonunda.
Adım adım gitmek isterseniz dosyadaki "Hazır promptlar" bölümünü sırayla kullanın.
