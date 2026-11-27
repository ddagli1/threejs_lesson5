# Ders 5: Mini Araba Oyunu (Klavye ile Surus)

## Bu derste yeni olan tek sey: KLAVYE
Tarayici "hangi tusa basildi" bilgisini bize olay (event) olarak verir.
Biz de basili tuslari bir "kutuda" (tus) tutariz:

    const tus = {};
    window.addEventListener("keydown", function (e) { tus[e.key] = true; });
    window.addEventListener("keyup",   function (e) { tus[e.key] = false; });

Sonra oyun dongusunde sorariz: `if (tus["ArrowUp"]) { ... }`

Diger her sey (sekil, renk, isik, golge, zaman, sin) onceki derslerden.
Araba ve agaclar hazir geliyor; sen sadece SURUSU yazacaksin.

## Dosyalar
- baslangic.html : BURADAN BASLA. Gorevleri sirayla yap.
- index.html     : Tam oyun. Takilirsan bak.
- three.min.js   : Silme, tasima.
- ogretmen/      : Odev cozumleri (ogretmene ozel).

## Gorevler
1. Tuslari dinle (tus kutusu + 2 dinleyici)
2. Ok tuslariyla araba gitsin
3. Araba gittigi yone baksin
4. Kamera arabayi takip etsin
5. (bonus) Paralar donsun ve suzulsun
6. (bonus) Araba zeminden dusmesin

## Konsol deneyi
F12 > Console: `tus` yaz. Bir ok tusuna basili tutarken tekrar yaz: `{ArrowUp: true}` gorursun.

## Bozma oyunu
- hiz = 0.15 -> 0.6 (araba cok hizli)
- hiz = 0.15 -> 0.02 (cok yavas)
- araba.position.z -= hiz  ->  += hiz (ters kontrol)
- kamera.position.z = ... + 9 -> + 3 (kamera cok yakin) / + 25 (cok uzak)
- keyup dinleyicisini sil: araba durmaz, bir tusa basinca hep gider!

## Odev
- Kolay: R, B, Y tuslariyla araba rengi degissin  (ogretmen/renk_tusu_cozum.html)
- Orta: Shift basiliyken araba turbo ile gitsin   (ogretmen/turbo_cozum.html)
- Zor: Arabayi paraya yaklastirinca para kaybolsun, skor artsin (ogretmen/para_topla_cozum.html)
