<a href="README.md">
  <img src="https://img.shields.io/badge/Language-English-blue?style=flat-square&logo=google-translate&logoColor=white" alt="English">
</a>
<a href="README-TR.md">
  <img src="https://img.shields.io/badge/Language-Türkçe-red?style=flat-square&logo=google-translate&logoColor=white" alt="Türkçe">
</a>

  <br />
  <br />

<div align="center">
  <img src="logo.png" width="120" height="120" />
  <br />
  <br />

  <p>
     HTML nitelikleriyle erişilebilir arayüz etkileşimleri kuran headless bir JavaScript kütüphanesi.
  </p>

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

  <p>
    <a href="#demo">Demo</a> •
    <a href="#about">Hakkında</a> •
    <a href="#features">Özellikler</a> •
    <a href="#tech">Teknolojiler</a> •
    <a href="#setup">Kurulum</a> •
    <a href="#license">Lisans</a>
  </p>

  <br />
  <br />
</div>

## <a id="demo"></a> 📷 Demo

- [https://xkintaro.github.io/aether-js-documentation/en/documentation.html](https://xkintaro.github.io/aether-js-documentation/en/documentation.html)

## <a id="about"></a> 📋 Hakkında

**Aether JS**, arayüz etkileşimlerini yöneten headless ve utility-first bir JavaScript kütüphanesidir. Hiç JavaScript yazmadan, yalnızca HTML'deki `data-aether-*` nitelikleriyle erişilebilir modallar, açılır menüler, sekmeler ve akordeonlar oluşturabilirsiniz.

Kütüphane yalnızca durumu yönetir ve stili tamamen size bırakır, bu yüzden Tailwind CSS ve benzeri framework'lerle iyi çalışır. Hiçbir bağımlılığı yoktur ve tek bir `aether.js` dosyasından oluşur. Yukarıdaki dokümantasyon sitesi her niteliği canlı örneklerle Türkçe ve İngilizce olarak anlatır.

## <a id="features"></a> ✨ Özellikler

- **Bileşenler**: İç içe olanlar dahil modallar, açılır menüler, sekmeler ve akordeonlar oluşturun.
- **Erişilebilirlik**: ARIA nitelikleri otomatik olarak güncellenir, sekmeler ve akordeonlar ok, Home ve End tuşlarıyla kullanılabilir.
- **Odak hapsetme ve otomatik odak**: Odağı açık bir modalın içinde tutun ve seçtiğiniz öğeye taşıyın.
- **Kapanma davranışı**: Son açılan öğeyi Escape tuşuyla ya da dışına tıklayarak kapatın.
- **Kaydırma kilidi**: Bir modal açıkken sayfa düzeni kaymadan sayfanın kaydırılmasını kilitleyin.
- **URL senkronizasyonu**: Açık öğeyi URL'de tutun, böylece sayfa yenilendiğinde yeniden açılsın ve geri tuşuyla kapansın.
- **Durum sınıfları**: Bir öğe açıkken ve kapalıyken eklenecek sınıfları seçin.
- **Tema değiştirme**: Açık ve koyu tema arasında geçiş yapın, seçimi hatırlayın ve sistem temasını izleyin.
- **Dinamik içerik**: Sayfaya sonradan eklenen öğeler otomatik olarak algılanır.
- **Olaylar**: `aether:open`, `aether:close` ve `aether:tab-change` gibi olayları dinleyin.

## <a id="tech"></a> 🛠️ Teknolojiler

- `JavaScript`: modal, kaydırma kilidi ve odak tuzağı gibi nitelik tabanlı etkileşimler

## <a id="setup"></a> 🚀 Kurulum

### Adım Adım Kurulum

1. **Kütüphaneyi ekleyin**

   `aether.js` dosyasını projenize indirin ve sayfanıza ekleyin.

   ```html
   <script src="/assets/js/aether.js"></script>
   ```

2. **Kütüphaneyi başlatın**

   Varsayılan ayarları kullanmak için `body` etiketine `data-aether-auto` niteliğini ekleyin.

   ```html
   <body data-aether-auto>
   ```

   Ayarları değiştirmek için `data-aether-auto` niteliğini kullanmayın ve script dosyasından sonra `AetherUI.init()` fonksiyonunu çağırın.

   ```html
   <script>
     AetherUI.init({
       prefix: "aether",
       hiddenClass: "hidden",
       blockScrollClass: "overflow-hidden",
       themeStorageKey: "theme",
       syncUrl: true,
       debug: false,
     });
   </script>
   ```

3. **Bir bileşen oluşturun**

   ```html
   <button data-aether-trigger="ui-control" data-aether-target="my-modal">
     Aç
   </button>

   <div id="my-modal" class="hidden" data-aether-scroll-lock data-aether-focus-trap>
     <p>Aether JS'ten merhaba.</p>
     <button data-aether-trigger="ui-control" data-aether-target="my-modal" data-aether-action="close">
       Kapat
     </button>
   </div>
   ```

Tüm nitelikler ve bileşenler için [dokümantasyona](https://xkintaro.github.io/aether-js-documentation/en/documentation.html) göz atın.

## <a id="license"></a> 📄 Lisans

Bu proje MIT Lisansı altında lisanslanmıştır. Detaylar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.

#

<p align="center">
  <sub>❤️ Mustafa TAŞAL (kintaro)</sub>
</p>
