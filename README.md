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
| Reklam kurulumu ve oyuncuyu kaçırmayan reklam sıklığı | `abonelik.md` (reklam bölümü) |
| İnceleme notu ve sık red sebeplerine karşı kontrol | `inceleme-notu.md` |
| Son kontrol listesi | `KONTROL.md` |

Ajanınız tarayıcı kullanabiliyorsa (Claude'un Chrome eklentisi, ChatGPT ve Codex'in tarayıcısı gibi) App Store Connect'teki
formları da kendisi doldurur. Apple hesabına giriş, ödeme, sözleşme, banka ve vergi bilgisi sizde kalır; "Submit for Review"
düğmesine siz basarsınız ya da açıkça "sen gönder" derseniz ajan basar.

Ölçüler ve kurallar 22 Kasım 2026'da Apple'ın kendi sayfalarından kontrol edildi, kaynak linkleri dosyanın sonunda.
Adım adım gitmek isterseniz dosyadaki "Hazır promptlar" bölümünü sırayla kullanın.
