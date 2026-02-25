# Web Tasarımının Temelleri - Hafta 2 Notları

Bu hafta HTML belgesinin başlık (head) kısmı, meta etiketleri, tablolar, resim ekleme işlemleri ve metin/sayfa biçimlendirme özellikleri üzerinde durulmuştur.

## 📄 Belge İskeleti ve Meta Veriler

- **`<html> </html>`** : HTML belgesinin başlangıcını ve bitişini belirtir.
- **`<head> </head>`** : Web sayfasının başlık, karakter seti ve meta veriler gibi arka plan bilgilerinin bulunduğu bölümdür.
- **`<body> </body>`** : Web sayfasının görünür içeriğinin (gövdesinin) yer aldığı bölümdür.
- **`<title> </title>`** : Tarayıcı sekmesinde görünen sayfa başlığını belirler.
- **`<meta>`** : Sayfa hakkında tarayıcılara ve arama motorlarına arka plan bilgisi (meta veri) sağlar.
  - **`charset="UTF-8"`** : Sayfanın karakter kodlamasını UTF-8 olarak ayarlar (Türkçe karakterlerin düzgün görünmesini sağlar).

## 📊 Tablo İşlemleri

- **`<table> </table>`** : Tablo oluşturmak için kullanılır.
  - **`border`** : Tablonun kenarlık kalınlığını belirler.
  - **`width`** : Tablonun genişliğini ayarlar.
  - **`bordercolor`** : Tablonun kenarlık rengini belirler.
- **`<tr> </tr>`** : Tabloda yeni bir satır (table row) oluşturur.
- **`<td> </td>`** : Tabloda bir veri hücresi (table data) oluşturur.

## 🖼️ Resim Ekleme ve Konumlandırma

- **`<img>`** : Web sayfasına resim eklemek için kullanılır. Kapanış etiketi yoktur.
  - **`src`** : Eklenecek resmin dosya yolunu (kaynağını) belirtir.
  - **`align="center"`** : Resmi yatayda ortalar.
  - **`hspace`** : Resmin sağından ve solundan (yatayda) boşluk bırakır.
  - **`vspace`** : Resmin altından ve üstünden (dikeyde) boşluk bırakır.
  - **`height`** : Resmin dikey yüksekliğini ayarlar.

## 🎨 Metin ve Sayfa Biçimlendirme

- **`background`** : Web sayfasının arka planına resim ekler (`<body>` etiketi içinde kullanılır).
- **`topmargin`** : Sayfanın en üstünden boşluk bırakır.
- **`<h1> </h1>`** : En büyük boyutta ana başlık oluşturur (h1'den h6'ya kadar küçülerek gider).
- **`<font> </font>`** : Aralığındaki metnin biçim özelliklerini (renk, boyut, yazı tipi) değiştirmek için kullanılır.
  - **`size`** : Yazının boyutunu ayarlar.
  - **`color`** : Yazının rengini belirler.
  - **`face`** : Yazının yazı tipini değiştirir (Örn: comic sans ms).
- **`<strong> </strong>`** : Metni anlamsal olarak vurgular ve kalın yazar (Görsel olarak `<b>` ile aynıdır ama arama motorları için "önemli" anlamına gelir).
- **`<i> </i>`** : Metni eğik (italik) olarak yazar.
- **`<br />`** : Bir alt satıra geçer (Satır atlatır).
- **`<hr />`** : Sayfaya baştan başa yatay bir çizgi çeker.
  - **`size`** : Çizginin kalınlığını ayarlar.
  - **`color`** : Çizginin rengini belirler.

---

## ⚠️ Sınavda Çıkabilir!

### Tablo Özellikleri:
- **`colspan`** : Bir hücrenin yatayda (sütun bazında) kaç hücrelik yer kaplayacağını / birleşeceğini belirler.
- **`rowspan`** : Bir hücrenin dikeyde (satır bazında) kaç hücrelik yer kaplayacağını / birleşeceğini belirler.

### Meta ve Biçimlendirme:
- **`name="viewport" / content="..."`** : Mobil cihazlarda sayfanın düzgün ve ölçekli görünmesi (duyarlı/responsive tasarım) için görünüm alanını ayarlar.
- **`noshade`** : Yatay çizginin (`<hr>`) standart 3 boyutlu gölgesini kaldırarak düz/katı renkli olmasını sağlar.