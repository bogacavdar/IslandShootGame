# Ada Parkuru

Tropik ada temalı, fizik tabanlı bir atış oyunu (100 bölüm). Android uygulaması oyunu
(`app/src/main/assets/index.html`) tam ekran bir WebView içinde açar.

## APK

`main` dalına her gönderimde GitHub Actions APK'yı derler ve **Releases** sayfasına
`AdaParkuru.apk` adıyla koyar (etiket: `son-surum`).

## Oyunu güncellemek

Yeni `index.html` dosyasını `app/src/main/assets/` içine koyup göndermek yeterli.

## Not

`debug.keystore` herkese açık bir deneme imzasıdır (parola: `android`). Amacı her
derlemenin aynı imzayı taşıması; mağaza yayını için kullanılmaz.
