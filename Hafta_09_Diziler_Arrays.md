# Hafta 9: Dizi (Array) Uygulamaları

## 1. Giriş ve Ön Hazırlık
Hafta 8 itibarıyla programlamanın iskeletini ve kalbini oluşturan temel elementlerin çoğuna (Değişkenler, If-Else Şartları, For ve While Döngüleri) ulaştık. Ancak fark etmişsinizdir ki, eğer bir laboratuvarda oturan yüzlerce öğrencinin yaşlarını alıp ortalamasını bulmak istesek, bellekte "100 adet" kutucuk yani tek tek `int Yas1, Yas2, ... Yas100;` yazmamız gerekirdi!
Eğer veri girişimiz (veritabanı sayımız) muazzam rakamlara ulaşacaksa değişken yaratmanın felsefesi biter.

Bu hafta tümünü tekleştiren bir kavram olan, C dilindeki "kümelerin ve liste koleksiyonlarının" yani **dizilerin (array)** kod mekanizmasına ışık tutacağız ve en çok iş akışı sunan `for` döngüsüyle ne kadar verimli çalıştığını göreceğiz.

**Bu Haftanın Hedefleri:**
- Dizi felsefesini, mimarisini tanımlama ve C diline uyarlayabilmeyi.
- Bellek bloklarına dizi elemanı adresiyle (indekslerle) değer atama ve değer okuma işlemlerini kurgulamayı.
- Sayaç ve döngü kurgusunu dizileri indekslerine göre taramak için kullanabilmeyi.

---

## 2. Diziler (Array) Nedir? Amacı Ne İşe Yarar?
Sistem içerisinde aynı türden verilerin tek bir isim altında art arda tutulduğu yapıya dizi denir. Dizi, tek seferde oluşturulan ve onlarca veriyi saklayabilen bir vagon dizisi gibidir.

*Değişken Kıyaslaması:*
*   Sıradan bir kutucuk (Değişken) `int kutu = 5; ` derseniz tek saklarsınız.
*   Halbuki Dizi felsefesi:  *(Tren gibidir. Vagonların Hepsi Öğrenci Sayılarıdır ama Adı 1 tanedir: PuanTren)*..

**Dizi tanımlama kuralı:**
`[Veri tipi (int, float vb.)] [Dizinin adı] [Eleman kapasitesi];`

```c
#include <stdio.h>
int main() {
    // 5 ögrenciden oluşan Yaslari tutan bir "Int Dizisi" tanımlamasi..
    int ogrenciYaslari[5];

    // Ya icersine biz elverisine aninda vercekseli: Kümeli Parantezi C ye gondeririz!
    float fiyatListeleri[3] = { 10.50 ,  15.99 ,  6.25  } ;

    return 0;
}
```

---

## 3. Dizilere / Vagonlara Erişim ("İndeks" Kavramı)
C Programı, Vagonları bir sayı listesinden sayarken **İNSANLAR GİBİ (1) NUMARALI VAGON'DAN SAYMAZ**.
Yazılımlar dizileri her koşulda 0 numaralı indeksten başlatır. Örneğin kapasitesi `5` olan bir dizi, `0, 1, 2, 3, 4` indekslerini içerir.

Bir dizi elemanına erişim veya elemanı değiştirme işlemi nasıl yapılır?
*   ` Dizinismi [ HANGI KUTUSU ]  ; `

```c
int main() {
    int okulumdakiPuanlar[3];  // Sayilar kapasitesi sadece => (Odan 0 ,Odan 1,  Odan 2 seklinde RAM'i acar !!)

    okulumdakiPuanlar[0] = 75; // "Sistem 0 numarali indeks kutusuna gitmeni emretti, icini degistir 75 yap dedi."
    okulumdakiPuanlar[1] = 42;
    okulumdakiPuanlar[2] = 95;

     // Eğer cikiisda Yazida Cagirmak isteseydiniz Aynen Degisken gibi!
     printf("Dizideki Ucuncu Sinav Notunuz  =  %d Puan! \n", okulumdakiPuanlar[2]);

     return 0;
}
```

---

## 4. For Döngüleriyle Dizilerin Sentezi
Diziler 5 elemanlıyken yukarıdaki indeksleri (`[0]`, `[1]`, `[2]`) elle kullanabilirsiniz. Ancak diziler genellikle binlerce eleman içerir; `for` döngüsündeki sayaç, bu indeksleri sırayla taramak için kullanılır.

Sayaç değişkenini dizinin içindeki `[*Buraya Sayaç Adımı Girer*]` bölümüne bağlayarak listeyi tek döngüyle tarayabilirsiniz.

*Örnek: Beş sayıyı listede tutup sırayla yazdırma:*

```c
#include <stdio.h>

int main() {
    // Toplancak Notu listeyi kapali sekile icerik doldurduk:
    int siraliCNotum[5] = { 10 , 20 , 30,  80, 100 };
    int i ; // (Kisa Dongu Simgemiz )

    // For kuruyoruz ; 0. Indeksten basliyor, Dizimiz[ 5 ] 'ten kucuk olduguna kadar okur cunku zaten son numara 5 degil "4 (Index kuralina gore) " tur .
    for( i = 0 ; i < 5 ;  i=i+1 ){

       // Iste Efsane Kesisim burada olur, Her defasinda siraliCnotun[0] -siraliCnotun[1] .. artan Donguyu  index e cevirdik !
       printf(" Vagon Kutusu No[%d] ' de su An Puaniniz := %d  Bulunmakta :) \n", i  ,  siraliCNotum[ i ]);

    }

    return 0;
}
```

---

## 5. Dizi ve Karar Yapılarıyla Not Hesaplama

### Uygulama Sorusu

Üç elemanlı bir `float` dizisi tanımlayın ve başlangıçta bu diziye üç not atayın. Daha sonra dizinin ikinci elemanını rastgele bir sayıyla değiştirin. Vize ve final notlarını ağırlıklı olarak hesaplayın. Hesaplanan ortalama 60'tan küçükse bütünleme notunu kullanın. Sonuca göre öğrencinin harf notunu ekrana yazdırın.

```c
#include <stdio.h>

int main() {
    float notlar[3] = {45, 69, 70};
    int ort = notlar[0] * 0.4 + notlar[1] * 0.6;

    // Final kontrolü: Ortalama 60'tan küçükse bütünleme notu devreye girer.
    if (ort < 60) {
        ort = notlar[0] * 0.4 + notlar[2] * 0.6;
    }

    if (ort <= 100 && ort >= 90) {
        printf("Harf notunuz: AA");
    } else if (ort < 90 && ort >= 80) {
        printf("Harf notunuz: BA");
    } else if (ort < 80 && ort >= 75) {
        printf("Harf notunuz: BB");
    } else if (ort < 75 && ort >= 70) {
        printf("Harf notunuz: CB");
    } else if (ort < 70 && ort >= 60) {
        printf("Harf notunuz: CC");
    } else {
        printf("Harf notunuz: FF");
    }

    return 0;
}
```

Bu örnekte `notlar[0]` vize, `notlar[1]` final ve `notlar[2]` bütünleme notu olarak kullanılmıştır. Dizinin indeksleri 0'dan başladığı için ikinci elemana `notlar[1]` ifadesiyle erişilir.

---

## 6. Dizi Uygulamalarında Metinler (Karakter/Char ile String)
Daha önce tek karakteri (`char harf = 'A';`) öğrenmiştik. C dilinde metin (kelime/cümle), harflerin art arda dizilmesiyle oluşan bir `char` dizisi olarak tutulur. "String" sözcüğü yaygın olsa da C dilinde bunun karşılığı `char diziAd[Harflimit]` biçimindeki dizidir.

- Metin (String) Yazdırma formatı `%s` ile Ekranda fırlatılsa basılır!

```c
#include <stdio.h>
int main() {
    // Merhaba kelimesini, harflerini siralicayan (char) formatinla Dizi Listesine Gonderir(Kapasiteyi o hesaplayaabilir de kucuk parantez bos olursa)!:
    char mesajListemiz[] = "Merhaba Algoritma Dunyasi!";

    printf("Ekrana Cikti: %s\n", mesajListemiz);

    return 0;
}
```

---

## 7. Haftalık Özet
Diziler, bellekte gereksiz yere binlerce farklı değişken adı oluşturmamızı engeller ve listelenen veriler üzerinde verimli işlem yapmamızı sağlar. İndekslerin 0'dan başladığını unutmamalıyız. `for` döngüsünün sayacı 0'dan listenin uzunluğunun 1 eksiğine kadar ilerlediğinde dizilerle tam olarak örtüşür; bu iki yapıyı birlikte kullanmayı gördük.

**Uygulama/Alıştırma Egzersizleri:**
1. İçinde 10 değer bulunan (örneğin `50, 22, 60...`) bir dizi oluşturun. `for` döngüsü ve bir `if` koşulu kullanarak dizideki 50'den büyük değerleri seçip ekrana yazdıran bir C programı geliştirin.
2. Beş elemanlı boş bir dizi (`int notlar[5];`) oluşturun. `for` döngüsüyle kullanıcıdan beş notu `scanf` kullanarak alıp diziye yerleştirin. Liste dolduğunda elemanların toplamını hesaplayıp C dilinde ekrana yazdırın.
