# Web Tasarımının Temelleri - Hafta 3 Notları

Bu hafta HTML5 belge standartları, listeler (sıralı ve sırasız), bağlantılar (linkler) ve sayfaya hareketlilik katan etiketler üzerinde durduk.

## 📄 Belge Standartları

- **`<!doctype html>`** : HTML5 belge türünü tanımlar ve tarayıcıya sayfanın güncel HTML standartlarında olduğunu bildirir.
- **`lang="en"`** : HTML belgesinin içeriğinin İngilizce dilinde olduğunu belirtir.

## 📋 Listeler

- **`<ul> </ul>`** : Sırasız, yani başlarında sayı/harf yerine madde işareti olan liste oluşturmak için kullanılır (Unordered List).
- **`<ol> </ol>`** : Sıralı, yani başlarında sayı veya harf olan numaralandırılmış liste oluşturmak için kullanılır (Ordered List).
- **`<li> </li>`** : Listelerin (hem `<ul>` hem de `<ol>`) içine eklenecek her bir liste maddesini tanımlar (List Item).

## 🔗 Bağlantılar (Linkler)

- **`<a> </a>`** : Başka bir web sayfasına veya siteye tıklanabilir bağlantı (link) oluşturmak için kullanılır (Anchor).
  - **`href="..."`** : Bağlantının (`<a>` etiketinin) tıklandığında kullanıcıyı yönlendireceği hedef web adresini (URL) belirtir.

## 🏃 Sayfa İçi Hareketli İçerikler

- **`<marquee> </marquee>`** : Sayfada kayan yazı, resim veya içerik oluşturmak için kullanılır. *(Not: Güncel web standartlarında artık kullanılmıyor olsa da sınavlarda sıkça sorulur.)*
  - **`width="..."`** : Kayan alanın genişliğini belirler.
  - **`direction="up"`** : İçeriğin kayma yönünü yukarı doğru ayarlar. (Aşağı `"down"`, sağa `"right"` veya sola `"left"` olarak da ayarlanabilir.)
  - **`scrollamount="..."`** : Kayma hızını ayarlar. Değer büyüdükçe içerik daha hızlı kayar.
  - **`onmouseover="this.stop()"`** : Fare imleci kayan içeriğin üzerine geldiğinde hareketin geçici olarak durmasını sağlar.
  - **`onmouseout="this.start()"`** : Fare imleci kayan içeriğin üzerinden çekildiğinde hareketin kaldığı yerden tekrar başlamasını sağlar.

## 📝 Metin Biçimlendirme ve Başlıklar

- **`<h2> </h2>`** : İkinci dereceden büyük bir alt başlık oluşturur (h1'den küçük, h3'ten büyüktür).

---

## ⚠️ Sınavda Çıkabilir!

### Liste Özellikleri:
- **`type="square"`** : Sırasız listelerdeki (`<ul>`) standart siyah nokta şeklindeki madde işaretini içi dolu kare yapar.
- **`type="circle"`** : Sırasız listelerdeki (`<ul>`) madde işaretini içi boş daire yapar.
- **`type="..."` (ol içinde)** : Sıralı listenin (`<ol>`) numaralandırma stilini değiştirir (`"A"` büyük harf, `"a"` küçük harf, `"I"` veya `"i"` Roma rakamı ile sıralar).
- **`start="..."`** : Sıralı listenin (`<ol>`) numaralandırmaya kaçıncı sıradan başlayacağını belirler. *(Örneğin `start="5"` ile başlanırsa liste 1, 2, 3 yerine 5, 6, 7 diye gider veya Roma rakamıyla V, VI, VII şeklinde devam eder).*

### Marquee (Kayan İçerik) Davranışları:
- **`behavior="alternate"`** : Kayma davranışını belirler. `alternate` değeri verilirse içerik ekranın sonuna gelince kaybolmaz, kenara çarpıp geri döner. Yani sağa sola git-gel yaparak hareketine devam eder.