# INDIREK C.P.

Sıfırdan yazılmış bir işletim sistemi. Çekirdek, sürücüler, dosya sistemi, ağ, pencere sistemi, masaüstü, komut satırı ve uygulamalar bu proje için yazıldı; yalnız kablosuz kart sürücüleri OpenBSD'den uyarlandı. Linux ya da Windows tabanlı değildir.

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

## Kablosuz ağ (deneysel)

Ayarlar, İnternet bölümünden bağlanılır. Parolasız ve WPA2 ağlar desteklenir. Sürücüsü olan kartlar: Intel (3945'ten AX210'a), Atheros AR5008-AR9485, Realtek RTL8188CE/8192CE/8188EE/8723AE, Ralink; yaygın Realtek, Ralink, Atheros ve MediaTek MT7601 USB çubukları. **Hiçbiri henüz gerçek kartta denenmedi.** Çalışırsa ya da çalışmazsa kartın Ayarlar, Donanım sayfasındaki numarasıyla bildirmen çok işe yarar. İnternet için kablo ya da telefonun USB paylaşımı da kullanılabilir.

## Bilinen sınırlar

- Sanal bilgisayarda denendi. Gerçek bilgisayarda çalışacağı garanti değildir; önemli dosyaların olduğu bir diske kurma.
- Windows programlarını kendi katmanıyla çalıştırır. OpenGL 1.x, DirectDraw, Direct3D 9 (gölgelendiricisiz), 10, 11 ve Vulkan 1.1 vardır; Direct3D 12 yoktur. Çizimi işlemci yaptığı için yeni ve ağır oyunlar çok yavaş olur ya da açılmaz. Hile korumalı oyunlar açılmaz.

## Başkalarından gelen parçalar

Kablosuz kart sürücüleri [OpenBSD](https://www.openbsd.org) projesinden uyarlandı; telif ve lisans metinleri [LISANSLAR.txt](LISANSLAR.txt) içinde. Kartların içinde çalışan aygıt yazılımları Intel, Realtek, Ralink/MediaTek ve Atheros'undur; değiştirilmeden dağıtılır, lisansları sistemde `/sistem/aygit` klasöründedir.

GRUB 2.12 önyükleyici (GPLv3, [kaynağı](https://ftp.gnu.org/gnu/grub/), Ubuntu 24.04 `grub2` paketi), mbedTLS 2.28 (Apache 2.0), QuickJS-ng (MIT), stb ve miniaudio (kamu malı), libgcc (GPLv3, çalışma zamanı ayrıcalığıyla), Mozilla kök sertifikaları (MPL 2.0), Inter ve DejaVu yazı tipleri (OFL ve kendi serbest lisansı).
