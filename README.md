# Erenium Dock

Windows için ekran kenarında duran, sekmeli program şeridi. Programlarınızı, kısayollarınızı ve klasörlerinizi tek yerden açın; masaüstünüz sade kalsın.

[![Son sürüm](https://img.shields.io/github/v/release/malieren/erenium-dock?label=s%C3%BCr%C3%BCm)](https://github.com/malieren/erenium-dock/releases/latest)

**[⬇ Son sürümü indir](https://github.com/malieren/erenium-dock/releases/latest)**

![Erenium Dock şeridi](dock.png)

![Erenium Dock Management](management.png)

## Özellikler

- **Sekmeli şerit:** Programları gruplara ayırın, her grup bir sekme olsun.
- **Tek tıkla açma:** Program zaten açıksa yenisi açılmaz, penceresi öne gelir.
- **Kaldırılan programlar gizlenir:** Windows'tan kaldırdığınız programın ikonu Dock'tan kendiliğinden kaybolur.
- **Explorer sekmesi:** Masaüstü, Belgeler, İndirilenler ve sürücüler hazır gelir; kendi klasörlerinizi ekleyebilirsiniz.
- **Sağ tıkla ekleme:** Windows Gezgini'nde exe, kısayol veya klasöre sağ tıklayıp grubu seçin; pencere açılmadan eklenir. Kurulumdan sonra menü kendiliğinden gelmez, bir kez açmanız gerekir (aşağıda "Sağ tık menüsünü açmak").
- **Görünüm ayarları:** Ekran kenarı, ikon boyu, renk, saydamlık, köşe ve çerçeve.
- **Akıllı katman:** Tam ekran programların önüne geçmez; fareyi ekran kenarına dayayınca öne gelir.
- **10 dil:** Türkçe, English, 中文, हिन्दी, Español, Français, Português, Русский, Deutsch, 日本語.
- **Kolay kaldırma:** Ayarlar → 🗑 Erenium Dock'u kaldır; kısayollar ve kayıtlar temizlenir.

## Kurulum

1. [Releases](https://github.com/malieren/erenium-dock/releases/latest) sayfasından `Erenium_Dock_Kurulum_v….exe` dosyasını indirin.
2. Çalıştırıp kurun. Program `C:\Program Files\Erenium Dock` klasörüne kurulur ve yönetici izni ister. Listeniz ve ayarlarınız `%APPDATA%\Erenium Dock` klasöründe tutulur.

Güncellemek için yeni kurulum dosyasını çalıştırmanız yeterlidir; program listeniz ve ayarlarınız korunur. Kaldırmak için Windows **Ekle/Kaldır** listesini kullanın.

### Dock'u görev çubuğunda en sola sabitleme

Windows, programların görev çubuğuna kendiliğinden sabitlenmesine izin vermez. Dock'un düğmesi her zaman en solda dursun istiyorsanız bir kez elle yapmanız yeterli:

1. Görev çubuğundaki Dock düğmesine sağ tıklayın ve **Görev çubuğuna sabitle**'yi seçin.
2. Düğmeyi fareyle en sola sürükleyin.

Dock'u başka bir klasöre taşır ya da yeniden kurarsanız düğmeyi bir kez kaldırıp aynı şekilde yeniden sabitleyin.

Kurulumsuz kullanmak isterseniz zip dosyasının tamamını kalıcı bir klasöre çıkarıp `Erenium Dock.exe` dosyasını açın. Zip'in içinden çalıştırmayın.

İlk açılışta Başlat menüsü kısayolları oluşturulur ve Erenium Dock Windows açılışına eklenir. Bunu Dock menüsünden kapatabilirsiniz.

Windows "Bilgisayarınız korundu" uyarısı verirse **Ek bilgi → Yine de çalıştır** seçin. Program imzasız olduğu için bu uyarı çıkar. Dosyanın değişmediğini, sürüm notlarındaki SHA-256 değeriyle kontrol edebilirsiniz.

## Kullanım

- **Tek tık:** Programı açar.
- **Fare tekerleği:** Sekme değiştirir.
- **Sağ tık:** Kenar, ikon boyu, otomatik gizleme ve görünüm ayarları.
- **Program eklemek:** Dock'a sağ tık → **Erenium Dock Management**.
- **Sağ tık menüsünü açmak:** Kurulum bu menüyü kendiliğinden eklemez. Dock'a sağ tık → **Erenium Dock Management** → ⚙ menüsünden **Sağ tık menüsüne ekle (exe / kısayol / klasör)**'ü seçin.

  ![Management ayarlar menüsü](ayar_menu.png)

  Sonra bir exe, kısayol veya klasöre sağ tıklayınca **Erenium Dock** görünür; üzerine gelip eklemek istediğiniz grubu seçin. Program pencere açılmadan o gruba eklenir. Windows 11'de menü **Daha fazla seçenek göster** altındadır. `.bat` ve `.cmd` dosyaları için menüdeki **Sağ tıkta .bat / .cmd de göster**'i işaretleyin. Menüyü kaldırmak için aynı yerden **Sağ tık menüsünden kaldır**'ı seçin.

## Güvenlik

Erenium Dock, kayıtlı kısayol ve programlarınızı denetler:

- Kısayolun hedefi veya dosyanın içeriği değişirse kaydı engeller ve açmadan önce sorar.
- İmzası aynı kalan normal program güncellemeleri uyarı vermez.
- Komut çalıştırıcılarını ve geçici klasörden çalışan hedefleri işaretler.
- İnternetten indirilmiş imzasız dosyaları ilk açılışta sorar.
- Kendi dosyalarının değişip değişmediğini kontrol eder.

Bu denetimler bir antivirüsün yerini tutmaz.

## Gizlilik

Program listeniz ve ayarlarınız sadece bilgisayarınızda, programın `veri` klasöründe durur. Hesap gerekmez.

İnternete yalnızca güncelleme denetimi için çıkar: günde en fazla bir kez GitHub'dan son sürüm numarasını okur, kişisel bilgi göndermez. Dosya indirmez; yeni sürüm varsa sorar ve indirme sayfasını tarayıcınızda açar. Bu denetimi Dock menüsünden kapatabilirsiniz.

## Gereksinimler

- Windows 10 veya üzeri (64 bit)
- `.py` programlarını Dock'tan açmak için bilgisayarda Python kurulu olmalıdır. Program için başka bir kurulum gerekmez.

## Sorun bildirme

Hata ve önerilerinizi [Issues](https://github.com/malieren/erenium-dock/issues) sayfasından iletebilirsiniz.

Web: [www.sanatsende.com.tr](https://www.sanatsende.com.tr)

## Lisans

Erenium Dock ücretsiz kullanılabilir, kaynak kodu kapalıdır. Ayrıntılar için [LICENSE.txt](LICENSE.txt) dosyasına bakın.
