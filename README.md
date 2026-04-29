# 🌍 Bil ve Fethet - Deutschland Edition (Classroom Quiz Game)

Bu proje, popüler bilgi ve fetih oyunu "Triviador" (Bil ve Fethet) mekaniklerinden esinlenerek **sınıf içi eğitim ve etkinlikler** için geliştirilmiş **tamamen tarayıcı tabanlı** ve **gerçek zamanlı** bir çok oyunculu quiz oyunudur.

Özellikle Almanya'nın bölgeleri (401 İlçe / Landkreise) üzerinde geçen bu versiyon, öğrencilerin telefonlarını birer kontrolcü (gamepad) olarak kullanarak akıllı tahta (veya projeksiyon) ekranındaki ana harita üzerinden birbiriyle yarışmasını sağlar.

## 🚀 Özellikler

- **📱 Akıllı Telefon Entegrasyonu:** Oyuncular uygulamayı indirmeden sadece ekrandaki QR kodu okutarak oyuna anında katılabilirler.
- **🗺️ Dinamik Harita ve D3.js:** Almanya'nın 401 bölgesini içeren (GeoJSON tabanlı) harita, SVG olarak dinamik bir şekilde render edilir.
- **⚔️ Puan Tabanlı Fetih Mekaniği:** Oyuncular sorulara verdikleri cevapların *doğruluğuna* ve *hızına* göre puan kazanır. Puanlara göre (Örn: 800+ puan 3 şehir, 500+ puan 2 şehir vb.) haritada otomatik olarak çevreye doğru yayılırlar.
- **💥 Rekabetçi Çakışma:** Oyuncular aynı anda aynı bölgeye genişlemeye çalışırsa, **o turda daha yüksek puan alan oyuncu** şehri ele geçirir (veya düşmandan çalar).
- **⏱️ Ayarlanabilir Soru Süresi:** Oyunu başlatmadan önce, host (sunucu) ekranından soruların süresi ihtiyaca göre ayarlanabilir.
- **☁️ %100 İstemci Taraflı (Client-Side):** Hiçbir veritabanı veya sunucu kurulumu gerektirmez. Bağlantılar [PeerJS](https://peerjs.com/) kullanılarak cihazlar arası (P2P) sağlanır. Doğrudan GitHub Pages üzerinden ücretsiz yayınlanabilir.

---

## 🛠️ Kurulum ve Kullanım (GitHub Pages)

Bu proje statik dosyalardan (`HTML`, `CSS`, `JS`) oluştuğu için herhangi bir backend kurulumu gerektirmez.

1. Projeyi kendi GitHub hesabınıza Fork'layın veya indirin.
2. Deponuzun **Settings > Pages** sekmesine gidin.
3. "Source" olarak **main** veya **master** branch'ini seçip kaydedin.
4. Birkaç dakika içinde GitHub size bir URL verecektir (Örn: `https://kullaniciadiniz.github.io/bvfa/`).
5. Bu URL'yi akıllı tahtada açın. Bu ekran **Host (Ana Ekran)** olacaktır.
6. Oyuncular telefonlarından **QR Kodu** okutarak veya bağlantı adresine gidip Host ID'sini girerek oyuna katılabilirler.

---

## 📁 Proje Yapısı

- `index.html` : Ana oyun tahtası ve lobi ekranı (Akıllı Tahta / Host için).
- `controller.html` : Oyuncuların telefonlarında açılan gamepad (kontrolcü) arayüzü.
- `js/board.js` : Ana ekranın UI geçişlerini, lobi mantığını ve PeerJS host bağlantılarını yönetir.
- `js/game.js` : Oyunun çekirdek motoru. Puan hesaplamaları, doğru cevap kontrolleri ve fetih genişleme güçlerini belirler.
- `js/map.js` : D3.js kullanarak GeoJSON verisini haritaya çizer ve şehirleri renklendirir.
- `js/controller.js` : Telefon arayüzünün mantığı ve Host'a cevap gönderme işlemleri.
- `data/questions.json` : Soruların, kategorilerin ve cevapların bulunduğu JSON dosyası. **Soruları buradan düzenleyebilirsiniz.**
- `data/germany_districts.geojson` : Almanya ilçelerinin harita verisi.

---

## 🔒 Güvenlik Notu

Proje %100 Frontend (İstemci taraflı) olduğu için:
- **API Anahtarı (API Key)** kullanılmamaktadır.
- Arka planda bir **veritabanı (Database)** bulunmamaktadır.
- Oyuncuların birbirine bağlanması PeerJS'in ücretsiz cloud sunucuları üzerinden P2P (Kişiden kişiye) olarak gerçekleşir.
- Bu nedenle projenin kaynak kodlarını public (herkese açık) olarak GitHub'da yayınlamanızda **hiçbir güvenlik riski veya açığı yoktur.** 

## 📝 Soruları Nasıl Düzenlerim?

Kendi dersinize veya konunuza uygun sorular eklemek için `data/questions.json` dosyasını açmanız yeterlidir.

Örnek Soru Formatı:
```json
{
  "type": "multiple_choice",
  "text": "Almanya'nın başkenti neresidir?",
  "options": ["Münih", "Berlin", "Hamburg", "Köln"],
  "answer": 1,
  "duration": 20
}
```
*(Not: `answer` kısmında doğru seçeneğin sırası 0'dan başlayarak yazılır. Örn: Berlin için indeks 1)*

---

**İyi oyunlar ve iyi dersler!** 🎓🎮
