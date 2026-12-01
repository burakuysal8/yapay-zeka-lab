# Yapay Zeka Laboratuvarı

Anaokulu çocukları için iki küçük yapay zeka oyunu. Tamamen tarayıcıda çalışır, internet gerektirmez, kamera görüntüleri ve çizimler cihazdan hiçbir yere gönderilmez.

Açılışta `index.html` hangi oyunun açılacağını sorar.

- **📷 Göster, Öğret** (`kamera.html`): Kameraya nesneler gösterilir, bilgisayar örneklerden öğrenir ve sesli olarak tahmin eder. MobileNet v2 + k-en yakın komşu.
- **✏️ Çiz, Bilsin** (`cizim.html`): Çocuk çizer, bilgisayar 345 nesne arasından Türkçe tahmin eder. Görev modu ve serbest çizim. DoodleNet (Quick, Draw! veriseti).

## Kullanım

- **Laptop:** `index.html` dosyasını Chrome veya Edge ile açın, menüden oyunu seçin.
- **Tablet / telefon:** Yayınlanan adresi açın, tarayıcı menüsünden **Ana ekrana ekle** deyin. İlk açılıştan sonra internetsiz çalışır.

## Güncelleme

Dosyalarda değişiklik yaptıktan sonra `sw.js` içindeki `VERSION` değerini artırın; yüklü cihazlar yeni sürümü indirir.

## Kaynaklar

- [TensorFlow.js](https://www.tensorflow.org/js) 4.22.0
- MobileNet v2 (Google, Apache 2.0)
- [DoodleNet](https://github.com/ml5js/ml5-data-and-models) (ml5.js), [Quick, Draw! veriseti](https://github.com/googlecreativelab/quickdraw-dataset) (Google, CC BY 4.0)
