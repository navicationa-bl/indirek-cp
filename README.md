# INDIREK C.P.

Sıfırdan yazılmış bir işletim sistemi. Çekirdek, sürücüler, dosya sistemi, ağ, pencere sistemi, masaüstü, komut satırı ve uygulamalar bu proje için yazıldı. Linux ya da Windows tabanlı değildir.

![Masaüstü](masaustu.png)

## İndir

[Son sürüm](https://github.com/navicationa-bl/indirek-cp/releases/latest)

| Dosya | Ne için |
|---|---|
| `INDIREK-CP.iso` | Ana sürüm. UEFI ve BIOS ile açılır |
| `INDIREK-CP-BIOS.iso` | Yalnız BIOS kullanan eski bilgisayarlar |

Sürümdeki öteki dosyaları (`surum.txt`, `surum.imza`, `sistem-*.img`, `fark-*`) kurulu sistemler kendileri indirir, senin indirmen gerekmez.

## Kur

1. ISO'yu Rufus ile bir USB belleğe yaz. Sorarsa **DD kipini** seç. USB bellekteki her şey silinir.
2. Bilgisayarı USB'den aç. UEFI bilgisayarda Güvenli Önyükleme (Secure Boot) kapalı olmalı.
3. Kurmadan deneyebilirsin. Kurmak için sol alttaki halkaya dokun, "Diske kur"u aç. **Seçtiğin diskin tamamı kullanılır.**
4. Diskte zaten INDIREK C.P. varsa "Dosyaları koru, sistemi yenile"yi seç.

## Otomatik güncelleme

Kurulu sistem altı saatte bir buradaki son sürüme bakar, yenisini arka planda indirir ve yeniden başlatınca açar. Her güncelleme imzalıdır; imzası tutmayan kurulmaz. Yeni sürüm açılamazsa sistem eskisine döner.

1.1.0 ve öncesi eski adrese bakar. Uçbirimde bir kez şunu yaz, sonra Ayarlar, Güncelleme bölümünden denetle:

```
echo https://github.com/navicationa-bl/indirek-cp/releases/latest/download > /etc/guncelleme.adres
```

## Bilinen sınırlar

- Sanal bilgisayarda denendi. Gerçek bilgisayarda çalışacağı garanti değildir; önemli dosyaların olduğu bir diske kurma.
- Windows programlarını kendi katmanıyla çalıştırır. Eski oyunlar için OpenGL 1.x, gölgelendiricisiz Direct3D 9, DirectDraw, DirectSound ve DirectInput vardır. Yeni oyunlar ve hile korumalı oyunlar açılmaz.
- Çizimi ekran kartı değil işlemci yapar.

## Başkalarından gelen parçalar

GRUB 2.12 önyükleyici (GPLv3, [kaynağı](https://ftp.gnu.org/gnu/grub/), Ubuntu 24.04 `grub2` paketi), mbedTLS 2.28 (Apache 2.0), QuickJS-ng (MIT), stb ve miniaudio (kamu malı), libgcc (GPLv3, çalışma zamanı ayrıcalığıyla), Mozilla kök sertifikaları (MPL 2.0), Inter ve DejaVu yazı tipleri (OFL ve kendi serbest lisansı).
