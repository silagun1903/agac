# Elle Büyüyen Ağaç 🎄

Kameraya elini gösterip kontrol ettiğin, karakterlerden (ASCII) oluşan bir yılbaşı ağacı.

## Hareketler

| Hareket | Ne olur |
| --- | --- |
| Elini yukarı kaldır | Ağaç büyür |
| Elini sağa ya da sola götür | Ağaç o yöne döner |
| Baş ve işaret parmağını birleştir | Işıklar patlar, hediyenin üstündeyse paket açılır |
| Yumruk yap | Ağaç harflere ayrılıp dağılır, açınca toplanır |
| Sadece işaret parmağını uzat | Havaya ışıkla çizersin |
| İki elinle kalp yap | Ağaç pembeleşir, kalpler uçuşur |
| Mikrofona üfle (menüden aç) | Kar fırtınası çıkar |

Kamera yoksa fareyle de çalışır: hareket ettir, tıkla, basılı tutup çiz. `H` tuşu düğmeleri gizler.

## Menüde neler var?

- **Müzik seç:** cihazındaki bir şarkı çalar, ışıklar ritme göre parlar.
- **Video kaydet:** sahneyi müzikle birlikte video olarak indirir.
- **Geri sayımı dene:** yılbaşı gecesini son 10 saniyeden başlatır. Gerçek geri sayım 31 Aralık gecesi kendiliğinden biter.
- **Birine özel link:** `...#isim=Elif` ile açılan sayfada "MUTLU YILLAR ELİF" yazar.

## Çalıştırma

`index.html` dosyasını Chrome'da aç ve "Kamerayı aç" düğmesine bas. Kurulum gerekmez. El takibi kütüphanesi ve modeli internetten yüklendiği için bağlantı gerekir.

## Nasıl çalışıyor?

1. **El takibi:** [MediaPipe Hand Landmarker](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker) her elde 21 eklem noktası bulur.
2. **Kontrol:** Avucun yüksekliği ağacın boyunu, sağ-sol konumu dönüş hızını belirler. Başparmak ile işaret parmağı ucu yaklaşınca ışıklar patlar.
3. **Çizim:** Ekran harflerden oluşan bir ızgaraya bölünür. Her hücrenin koninin hangi noktasına denk geldiği hesaplanır, parlaklığına göre bir karakter seçilir.

Kamera, mikrofon ve müzik tarayıcıda işlenir, bu proje bunları hiçbir yere göndermez.

## Değiştirme

`index.html` içindeki "AYARLAR" bölümünden hediye mesajlarını, renkleri, ışıkları ve kar miktarını değiştirebilirsin.

## Not

Yapay zeka (Claude) yardımıyla yapıldı.
