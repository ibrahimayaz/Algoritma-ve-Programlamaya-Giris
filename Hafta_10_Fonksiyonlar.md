# Hafta 10: Fonksiyonlar (Functions)

## 1. Giriş ve Ön Hazırlık
Haftalarca kodlarımızı ve döngülerimizi C dilindeki ana blok olan `int main() { ... }` içine yazdık.
Ancak program büyüdüğünde, binlerce satırlık kodu tek bir `main` bloğunda tutmak mümkün değildir. Aynı hesaplamayı (örneğin %18 KDV ekleme veya ortalama alma) tekrar tekrar yazmak yerine fonksiyonlardan yararlanırız.

İşte bu evrede **"Fonksiyonlar (Functions - Alt Programcıklar)"** dediğimiz modüler kod mimarisine gireceğiz.

**Hedeflerimiz:**
- Modüler C kodunun mantığını ve neden fonksiyonlara ihtiyaç duyduğumuzu öğrenmek.
- `main` bloğundan bağımsız, belirli işleri yapan alt programlar kurabilmek.
- Fonksiyon çağrılarını ve sonuç döndürmeyi koda yansıtmak.

---

## 2. Fonksiyon Nedir? Faydaları Neler?
Belirli ve yalnızca "TEK BİR İŞLEMİ" yapmak üzere oluşturulmuş kod bloğuna (mini programa) fonksiyon denir.

*Örnek:* Bir müzik çalar uygulamasında ses artırma, parça değiştirme ve parçayı başlatma gibi ayrı fonksiyonlar bulunabilir. Bunların tümünü `main` içinde birleştirmek yerine, gerektiğinde ilgili fonksiyonu çağırır ve işlem tamamlandığında `main`e dönersiniz.

1. **Tekrarlardan ve kod kalabalığından uzaklaştırır:** Kodunuzu bir kez fonksiyonda tasarlar, `main` içinden istediğiniz zaman çağırabilirsiniz.
2. **Sorun tespitini kolaylaştırır:** Program bozulduğunda tüm `main` bloğunu taramak yerine, sorunun bulunduğu küçük fonksiyonu inceleyebilirsiniz.
3. **Ekip çalışmasına uygundur:** Ekip üyeleri farklı fonksiyonlar üzerinde çalışabilir ve bunları sonunda `main` içinde birleştirebilir.

---

## 3. C'de Kendi Fonksiyonlarımızı (Metot/AltPrg) Tasarlamak
Kendi fonksiyonlarımızı genellikle ana fonksiyondan önce tanımlarız. Böylece derleyici, `main` çalışmadan önce bu fonksiyonların bildirimini görür.

C dilinde iki temel fonksiyon türü vardır:
1. **Veri döndürmeyen (işlemi yapıp gerekirse ekrana yazdıran `void` fonksiyonu)**
2. **Veri döndüren (işlemi yapıp sonucu `main`e ileten `int`, `float` vb. fonksiyonlar)**

### 3.1. `void` Fonksiyonu (Değer Döndürmeyen Fonksiyonlar)
`void` fonksiyonu işlemi yapar, gerekirse ekrana yazdırır ve değer döndürmeden sonlanır.

**Tasarım şeması:** `void FonksiyonAdi() { /* Kodlarınız */ }`

```c
#include <stdio.h>

// Fonksiyon, main'den önce tanımlanır.
void selamYazdirBana() {
     // Bu fonksiyon yalnızca ekrana yazı yazdırır; matematiksel sonuç döndürmez.
     printf("\n >>> Hos Geldiniz Sayin Uye Sistemimiz Acildi !! <<<\n");
}  // Fonksiyonun gövdesi burada biter.


int main() {

    printf("Su An Ben Main (Programin Ana Kalbindeyim) Fonksiyondayim..\n");

    // Fonksiyonu adıyla çağırıyoruz.
    selamYazdirBana();
    // Döngü kullanmadan iki kez de çağırabiliriz.
    selamYazdirBana();

    printf("Hepsine gidip gorevlerini taptiklarinda Bende Main'e asagi kactim..\n");
    return 0;
}
```

---

## 4. Matematiksel Fonksiyonlara Parametre Atama ve Sonuç Döndürme
C programlamasında parametre alan ve sonuç döndüren fonksiyonlar, `main` ile alt program arasında veri alışverişi sağlar.

Bu kez `void` yerine fonksiyonun döndüreceği tür (`int`, `float` vb.) başta belirtilir. Fonksiyon, dışarıdan aldığı parametreleri parantez içinde tanımlar.

*Basit örnek:* İki rakam gönderilecek ve toplam sonucu `main`e döndürülecektir.

```c
#include <stdio.h>

// Fonksiyon void değil, int döndürür; çünkü main'e toplamı tamsayı olarak iletir.
// Parantez içinde iki parametre tanımlanmıştır.
int ikiRakamTopla(int RakamA, int RakamB) {

     int ToplamCikan = RakamA + RakamB;

     // Sonucu, fonksiyonun çağrıldığı yere döndürür.
     return ToplamCikan;
}

int main() {

    int GelenKuryeninVerisi; // Dönen toplamı bu değişkende tutarız.

    // 10 ve 20 değerlerini parametre olarak gönderiyoruz.
    GelenKuryeninVerisi = ikiRakamTopla(10 , 20);

    // Dönen sonucu main içinde ekrana yazdırıyoruz.
    printf("Ustaki Ozel Islemcinin Fiyatisal Sonuc Ciktisi: %d \n", GelenKuryeninVerisi);

    return 0;
}
```
*Artık ben 1 Milyar Kere de Ana sistemden 1 Topla çağrısı fonksiyonuna istedeğim (70,80) , (90,10) lar atıp yüzlerce değişkeni o bir sistem bloğundan çıkartabiliyorum demektir !*

---

## 5. Haftalık Özet
Fonksiyonlar, programı küçük ve yönetilebilir parçalara ayırır. Her fonksiyon tek bir işe odaklanmalı; ihtiyaç duyduğu verileri parametre olarak almalı ve bir sonuç üretiyorsa `return` ile uygun türde değer döndürmelidir. Böylece tüm kodu tek bir `main` bloğuna yığmaktan ve karmaşık, bakımı zor programlar oluşturmaktan kaçınırız.

**Uygulama/Alıştırma Egzersizleri:**
1. `int` türünde bir yarıçap parametresi alan ve dairenin alanını (`3.14 * r * r`) `float` olarak döndüren bir fonksiyon yazın. `main` içinde sonucu `printf` ile gösterin.
2. Kullanıcı adını `%s` ile, şifresini ise uygun bir veri tipiyle alan bir program yazın. `KullaniciDogrumuHesapla` adlı `void` fonksiyonda şifreyi `if (1234)` koşuluyla kontrol edip ekrana "Başarılı" veya "Başarısız" yazdırın.
