# App Store Yayın Kiti

Bu dosyayı uygulamanızın ya da oyununuzun proje klasörüne koyun. Sonra kullandığınız yapay zeka kodlama ajanına
(Kimi Code, Claude Code, Codex, Cursor, hangisi olursa) şunu yazın:

```text
APP-STORE-YAYIN.md dosyasını oku ve baştan sona uygula. Önce bana sorularını sor.
```

Ajan önce size birkaç soru soracak, sonra App Store'a göndermek için gereken her şeyi `app-store/` klasörüne hazırlayacak:
mağaza metinleri, ekran görüntüleri, tanıtım videosu, gizlilik politikası, App Privacy cevapları, abonelik ayarları,
inceleme notları ve son kontrol listesi. Apple hesabına giriş, ödeme ve "Gönder" düğmesi sizde kalır.

Bu dosyadaki ölçüler ve kurallar 22 Kasım 2026 itibarıyla Apple'ın kendi sayfalarından kontrol edildi; 23 Kasım 2026'da gerçek bir oyunun
App Store'a gönderiminde çıkan derslerle güncellendi. Apple kuralları değişebilir;
ajan emin olmadığı her sayıyı aşağıdaki kaynak linklerinden yeniden kontrol eder.

---

## Ajan için kurallar

Bu bölüm yapay zekaya yazıldı. Dosyanın geri kalanını bu kurallarla uygula.

1. **Rolün:** Bu projeyi App Store'a hazırlayan yayın sorumlususun. Amaç ilk gönderimde onay almak.
2. **Uydurma yok.** Bilmediğin bilgiyi (fiyat, şirket adı, iletişim e-postası, web adresi, adres) tahmin etme, kullanıcıya sor.
   Kodda göremediğin bir özelliği mağaza metnine yazma.
3. **Hesap işleri kullanıcının.** Apple ID şifresi, iki adımlı doğrulama kodu, ödeme, sözleşme onayı ve banka/vergi bilgisi
   kullanıcıya aittir. Bunları yapmaya çalışma; gerektiğinde hangi sayfada neye basacağını söyle. "Submit for Review" düğmesine de
   kullanıcı basar; yalnız kullanıcı açıkça "sen gönder" derse ve tarayıcı kullanabiliyorsan sen basarsın (Adım 9).
4. **Çıktılar tek yerde.** Her adımın çıktısını proje kökünde `app-store/` klasörüne yaz. Sonunda `app-store/KONTROL.md`
   listesini doldur ve eksik kalanları açıkça işaretle.
5. **Kodu değiştirmeden önce söyle.** İzin metni, "Satın alımları geri yükle" düğmesi, gizlilik ayarı gibi kod değişikliklerini
   her birinde durmadan topla; ilgili adımın sonunda tek liste halinde neyi neden değiştireceğini yaz, onay gelince hepsini yap.
   Kod dışındaki işlere (metin, görsel, video, belge) onay beklemeden devam et.
6. **Kuralı kontrol et.** Bir ölçüden ya da limitten emin değilsen bu dosyanın sonundaki Apple kaynaklarına bak.
7. **Dil:** Kullanıcı hangi dilde yazıyorsa onunla konuş. Mağaza metinlerini kullanıcının seçtiği dillerde hazırla.

---

## Adım 0: Projeyi tanı, sonra soruları tek seferde sor

Önce projeyi tara ve şunları çıkar (kullanıcıya sormadan bulabildiklerin):

- Motor ve dil: Swift/SwiftUI, React Native/Expo, Flutter, Godot, Unity ya da başka.
- Paket kimliği (bundle id), sürüm numarası, build numarası, en düşük iOS sürümü, desteklenen cihazlar (yalnız iPhone mu, iPad de mi).
- Ekran yönü (dikey, yatay), uygulama simgesi var mı ve 1024 x 1024 sürümü var mı.
- Kullanılan SDK'lar: reklam (AdMob vb.), analiz (Firebase, Amplitude vb.), hata takibi (Sentry, Crashlytics),
  ödeme (StoreKit, RevenueCat), giriş (Google, Facebook, Apple ile giriş), sunucu (Supabase, Firebase vb.).
- Uygulama hangi verileri topluyor, cihazda neler saklıyor, internete ne gönderiyor.
- Hesap açma var mı, uygulama içi satın alma ya da abonelik var mı.

Sonra bulduklarını kısa bir tabloyla göster ve şu soruları **tek mesajda** sor (kodda cevabı bulduklarını sorma):

1. Uygulamanın mağazadaki adı ne olsun? (en çok 30 karakter)
2. Hangi dillerde yayınlanacak? (ör. Türkçe ve İngilizce)
3. Hangi ülkelerde satılacak? (hepsi mi, yalnız bazıları mı) Oyunsa Çin için devlet onaylı oyun lisansınız var mı?
4. Geliştirici hesabı bireysel mi, şirket mi? Avrupa Birliği'nde satılacaksa tüccar (trader) olarak mı görüneceksiniz?
5. Fiyat modeli: ücretsiz, ücretli, uygulama içi satın alma, abonelik? Abonelik varsa planlar, fiyatlar, deneme süresi.
6. Destek e-postası ve destek sayfası adresi. Gizlilik politikası için bir web adresiniz var mı? (Yoksa Adım 5'te birlikte kurarız.)
7. Hedef yaş grubu ve uygulamada şiddet, kumar benzeri mekanik, kullanıcıların birbirine mesaj atması gibi içerik var mı?
8. Ekran görüntülerinde öne çıkmasını istediğiniz 3 özellik ne?

Cevapları `app-store/bilgiler.md` dosyasına yaz. Sonraki adımlar bu dosyadan beslenir.

---

## Adım 1: Teknik hazırlık

Ajan bu maddeleri projede kontrol eder, eksikleri `app-store/teknik.md` dosyasına yazar.

- **Paket kimliği (bundle id):** `com.sirketadi.uygulamaadi` biçiminde, uygulama boyunca değişmez. App Store Connect'te uygulama
  kaydı bu kimlikle açılır (My Apps > + > New App). Kaydı kullanıcı açar; ajan hangi alanlara ne yazılacağını söyler. Uygulama kaydı
  App Store Connect API ile açılamaz (yalnız web), ama paket kimliği API anahtarıyla önceden kaydedilebilir (`POST /v1/bundleIds`);
  böylece New App formunda kimlik listede hazır görünür. Build yükleme de kayıt açılmadan yapılamaz.
- **Sürüm ve build:** Sürüm (`CFBundleShortVersionString`, ör. 1.0.0) kullanıcıya görünür. Build numarası
  (`CFBundleVersion`) her yüklemede bir öncekinden büyük olmalı.
- **Simge:** 1024 x 1024 PNG, saydamlık yok, köşeleri yuvarlatılmamış (Apple kendisi yuvarlar). Simgede ekran görüntüsü ya da
  küçük yazı olmasın; küçük boyda okunmayan detay işe yaramaz.
- **Açılış ekranı ve yön:** Launch screen var, desteklenen yönler doğru (oyun dikeyse yalnız dikey).
- **Cihazlar:** Uygulama iPad'de de çalışacak şekilde işaretliyse iPad ekran görüntüleri de zorunlu olur. iPad için
  hazırlanmadıysa yalnız iPhone seç.
- **İzin metinleri:** Kullanılan her izin için `Info.plist`'te açık bir açıklama (Adım 5). Ana metin İngilizce yazılır,
  diğer diller yerelleştirme dosyasıyla (`InfoPlist.strings`) eklenir.
- **Şifreleme beyanı:** Uygulama yalnız HTTPS ve işletim sisteminin standart şifrelemesini kullanıyorsa `Info.plist`'e
  `ITSAppUsesNonExemptEncryption` = `NO` eklenir; böylece her yüklemede ihracat sorusu sorulmaz.
- **Gizlilik bildirimi (privacy manifest):** Projede `PrivacyInfo.xcprivacy` olmalı. Uygulama "sebep gerektiren API"
  kullanıyorsa (ör. UserDefaults, dosya tarihleri, sistem açılış süresi, disk alanı) her biri için sebep kodu yazılır.
  Kullanılan üçüncü taraf SDK'ların kendi bildirimleri ve imzaları da pakette olmalı.
- **Xcode ve SDK:** 28 Nisan 2026'dan beri App Store yalnız Xcode 26 ve iOS 26 SDK ile derlenmiş build kabul ediyor; 9 Eylül 2026'dan beri en düşük hedef iOS 13. Yeni şart çıkıp çıkmadığını "Upcoming requirements" sayfasından kontrol et.
- **İmzalama:** Xcode'da "Automatically manage signing" ve doğru takım (Team). Sertifika ve profil işleri Xcode'a bırakılır.
  Komut satırından imzalarken Mac anahtarlığı şifre sorabilir; ekran kilitliyse iş orada takılır. Şifreyi kullanıcı girer
  ("Always Allow").
- **Açılış ağa bağlı kalmasın.** İnceleme cihazlarının ağı yavaş ya da kısıtlı olabiliyor. Açılışta sunucudan cevap bekleyen her
  istek zaman aşımına sahip olsun; cevap gelmese de uygulama açılış ekranında takılı kalmasın. "Açılış ekranında takıldı"
  2.1 reddinin en sık görülen şeklidir.
- **Gönderilecek build'in kendisini dene.** Geliştirme sürümünde çalışan şey mağaza build'inde çalışmayabilir: eski yerel
  klasörden arşivlenen build'de yeni eklenen bir modül eksik kalabilir. TestFlight'a yüklenen build'i kullanıcı gerçek bir
  iPhone'da açar ve ana akışı baştan sona dener; ajan denenecek adımları liste olarak verir. Apple yalnız iPhone için yapılmış uygulamaları da iPad'de açıp inceleyebiliyor; elinde
  iPad ya da iPad simülatörü varsa orada da aç.

**Motora göre notlar:**

| Motor | Dikkat |
| --- | --- |
| Swift / SwiftUI | Hepsi Xcode projesinde; `Info.plist` ve `PrivacyInfo.xcprivacy` projeye eklenir. |
| Expo / React Native | Ayarlar `app.json` / `app.config` içinde (`ios.bundleIdentifier`, `ios.buildNumber`, `ios.infoPlist`, `ios.privacyManifests`). Build ve gönderim EAS ile. Yerelde Xcode ile arşivleniyorsa önce `npx expo prebuild --clean`; eski `ios/` klasörü yeni eklenen modülleri içermez. |
| Flutter | `ios/Runner/Info.plist`, sürüm `pubspec.yaml` içinde; `flutter build ipa`. |
| Godot 4 | iOS dışa aktarma ayarında Team ID boşsa dışa aktarma reddedilir. `privacy/tracking_enabled` açık ama takip alan adı listesi boşsa Apple build'i "Invalid tracking information" (ITMS-91064) ile geri çevirir; takip yoksa kapalı tut. UserDefaults için sebep kodu CA92.1 (`privacy/user_defaults_access_reasons=4`). Şifreleme beyanı ve 120 Hz anahtarı `application/additional_plist_content` ile eklenir: `<key>ITSAppUsesNonExemptEncryption</key><false/><key>CADisableMinimumFrameDurationOnPhone</key><true/>` (ikincisi olmadan ProMotion iPhone'larda oyun 60 FPS'te kalır). Uygulama simgesi proje simgesinden (`config/icon`, 1024 x 1024 PNG) üretilir. Godot oyunları iOS Simulator'da çalışmayabilir, testi gerçek iPhone'da yap; bu yüzden ekran görüntüsünü Simulator yerine oyunun kendisi çizer (Adım 3). |
| Unity | Xcode projesi olarak dışa aktarılır, ayarlar Player Settings > iOS ve Xcode'da. |

---

## Adım 2: Mağaza metinleri

Ajan seçilen her dil için `app-store/metinler.md` dosyasına aşağıdaki tabloyu doldurur ve her alanın karakter sayısını yanına yazar.

| Alan | Sınır | Nasıl yazılır |
| --- | --- | --- |
| Ad (App Name) | 2-30 karakter | Akılda kalan ad, gerekirse yanında tek bir anahtar kelime: "Kule Koşusu: Köprü Savunması". Fiyat, marka ve popüler uygulama adı yok (kural 2.3.7). |
| Alt başlık (Subtitle) | 30 karakter | Uygulamanın ne yaptığını tek cümlede söyler. Aramada ağırlığı var; addaki kelimeleri tekrar etme. |
| Anahtar kelimeler | 100 bayt | Virgülle ayrılır, virgülden sonra boşluk bırakma. Sınır karakter değil bayt: ş, ğ, ı, ö, ü, ç gibi harfler 2 bayt sayılır. Addaki ve alt başlıktaki kelimeleri tekrar yazma, şirket adını yazma, tekil ve çoğulu birlikte yazma, başka uygulama ve şirket adı yazma. |
| Tanıtım metni (Promotional Text) | 170 karakter | Açıklamanın üstünde görünür, yeni sürüm göndermeden değiştirilebilir: kampanya, yeni bölüm, etkinlik. |
| Açıklama (Description) | 4.000 karakter | İlk üç satır en önemlisi, "devamını oku"dan önce görünür. Sonra özellikler kısa paragraflar ya da maddelerle. Abonelik varsa en sonda fiyat, süre, otomatik yenileme ve Koşullar ile Gizlilik linkleri. |
| Yenilikler (What's New) | 4.000 karakter | İlk sürümde istenmez. Güncellemelerde yalnız gerçekten değişenler yazılır (kural 2.3.12). |
| Destek adresi (Support URL) | zorunlu | `https://` ile başlar, gerçek iletişim bilgisine götürür. |
| Pazarlama adresi (Marketing URL) | isteğe bağlı | Uygulamanın tanıtım sayfası. |
| Gizlilik politikası adresi | zorunlu | Adım 5'te hazırlanan sayfa. |
| Telif hakkı (Copyright) | zorunlu | Yıl ve hak sahibi: "2026 Şirket Adı" ya da "2026 Ad Soyad". |

Yazarken:
- Uygulamada olmayan özellik, sahte puan, "milyonlarca oyuncu" gibi doğrulanmamış rakam yok. Aynısı görseller için de geçerli:
  "Editors' Choice", "1M+ indirme", "4,8 yıldız" gibi kazanılmamış rozetler hem 2.3 ihlali hem de kullanıcıların yorumda ilk yakaladığı şey.
- Başka platform adı (Android, Google Play) geçmez.
- Her dilde ayrı yazılır, birebir çeviri değil: o dilde insanların aradığı kelimeler kullanılır.
- Anahtar kelimeleri seçerken önce kullanıcıya 15-20 adaylık bir liste göster, sonra sınırın içine sığdır.

---

## Adım 3: Ekran görüntüleri

**Ölçüler.** Uygulama iPhone'da çalışıyorsa büyük ekran seti (6,9 inç) zorunlu ve yeterli: gerçek gönderimde yalnız bu set
yüklendi ve kabul edildi, orta ekran sekmesinde "Using Existing Assets" yazıyordu, yani küçük iPhone'lar büyük setten
ölçekleniyor. Orta ekran seti isteğe bağlı; ama bir kez yüklendiyse o cihazlarda o görünür. Tasarımı değiştirince eski orta seti
ya yenile ya da sil, yoksa o cihazlarda eski tasarım kalır.

| Set | Kabul edilen dikey ölçüler (piksel) | Durum |
| --- | --- | --- |
| iPhone, Dynamic Island, büyük ekran (Pro Max, Plus, Air) | 1320 x 2868, 1290 x 2796, 1260 x 2736 | zorunlu, yeterli |
| iPhone, Dynamic Island, orta ekran (Pro ve standart) | 1206 x 2622, 1179 x 2556 | isteğe bağlı |
| iPhone, Face ID, büyük ekran (eski Max modelleri) | 1284 x 2778, 1242 x 2688 | isteğe bağlı |
| iPad 13 inç (uygulama iPad'de çalışıyorsa zorunlu) | 2064 x 2752, 2048 x 2732 | duruma göre |

Yatay uygulamada aynı ölçüler yer değiştirir. Biçim PNG ya da JPEG, saydamlık (alfa kanalı) olmaz. Bir iPhone 17 Pro'nun kendi
ekran görüntüsü (1206 x 2622) orta ekran setine doğrudan uyar. Uygulama yalnız iPhone'daysa iPad, Apple Watch ve diğer cihaz
sekmeleri yine görünür; boş kalmaları gönderimi engellemez. Arama sonuçları için yeni yatay başlık görseli de isteğe bağlı.
Birden çok dilde her dil için ayrı set yüklenir; bir dilin seti yoksa ne gösterildiğini Apple'ın sayfasından kontrol et.

**Kaç tane ve hangi sırayla.** Her dil ve her cihaz seti için 1 ile 10 arası görsel. Set doluysa yenilerini yüklemeden önce eskileri sil. Arama sonuçlarında ilk görseller görünür; asıl satış onlarda:
1. Uygulamanın en güçlü anı, tek bakışta ne olduğu anlaşılsın.
2. Ana kullanım ya da oyunun temel döngüsü.
3. Uygulamayı farklı kılan özellik.
4-6. Diğer özellikler, ilerleme, ödül, ayarlar.

**Görüntüyü al.**
- Simulator'da: hedef cihazı aç, uygulamayı çalıştır, durum çubuğunu temizle, görüntüyü al:

```bash
# kurulu cihazları gör, en büyük ekranlı iPhone'u seç (adı Xcode sürümüne göre değişir)
xcrun simctl list devices available
xcrun simctl boot "iPhone 17 Pro Max"
xcrun simctl status_bar booted override --time 9:41 --batteryState charged --batteryLevel 100 --wifiBars 3 --cellularBars 4
xcrun simctl io booted screenshot app-store/ekran/ham/01.png
```

- Uygulamada istenen ekrana gitmek: ajan ekrana dokunamıyorsa kullanıcıdan o ekranı açmasını iste ve sonra görüntüyü al;
  ya da yalnız test için bir başlangıç parametresi ekle (ör. `-ekran magaza`) ve uygulama doğrudan o ekranla açılsın. Bu parametre
  mağaza build'inde çalışmamalı. XCUITest ya da Maestro gibi bir arayüz testi aracı kuruluysa onunla gezilir.
- Oyun motorunda (Godot, Unity) ve Simulator'ın açamadığı uygulamada: oyun, istenen ölçüdeki bir ekran dışı görünüme (Godot'ta
  `SubViewport`, boyu 1290 x 2796) çizdirilip o görünümün karesi kaydedilir. Pencereyi büyütmek işe yaramaz: işletim sistemi pencereyi
  ekran boyuna kırpar ve görüntü 1290 x 1018 gibi yanlış bir ölçüde çıkar. Çıktının ölçüsünü her seferinde ölç.
- Gerçek iPhone'da: ekran görüntüsü al (yan tuş + ses açma), fotoğrafları Mac'e aktar. Cihazın ölçüsü Apple'ın istediğiyle aynı
  değilse görüntü aşağıdaki çerçevenin içine ölçeklenerek yerleştirilir.

**Görseli tasarla.** Üç yaygın düzen var; kullanıcıya örnekle göster, birini seçsin:
- **Başlık bandı:** üstte 2-5 kelimelik başlık, uygulamanın renginde zemin; altta gerçek ekran, hafif yuvarlatılmış köşe.
- **Telefon çerçevesi:** iki satırlık kanca başlık (ikinci satır vurgu renginde), ortada telefon çerçevesinin içinde gerçek ekran,
  arka planda aynı karenin bulanık hali, yanlarda uygulamanın kendi öğelerinden küçük etiketler. Oyunlarda canlı durur.
- **Bantsız tam ekran:** görsel uygulamanın kendi karesi, üstünde yalnız kısa bir başlık. Oyunun kendisi zaten güçlüyse en sadesi.
- Hangisi seçilirse seçilsin bütün görsellerde aynı yazı tipi, aynı renk, aynı düzen.
- Telefon çerçevesi kullanılacaksa ekran cihazın güvenli alanıyla (safe area) çekilmiş olmalı. Oyun motorunda ya da masaüstünde
  alınan kare bu payı taşımaz ve çerçevedeki Dynamic Island üst çubuğun üstüne biner. Çözüm: yalnız test için bir başlangıç
  parametresiyle üst ve alt güvenli alan payını iPhone'daki kadar zorlamak (1170 genişlikte üstte yaklaşık 190, altta yaklaşık
  106 birim).
- Yan etiketler uygulamanın kendi öğelerinden yapılırsa (+1, x2, altın simgesi, yıldız) her dilde aynı kalır, çeviri gerekmez.
- Çok dilli başlıkta yazı tipinin o alfabeyi taşıdığını kontrol et (ör. `fontTools` ile karakter haritası): Latin yazı
  tiplerinin çoğunda Kiril, Çince-Japonca-Korece ve Arap harfi yok. Arapça başlık sağdan sola ve harf birleştirmeyle yazılır
  (Pillow'da `raqm`, `direction="rtl"`), sağa hizalanır; seçilen Arapça yazı tipinde 0-9 rakamları ve + işareti de olmalı.
- Sahte arayüz ve uygulamada olmayan ekran yok. Açılış ekranı ya da giriş ekranı satış görseli olmaz; uygulama kullanılırken görünmeli (kural 2.3.3).

Ajan bunu kodla üretir: her görsel için bir HTML sayfası (tam piksel ölçüsünde) yazar ve tarayıcıyla PNG'ye çevirir, ya da
Python (Pillow) ile birleştirir. Çıktı: `app-store/ekran/<dil>/01.png`, `02.png`... Her dosyanın ölçüsünü kontrol edip tabloya yazar.

Görsel üretim modeli (GPT Image, Gemini, Midjourney vb.) yalnız arka plan süsü için kullanılabilir; uygulamanın ekranı her zaman
gerçek ekran görüntüsünden gelir. Arka plan için örnek prompt:

```text
Mobil uygulama mağaza görseli için sade arka plan, dikey 1320 x 2868 piksel, uygulamanın ana renkleri [renkler], yumuşak ışık, üstte başlık için boş alan, ortada telefon ekranı için boş alan, yazı yok, logo yok, karakter yok.
```

Başlık metinleri için ajana verilecek prompt:

```text
Bu uygulamanın ekran görüntüleri için her görsele 2-5 kelimelik bir başlık yaz. Her başlık o ekranda gerçekten görünen şeyi anlatsın, abartma ve doğrulanmamış rakam olmasın. Seçtiğim her dil için ayrı yaz, birebir çevirme.
```

---

## Adım 4: Tanıtım videosu (App Preview)

Tanıtım videosu zorunlu değil ama oyunlarda ve görsel uygulamalarda indirmeyi belirgin şekilde etkiler. Mağazada sessiz ve
otomatik oynar, ilk saniyeler her şeydir.

**Önce karar: konacak mı?** Telefonun ekran kaydından kesilip yapılan video ürün sayfasında amatör durur; gerçek gönderimde bu
yüzden kaldırıldı. Ya temiz, kurgulanmış bir oynanışla yapılır ya da hiç konmaz: videosuz sayfa, kötü videolu sayfadan iyidir.
Telefon kaydının asıl yeri inceleme ekidir (Adım 8).

**Kurallar ve ölçüler.** 

| Konu | Kural |
| --- | --- |
| Süre | 15-30 saniye |
| Adet | her cihaz seti ve her dil için en çok 3 |
| Dikey ölçü | iPhone (Dynamic Island ve Face ID modellerinin hepsi): 886 x 1920. iPad 13 ve 11 inç: 1200 x 1600. Yatayda yer değiştirir. |
| Kare hızı | en çok 30 fps |
| Biçim | H.264 (.mov, .m4v ya da .mp4, 10-12 Mbps, en çok High Profile 4.0) ya da ProRes 422 HQ (.mov) |
| Ses | stereo, AAC 256 kbps, 44,1 ya da 48 kHz |
| Dosya boyutu | en çok 500 MB |
| Kapak karesi | varsayılan 5. saniye; onaylanmış videoda değiştirmek videoyu yeniden incelemeye sokar |

İçerik kuralları: yalnız uygulamanın içinden alınmış görüntü; insan, el, telefonu tutan biri yok; oyunsa ara sahneden çok
oynanış; belirli fiyat ve tarih yok; her yaşa uygun; kullanılan müziğin hakkı uygulama sahibinde olmalı. Seslendirme ve ekran yazısı serbest.
Yüklenen video işlenirken 24 saate kadar bekleyebilir ve işleme bitmeden sürüm incelemeye eklenemez. Videoyu gönderimden önce erken yükle.

**Senaryo (15-30 sn).** Ajan önce `app-store/video/senaryo.md` yazar:

| Saniye | Ne görünür |
| --- | --- |
| 0-3 | En etkileyici an. Açılış ekranı, logo, menü değil. |
| 3-15 | Temel döngü: kullanıcı ne yapıyor, ne kazanıyor. |
| 15-25 | İlerleme, büyüyen sonuç, zor an, ödül. |
| Son 3 sn | Sakin bir kare: video başa sarınca göze batmasın. |

Ekrandaki yazılar kısa olsun (en çok 3-4 kelime), ses kapalıyken de anlaşılsın.

**Kaydı al.**

```bash
# Simulator'da: uygulama açıkken başlat, 35 saniye sonra kendisi durur
xcrun simctl io booted recordVideo --codec h264 app-store/video/ham.mov &
KAYIT=$!; sleep 35; kill -INT $KAYIT; wait $KAYIT
```

Gerçek iPhone'da: Mac'te QuickTime > Yeni Film Kaydı > kamera olarak iPhone'u seç, ya da iPhone'un kendi ekran kaydı.
iPhone'un ekran kaydı oyunun sesini almayabilir (ses izi var ama boş); sesi ölçmeden kullanma. Kayıt HEVC ve büyüktür
(2 dakika yaklaşık 250 MB). Sahne geçişleri yarım saniyelik koyu kareler bırakabilir; kesim noktalarını her karenin
parlaklığını ölçerek seç.

**Apple'ın ölçüsüne çevir** (ffmpeg). Örnek, dikey iPhone videosu için:

```bash
ffmpeg -i app-store/video/ham.mov -f lavfi -i anullsrc=r=44100:cl=stereo \
  -vf "scale=886:1920:force_original_aspect_ratio=increase,crop=886:1920,fps=30" \
  -map 0:v -map 1:a -c:v libx264 -profile:v high -level 4.0 -pix_fmt yuv420p \
  -b:v 11M -maxrate 12M -bufsize 24M -c:a aac -b:a 256k -ar 44100 -ac 2 \
  -shortest -t 30 app-store/video/app-preview.mp4
```

Bu komut kaydın sesini atıp yerine sessiz bir stereo ses izi koyar; kaydın kendi sesi kullanılacaksa `-map 1:a` yerine `-map 0:a` yazılır ve ikinci giriş kaldırılır. Süre 15 saniyenin altına düşmemeli. Komut görüntüyü 886 x 1920'ye doldurup taşan kenarı kırpar; siyah bant eklenmez, önemli bir şey kenarda kalıyorsa kayıt ona göre alınır. Ajan çıktının ölçüsünü, kare hızını ve süresini `ffprobe` ile ölçüp
`app-store/video/kontrol.md`'ye yazar, kapak karesi (poster frame) için en güçlü saniyeyi önerir.

---

## Adım 5: Gizlilik

Apple her uygulamadan iki şey ister: herkesin açabildiği bir **gizlilik politikası adresi** ve App Store Connect'teki
**App Privacy** sorularının doğru cevapları (mağaza sayfasındaki "gizlilik etiketi"). İkisi de koddaki gerçek davranışla aynı olmalı.

**1. Veri tablosu çıkar.** Kodu ve SDK listesini tara, `app-store/veri-tablosu.md` dosyasına yaz:

| Veri | Nereden | Neden | Kullanıcıya bağlı mı | Takip için mi |
| --- | --- | --- | --- | --- |
| ör. Reklam kimliği | AdMob | Reklam | Hayır | Evet (izin verilirse) |
| ör. Çökme kayıtları | Crashlytics | Hata düzeltme | Hayır | Hayır |
| ör. E-posta | Giriş ekranı | Hesap | Evet | Hayır |

Sık görülen SDK'ların topladıkları: reklam SDK'ları (cihaz kimliği, reklam etkileşimi, kaba konum), analiz SDK'ları
(uygulama içi etkileşim, cihaz kimliği), hata takibi (çökme ve performans verisi), ödeme altyapısı (satın alma geçmişi,
kullanıcı kimliği), giriş servisleri (e-posta, ad). Kesin liste için her SDK'nın kendi "App Store privacy" sayfasına bak.
Hiç veri toplamıyorsa bunu da açıkça yaz: App Privacy'de "Data Not Collected" seçilir.

**Reklam varsa ayrıca:**
- `app-ads.txt` dosyası, mağaza kaydındaki pazarlama adresinin (Marketing URL; yoksa destek adresinin) alan adının kökünde durur ve reklam ağının panelinde
  doğrulanır; doğrulanmazsa reklam geliri kısılır.
- Avrupa, İngiltere ve İsviçre kullanıcıları için reklam ağının onay penceresi (ör. Google UMP) kurulur.
- Reklam ağının istediği `SKAdNetworkItems` listesi `Info.plist`'e eklenir.
- Onay ve takip izni pencereleri reddedilse de uygulama aynı çalışır; bu, inceleme notunda da yazılır.

**2. Gizlilik politikası.** Veri tablosundan seçilen dillerde sade bir sayfa yaz (`app-store/gizlilik-politikasi.md` ve
`.html`). İçinde: hangi veri, neden, kimlerle paylaşılıyor (SDK adlarıyla), ne kadar saklanıyor, kullanıcı nasıl sildirir,
çocuklar, iletişim e-postası, son güncelleme tarihi. Sayfa herkese açık bir adreste durmalı: kendi siteniz, GitHub Pages ya da
herkese açık bir Notion sayfası. Adresi kullanıcıdan al, uydurma. Aynı link uygulamanın içinde de olmalı, ör. Ayarlar ekranında (kural 5.1.1(i)).

**3. App Privacy cevapları.** Veri tablosunu App Store Connect'teki sorulara çevir (`app-store/app-privacy.md`): her veri
türü için "toplanıyor mu", "ne amaçla", "kullanıcının kimliğine bağlı mı", "takip için kullanılıyor mu". Kullanıcı bunları
App Store Connect > uygulama > App Privacy sayfasında işaretler. Bu cevaplar sonradan yeni sürüm göndermeden de güncellenebilir.

**4. Takip izni (ATT).** Uygulama reklam kimliğini (IDFA) kullanıyor ya da kullanıcıyı başka şirketlerin uygulama ve
sitelerinde izliyorsa, bunu yapmadan önce App Tracking Transparency penceresiyle izin istemeli. `Info.plist`'e
`NSUserTrackingUsageDescription` eklenir; kullanıcı reddederse takip yapılmaz ve uygulama yine tam çalışır (kural 5.1.2).
Reklam ve analiz SDK'ları izin penceresinin cevabından sonra başlatılır; izinden önce reklam kimliği okunmamalı.

**5. İzin metinleri.** Kamera, mikrofon, fotoğraf, konum gibi izinlerin her biri için `Info.plist`'te neden istendiğini anlatan
açık bir cümle olmalı. Kullanılmayan izni ekleme. İzni kullanıcı o özelliğe ilk dokunduğunda iste, açılışta toplu isteme.

**6. Hesap silme.** Uygulamada hesap açılabiliyorsa hesabı silme de uygulamanın içinden yapılabilmeli. Hesabı yalnız dondurmak yetmez; Apple ile Giriş kullanılıyorsa jetonlar da iptal edilir (kural 5.1.1(v)).

---

## Adım 6: Yaş sınırı, kategori, fiyat, ülkeler

**Yaş sınırı.** Apple Temmuz 2025'te yaş sınırlarını 4+, 9+, 13+, 16+ ve 18+ olarak yeniledi ve ankete yeni sorular ekledi: uygulama içi ebeveyn denetimi, yaş doğrulama, yetenekler (kullanıcı içeriği, mesajlaşma, reklam), sağlık ve esenlik konuları, şiddet temaları, ganimet kutusu ve kumar benzeri mekanik. Anketi yeni sorularla cevaplamamış uygulamaların güncellemesi gönderimde durdurulur.
Kasım 2026'da iki soru daha geldi: konum paylaşımı ve tanışma/ilişki. Yeni uygulamada ikisi boş gelir ve hemen cevaplanmalı;
mevcut uygulamalar için son tarih 15 Ocak 2027. Bu uyarı API'de değil sürüm sayfasının üstünde görünür. API ile doldurulursa
ikisi de evet/hayır (boolean) alanıdır (`sharedLocation`, `datingAndRelationships`); metin değeri gönderilirse 409 hatası döner.
Bütün kaydı baştan kuran bir betik sonradan yeniden çalıştırılırsa elle düzeltilmiş yaş cevaplarını ezer; metin güncellemesi
için yalnız metne dokunan ayrı bir adım kullan. Ajan uygulamayı tarar ve her soruya önerdiği cevabı gerekçesiyle `app-store/yas-siniri.md`
dosyasına yazar: şiddet (çizgi film tarzı ya da gerçekçi), korku, kumar ya da kumara benzer mekanik (ör. ganimet kutusu),
kullanıcıların birbirine mesaj atması ya da içerik paylaşması, sınırsız web erişimi, reklam. Cevaplar dürüst verilir; yanlış yaş
sınırı red ya da yayından kaldırma sebebidir.

**Kategori.** Bir ana, bir yardımcı kategori. Oyunsa ana kategori "Games" ve altında tür (Action, Strategy, Casual...).

**Fiyat ve ülkeler.** Ücretsiz ya da bir fiyat seviyesi; satışın yapılacağı ülkeler. Ücretli uygulama ve satın alma için Paid
Apps Agreement şart (Adım 7). Oyunlar Çin anakarasında devletin verdiği oyun lisansı olmadan yayınlanamaz; lisans yoksa ülke
listesinden Çin çıkarılır (Çin çıkarıldıysa sürüm sayfasındaki Çin'e özel güvenlik ve yapay zeka beyanı uyarıları gönderimi
engellemez). Mağaza sayfasının ana dili hedef kitleye göre seçilir; çok ülkeye açılacaksa İngilizce ana dil, diğerleri
yerelleştirme olarak eklenir. Mağaza sayfası, uygulamanın arayüzünde olmayan dillerde de yerelleştirilebilir; o zaman her dilin
açıklamasına uygulamanın gerçekte hangi dillerde olduğu yazılır (ör. "Spielsprache: Englisch und Türkisch"), yoksa kullanıcı
kendi dilinde arayüz bekler.

**Avrupa Birliği.** Her geliştirici hesabı AB Dijital Hizmetler Yasası için durumunu beyan etmek zorunda. Tüccar (trader) olan; adres, telefon ve e-posta verir (doğrulama kodlarıyla), bir belge yükler ve bu bilgiler 27 AB ülkesinde ürün sayfasında herkese görünür. Tüccar olmayan, Business > Agreements > Compliance bölümünde "This is not a trader account" seçer. Durumu girilmemiş uygulamalar 17 Şubat 2025'ten beri AB mağazasından kaldırılıyor. Hangi durumun size uyduğu hukuki bir karar; ajan seçmez, kullanıcıya sorar.

**Telif ve içerik hakları.** Uygulamadaki görsel, müzik, yazı tipi ve modellerin kullanım hakkı olmalı. Ajan projedeki hazır
varlıkları (asset) ve lisans dosyalarını listeler; lisansı belirsiz olanları kullanıcıya sorar. App Store Connect'te "Content
Rights" sorusu buna göre cevaplanır.

---

## Adım 7: Uygulama içi satın alma ve abonelik

Uygulamada satın alma yoksa bu adımı atla.

**0. Önce sözleşme.** Ücretli uygulama, satın alma ya da abonelik için App Store Connect > Business bölümünde **Paid Apps
Agreement** imzalı, banka ve vergi bilgileri tamam olmalı. Bu olmadan satın alma testte bile ürün döndürmez. Sözleşmenin, vergi formunun ve banka bilgisinin "Active" olması günler
sürebilir; işin en başında başlatılmalı, yoksa boş kalan satın alma ekranı 2.1 kuralından red getirir. Bu adım kullanıcının.

**1. Ürünleri tasarla** (`app-store/abonelik.md`):

| Tür | Ne için | Örnek ürün kimliği |
| --- | --- | --- |
| Tüketilebilir (consumable) | Biten şey: altın, can, ipucu paketi | `com.sirket.uygulama.altin100` |
| Tüketilmeyen (non-consumable) | Bir kez alınır, kalır: reklamsız sürüm, bölüm paketi | `com.sirket.uygulama.reklamsiz` |
| Otomatik yenilenen abonelik | Süreli erişim: Premium aylık, yıllık | `com.sirket.uygulama.premium.yillik` |

Ürün kimliği sonradan değişmez ve silinse bile yeniden kullanılamaz; dikkatli seç.

**2. Abonelik grubu.** Aynı şeye erişim veren planlar (Premium aylık, Premium yıllık) tek grupta durur; kullanıcı grupta aynı anda
tek plana abone olur. Grubun içinde planları en çok şey verenden en aza sırala (seviye 1 en üst plan). Aylıktan yıllığa geçiş böyle çalışır.

**3. Her ürün için doldurulacaklar:**

| Alan | Sınır |
| --- | --- |
| Referans adı (mağazada görünmez) | 64 karakter |
| Ürün kimliği | 100 karakter, bir kez kullanılır |
| Görünen ad (her dil) | 2-30 karakter |
| Açıklama (her dil) | 45 karakter |
| İnceleme ekran görüntüsü | satın alma ekranının görüntüsü, ekran görüntüsü ölçülerinden biri |
| İnceleme notu | 4.000 karakter |
| Tanıtım görseli (isteğe bağlı) | 1024 x 1024 |

Abonelik süreleri: 1 hafta, 1, 2, 3 ya da 6 ay, 1 yıl. En kısa süre 7 gün (kural 3.1.2(a)). Bir grupta en çok 100 abonelik.

**4. Deneme ve teklifler.** Yeni abonelere ücretsiz deneme, ilk dönemlerde indirimli fiyat ya da ilk dönemi peşin ödeme verilebilir (introductory offer); her abonelik için her ülkede tek giriş teklifi olur. Mevcut ya
da eski abonelere promosyon teklifleri, teklif kodları ve geri kazanma teklifleri ayrıca kurulur.

**5. Satın alma ekranı (paywall) şartları, kural 3.1.2.** Satın alma ekranında şunlar açıkça görünmeli:
- planın adı, süresi ve yenileme fiyatı; ekrandaki en belirgin fiyat bu olmalı (ör. "Yıllık, 499,99 TL / yıl"),
- planın neler verdiği,
- deneme varsa deneme bitince ne kadar ücret alınacağı ve aboneliğin kendiliğinden yenileneceği,
- çalışan **Kullanım Koşulları (EULA)** ve **Gizlilik Politikası** linkleri,
- **"Satın alımları geri yükle"** düğmesi (ya da hesapla giriş yapıp aboneliği geri getirme yolu).
Fiyatı küçük ve soluk yazıp ücretsiz denemeyi büyük göstermek red sebebidir.

**6. Mağaza tarafında linkler.** Apple, Kullanım Koşulları ve Gizlilik Politikası linklerinin hem uygulamada hem mağaza
metinlerinde olmasını istiyor. Gizlilik adresi App Store Connect'te zorunlu alandır. Kullanım Koşulları için ya Apple'ın
standart EULA linki açıklamanın sonuna eklenir ya da uygulamaya özel EULA App Store Connect'teki "License Agreement" alanına girilir.

**7. Kod tarafı.** Satın almayı StoreKit 2 ya da RevenueCat gibi bir altyapıyla kur; motor eklentisi kullanılıyorsa (Godot,
Unity, Expo) onun belgesine uy. Satın alma doğrulanmadan premium açılmasın, uygulama yeniden açılınca abonelik durumu kontrol edilsin.
Satın alınan şey (altın, kilit açma) kullanıcının kaydına yazıldıktan sonra işlem bitirilir (finish); önce bitirilirse uygulama
kapanınca satın alma kaybolur. Ürünler mağazadan yüklenemezse satın alma kartları gizlenir, boş ya da fiyatsız düğme gösterilmez.

**8. Test.** Önce Xcode'daki StoreKit Configuration dosyasıyla yerel test, sonra cihazda sandbox hesabıyla (iPhone Ayarlar >
Geliştirici > Sandbox hesabı), sonra TestFlight. TestFlight'taki satın almalar ücret almaz.

**9. İlk gönderim.** İlk satın alma ürünleri ve ilk abonelik bir uygulama sürümüyle birlikte incelemeye gönderilir: sürüm
sayfasında "In-App Purchases and Subscriptions" bölümünden ürünleri seç. İlk ürünler App Store Connect API ile gönderime
eklenemeyebiliyor; o durumda kullanıcı her ürünün sayfasında web'den ekler. Gönderim geri çekilirse ürünler "Developer Rejected"
görünür; bu normaldir, bir sonraki gönderimde yeniden eklenir.

### Reklam (AdMob ve benzeri)

Uygulamada reklam yoksa bu bölümü atla. Gizlilik tarafı (onay penceresi, ATT, `app-ads.txt`) Adım 5'te; burada kurulum ve
oyuncuyu kaçırmayan sıklık var. Kurallar gerçek bir mobil oyunun App Store gönderiminden çıktı. Kararlar `app-store/abonelik.md`
dosyasında "Reklam" başlığı altına yazılır.

**1. Hesap işleri kullanıcının.** Reklam ağı hesabı (ör. AdMob), uygulama kaydı, ödeme ve vergi bilgisi kullanıcıya aittir.
Ajan kullanıcıdan uygulama kimliğini (`ca-app-pub-...~...`) ve reklam birimi kimliklerini ister; bunları uydurmaz.

**2. Geliştirirken test reklamı.** Debug build'de reklam ağının resmi test kimlikleri kullanılır, gerçek kimlik yalnız release
build'de. Kendi reklamına tıklamak hesabı kapattırabilir.

**3. Kurulum.** Motorun yaygın eklentisi kullanılır: Godot'ta topluluğun AdMob eklentisi (iOS eklentisi dışa aktarmada açılır),
React Native/Expo'da `react-native-google-mobile-ads`, Unity'de Google Mobile Ads paketi. `Info.plist`'e
`GADApplicationIdentifier` ve reklam ağının istediği `SKAdNetworkItems` listesi eklenir. Açılış sırası: önce onay penceresi
(Avrupa, İngiltere, İsviçre için UMP), sonra ATT izni, en son reklam SDK'sı başlatılır. Godot'ta gizlilik bildiriminde takip
kapalı kalır (`privacy/tracking_enabled=false`); açıp alan adı listesini boş bırakmak build'i ITMS-91064 ile geri çevirtir.

**4. Sıklık: oyuncuyu kaçırmayan düzen.** Ajan bunu kullanıcıyla konuşup koda yazar; örnek düzen:
- İlk oturumda reklam yok.
- Ödüllü reklam hep isteğe bağlı: ikinci şans, iki kat ödül, ek sandık. Oyuncu seçer, ödül reklam bitince verilir.
- Geçiş reklamı seyrek: ilk birkaç bölümden sonra, en çok birkaç zaferde bir, oturumda üst sınırlı; hiçbir zaman oynanışın ortasında ya da
  uygulama açılırken değil.
- Satın alma yapan oyuncuya geçiş reklamı yok; "Reklamları kaldır" tüketilmeyen ürün olarak satılabilir (Adım 7).
- Reklam yüklenemezse oyun beklemez, düğme gizlenir.

**5. Mağaza tarafı.** App Store Connect'te App Privacy cevaplarına reklam SDK'sının topladıkları girilir (Adım 5), yaş sınırı
anketinde reklam "var" işaretlenir (Adım 6). Uygulama mağazada yayınlanınca reklam ağı panelinde mağaza kaydına bağlanır ve
`app-ads.txt` doğrulanır; o zamana kadar reklam doluluk oranı düşük olabilir, bu normaldir.

---

## Adım 8: İnceleme notları ve sık red sebepleri

App Review bir insan inceler. Apple'ın verisine göre çözülmeyen sorunların yüzde 40'tan fazlası 2.1 (eksiksizlik) kuralından geliyor.
Gönderimden önce hepsini tek tek kontrol et:

| Kural | Ne demek | Ne yap |
| --- | --- | --- |
| 2.1 Uygulama eksiksizliği | Çökme, çalışmayan düğme, boş ekran, "yakında" yazan bölüm, giriş yapılamayan hesap, kapalı sunucu | Temiz kurulumla baştan sona dene. Giriş varsa süresi dolmayan bir demo hesap ver. Yarım özelliği kaldır, sunucu inceleme boyunca açık kalsın. |
| 2.3 Doğru metadata | Ekran görüntüsü ya da açıklama uygulamada olmayan şeyi gösteriyor; başlıkta fiyat, rakip adı, gereksiz anahtar kelime | Görseller gerçek ekranlardan çıksın, metinde yalnız var olan özellik olsun. |
| 2.3.x Platform adları | Açıklamada Android, Google Play gibi başka platform adları | Kaldır. |
| 4.2 En az işlev | Sadece bir web sitesini saran ya da çok az iş yapan uygulama | Uygulamaya özgü, cihazda çalışan gerçek değer göster. |
| 4.3 Spam | Aynı şablondan çıkmış, mağazada çok benzeri olan uygulama, aynı uygulamanın birden çok kopyası | Kendi tasarımın, kendi içeriğin olsun; tek uygulama, tek paket kimliği. |
| 3.1.1 Uygulama içi satın alma | Dijital içerik ya da özelliği Apple dışı ödemeyle satmak | Dijital içerik ve abonelik StoreKit ile satılır. |
| 3.1.2 Abonelik | Fiyat, süre, otomatik yenileme, Koşullar ve Gizlilik linkleri eksik | Adım 7'deki satın alma ekranı listesini uygula. |
| 4.8 Giriş servisleri | Ana giriş Google ya da Facebook gibi bir dış servis | Yanına yalnız ad ve e-posta isteyen, e-postayı gizleme seçeneği olan eşdeğer bir giriş ekle (ör. Apple ile Giriş). |
| 5.1.1 Veri toplama | Gereksiz izin, zorunlu kayıt, belirsiz izin metni | İzni yalnız gerektiğinde iste, metinde nedenini açık yaz. Kayıt zorunlu değilse zorunlu tutma. |
| 5.1.1(v) Hesap silme | Hesap açılabiliyor ama uygulamanın içinden silinemiyor | Ayarlara "Hesabımı sil" ekle, verileri gerçekten sil. Dondurmak yetmez. |
| 5.1.2 Takip | İzin almadan reklam kimliği ya da uygulamalar arası takip | App Tracking Transparency izni iste, izin yoksa takip etme. |

**İnceleme notu.** Apple yeni uygulamalarda çoğu zaman gönderimi bekletip altı soruluk bir bilgi isteği gönderiyor
(kural 2.1, "Information Needed"). Bu altı soruyu baştan cevaplayan not bu turu atlatır. Not `app-store/inceleme-notu.md`
dosyasına yazılır, App Store Connect'te "App Review Information" bölümündeki notlar alanına girer:

```text
1. RECORDING: A screen recording is attached (walkthrough.mp4). It was captured on a physical iPhone running this exact build. It shows [launch, main screens, the purchase flow in sandbox].

2. PURPOSE AND AUDIENCE: [App name] is a [what it is] for [who]. [What the user does in two sentences.]

3. HOW TO ACCESS: [No account needed / Demo account: user / password]. [Step by step path to every main feature. For games: how to pass each step the reviewer could get stuck on, including codes and puzzle answers.]
PAID CONTENT: [Where the store is, what each product gives, where Restore Purchases, Terms and Privacy links are.]

4. EXTERNAL SERVICES: [Every SDK and service: ads, analytics, payments, backend, AI. Consent and tracking prompts, and that the app works the same if they are denied.]

5. REGIONAL DIFFERENCES: [The features are the same in all regions / what differs and why.]

6. THIRD-PARTY MATERIAL: [Who made the content; licenses for fonts, music, models. Regulated industry or gambling: none / details.]
```

**Ek (varsayılan olarak koy):** Notun yanına en çok bir dosya eklenebilir; yenisini koymadan önce eskisi silinir. Yeni oyun ve
uygulamalarda Apple çoğu zaman 2.1 "Information Needed" ile gerçek cihaz kaydı istiyor, bu yüzden kayıt baştan eklenir; "can be
sent on request" yalnız son çare. En işe yarayan ek, incelenecek build'in gerçek iPhone'da çekilmiş ekran kaydı: açılıştan
başlar, ana özellikleri ve sandbox satın almayı gösterir. Baştaki ve sondaki Denetim Merkezi, bildirim çubuğu ve kilit ekranı
kareleri kesilir. iPhone kaydı büyük HEVC olduğu için H.264 MP4'e çevrilir; 720 piksel genişlik ve 30 fps yeter:

```bash
ffmpeg -ss 1.5 -to 129 -i kayit.MP4 -vf "scale=720:-2,fps=30" -c:v libx264 -crf 25 -pix_fmt yuv420p \
  -c:a aac -b:a 128k -movflags +faststart app-store/inceleme-kaydi.mp4
```

(2 dakikalık kayıt yaklaşık 23 MB olur.) Notun 1. maddesi ekte sırayla ne göründüğünü sayar.

İnceleme notu en çok 4.000 bayt, İngilizce yazılır. Demo hesabın süresi dolmamalı. Aynı bölümde incelemecinin ulaşabileceği
kişinin adı, soyadı, e-postası ve uluslararası biçimde telefon numarası da zorunlu; bunları kullanıcıdan al. Giriş SMS kodu ya
da iki adımlı doğrulama istiyorsa demo hesap için sabit bir test kodu tanımla ve nota yaz, incelemeci SMS alamaz.

---

## Adım 9: Yükleme, TestFlight ve gönderim

**1. Arşivle ve yükle.** Yükleme yolu kullanıcının tercihi; hepsi aynı yere gider:

- **Xcode:** Product > Archive, sonra Organizer'da Distribute App > App Store Connect.
- **Komut satırı:** `exportOptions.plist` içinde `method` = `app-store-connect`, `destination` = `upload`, `teamID` = takım kimliği:

```bash
xcodebuild -project Uygulama.xcodeproj -scheme Uygulama -configuration Release \
  -archivePath build/Uygulama.xcarchive -allowProvisioningUpdates archive
xcodebuild -exportArchive -archivePath build/Uygulama.xcarchive \
  -exportOptionsPlist exportOptions.plist -exportPath build/yukleme -allowProvisioningUpdates
```

- **Transporter:** Mac App Store'daki Transporter uygulamasına `.ipa` dosyasını sürükle.
- **Diğer yollar:** `xcrun altool --upload-app`, App Store Connect API ya da Xcode Cloud.
- **Expo:** `eas build -p ios --profile production` ve `eas submit -p ios`.

Yüklenen build birkaç dakika ile yarım saat arasında işlenir, sonra App Store Connect'te görünür. İşleme sırasında Apple
sorun bulursa geliştirici hesabının e-postasına yazar; App Store Connect sayfası sebebi göstermeyebilir. Build listede geçerli
görünse bile birkaç dakika sonra "Invalid Binary" olabilir (ör. gizlilik bildiriminde takip açık ama alan adı listesi boş:
ITMS-91064). Yükledikten sonra kullanıcı o e-posta kutusuna bakar; ajan bunu kullanıcıya hatırlatır.

**İsteğe bağlı: ajana yükleme yetkisi.** Kullanıcı App Store Connect > Users and Access > Integrations bölümünden "App Manager"
rolünde bir App Store Connect API anahtarı oluşturup anahtar dosyasını (`.p8`), Key ID'yi ve Issuer ID'yi ajana verirse, ajan metinleri, ekran görüntülerini, videoyu ve inceleme
notunu kendisi yükleyebilir. Bu üçü gizlidir: repoya girmez, anahtar dosyası `.gitignore`'a eklenir.

API ile çalışırken bilinen tuzaklar:
- **Dil eklemek iki kayıttır.** Ad, alt başlık ve gizlilik adresi uygulama bilgisinde (`appInfoLocalizations`); açıklama,
  anahtar kelime, tanıtım metni, destek ve pazarlama adresi sürümde (`appStoreVersionLocalizations`). Uygulama bilgisine dil
  eklenince Apple sürüm tarafını kendisi açar; ardından sürüm yereli POST edilirse 409 "already exists" döner. Doğru sıra: uygulama
  bilgisine POST, sürüm yerellerini GET, sonra PATCH.
- **Görsel yüklemek üç adımdır:** dosya adı ve boyutuyla kayıt (POST), dönen `uploadOperations` adreslerine dosyanın parçaları
  (PUT), sonra `uploaded: true` ve md5 `sourceFileChecksum` ile onay (PATCH). `assetDeliveryState` COMPLETE olana kadar beklenir.
  Görsel değiştirirken önce eskisi silinir.
- **Video** aynı yolla yüklenir; önce dosya, sonra video işlemesi biter (birkaç dakika sürebilir). İnceleme eki
  (`appStoreReviewAttachments`) inceleme bilgisine bağlanır.
- **Build'i sürüme bağlamak** sürümün `build` ilişkisini güncellemektir; TestFlight'taki "neyi test et" metni dil başına yazılır.

**İsteğe bağlı: ajan App Store Connect'i tarayıcıdan doldursun.** Ajanın tarayıcı kullanma özelliği varsa (Claude'un Chrome
eklentisi, ChatGPT ve Codex'in tarayıcısı gibi), API anahtarı olmadan da App Store Connect sayfalarını kendisi doldurabilir:
uygulama kaydı (ad, paket kimliği, SKU), uygulama bilgileri, fiyat ve ülkeler, yaş sınırı anketi, App Privacy soruları, satın alma
ürünleri, sürüm sayfasındaki metinler, ekran görüntüleri ve video, inceleme notu. Kaynak hep `app-store/` klasöründeki hazır
dosyalardır; ajan sayfaya yazarken yeni metin uydurmaz.
- Giriş, şifre, iki adımlı doğrulama, sözleşme, banka ve vergi formu kullanıcının; ajan bu sayfalarda durur ve kullanıcıyı çağırır.
- Her sayfadan sonra "Save" ve sayfanın üstündeki uyarılar okunur; kırmızı uyarı kalırsa sonraki sayfaya geçilmez.
- Son adımda ajan sürüm sayfasını baştan sona okur, eksik kalanları listeler ve "Add for Review" ekranını açar. Göndermeyi
  varsayılan olarak kullanıcı yapar; kullanıcı açıkça "sen gönder" derse ajan "Submit for Review"a basar ve durumun "Waiting for
  Review" olduğunu doğrular.

**Build ve sürüm numarası.** Görünen sürüm (`CFBundleShortVersionString`, ör. 1.0.0) mağazada görünür; build numarası
(`CFBundleVersion`) her yüklemede artar. Godot 4'te ikisi iOS dışa aktarma ayarında `application/short_version` ve
`application/version`; yalnız iPhone için `application/targeted_device_family=0` seçilir, yoksa iPad ekran görüntüleri de zorunlu olur.

**2. TestFlight.** İç test: App Store Connect ekibinden en çok 100 kişi, inceleme yok. Dış test: davet ya da herkese açık
linkle en çok 10.000 kişi; ilk dış build Apple incelemesinden geçer. TestFlight build'leri 90 gün sonra süresi dolar.
Gerçek cihazda bir tam tur oynanmadan incelemeye gönderme.

**3. Sürüm sayfası.** App Store Connect > uygulama > iOS sürümü: metinler, görseller, video, build, satın alma ürünleri,
inceleme notu, yaş sınırı, gizlilik. Yayın seçeneği: onaydan sonra kendiliğinden, elle ya da belirli bir tarihte.
Güncellemelerde istenirse kademeli yayın (phased release, ilk sürümde yok): güncelleme 7 günde yüzde 1, 2, 5, 10, 20, 50 ve 100 diye otomatik güncellemesi açık
kullanıcılara açılır; toplam 30 güne kadar durdurulabilir, istenince herkese açılır.

**4. Gönder.** Önce sürüm sayfası yenilenip baştan sona okunur: yeni anket soruları gibi uyarılar API'de değil sayfanın üstünde
çıkar. Erişilebilirlik (App Accessibility) bölümü boş kalabilir, gönderimi engellemez. "Add for Review" ve "Submit for Review"
düğmelerine kullanıcı basar. Gönderimden sonra sürüm "Prepare for Submission"dan "Waiting for Review"a geçer. İnceleme çoğu zaman bir iki gün sürer, ama
ilk gönderimlerde ve yoğun dönemlerde bir haftayı geçtiği de oluyor; çıkış tarihi bu payla planlanır.

**5. Red gelirse.** Sebep App Store Connect'te mesaj olarak gelir. Ajan mesajı okuyup ilgili kuralı bulur, düzeltmeyi yapar,
cevabı İngilizce ve kısa yazar; düzeltme kodda ise yeni build yüklenir. Sadece metadata sorunu ise build değişmeden düzeltilip
yeniden gönderilir. Mesaj red değil yalnız bilgi isteğiyse ("Information Needed") build değiştirilmez, mesaja cevap yazılır.
Yeniden gönderim sırası: yeni build'i sürüme bağla, sürüm sayfasında "Update Review", sonra gönderim
sayfasında "Resubmit to App Review".

**6. İncelemedeki sürümü değiştirmek.** İnceleme beklerken yeni bir build bağlamak gerekirse gönderim geri çekilir, yeni build
bağlanır, sonra yeniden gönderilir. Geri çekmek sıradaki yeri sıfırlayabilir; küçük bir düzeltme için gerekip gerekmediğini tart.

---

## Son kontrol listesi

Ajan bu listeyi `app-store/KONTROL.md` olarak kopyalar ve her satırı işaretler. Yapılamayanlar en üste, nedeniyle yazılır.

```text
TEKNİK
[ ] Paket kimliği, sürüm ve build numarası doğru, build numarası öncekinden büyük
[ ] 1024 x 1024 simge saydamlıksız, tüm simgeler yerinde
[ ] Yalnız kullanılan izinler var, her izin metni açık
[ ] Şifreleme beyanı (ITSAppUsesNonExemptEncryption) doğru
[ ] PrivacyInfo.xcprivacy var, SDK'ların gizlilik bildirimleri dahil
[ ] Güncel Xcode ve iOS SDK ile derlendi
[ ] TestFlight'taki build'in kendisi gerçek iPhone'da baştan sona denendi (kullanıcı; mümkünse iPad'de de)
[ ] Ağ yokken ya da yavaşken açılış ekranında takılmıyor

MAĞAZA
[ ] Her dilde ad, alt başlık, anahtar kelime, tanıtım metni, açıklama sınırların içinde
[ ] Ekran görüntüleri istenen ölçüde, ilk üçü en güçlü anlar, hepsi uygulamanın gerçek ekranı
[ ] Eski tasarımdan kalan orta ekran seti yok (yenilendi ya da silindi)
[ ] Mağaza dili arayüzde yoksa açıklamada uygulamanın gerçek dilleri yazıyor
[ ] Tanıtım videosu (varsa) süre, ölçü ve kare hızı kurallarına uygun, kapak karesi seçili
[ ] Destek adresi ve gizlilik politikası adresi açılıyor
[ ] Kategori, yaş sınırı anketi (konum paylaşımı ve tanışma soruları dahil), fiyat ve ülkeler seçildi
[ ] AB'de satılacaksa tüccar (trader) durumu girildi

GİZLİLİK
[ ] Veri tablosu koddaki gerçek davranışla aynı
[ ] App Privacy cevapları veri tablosuyla aynı
[ ] Takip varsa ATT izni isteniyor, reddedilince uygulama aynı çalışıyor
[ ] Reklam varsa app-ads.txt doğrulandı, AB onay penceresi ve SKAdNetworkItems var
[ ] Hesap varsa uygulamanın içinden silinebiliyor

SATIN ALMA (varsa)
[ ] Paid Apps Agreement, banka ve vergi tamam
[ ] Ürünler ve abonelik grubu kuruldu, inceleme görselleri yüklü
[ ] Satın alma ekranında fiyat, süre, yenileme, Koşullar ve Gizlilik linkleri, geri yükle düğmesi var
[ ] Sandbox ve TestFlight'ta satın alma ve geri yükleme denendi
[ ] Ürünler sürüm sayfasında seçildi

GÖNDERİM
[ ] İnceleme notu altı maddeyle yazıldı, gerekiyorsa demo hesap ve takılınacak yerlerin çözümü var
[ ] Gerçek iPhone'da çekilmiş ekran kaydı nota eklendi (H.264, Denetim Merkezi kareleri kesik)
[ ] İnceleme iletişim kişisi (ad, e-posta, telefon) girildi
[ ] Tanıtım videosunun işlenmesi bitti
[ ] Build sürüm sayfasına bağlandı
[ ] Yayın seçeneği (otomatik, elle, tarihli, kademeli) seçildi
[ ] Sürüm sayfası yenilenip baştan sona okundu, üstte uyarı yok
[ ] "Submit for Review" (kullanıcı basar)
[ ] Yüklemeden sonra geliştirici hesabının e-postasında "Invalid Binary" ya da "Action needed" yok (kullanıcı bakar)
```

---

## Hazır promptlar

Ajanla adım adım gitmek isterseniz bu promptları sırayla yapıştırın. Her biri yukarıdaki adımlardan birini çalıştırır.

**1. Hazırlık raporu**

```text
APP-STORE-YAYIN.md dosyasının "Ajan için kurallar" ve "Adım 0" bölümünü uygula. Projeyi tara, bulduklarını tabloyla göster, eksik bilgileri tek mesajda sor. Cevaplarımı app-store/bilgiler.md dosyasına yaz.
```

**2. Teknik kontrol**

```text
APP-STORE-YAYIN.md "Adım 1"i uygula. Simge, sürüm, build numarası, izin metinleri, şifreleme beyanı, gizlilik bildirimi ve imzalama ayarlarını kontrol et. Eksikleri listele, düzeltmeden önce bana neyi değiştireceğini söyle.
```

**3. Mağaza metinleri**

```text
APP-STORE-YAYIN.md "Adım 2"yi uygula. app-store/bilgiler.md ve projedeki gerçek özelliklere göre seçtiğim her dilde ad, alt başlık, anahtar kelimeler, tanıtım metni ve açıklamayı yaz; bu bir güncellemeyse "Yenilikler" metnini de yaz. Karakter sınırlarını say ve tabloda göster. Uygulamada olmayan hiçbir özelliği yazma.
```

**4. Ekran görüntüleri**

```text
APP-STORE-YAYIN.md "Adım 3"ü uygula. Uygulamayı Simulator'da (ya da bağlı iPhone'da) çalıştır, en güçlü anları çek, üstüne kısa başlıklar koyup Apple'ın istediği ölçüde PNG olarak app-store/ekran/ klasörüne kaydet. İlk üç görsel uygulamanın en iyi yanını anlatsın.
```

**5. Tanıtım videosu**

```text
APP-STORE-YAYIN.md "Adım 4"ü uygula. Önce videonun gerekip gerekmediğini benimle konuş: ham telefon kaydından kesilmiş video koyma. Gerekiyorsa 15-30 saniyelik bir App Preview senaryosu yaz, uygulamanın gerçek kaydını al, ffmpeg ile Apple'ın istediği ölçü, kare hızı ve ses ayarına çevir, app-store/video/ klasörüne kaydet. Kapak karesini de seç.
```

**6. Gizlilik**

```text
APP-STORE-YAYIN.md "Adım 5"i uygula. Kodu ve SDK'ları tarayıp uygulamanın hangi verileri topladığını çıkar. Bu tabloya göre gizlilik politikası sayfasını (seçtiğim dillerde) ve App Store Connect'teki App Privacy sorularının cevaplarını hazırla. Emin olmadığın veriyi bana sor.
```

**7. Abonelik ve satın alma**

```text
APP-STORE-YAYIN.md "Adım 7"yi uygula. Ürün kimliklerini, abonelik grubunu, fiyatları ve deneme süresini app-store/abonelik.md dosyasına yaz. Satın alma ekranını Apple'ın 3.1.2 kuralına göre denetle: fiyat, süre, neyin dahil olduğu, Kullanım Koşulları ve Gizlilik linkleri, "Satın alımları geri yükle" düğmesi. Eksik olanları düzelt.
```

**8. Reklam**

```text
APP-STORE-YAYIN.md "Adım 7" içindeki "Reklam" bölümünü uygula. Reklam ağının kimliklerini benden iste, debug'da test kimlikleri kullan. Onay penceresi, ATT ve SKAdNetwork ayarlarını kur. Reklam sıklığını önce benimle konuş, sonra koda yaz: ilk oturumda reklam yok, ödüllü reklam isteğe bağlı, geçiş reklamı seyrek, satın alana yok.
```

**9. İnceleme notları ve son kontrol**

```text
APP-STORE-YAYIN.md "Adım 8" ve "Adım 9"u uygula. App Review için altı maddelik inceleme notunu yaz, sık red sebeplerine karşı uygulamayı tek tek kontrol et, sonra app-store/KONTROL.md listesini doldur. Eksik kalanları ve benim yapmam gereken adımları en üste yaz.
```

**10. App Store Connect'i tarayıcıyla doldur**

```text
APP-STORE-YAYIN.md "Adım 9"daki tarayıcı bölümünü uygula. Chrome'da App Store Connect'i aç, girişi ben yapacağım. app-store/ klasöründeki hazır dosyalardan uygulama bilgilerini, fiyatı, yaş sınırını, App Privacy cevaplarını, satın alma ürünlerini, sürüm metinlerini, görselleri ve inceleme notunu sırayla gir. Şifre, sözleşme ve banka sayfasında dur. Sonunda eksik listesini ver ve "Add for Review" ekranını aç.
```

---

## Apple kaynakları

Bu dosyadaki sayılar 22 Kasım 2026'da bu sayfalardan kontrol edildi:

- Ekran görüntüsü ölçüleri: https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications
- Tanıtım videosu ölçüleri: https://developer.apple.com/help/app-store-connect/reference/app-information/app-preview-specifications
- Tanıtım videosu içerik kuralları: https://developer.apple.com/app-store/app-previews/
- Uygulama bilgileri ve metin sınırları: https://developer.apple.com/help/app-store-connect/reference/app-information/app-information
- Sürüm bilgileri (açıklama, anahtar kelime, tanıtım metni): https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information
- Yaklaşan şartlar (Xcode/SDK, yaş sınırı, AB): https://developer.apple.com/news/upcoming-requirements/
- Yeni yaş sınırı sistemi: https://developer.apple.com/news/?id=ks775ehf
- Yaş sınırı tanımları: https://developer.apple.com/help/app-store-connect/reference/app-information/age-ratings-values-and-definitions
- Gizlilik bildirimi (privacy manifest): https://developer.apple.com/documentation/bundleresources/privacy-manifest-files
- Şifreleme beyanı: https://developer.apple.com/documentation/security/complying-with-encryption-export-regulations
- App Privacy etiketi: https://developer.apple.com/app-store/app-privacy-details/
- Takip izni (ATT): https://developer.apple.com/documentation/apptrackingtransparency
- AB tüccar durumu: https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements
- Satın alma ürün bilgileri: https://developer.apple.com/help/app-store-connect/reference/in-app-purchases-and-subscriptions/in-app-purchase-information
- Abonelik kurulumu: https://developer.apple.com/help/app-store-connect/manage-subscriptions/offer-auto-renewable-subscriptions
- Abonelik rehberi ve satın alma ekranı: https://developer.apple.com/app-store/subscriptions/
- Satın alma testi: https://developer.apple.com/documentation/storekit/testing-at-all-stages-of-development-with-xcode-and-the-sandbox
- İnceleme kuralları: https://developer.apple.com/app-store/review/guidelines/
- Hesap silme: https://developer.apple.com/support/offering-account-deletion-in-your-app/
- Build yükleme: https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds
- TestFlight: https://developer.apple.com/help/app-store-connect/test-a-beta-version/testflight-overview
- Kademeli yayın: https://developer.apple.com/help/app-store-connect/update-your-app/release-a-version-update-in-phases
- Özel ürün sayfaları (ileri seviye, farklı reklamlar için farklı mağaza sayfası): https://developer.apple.com/app-store/custom-product-pages/
