# VeriCheck v8.1

Eğitim ve test fotoğrafları arasında birebir aynı dosyaları (SHA-256) ve birbirine çok benzeyen fotoğrafları (pHash + yaprak hizalama) bulan, telefonda çalışan web uygulaması. Fotoğraflar hiçbir sunucuya gönderilmez.

## GitHub'a yükleme
Deponun kök dizininde `index.html`, `sw.js`, `manifest.webmanifest` ve `README.md` dosyalarını, `icons` klasörüyle birlikte güncelleyin.

## Önemli
v6 service worker önbelleği nedeniyle iPhone'daki mevcut ana ekran uygulaması v7'yi hemen alamayabilir. İlk geçişte Safari'den yeni sürümü açıp gerekirse uygulamayı ana ekrana yeniden ekleyin. v7 kurulduktan sonraki sürümler için yeni sürüm uyarısı ve Güncelle butonu bulunur.

Güncelleme sayfayı yeniden açacağından kaydedilmemiş deney sonuçları için kullanıcıdan onay alınır. Çevrimdışı çalışmada güncelleme kontrolü yapılamaz.

## Bilimsel not (v7)
v7 algoritmanın eşiklerini veya doğruluğunu değiştirmez; sadece güncelleme yönetimini geliştirir.

## v8 — v7.2 ölçümü + "Tahmin et, Ölç, Sorgula" farkındalık bölümü
- v7.1: Görüntü 32×32'ye yarıya yarıya küçültülür; sonuç tarayıcının küçültme kalitesine bağlı kalmaz.
- v7.2: Yaprak hizalama. Yaprak renk doygunluğuyla bulunur, ortalanır, uzun ekseni dikey çevrilir, kırpılır; ikinci bir pHash hesaplanır (ve 180° hâli). Karar için doğrudan ve hizalanmış mesafeden küçük olanı kullanılır. Yaprak bulunamazsa yalnızca doğrudan mesafe kullanılır. Eşikler 10 / 16 değişmedi. CSV'ye phash_direct, phash_aligned, app_version sütunları eklendi.
- Farkındalık: 3 çiftlik etkinlik (tahmin et → VeriCheck ölçsün → sorgula). Örnek yapraklar ekranda çizilir. Hiçbir yanıt kaydedilmez veya gönderilmez.
- Önbellek adı: vericheck-student-v8.


## v8.1 – Öğrenci sonuç ekranı yenilendi
- Ölçüm yöntemi v7.2 ile aynıdır (SHA-256 + pHash + yaprak hizalama). Deney 1'in 300 çiftinde v8 ile fark yoktur.
- Öğrenci Modu sonuçları renkli özet kutularıyla gösterilir: Aynı dosya, Çok benziyor – incele, Biraz benziyor, Benzemiyor. Kutular filtre olarak çalışır.
- Kartlar en benzer çiftten başlayarak sıralanır; önce 20 kart gösterilir, "Daha fazla göster" ile tüm çiftlere ulaşılır (eski 60 çift sınırı kaldırıldı).
- Her kartta sade bir açıklama, 0–64 "fark puanı" çubuğu ve "Nasıl ölçüldü?" bölümü vardır.
- "Sen ne düşünüyorsun?" seçimi yapılınca kart, VeriCheck'in doğru uyarıp uyarmadığını hemen söyler.
- Giriş ekranında Eğitim ve Test klasörlerini anlatan yardım kutusu eklendi.
- CSV'de app_version = v8.1. Önbellek adı: vericheck-student-v8-1.
