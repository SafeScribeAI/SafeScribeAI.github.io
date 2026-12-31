---
layout: default
title: "Destek: SafeScribe"
description: SafeScribe için yardım ve sık sorulan sorular.
lang: tr
page_key: support
---
{% assign app = site.data.app %}{% assign ships = app.ships %}{% capture mail %}[{{ site.support_email }}](mailto:{{ site.support_email }}){% endcapture %}
# Destek

<div class="callout" markdown="1">
**Bize yazın:** {{ mail }}

Türkçe ya da İngilizce yazabilirsiniz. Ne yaptığınızı, ne olduğunu ve her seferinde olup olmadığını anlatın. Uygulamadaki **Ayarlar → Sorun bildir**, sürüm bilginizle bir e-posta hazırlar; içinde ses ve metin bulunmaz.
</div>

## Satın alma ve ödeme

### Neler ücretsiz?

İlk {{ app.free_recordings }} kaydınızda her özellik açıktır. Sonrasında {{ app.free_minutes }} dakikaya kadar kayıtlar ücretsiz kalır. Daha uzunları için SafeScribe Pro'yu bir kez alırsınız. Abonelik yoktur.

### Pro aldım ama uygulamada görünmüyor.

Play Store'da satın aldığınız hesabın açık olduğuna bakın, sonra uygulamada satın alımı geri yükleyin. Olmazsa sipariş numaranızı bize gönderin. Numara GPA ile başlar ve Google Play'den gelen e-postada yazar.

### Nasıl iade alırım?

İlk 48 saatte [Google Play iade sayfasını](https://support.google.com/googleplay/answer/15574897?hl=tr) kullanın. Sonrasında sipariş numaranızla bize yazın.

## Uygulamayı kullanma

### Sesim bir yere gönderiliyor mu?

Hayır. İş cihazınızda yapılır. Yapay zeka modelleri indikten sonra uçak modunu açıp deneyebilirsiniz.

### Neden önce bir şey indiriyor?

Konuşmayı anlamak için yapay zeka modelleri gerekir. Uygulama başlamadan önce boyutu gösterir, modeller cihazınızda kalır. Mümkünse Wi-Fi kullanın.

### İndirme yarıda kaldı.

**Ayarlar → Yapay zeka modelleri**'ni açıp yeniden başlatın. Kaldığı yerden sürer. Yine olmazsa boş alanınıza bakın.

### Metinde hatalar var.

Cihazı konuşana yaklaştırın, gürültüden uzak durun, aynı anda konuşmamaya çalışın. Konuşulan dili kendiniz seçmek de yardımcı olur. Metni uygulamada **Metni düzelt** ile düzeltebilirsiniz.

### Hangi dilleri yazıya döker?

Türkçe, İngilizce, Almanca, Fransızca, İspanyolca ve daha birçoğu. Tam liste uygulamadadır.

### Yeni telefona nasıl geçerim?

{% if ships.backup %}Eski telefonda **Ayarlar**'dan yedek alın, yenisinde geri yükleyin.{% else %}Kayıtlarınız telefonun otomatik yedeğinde bulunmaz. Eski telefonda **Ayarlar → Tümünü dışa aktar** ile dosyaları alıp saklayın. Bunlar sıradan metin ve ses dosyaları olarak açılır; uygulama onları kayıt olarak geri yükleyemez.{% endif %} Satın alımınız Google hesabınızla gelir.

### Verilerimi nasıl silerim?

Tek bir kaydı listeden, hepsini **Ayarlar → Tüm verileri sil** ile silersiniz. {% if ships.recently_deleted %}Silinen kayıtlar, oradan kaldırmazsanız 30 gün **Son silinenler**'de durur.{% else %}Bu geri alınamaz.{% endif %}
