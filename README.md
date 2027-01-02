<p align="center"><img src="kapak.png" width="300" alt="The Binding of Isaac Türkçe Yama"></p>

# The Binding of Isaac Türkçe Yama

Yüzlerce hatta binlerce saatimizi harcadığımız bodrumda artık her şey Türkçe.

Repentance, Repentance+ ve REPENTOGON için hazırlandı. Menüler, eşyalar, başarımlar, altyazılar ve daha fazlası Türkçe. Yanında Türkçe eşya açıklama paneli de geliyor.

> **Oyunu Steam'de mi oynuyorsun?** Modu [Steam Atölyesi](https://steamcommunity.com/sharedfiles/filedetails/?id=3864711639) sayfasından indir, güncellemeler kendiliğinden gelir. Bu sayfa, oyunu başka yerden (Epic Games gibi) alanlar için.

### [⬇ Modu indir (v7.5)](https://github.com/wicazreyiz-yasuo/isaac-turkce-yama/releases/latest/download/isaac-turkce-yama.zip)

## Kurulum

1. Oyunu kapat.
2. [**isaac-turkce-yama.zip**](https://github.com/wicazreyiz-yasuo/isaac-turkce-yama/releases/latest/download/isaac-turkce-yama.zip) dosyasını indir.
3. Oyunun `mods` klasörünü bul:
   - Oyunun kurulu olduğu klasörü aç. (Epic Games'te: Kütüphane > oyunun yanındaki üç nokta > Yönet > klasör simgesi)
   - İçindeki `savedatapath.txt` dosyasını aç. **Modding Data Path** satırında `mods` klasörünün yeri yazar.
   - Klasör yoksa kendin oluştur.
4. Zip'in içindeki `!rep tr` klasörünü `mods` klasörüne çıkar. Sonuç şöyle olmalı:
   ```
   mods/!rep tr/main.lua
   ```
5. Oyunu aç, ana menüdeki **Mods** listesinde yamanın açık olduğuna bak.

**Başlamadan önce**
- Oyunun dili **İngilizce** olmalı. Türkçe yazılar İngilizcenin yerine geçiyor.
- Repentance+ oynuyorsan oyunun kendi "Item Descriptions" ayarını kapat, yoksa iki açıklama üst üste binebilir.

## Güncelleme

Zip'i yeniden indir. `mods` içindeki eski `!rep tr` klasörünü sil, yenisini aynı yere çıkar. Bu sürüm kendiliğinden güncellenmez.

## Tuşlar

| Tuş | Ne yapar? |
|---|---|
| **F2** | Eşya panelini açar, kapatır |
| **F7** | Ayarları açar: panelin yeri, boyutu, saydamlığı ve tuşlar (tamamlanmamış odalarda açılmaz) |

## Sorun mu var?

- **Mod listede görünmüyor:** İç içe iki klasör olmuş olabilir. `main.lua` doğrudan `!rep tr` klasörünün içinde durmalı.
- **Bazı yazılar İngilizce kalıyor:** Diğer modları kapatıp yeniden dene. Eşya ya da kart yazılarını değiştiren bir mod varsa çakışabilir.
- **Afterbirth+ ile çalışmaz.** En az Repentance gerekir.

Çözemediysen [Issues](../../issues) sayfasına yaz. Oyun sürümünü, oyunu nereden aldığını, kullandığın diğer modları ve mümkünse bir ekran görüntüsünü ekle.

## Teşekkürler

- Bizi yıllardır bu bodrumda tutan Edmund McMillen'a ve Nicalis'e
- [External Item Descriptions](https://steamcommunity.com/sharedfiles/filedetails/?id=836319872) için Wofsauge'a ve emeği geçen herkese. EID desteği ve paneldeki ek notlar o modun metinlerine ve kurallarına dayanıyor
- TheMilyos'a

Bu bir hayran çevirisidir, oyunun yapımcılarıyla resmi bir bağı yoktur. Oyunun kendisi bu sayfada yoktur.

---

**English:** Unofficial Turkish localization mod for The Binding of Isaac: Repentance, Repentance+ and REPENTOGON. Steam players should use the [Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3864711639). For other stores, download [`isaac-turkce-yama.zip`](https://github.com/wicazreyiz-yasuo/isaac-turkce-yama/releases/latest/download/isaac-turkce-yama.zip), extract the `!rep tr` folder into the game's `mods` folder and keep the game language set to English.
