---
layout: default
title: "Gizlilik politikası: SafeScribe"
description: SafeScribe konuşmayı cihazınızda yazıya döker. Sesiniz ve metinleriniz bize gönderilmez.
lang: tr
page_key: privacy
---
{% assign app = site.data.app %}{% assign ships = app.ships %}{% capture mail %}[{{ site.support_email }}](mailto:{{ site.support_email }}){% endcapture %}
# Gizlilik politikası

<p class="page-meta">Son güncelleme: 31 Aralık 2026</p>

<div class="callout" markdown="1">
**Kısaca:** kayıtlarınız ve metinleriniz cihazınızda oluşur ve orada durur. Bunları alan bir sunucumuz yoktur. Hesap, reklam ve kullanım takibi yoktur. SafeScribe Pro alırsanız ödemeyi Google Play yürütür.
</div>

## Bize ne ulaşır

**Uygulamadan: hiçbir şey.** Kayıtlarınız, metinleriniz, uygulamayı nasıl kullandığınız ve çökme raporları bize gönderilmez. Adınızı, e-posta adresinizi ya da telefon numaranızı istemeyiz.

**Hakkınızda yalnız iki durumda bilgi ediniriz:** SafeScribe Pro aldığınızda ve bize yazdığınızda. İkisi de aşağıda anlatılıyor.

## Kayıtlarınız ve metinleriniz nerede durur

Cihazınızda, uygulamanın kendi özel alanında durur. Uygulama bunları iOS ve Android'in otomatik yedeklerinin dışında tutar. iOS'ta sistemin kendi şifrelemesi (Veri Koruması) de uygulanır.

Uygulama, okurken dinleyebilmeniz için sesi saklar. Bunu **Ayarlar → Sesi sakla** ile kapatabilir ya da tek bir kaydın sesini silebilirsiniz.
{% if ships.backup %}
**Yedek sizin seçiminizdir.** Siz açana kadar kapalıdır. Açarsanız uygulama şifreli bir kopya hazırlar ve seçtiğiniz yere kaydeder. Bir bulut hizmeti seçerseniz şifreli kopya o şirkette durur ve onun gizlilik politikası geçerlidir. Kopya da anahtarı da bize ulaşmaz.
{% endif %}{% if ships.voice_id %}
**Kişileri sesinden tanıma sizin seçiminizdir.** Siz açana kadar kapalıdır. Açarsanız uygulama, ad verdiğiniz kişilerin ses izini yalnız cihazınızda tutar; tek dokunuşla silebilirsiniz. Ses izi biyometrik veri sayılabilir, bu yüzden önce o kişinin iznini alın.
{% endif %}
## Silme

Tek bir kaydı ya da **Ayarlar → Tüm verileri sil** ile hepsini silebilirsiniz. Uygulamayı kaldırmak da verilerini siler. Bizde kopyası yoktur.
{% if ships.recently_deleted %}
Silinen kayıt önce **Son silinenler**'e gider ve 30 gün sonra kalıcı olarak silinir. İsterseniz oradan hemen kalıcı silebilirsiniz.
{% endif %}
## Uygulama interneti ne zaman kullanır

Yazıya dökme, kişileri ayırma ve çeviri bağlantı olmadan çalışır. Aşağıdaki durumların hiçbirinde sesiniz ya da metniniz gönderilmez:

- **Yapay zeka modellerini indirirken.** Uygulama gereken modelleri GitHub ve Hugging Face'ten indirir. Her indirmede olduğu gibi o şirket IP adresinizi görür ve kendi gizlilik politikası geçerlidir.
- **Yapıştırdığınız bağlantıdaki dosyayı indirirken.** Uygulama yalnız o dosyayı o adresten alır. Site, isteği ve IP adresinizi görür. Adres bize ulaşmaz, uygulama da saklamaz.
- **Google Play.** Android'de güncelleme denetimini ve satın almayı cihazınızdaki Play Store yapar. Google Play'de satış yapan her uygulamada bulunması gereken Google ödeme kitaplığı, kendi çalışmasıyla ilgili teknik verileri Google'a gönderebilir. Bunların içinde kayıtlarınız ve metinleriniz yoktur.

## SafeScribe Pro alırsanız

Ödemeyi Google Play alır. Kart ve banka bilgilerinizi görmeyiz. Google bize bir sipariş kaydı gösterir: sipariş numarası, ürün, tarih, tutar, alıcının ülkesi ya da bölgesi gibi. Bunu satın aldığınızı sunmak, iade taleplerini yanıtlamak ve kanunun istediği kayıtları tutmak için kullanır, vergi mevzuatının gerektirdiği süre boyunca saklarız. Google'ın verilerinizi nasıl kullandığı [Google Gizlilik Politikası](https://policies.google.com/privacy?hl=tr)'nda yazar.

## Bize yazarsanız

Yazdıklarınız ve e-posta adresiniz bize ulaşır, bunları yalnız size yanıt vermek için kullanırız. İletiyi bu iş bitene kadar saklar, isterseniz daha önce sileriz. Posta kutusunu Google (Gmail) sağlar, bu yüzden iletiler ülkenizin dışında saklanabilir.

**Ayarlar → Sorun bildir** bir e-posta taslağı açar. İçine ne gireceğini siz seçersiniz, siz göndermeden hiçbir şey gitmez. Raporda ses ve metin bulunmaz.

## Haklarınız

Kayıtlarınız ve metinleriniz cihazınızda olduğu için haklarınızı da orada kullanırsınız: **Ayarlar → Tümünü dışa aktar** size bir kopya verir, **Metni düzelt** ile metni düzeltir, **Tüm verileri sil** ile silersiniz.

Sipariş kaydınız ya da bize gönderdiğiniz ileti için bilgi, düzeltme, silme, sınırlama isteyebilir ya da itiraz edebilirsiniz. {{ mail }} adresine yazın, bir ay içinde yanıtlarız. Kanunun saklamamızı istediği kayıtları tutmamız gerekebilir.

Kayıtlarınız ve metinleriniz bize hiç ulaşmadığı için değerlendirmemiz, bunlar bakımından veri sorumlusu olmadığımızdır. Kullandığımız sipariş kayıtları ve destek yazışmaları bakımından veri sorumlusu biziz. Bu kendi değerlendirmemizdir, hukuki görüş değildir ve haklarınızı sınırlamaz.

Yanıtımız sizi tatmin etmezse Türkiye'de Kişisel Verileri Koruma Kurumu'na, AEA'da ulusal veri koruma otoritenize, Birleşik Krallık'ta Information Commissioner's Office'e şikâyette bulunabilirsiniz.

## Biz kimiz

SafeScribe'ı Türkiye'de bağımsız bir geliştirici yapar. Satıcının yasal adı ve adresi uygulamanın Google Play sayfasında görünür. Uygulama yetişkinler (18+) içindir ve AEA ile Birleşik Krallık dâhil dünya genelinde sunulur.

Bu politika değişirse üstteki tarih de değişir.

İletişim: {{ mail }}
