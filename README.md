<div align="center">

# Yeacuni

**Tasarımcılar için, Debian tabanlı Linux dağıtımı.**
Bir **Astax Studio** projesidir.

`Debian 13 (trixie)` · `XFCE 4.20` · `live-build` · `x86_64`

</div>

---

## ✨ Nedir?

Yeacuni, Debian'ın üstüne sıfırdan tasarlanmış bir masaüstü arayüzüdür. Altyapı (çekirdek, paketler, `apt`) Debian'dır; görünüm ve araçlar Astax Studio'ya aittir.

> Bu proje Debian'ın kendisi değildir. Debian Projesi ile bağlantısı ya da onayı yoktur.

## 🎨 Neler var?

| Bileşen | Açıklama | Durum |
|---|---|---|
| **Pencere teması** | Yuvarlak renkli pencere düğmeleri (xfwm4) | v9.4'te yeni |
| **Üst panel** | Wi-Fi / ses / pil için tek simge, ortada pencere adı, sağda saat | v9.4'te yeni |
| **Hızlı Panel** | Simgeye basınca açılır: ses, parlaklık, Wi-Fi listesi, Bluetooth, Uçak Modu | v9.4'te yeni |
| **Dock** | Altta yarı saydam, otomatik gizlenir | v9.4'te yeni |
| **Uygulamalar** | Tek pencereli uygulama listesi | v9.2'de görüldü |
| **Hoş Geldiniz** | İlk açılış, kullanıcı ekleme | v9.2'de görüldü |
| **Mağaza** | `.yeapp` paketleri için | ⚠️ Deneysel, test edilmedi |
| **Paket kurucu** | `.yeapp` doğrular, betiği gösterir, onayınla kurar | ⚠️ Deneysel |

Özel uzantılar: `.yeapp` (uygulama), `.yetema` (tema), `.yepu` (arşiv).

## 📥 İndirme

[Releases](../../releases) sayfasından `Yeacuni-vX.iso` ve `SHA256SUMS` dosyalarını indir.

### Bütünlüğü doğrula

```
sha256sum -c SHA256SUMS --ignore-missing
```

`OK` görmelisin. Görmüyorsan dosya bozuktur, kullanma.

## 🚀 Denemek

**Sanal makinede (önerilir):**

```
qemu-system-x86_64 -enable-kvm -m 4G -smp 4 -cpu host -vga virtio -display gtk -cdrom Yeacuni-vX.iso -boot d
```

**USB'ye yazarak:** Rufus ile **DD Image** modunu seç.
> ⚠️ Yazma işlemi USB'nin içindekileri siler. Doğru sürücüyü seçtiğinden emin ol.

Canlı sistemde kullanıcı adı `yeacuni`.

## 🧪 Bilinen sorunlar

- Gerçek donanımda Wi-Fi, parlaklık, Bluetooth, UEFI / Secure Boot **henüz test edilmedi**.
- Mağaza henüz çalışırken test edilmedi.
- Sanal makinede şarj, parlaklık, Wi-Fi ve Bluetooth yoktur; Hızlı Panel'de bunların gri görünmesi normaldir.
- Pencere teması düğmeleri şimdilik düz renkli dairelerdir (içlerinde simge yok).
- <!-- DOLDUR: v9.4 QEMU testinden çıkan sorunlar buraya -->

## 📜 Lisans ve kaynaklar

- **Debian:** Yeacuni, Debian paketlerinden oluşur. Her paket kendi lisansıyla gelir. Kaynak kodlar: <https://sources.debian.org> ve <https://www.debian.org/distrib/packages>
- **Yeacuni'ye özel kodlar** (Hızlı Panel, Mağaza, paket kurucu, temalar): <!-- DOLDUR: lisans (kararı Astax Studio verir) -->
- **Brave Browser:** ISO içinde yer alır. <!-- DOLDUR: Brave dağıtım koşulları kontrol edilince buraya yaz. Şu an kontrol edilmedi. -->
- **Firmware:** <!-- DOLDUR: ISO'ya giren non-free firmware paketleri kontrol edilince listele. -->

## ™️ Marka

*Debian* ve Debian logosu, Software in the Public Interest, Inc.'in tescilli markalarıdır. Yeacuni, Debian Projesi ile bağlantılı değildir ve onun tarafından onaylanmamıştır. **Yeacuni** ve **Astax Studio** adları Astax Studio'ya aittir.

## 🕊️ Ithaf

<!-- DOLDUR: İthaf satırı ve adın yazılıp yazılmayacağı kararı Astax Studio'da. -->

---

<div align="center">

**Astax Studio** · Yeacuni

</div>
