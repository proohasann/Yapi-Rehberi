# Yapı Rehberi

Deprem yönetmeliği (TBDY) ve yapı mevzuatı için kaynak arama, yönetmelik asistanı ve mühendislik araçları.

## İndir ve kur

Son sürüm: [**Releases**](https://github.com/proohasann/Yapi-Rehberi/releases/latest)

### Windows

1. Son sürüm sayfasından `Yapi-Rehberi-Setup-….exe` dosyasını indirip çift tıklayın.
2. Windows SmartScreen uyarırsa: **Ek bilgi → Yine de çalıştır**. (Uygulama henüz ücretli bir sertifikayla imzalı değil; güncellemeler ayrıca kendi anahtarımızla imzalıdır.)
3. Kurulum sihirbazını izleyin. Başlat menüsünde ve masaüstünde **Yapı Rehberi** kısayolu oluşur; Ayarlar → Uygulamalar'dan kaldırılabilir.

### Linux (önerilen: AppImage)

1. Son sürüm sayfasından `Yapi-Rehberi-…-linux-x86_64.AppImage` ve `kur.sh` dosyalarını **aynı klasöre** indirin.
2. Terminalde o klasörde tek komut çalıştırın:

   ```bash
   bash kur.sh
   ```

   (Dosya yöneticisinde `kur.sh`'ye sağ tık → "Terminalde çalıştır" da olur.) Uygulama menüsüne ve masaüstüne **Yapı Rehberi** kısayolu eklenir; dosya `~/Applications/Yapi-Rehberi.AppImage` olarak durur.
3. Kaldırmak için: `bash kur.sh --kaldir`

**Gereksinimler:** güncel bir dağıtım (Ubuntu 24.04+, Fedora 40+, Arch vb.) ve FUSE 2 (`libfuse2` / `fuse2` / `fuse-libs`). AppImage WebKitGTK'yi içinde taşır; açılmazsa `libwebkit2gtk-4.1-0`, `libgtk-3-0` ve `libxcb-cursor0` paketlerinin kurulu olduğundan emin olun.

### Linux (.deb, sistem kurulumu isteyenler için)

```bash
sudo apt install ./Yapi-Rehberi-*-linux-amd64.deb
```
**.deb kendini güncellemez; yeni sürümü elle indirip aynı komutla kurun.**

## Otomatik güncelleme

Windows ve Linux (AppImage) sürümleri açılışta GitHub Releases'ı denetler; yeni sürüm varsa sorar, onaylarsanız indirip kendini günceller ve yeniden başlar. İnternet yoksa uygulama sessizce çevrimdışı çalışır. Elle denetlemek için: **Ayarlar → Güncellemeleri denetle**.

## Özellikler

- TBDY ve mevzuat içinde hızlı arama
- Bina profiline göre ilgili maddeler ve ön değerlendirme
- Yönetmelik asistanı
- Birim dönüştürücü (Serbest Mod), yük aktarımı, kesit/kiriş hesapları, TAKS/KAKS hesabı
- Belediye ve yerel mevzuat: il/ilçe seçince e-İmar bağlantıları ve resmi sorgu araçları
- Bağlantılar cihazın kendi tarayıcısında açılır
- Çevrimdışı çalışır

Geliştirici: Hasan Karadağ
