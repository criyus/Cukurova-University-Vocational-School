# Web Tasarımının Temelleri - Hafta 1 Notları

Bu hafta HTML'e temel bir giriş yaptık ve sayfa yapısını oluşturan ilk etiketleri (tagleri) öğrendik.

## 📌 Temel Etiketler

- **`<>`** : Tag (etiket) açılış.
- **`</>`** : Tag (etiket) kapanış.

## 📄 Sayfa İskeleti

- **`<html> </html>`** : HTML belgesinin başlangıcını ve bitişini belirtir. Kodların tamamı bu etiketler arasına yazılır.
- **`<body> </body>`** : Web sayfasının görünür içeriğinin (gövdesinin) yer aldığı, kullanıcıya gösterilecek her şeyin (metinler, resimler, linkler vb.) yazıldığı bölümdür.

## 🎨 Görünüm Formatlama (Body Nitelikleri)

- **`bgcolor`** : Sayfanın arka plan rengini ayarlar. (Örn: `<body bgcolor="red">`)
- **`leftmargin`** : Sayfanın sol tarafından boşluk (marjin) bırakır.

## 📝 Metin Biçimlendirme

- **`<h1> </h1>`** : En büyük boyutta ana başlık oluşturur (Heading 1). `<h2>` ile `<h6>`'ya kadar küçülerek devam eder.
- **`<br />`** veya **`<br>`** : Bir alt satıra geçer (Satır atlatır / Break). Kapanış etiketi yoktur.
- **`<p> </p>`** : Paragraf oluşturmak için kullanılır.
  - **`align="justify"`** : Paragraf içi metni sola ve sağa dayalı olarak yaslar. (Örn: `<p align="justify">`)
- **`<u> </u>`** : İçindeki metnin altını çizer (Underline).
- **`<b> </b>`** : İçindeki metni kalın (Bold) olarak yazar.
- **`<strike> </strike>`** : Metnin üzerini çizer (Üstü çizili metin).

---

## ⚠️ Sınavda Çıkabilir!

- **`<sup> </sup>`** : Aralığındaki yazıyı **üstyazı** halinde yazar. (Örn: m²'deki 2 gibi: `m<sup>2</sup>`)
- **`<sub> </sub>`** : Aralığındaki yazıyı **altyazı** halinde yazar. (Örn: H₂O'daki 2 gibi: `H<sub>2</sub>O`)
