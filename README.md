# Türkçe Asistan — Dil ve Yazım Denetmeni

Türk Dil Kurumu (TDK) kurallarına göre **yazım yanlışlarını**, **noktalama ve büyük harf hatalarını** ve **yabancı kökenli kelimelerin Türkçe karşılıklarını** anlık olarak denetleyen, tek dosyalı, açık kaynaklı web uygulaması.

## Özellikler

- **Seçici Filtreleme:** Sadece yazım yanlışlarını, sadece noktalamayı veya sadece yabancı kelimelerin Türkçe karşılıklarını ayrı ayrı açıp kapatabilirsiniz.
- **Odaklı Dil Denetimi:** Genel amaçlı sohbet robotu değildir; yalnızca Türkçe metin denetimine odaklanır.
- **Kurulum Gerektirmez:** Tek bir `index.html` dosyasından oluşur; doğrudan tarayıcıda veya GitHub Pages üzerinde çalışır.
- **Gizlilik Odaklı (BYOK):** Her kullanıcı kendi ücretsiz Google Gemini API anahtarını tarayıcısına kaydeder. Anahtar ve metinler yalnızca kullanıcının tarayıcısı ile Google Gemini API arasında iletilir; hiçbir haricî sunucuda saklanmaz.

## Kullanım

1. Uygulamayı açın (yerelde `index.html` dosyasını çift tıklayarak veya GitHub Pages bağlantısı üzerinden).
2. Sağ üstteki **API Anahtarı Gerekli** düğmesine tıklayın.
3. [Google AI Studio](https://aistudio.google.com/apikey) üzerinden ücretsiz bir Gemini API anahtarı alıp yapıştırın ve **Kaydet**'e basın.
4. Metninizi yazın ve **Metni Denetle** (`Ctrl + Enter`) düğmesine tıklayın.

## GitHub Pages ile Herkese Açık Yayınlama

1. Bu depodaki dosyaları GitHub'da herkese açık (**Public**) bir depoya yükleyin.
2. Depo ayarlarından **Settings → Pages** bölümüne gidin.
3. **Source** kısmından **Deploy from a branch** seçeneğini, dal olarak `main` ve klasör olarak `/ (root)` seçip **Save** deyin.
4. Birkaç dakika içinde `https://<kullanici-adiniz>.github.io/<depo-adiniz>/` adresinden herkesin erişebileceği canlı bağlantınız hazır olur.

## Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
