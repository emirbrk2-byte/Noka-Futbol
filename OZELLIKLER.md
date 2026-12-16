# Noka Futbol Çizim — Özellikler

Bu sayfa programın bütün bölümlerini ve araçlarını tek tek anlatır.
Ana sayfaya dön: [README](README.md)

<sub>Ekran görüntülerindeki saha bilgisayarda üretilmiş bir deneme görüntüsüdür; oyuncu adları, kulüpler ve puanlar uydurmadır. Her bölümün başındaki tanıtım görselinin düzeni yapay zekâyla hazırlandı; içindeki ekranlar programın gerçek ekranlarıdır.</sub>

**İçindekiler**

1. [Başlangıç ekranı ve ortak özellikler](#1-başlangıç-ekranı-ve-ortak-özellikler)
2. [Taktik Çizim — video ve fotoğraf üstüne çizim](#2-taktik-çizim--video-ve-fotoğraf-üstüne-çizim)
3. [2D Taktik Tahtası](#3-2d-taktik-tahtası)
4. [Antrenman Planlayıcı](#4-antrenman-planlayıcı)
5. [Taktik Analiz](#5-taktik-analiz)
6. [Oyuncu Kütüphanesi](#6-oyuncu-kütüphanesi)
7. [Faydalı Makaleler](#7-faydalı-makaleler)
8. [Veri güvenliği ve yedekleme](#8-veri-güvenliği-ve-yedekleme)

---

## 1. Başlangıç ekranı ve ortak özellikler

![Programın bölümleri](assets/tanitim/bolumler.jpg)

![Başlangıç ekranı](assets/screens/ana-sayfa.png)

- **Altı bölüm kartı:** Taktik Çizim, 2D Taktik Tahtası, Antrenman Planlayıcı, Taktik Analiz,
  Oyuncu Kütüphanesi, Faydalı Makaleler. Bölümler birbirinden bağımsız çalışır ve her biri
  kendi işini ayrı kaydeder.
- **Son çalışmalar:** açtığın tahtalar, planlar ve projeler aranabilir bir listede.
- **Hızlı işlemler:** Tema ve Görünüm, Takımlar, İçe aktar, Yedekleme, Kısayollar, Ayarlar.
- **Klavye:** `Ctrl+0` başlangıç ekranı, `Ctrl+1 … Ctrl+6` bölümler, `Ctrl+,` ayarlar.
- **Her bölüm için üç görünüm:** bir bölümü ilk açtığında üç farklı düzeni canlı önizlemeyle
  görür, sana uyanı seçersin (ör. makalelerde "Okuma masası", "Araştırma okuyucusu",
  "Antrenörün özeti"). Sonradan Görünüm düğmesiyle değiştirilebilir.
- **Temalar:** Varsayılan (Grafit), Sıcak Stüdyo, Gece Mürekkebi, Sakin Petrol. Genel tema ve
  bölüm bazında ayrı tema seçilebilir.
- **"Varsayılana dön":** ayar sunan her pencerede ve panelde aynı adlı düğme vardır; üstüne
  gelince neyin sıfırlanacağını söyler.
- **Geri al / yinele:** çizim, tahta ve plan düzenlemelerinin tamamı geri alınabilir.

---

## 2. Taktik Çizim — video ve fotoğraf üstüne çizim

![Taktik Çizim tanıtım görseli](assets/tanitim/taktik-cizim.jpg)

![Taktik Çizim](assets/screens/taktik-cizim.png)

### Medya

- Video ve fotoğraf açılır (iPhone HEIC/HEIF fotoğrafları ve HDR videolar dahil). Çok ağır
  videolar (ör. 4K) için yalnız önizlemede kullanılan hafif bir kopya hazırlanır; dışa
  aktarma her zaman özgün videodan yapılır.
- **Kare doğruluğu:** her çizim belirli karelere bağlıdır; ileri-geri sararken bir kare bile
  kaymaz.
- Sesli oynatma, kare kare ilerleme, belirli zamana atlama ("45:30", "90s", "#1234" gibi).

### Çizim araçları

Araçlar Yollar, Alanlar, Oyuncular, Analiz ve Yazı gruplarında durur; parantezdeki harf
varsayılan kısayoldur (takım başına değiştirilebilir). "Sahaya bağlı" araçlar saha eşleştirmesi
(kalibrasyon) ister.

**Yollar — pas, koşu, top sürme**

| Araç | Ne yapar? |
|---|---|
| **Ok** (A) | Pas veya hareket yönünü okla gösterir. Tıkla ya da sürükle. |
| **Kesikli Ok** (Q) | Aynı işi kesik çizgili okla yapar (ör. topsuz koşu). |
| **Çizgi** (L) | İki nokta arasına düz çizgi. |
| **Kavisli ok** (V) | Kavisli pas veya koşu; ortadaki kontrol noktasıyla eğrilik ayarlanır. |
| **Kesik Çizgi** (B) | Koşu yolunun köşelerini sırayla tıkla, Enter ile bitir. |
| **Serbest çizim** (P) | Fareyi basılı tutarak elle çiz. |
| **Dribling oku** (D) | Top sürmeyi dalgalı ya da zikzak okla gösterir. |
| **Orta / havadan top** (Shift+C) | Ortalar ve havadan toplar: yerde gölgeli havadan yay ya da düz kavis; yükseklik ortadaki noktadan. |
| **3B ok — havadan pas** (Shift+A) | Havadan pası yay biçiminde gösterir; saha eşleşmişse gerçek perspektifle. |
| **Kesikli oval ok** (Shift+E, deneme) | Oyuncunun ya da bölgenin çevresinde dönüş, çevirme ya da kuşatma hareketi. |

**Alanlar — bölge ve boşluk**

| Araç | Ne yapar? |
|---|---|
| **Oyuncu Dairesi** (E) | Oyuncuya tıkla: daire ayaklarının altına, zemine yatık oturur. Renkli çift halka, şeffaf çift halka ya da sade elips. Takip hazırsa oyuncuyla birlikte hareket eder. |
| **Taralı Alan** (F) | Üç ya da daha fazla köşe tıkla, Enter ile beyaz kenarlı, taralı bir bölge oluştur. İnce eğik tarama ya da öne doğru belirginleşen şerit. |
| **Half-space** (W, sahaya bağlı) | Half-space içinde başlayıp saha boyunca sürükle: ceza sahası çizgisi ile 6 pas çizgisinin uzantısı arasındaki koridora oturan yarı saydam şerit, kesik kenarlar, yumuşak uçlar ve zemine yatık "HALF-SPACE" yazısı (yazısız da olur). |

**Oyuncular**

| Araç | Ne yapar? |
|---|---|
| **Bağlantılı Oyuncu Dairesi** (J) | Oyuncuları sırayla tıkla; halkalar zemine yatık şeritlerle bağlanır (savunma hattı, orta saha bloğu). Enter ile bitir. |
| **Oyuncu İsim/Numara** (R) | Oyuncunun gövdesine tıkla, "7) Arda" gibi yaz: oyun tarzı isim bandı ve renkli üçgen başının üstünde görünür. Takım kadrosundan otomatik tamamlar. |
| **X / O / Numaralı işaret** (X, O, N) | Bir oyuncuyu ya da konumu işaretler; yanlış seçenek için X, numaralandırma için sayı. |
| **Gölgeleme koridoru** (Shift+K, deneme) | Baskı yapan oyuncunun arkasında kapattığı pas koridorunu gölge olarak çizer. |
| **Saha görüş açısı** (Shift+J, deneme) | Oyuncudan baktığı yöne iki ışın ve aradaki açı; eşleşmiş sahada gerçek derece. |

**Yazı ve diğerleri**

| Araç | Ne yapar? |
|---|---|
| **Düz yazı** (T) | Görüntünün üstüne yazı; kutu ve yazı birlikte boyutlanır. |
| **3D saha yazısı** (Shift+W) | Sahaya yatırılmış yazı: beyaz plaka, yalnız yazı ya da boş plaka. Saha eşleşmişse sahaya sabitlenir. |
| **Büyüteç** (Z) | Tıkladığın bölgeyi 1,5×, 2× ya da 3× büyütür. |
| **Seç / düzenle** (C) | Çizimi seçer, taşır, boyutlandırır, uçlarını düzenler. |
| **Silgi** (H) | Tıkladığın ya da üzerinden geçtiğin çizimleri siler. |

### Çizimleri biçimlendirme (Özellikler paneli)

- Renk (takımın iki ana rengi ve son kullanılan renkler), kalınlık, düz/kesik/noktalı çizgi,
  ok başları, dolgu ve saydamlık, yazı tipi ve boyutu, araca özel türler.
- **Bağlanma:** çizim ekrana, sahaya (metre cinsinden) ya da bir oyuncuya bağlanabilir.
- **Zamanlama ve animasyon:** belirme/kaybolma, solma, çizginin çizilerek uzaması, anahtar
  karelerle hareket.
- **Oyuncuların arkasında çiz:** daireler ve alanlar çime boyanmış gibi oyuncuların altında
  kalır.
- **Araç hafızası:** her aracın son ayarı, en çok kullanılan araçlar, sabitlenen araçlar ve
  hazır ayarlar hatırlanır; hızlı çubukta 1–9 tuşlarıyla seçilir.

### Saha eşleştirme (kalibrasyon)

- Numaralı saha noktalarını görüntüde işaretleyerek ya da geniş yayın çekimlerinde **otomatik**
  olarak sahayı bulur; ince ayarı beyaz çizgilere göre kendisi yapar.
- Kamera hareket ettiğinde eşleştirmeyi anahtar kareler arasında takip eder.
- Eşleştirme hatası piksel cinsinden gösterilir. Eşleştirme yoksa sahaya bağlı araçlar çizmez
  ve bunu açıkça söyler.

### Oyuncu bulma ve takip

- Görüntüdeki oyuncuları bilgisayarındaki yapay zekâ modeliyle bulur, numaralandırır ve kamera
  hareketine rağmen takip eder; forma renginden takımı ayırır.
- Daireler, etiketler ve bağlantılar takip edilen oyuncuya bağlanır.
- Windows'ta ekran kartıyla (DirectML) ya da işlemciyle çalışır; en hızlı yolu ilk seferde ölçüp hatırlar.
- Algılama görüntü kalitesine, oyuncu örtüşmesine ve kamera açısına göre yanılabilir; bulunamayan
  oyuncuya çizim tahminle yerleştirilmez.

### Zaman çizelgesi

- Bütün videoyu gösteren bir şerit (tıkla, git; pencereyi sürükleyerek yakınlaş) ve ayrıntılı
  zaman çizelgesi.
- **Her araç kendi satırında**, ilk kullandığın araç en üstte. Aynı saniyedeki çizimler sayıyla
  gösterilir. Satır başındaki göz ve kilit düğmeleri bütün satırı gizler/kilitler.
- Çizim çubuklarını sürükleyerek taşı, kenarlarından kısalt/uzat, böl; işaretler ve klipler.
- Çizim karelerinde oynatma isteğe bağlı olarak otomatik durur.

### Takımlar

- Her takım için iki ana renk, yazı tipi, araç sırası, kısayollar ve kadro (numara + isim).
  Takım değiştirince çizim renkleri ve kısayollar takımınkiyle gelir.

### Görüntü düzenleme

- **Saha rengi:** çimin rengini değiştir; oyuncular ve kenarlar korunur.
- **Kırpma:** videonun bir bölümünü kırp. İkisi de özgün videoya dokunmaz.

### Dışa aktarma

- Ön ayarlar: **YouTube 1080p**, **YouTube 4K**, **Shorts / Reels / TikTok (dikey 9:16)**,
  **DaVinci Resolve / Premiere katmanı** (yalnız çizimler, saydam), özel.
- Kalite (yüksek, standart, küçük dosya), ses dahil etme, çizim karelerinde 3–10 saniye bekleme.
- Birden çok klip tek videoda, aralarında kısa kararma geçişiyle; dijital yakınlaştırma.
- Tek kare görsel çıktı. Dışa aktarma arka planda kuyrukta çalışır, iptal edilebilir; bitince
  çıkan dosya kontrol edilir.
- Önizlemede ne görüyorsan dışa aktarılan videoda da o vardır (aynı çizim motoru).

### Kayıt ve kurtarma

- Projeler tek dosyada (`.taktik`). Otomatik kayıt; program beklenmedik kapanırsa son hâl geri
  getirilir. Aynı videoyu yeniden açtığında çizimlerin geri gelir.

---

## 3. 2D Taktik Tahtası

![2D Taktik Tahtası tanıtım görseli](assets/tanitim/taktik-tahtasi.jpg)

![2D Taktik Tahtası](assets/screens/taktik-tahtasi.png)

- **Saha:** tam saha, kendi/rakip yarı saha, ceza sahası bölgesi görünümleri.
- **Oyuncular ve top**, takım başına diziliş ve kadro; **malzemeler:** huni, disk, direk,
  merdiven, engel, kale, mini kale (döndürülebilir).
- **Taktik Çizim'in araçları tahtada da var:** oklar, alanlar, half-space, bağlantılı halkalar,
  yazılar… Aynı Özellikler paneliyle, aynı görünümle.
- **Adım adım anlatım:** "Sonraki adım" ile sahnenin kopyasını oluştur, oyuncuları taşı; adımları
  sırala, sil, geri getir. Her oyuncunun hareket zamanlaması çubuklarla ayarlanır; sabit hız ya
  da yumuşak başlangıç/bitiş.
- **Oynatma:** adımlar animasyonla oynar; hız, tekrar, zaman çubuğunda sürükleme.
- **Çizimler oyuncuyu izler:** bir oyuncuya bağlı ok ya da halka, oyuncu yürüdükçe onunla gider.
- **Dışa aktarma:** görsel, yazdırılabilir PDF, SVG; **MP4 yatay ve dikey 1080p** animasyon.
- **Çalışmalarım:** ad/kategoriye göre arama, favoriler, şablonlar; paylaşmak için tahta paketi
  (`.nokatahta`).

---

## 4. Antrenman Planlayıcı

![Antrenman Planlayıcı tanıtım görseli](assets/tanitim/antrenman.jpg)

![Antrenman seans kurgusu](assets/screens/antrenman-seans.png)

- **Egzersiz düzenleyici:** egzersizi 2D tahtadaki araçlarla çiz, süre, set, dinlenme, yoğunluk
  ve notları gir. Hazır, özgün başlangıç egzersizleri ve kısa öğretim örnekleri.
- **Seans kurgusu:** egzersizleri sırala, bölüm ve geçiş sürelerini ayarla, grup başına yelek
  rengi seç. Her seans egzersizin kendi kopyasını taşır; şablonu değiştirmek eski seansları
  bozmaz.
- **Haftalık döngü:** takvime sürükle-bırak; maç gününe göre MD etiketleri, haftalık toplam süre
  ve yük (dakika × yoğunluk).
- **Sahada:** büyük ekranlı geri sayım; çalışma ve dinlenme süreleri, bitişte sesli uyarı,
  sonraki sete geçiş.
- **Çıktı:** yazdırılabilir seans sayfaları; plan paketi (`.nokaplan`) ve şablon paketi
  (`.nokasablon`).

---

## 5. Taktik Analiz

> Bu bölüm görüntünün gösterdiğinden fazlasını iddia etmez. Her değerin kaç dakikaya dayandığı,
> sınırları ve güven derecesi yazılır. Bazı ölçümler henüz **deneysel** olarak işaretlidir.

- **Maç hazırlığı:** takımlar ve renkleri, devreler, sahanın doğrulanması, ilk 11'ler.
- **Arka planda analiz:** ana kamera bulunur ve iki kez doğrulanır; oyuncular sahada metre
  cinsinden takip edilir, takımlara ayrılır. Analiz istediğin anda durdurulup kaldığı yerden
  sürdürülebilir.
- **Top ve oyun evreleri:** topun yolu, topa kimin sahip olduğu, hücum/savunma/geçiş evreleri.
- **Takım şekli:** boy, genişlik, blok yüksekliği; diziliş tahmini.
- **Boşluk ve sayısal üstünlük:** açık alanlar ve üstünlük anları, izlenecek anlar listesiyle.
- **Pres ve markaj:** topa baskı, top kaybından sonraki ilk saniyeler; savunmacının rakibini mi
  takip ettiği yoksa blokta yerini mi koruduğu (deneysel).
- **Bulgular:** her bulgu klipleriyle, sınırlarıyla ve bir güven harfiyle gelir. "Doğru / Yanlış"
  diyebilirsin; yanlış dediğin şey bir daha gösterilmez.
- **Köprüler:** bir anı tek tıkla Taktik Çizim'e ya da 2D tahtaya gönder; ya da analiz ekranında
  "Burada çiz" ile doğrudan üstüne çiz.
- **PDF raporu:** görseller, sınırlar ve güven harfleriyle; yanlış dediklerin rapora girmez.
- **Öğrenme:** cevapların saklanır; maçlar arasında dikkatli, kademeli olarak ayarlara yansır.
- **Bilgi kartları:** kaynaklı, onaylanmış taktik bilgi kartları; bu maça hangilerinin uyduğu ve
  nedeni.

---

## 6. Oyuncu Kütüphanesi

![Oyuncu Kütüphanesi tanıtım görseli](assets/tanitim/oyuncu-kutuphanesi.jpg)

![Oyuncu Kütüphanesi gözlem defteri](assets/screens/oyuncu-gozlem-defteri.png)

- **Oyuncu kartı:** ad, doğum tarihi, boy/kilo, ayak, uyruk, kulüp, sözleşme; sahada ana mevki
  ve oynayabildiği mevkiler (uygunluk derecesiyle), fotoğraf.
- **İzlemeler:** her izleme ayrı kayıt: tarih, sezon (2025/26 gibi), maç, mevki, dakika, izleyen;
  **Teknik, Taktik, Fiziksel, Mental** başlıklarında maddeler (1–10), notlar ve öneri (takip et /
  öner / bırak). Maddeleri kendine göre ekleyip adlandırabilirsin.
- **Dürüst özet:** ortalama yalnız doldurduğun maddelerden hesaplanır; tek izlemede eğilim
  çizilmez; her özette kaç izlemeye dayandığı yazar.
- **Üç görünüm:** Scout tahtası (sahada oyuncular), Oyuncu kartı, Gözlem defteri.
- **Arama ve süzgeç:** mevki, sezon, kulüp, yaş, öneri, etiket; Türkçe harf duyarlı arama.
- **Karşılaştırma:** iki oyuncu yan yana.
- **PDF rapor:** tek oyuncu, iki oyuncu karşılaştırması ya da liste.
- **Paylaşım:** oyuncu paketi (`.nokaoyuncu`); dışa aktarırken fotoğraf ve notları çıkarma
  seçeneği. Silinenler çöp kutusundan geri getirilebilir.

---

## 7. Faydalı Makaleler

![Faydalı Makaleler tanıtım görseli](assets/tanitim/faydali-makaleler.jpg)

![Makale okuyucu](assets/screens/makale-okuyucu.png)

<sub>Bu bölümün görsellerindeki makale metni: Rössler R ve ark., “A Multinational Cluster Randomised Controlled Trial to Assess the Efficacy of ‘11+ Kids’: A Warm-Up Programme to Prevent Injuries in Children’s Football”, <i>Sports Medicine</i> 2018;48(6):1493–1504, doi:<a href="https://doi.org/10.1007/s40279-017-0834-8">10.1007/s40279-017-0834-8</a>, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. Türkçe çeviri ve grafikler Noka Futbol tarafından hazırlanmıştır (değişiklik yapılmıştır).</sub>

- **Hazır makaleler:** açık lisanslı (CC BY) bilimsel makalelerin kaynaklı Türkçe çevirileri;
  her biri "Uzman" ve "Sade" anlatımla. Şu an yedi makale:
  - 11+ Kids: Çocuk futbolunda sakatlıkları önleyen ısınma programı (2018)
  - Genç futbolunda büyüme, olgunlaşma ve sakatlıklar (2022)
  - Sakatlık önleme programları her yaşta ne kadar etkili? (2023)
  - FUNBALL: Genç futbolcular için sakatlık önleme programı nasıl geliştirildi? (2024)
  - Isınmada nöromüsküler antrenman mı, germe mi? (2025)
  - Akademi futbolcularında büyüme, olgunlaşma ve sakatlık (2026)
  - Devre arası yeniden ısınma: performansa ve algılanan zorluğa etkisi (2026)
- **Kendi metnin:** yapıştır ya da `.txt`, `.md`, Word (`.docx`) dosyası ekle.
- **Okuma ayarları:** yazı tipi, boyut, satır aralığı, satır uzunluğu, paragraf arası; Kâğıt,
  Sepya, Koyu, Yüksek karşıtlık görünümleri; odak kipi (yalnız okuduğun paragraf parlak); tam
  ekran.
- **Okurken:** içindekiler, arama, ilerleme ve kalan süre, kaldığın yerden devam, yer imleri
  (`Ctrl+B`), dört renkli vurgulama, kenar notları, terim sözlüğü.
- **Notları dışa aktar:** vurgular ve notlar Markdown ya da PDF olarak.
- **Antrenmana taşı:** makaledeki saha uygulamalarını tek tıkla antrenman planına ekle.
- Makale bilgileri: yazarlar, dergi, yıl, DOI, bağlantı, lisans, çeviren.

---

## 8. Veri güvenliği ve yedekleme

- Bütün veriler bilgisayarında kalır; program internete bir şey göndermez.
- Kaydetmeler güvenli yapılır (yarıda kesilirse dosya bozulmaz), önceki sürüm yedek olarak
  tutulur.
- **Tam yedek** (`.nokayedek`): tahtalar, planlar, oyuncular ve makaleler tek dosyada; geri
  yüklerken kopya / güncelle / atla seçimi.
- Paylaşım paketleri yalnız veri içerir, boyutları sınırlıdır ve açılırken denetlenir.
