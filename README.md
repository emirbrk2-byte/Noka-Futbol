# Noka Futbol Çizim

![Noka Futbol Çizim](assets/tanitim/banner.jpg)

**Futbol taktiklerini maç görüntüsünün üstüne çiz, 2D tahtada kur, antrenmanı planla, maçı oku.**
Tamamen Türkçe, ücretsiz bir masaüstü programı. İlk sürüm Windows için; macOS ve
Linux sürümleri de hazırlanıyor. Her şey senin
bilgisayarında çalışır; videoların ve notların hiçbir yere gönderilmez.

> Bu depo programın **tanıtım sayfasıdır**. Program kapalı kaynaklıdır; burada kaynak kod
> bulunmaz. Programı ücretsiz indirmek için aşağıdaki [İndirme](#indirme) bölümüne bak.

---

## 🎬 Geliştirme serisi — 1. bölüm

[![Yapay Zeka ile Kendi Futbol Analiz Programımı Yapıyorum (Ücretsiz Olacak!) | Bölüm 1](https://img.youtube.com/vi/8H0YUrsYh98/maxresdefault.jpg)](https://youtu.be/8H0YUrsYh98)

**[Yapay Zeka ile Kendi Futbol Analiz Programımı Yapıyorum (Ücretsiz Olacak!) | Bölüm 1](https://youtu.be/8H0YUrsYh98)**
Programı nasıl geliştirdiğimi anlattığım serinin ilk videosu. Yeni bölümler geldikçe buraya
eklenecek.

---

## Bir bakışta

| Bölüm | Ne işe yarar? |
|---|---|
| 🎥 **Taktik Çizim** | Maç videosunun ya da fotoğrafın üstüne ok, oyuncu dairesi, taralı alan, half-space, isim etiketi gibi 20'den fazla araçla çiz; çizimli videoyu dışa aktar. |
| 🟩 **2D Taktik Tahtası** | Dizilişi kur, oyuncuları adım adım yürüt, hareketi animasyonla göster; görsel, PDF ya da video olarak al. |
| 📅 **Antrenman Planlayıcı** | Egzersizi çiz, seansı kur, haftayı planla; sahada geri sayım sayacıyla uygula. |
| 🔎 **Taktik Analiz** | Maç videosunu yükle; takım şekli, boşluklar, topa sahip olma, pres ve markaj hakkında **sınırlarıyla birlikte** bulgular al. |
| 🧑‍💼 **Oyuncu Kütüphanesi** | İzlediğin oyuncuları 1–10 puanla, notla, sezon sezon takip et; oyuncu raporunu PDF al. |
| 📚 **Faydalı Makaleler** | Açık lisanslı bilimsel makalelerin Türkçe çevirilerini sakin bir ekranda oku; vurgula, not al. |

![Programın bölümleri](assets/tanitim/bolumler.jpg)

Her bölümün bütün özellikleri, araç araç: **[ÖZELLİKLER.md](OZELLIKLER.md)**

<sub>Tanıtım görsellerinin düzeni yapay zekâyla hazırlandı; içlerindeki ekranlar programın gerçek ekran görüntüleridir. Oyuncu adları, kulüpler ve puanlar uydurmadır.</sub>

---

## Ekran görüntüleri

**Taktik Çizim** — sahaya oturan bağlantılı halkalar (savunma dörtlüsü), half-space şeridi,
kavisli pas ve topsuz koşu oku; solda araçlar, sağda ayarlar, altta her aracın kendi satırı.

![Taktik Çizim ekranı](assets/screens/taktik-cizim.png)

<table>
<tr>
<td width="50%"><b>Başlangıç ekranı</b><br><img src="assets/screens/ana-sayfa.png" alt="Başlangıç ekranı"></td>
<td width="50%"><b>2D Taktik Tahtası</b> — pas ve koşu okları<br><img src="assets/screens/taktik-tahtasi.png" alt="2D Taktik Tahtası"></td>
</tr>
<tr>
<td><b>Antrenman — seans kurgusu</b><br><img src="assets/screens/antrenman-seans.png" alt="Antrenman seans kurgusu"></td>
<td><b>Antrenman — haftalık döngü</b> (MD etiketleri, günlük yük)<br><img src="assets/screens/antrenman-hafta.png" alt="Haftalık antrenman döngüsü"></td>
</tr>
<tr>
<td><b>Oyuncu Kütüphanesi — scout tahtası</b><br><img src="assets/screens/oyuncu-scout-tahtasi.png" alt="Scout tahtası"></td>
<td><b>Faydalı Makaleler — okuyucu</b><br><img src="assets/screens/makale-okuyucu.png" alt="Makale okuyucu"></td>
</tr>
</table>

<sub>Görüntüler programın kendisinden alınmıştır. İçlerindeki saha bilgisayarda üretilmiş bir
deneme görüntüsüdür; oyuncu adları, kulüpler ve puanlar uydurmadır. Gerçek maç görüntüsü
kullanılmamıştır. Makale görüntüsündeki metin: Rössler R ve ark., “A Multinational Cluster Randomised Controlled Trial to Assess the Efficacy of ‘11+ Kids’: A Warm-Up Programme to Prevent Injuries in Children’s Football”, <i>Sports Medicine</i> 2018;48(6):1493–1504, doi:<a href="https://doi.org/10.1007/s40279-017-0834-8">10.1007/s40279-017-0834-8</a>, <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. Türkçe çeviri ve grafikler Noka Futbol tarafından hazırlanmıştır (değişiklik yapılmıştır).</sub>

---

## Öne çıkanlar

- **Sahaya yapışan çizimler.** Sahayı bir kez eşleştirdiğinde (kalibrasyon) çizimler metre
  cinsinden sahaya oturur; kamera kaysa da yerinde kalır, uzakta perspektifle küçülür.
- **Oyuncuyu bulan daireler.** Oyuncuya tıkla, daire ayaklarının altına otursun; takip
  hazırsa oyuncuyla birlikte yürür. Çizimler istersen oyuncuların **arkasında** kalır.
- **Yayın tarzı görünüm.** Yarı saydam şeritler, kesik kenarlar, zemine yatık yazılar, isim
  bantları; çizim nasıl görünüyorsa dışa aktarılan videoda da öyle çıkar.
- **Zaman çizelgesi.** Her araç kendi satırında; çizimlerin ne zaman belirip kaybolacağını
  sürükleyerek ayarla, çizim karesinde otomatik bekleme ekle.
- **Takımlar.** Her takımın renkleri, yazı tipi, kısayolları ve kadrosu ayrı saklanır.
- **Temalar.** Dört görünüm (Grafit, Sıcak Stüdyo, Gece Mürekkebi, Sakin Petrol); her bölüme
  ayrı tema seçilebilir.
- **Dürüst analiz.** Program görüntünün göstermediği şeyi iddia etmez: her bulgunun kaç
  dakikaya dayandığı, sınırları ve güven derecesi yazılır; emin değilse çizmez, uyarır.

## Verilerin sende kalır

- Videolar, projeler, oyuncu notları ve maç analizleri **yalnız bilgisayarında** işlenir ve
  saklanır. Hesap açmak, internete bağlanmak ya da bir sunucuya dosya yüklemek gerekmez.
- Oyuncu algılama ve analiz, programın içindeki modellerle bilgisayarında çalışır.
- Silinen kayıtlar önce çöp kutusuna gider, geri alınabilir. Kaydetmeler yarıda kesilse bile
  dosyayı bozmayacak şekilde yapılır; çökme olursa son çalışman kurtarılır.

<a id="indirme"></a>

## İndirme

**[⬇️ Noka Futbol Çizim 1.32 — Windows kurulumu (ücretsiz)](https://github.com/emirbrk2-byte/Noka-Futbol/releases/latest)**

1. [Sürüm sayfasında](https://github.com/emirbrk2-byte/Noka-Futbol/releases/latest) **Assets**
   altından `Noka-Futbol-Cizim-1.32-setup.exe` dosyasını indir.
2. Çalıştır. Windows "Bilinmeyen yayıncı" uyarısı gösterirse **Ek bilgi → Yine de çalıştır**'a
   tıkla: kurulum dosyası henüz dijital imzalı değil (ücretli bir sertifika gerektiriyor).
3. Kurulum Türkçe ilerler ve yönetici izni istemez.

- Windows 64 bit gerekir (Windows 11'de denendi). Yaklaşık 1,1 GB boş alan.
- İndirdiğin dosyayı doğrulamak istersen sürüm sayfasındaki `SHA256SUMS.txt` kodlarını kullan.
- Aynı sayfadaki lisans arşivi, programdaki açık kaynak kütüphanelerin (FFmpeg, Qt vb.)
  lisanslarını ve kaynak kodlarını içerir; programı kullanmak için gerekmez.
- macOS ve Linux sürümleri hazırlanıyor. Yeni sürümlerden haberdar olmak için
  "Watch → Releases" seçebilirsin.

## Hakkımda

Ben **Emir Noka**, futbol taktik analistiyim. Analiz yaparken ihtiyaç duyduğum araçları tek bir
programda toplamak için Noka Futbol Çizim'i geliştiriyorum ve bu süreci YouTube'da bölüm bölüm
paylaşıyorum. Kendi çapımda bir şeyler yapıp insanların hizmetine sunmak istiyorum.

YouTube: [@EmirNoka2](https://www.youtube.com/@EmirNoka2)

## Lisans

Noka Futbol Çizim **kapalı kaynaklı** bir programdır; ücretsiz dağıtılır. Bu depodaki
metin ve görseller tanıtım amaçlıdır. Ayrıntı: [LICENSE](LICENSE).
