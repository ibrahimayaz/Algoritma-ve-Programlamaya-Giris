# Hafta 14: Genel Tekrar ve Dönem Sonu Değerlendirmesi

## 1. Giriş ve Döneme Bakış
Saygıdeğer öğrencilerimiz, "Algoritma ve Programlamaya Giriş" dersimiz boyunca 13 haftalık yoğun bir eğitim serüvenini tamamladık. Sıfırdan bir donanımın veriyi nasıl anladığı ile başlayıp, problem çözme sanatına, akış diyagramlarına, C dilinin kurallarına ve nihayetinde matris ile sıralama (Bubble sort vb.) yapılarına uzanan büyük bir yolculuk gerçekleştirdik.

Bu son haftamız, yeni bir konu öğrenmekten ziyade, baştan sona tüm modülleri birbiriyle bütünleştirerek "Kuş Bakışı" dönem tekrarı yapmak için tasarlanmıştır.

**Hedeflerimiz:**
- Algoritma ile kodlama ilişkisindeki köprüyü tekrar kavramak.
- Temel bileşenleri (Değişkenler, Operatörler, Döngüler, Şartlar) süzgeçten geçirmek.
- Dönem boyu öğrendiklerimiz arasında sık karşılaşılan hataları vurgulamak.

---

## 2. Programlamanın Zihinsel Temeli (Hafta 1-3 Tekrarı)
Sürekli vurguladığımız gibi programlama dili bilmek (C kodu yazabilmek) sadece bir "kural" (syntax) bilmektir. Asıl önemli olan "Problemi nasıl parçalayacağını bilmektir" ve buna biz `Algoritma` diyoruz.
- Bilgisayar elektronik tepkimeleri 0 ve 1 olarak algılar, Derleyiciler (Compiler) İngilizce harflerle yazdığımız kodları derleyerek makinenin 0 ve 1 diline basarlar.
- Problemler "Giriş (input) -> İşleme Süreçleri -> Çıkış (output)" olarak süzülür.
- Operatörler algoritmanın kalbidir. Matematiksel (`+`, `-`, `/`, `%`) ve mantıksal (`&&` VE, `||` VEYA, `!` DEĞİL) işleçleri ilk haftalarda öğrendik.

---

## 3. Akış Diyagramları Dönem Tekrarı (Hafta 4-5)
Bir inşaat mühendisi eve başlamadan kroki çizmek zorundaysa, bir yazılımcının "Flowchart" çizmeye o denli ihtiyacı vardır.

**Geometrik Temellerin Hatırlanması:**
- **Oval/Elips (Başla-Bitir):** Giriş çıkış tapusu.
- **Eşkenar Dörtgen (Karar / IF):** Soru sorduğumuz ve daima Evet/Hayır (Doğru/Yanlış) ile min. iki koldan seken diyagram.
- **Dikdörtgen (İşlem / Atama):** Sadece işlemler ( A=A+B gibi) ve formül aktarımı yapar.

```mermaid
graph TD
    A([Başla]) --> B[/Final Puani Gir/]
    B --> C{Puan < 0 mi?}
    C -- EVET (Hata) --> D[/Negatif Olmaz, Tekrar Dene - Döngü Oku/]
    D --> B
    C -- HAYIR (Normal Akış) --> E[Sistem Kaydediyor..]
    E --> F([Biitir])
```
*Görüldüğü üzere akış diyagramlarında okların kendi üzerine dönmesi, kodlarda döngü ve sayaç yapılarına; karar düğümleri ise `if` koşullarına karşılık gelir.*

---

## 4. C Programlarının Alt Yapısı ve Bileşenleri (Hafta 6-8)
Akıştan koda geçtiğimiz dönemde C dilinin temel kurallarını öğrendik. C, belleğin verimli kullanılmasını önemseyen bir dildir.
Değişken tanımlamadan işlem yapamayız; bu nedenle her değişkenin veri tipini belirtmeliyiz:
1. `int`: Tam sayı türü. Ekrana yazdırmak için `%d` kullanılır.
2. `float`: Ondalık değer türü. Ekrana yazdırmak için `%f` kullanılır.
3. `char`: Tek karakter türü (`'x'`). Ekrana yazdırmak için `%c` kullanılır.

**Kullanım hatası tuzağı:** C dili büyük-küçük harfe duyarlıdır; değişken adlarını her yerde aynı biçimde yazın. Komutların sonuna noktalı virgül (`;`) koymayı unutmayın. `scanf("%d", &AdresKarti)` çağrısında `&` işaretini unutmak, girilen verinin değişkene aktarılmasını engeller.

### 4.1.  Şart (Karar) Bloğu: `if - else if - else`
Bir akış şemasının temel noktası karar yapısıdır. Bilgisayar kendi başına karar veremez; koşulları programcı tanımlar.
```c
 if ( Bakiye >= Fiyat  && SicilTemiz == 1 ) {
       // Ikiside ayni anda (&&) okeyse, urun satilir..
 } else {
       // Hicbiri degilse Cihaz C-Kolanin bu tarafina atlar..
 }
```

### 4.2. Döngü Çemberleri: `for` ve `while`
Sayısız kod satırı yazmak yerine aynı bloğu koşul sağlandığı sürece tekrar çalıştırabiliriz.
- `while()` koşul doğru olduğu sürece döner. Sayaçları veya döngüyü sonlandıran `break;` ifadesini uygun yere eklemek programcının görevidir.
- `for (başlangıç; bitiş koşulu; sayaç)` üç bölümün tamamını tek satırda birleştirir ve dizileri taramak için pratik bir yapı sunar.

---

## 5. İleri Düzey Taşıyıcılar ve Modüller (Hafta 9-13)
Dönemimizin son çeyreğinde daha gelişmiş veri yapıları ve problem çözme teknikleri üzerinde çalıştık:

1. **Diziler (Arrays):** Aynı türden veriler için 500 ayrı değişken (`int X, M, b, c` vb.) tanımlamak yerine `int Maaslar[500]` biçiminde tek bir dizi oluşturabilirsiniz. Unutulmaması gereken kural, indekslerin 0'dan başlamasıdır; diziler ve `for` döngüleri birlikte verimli çalışır.
2. **Fonksiyonlar (Functions / `void` ve değer döndüren fonksiyonlar):** Büyük bir programı tek `main` bloğunda toplamak kodu karmaşıklaştırır. Bunun yerine belirli görevleri yapan fonksiyonlar oluşturulur; `main` bu fonksiyonları çağırır ve dönen sonuçları kullanır.
3. **Algoritma Pratikliği ve Problem Süzme:** Max-Min bulmada ilk elemanı başlangıç değeri kabul etmeyi; dizi elemanlarını Bubble Sort benzeri geçici kutularla (Swap/Temp takas mantığıyla) sıralamayı öğrendik.

---

## 6. Veda ve Daha İlerisine Taşıyacak Kariyer Öğütleri
C dili programlama temellerini öğrenirken sabrınızı sınar. Sıralı `if` yapılarının, `scanf` girişlerinin ve fonksiyon çağrılarının neden kullanıldığını kavrarsanız Python'a, C#'a ve Java'ya geçişiniz kolaylaşır.

Algoritma mantığı bitmez. Yeni bir projede doğrudan kod yazmaya başlamadan önce kâğıt üzerinde adımları ve gerekli döngüleri taslak hâlinde planlamak, mühendislikteki analitik düşüncenin temelidir.

Başarılar dileriz, Geleceğin parlayan Programcıları!
(Algoritma & Programlamaya Giriş Akademik Dönem Sonudur..)
