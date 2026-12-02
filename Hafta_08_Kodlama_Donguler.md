# Hafta 8: Akış Diyagramlarından Kodlamaya: Döngü Yapıları ve Diğer Komutlar

## 1. Giriş ve Ön Hazırlık
Hafta 5 ve 7'deki birikimlerimizde karar verme işlemlerinin koda dönüştüğünü (`if - else`) ve kullanıcıdan veri almayı (`scanf`) C programlama üzerinden pekiştirdik.
Bu hafta, programlamanın en zorlayıcı ama en çok zaman kazandıran temel yapılarına geçeceğiz. Algoritmalarda taslak olarak kullandığımız, okun başına dönen ve sayaçla ilerleyen döngüleri kodlarda somut kurallara dönüştüreceğiz.

**Hedeflerimiz:**
- C programlamasındaki tekrar felsefesi olan `while` , `for` yapılarına ısınarak mantığını kavrayabilmek.
- İlgili Karar (Koşul) ve Arttırımı (Sayaç) aynı program kodlarının içine uygun süslü paranteze entegre etmek.
- "Kırıcı - Devam Ettirici" özel kelimelerin (`break` ve `continue`) işlevine dair tecrübe edinme.

---

## 2. Döngüler (Loops) Ve Komut Yapılanmaları Nelerdir?
Eğer bir soruna ait belirli komut satırlarının şart sağlandığı sürece sayısız kere (ister 1 milyon, ister sonsuz) çalışmasını kodla istiyorsanız o birim için bir Döngü çemberi programlarsanız!

Kodlamada, tıpkı "Karar yapıları (if)" gibi "Tekrar/Döngü" fırlatmasının ingilizce türevleri C dillerine kod kelimesi olmuştur:
*   **While**
*   **For**
Bu kavramlar aslında teknik felsefe ve diyagram akışları bakımından yüzde 90 aynı görevi icra ederler ancak kelime kalıbı ve kuralına göre "kullanıcı açısından" pratik seçim farklılığı mevcuttur.

### 2.1.  `while` Döngüsü  (Olan "SÜRECE" Dön!)
While kelime olarak "sırasında/olduğu esnada" şekline bürünür. Şartımız (Aynen IF parantezine konan `Sayi<100` benzeri bir karar parametresi) olduğu müddetçe altındaki süslü yapı parantezi ne var ne yok sürekli ekranda akmaya kodunu devirir!

**Temel C Formülizasyonu (While):**

```c
// Formul Yapisi / Taslak Blok
while ( KOSUL/SART BURADAN DOGRU "EVET" CIKIYORSA ) {
    // BURADAKİ SATİRA GİRECEK!
    // FAKAT "IF"TEN FARKI: BITINCE ALT SATIRA KACAMAZ, PARANTEZ KAPANINCA TEKRAR O "WHILE" IN SORUSUNA ÜSTE GİDER !! (TA KI KOSUL KIRILINCAYA DEK)

     // DONGU SONSUZA GITMESIN DIYE (Algoritmayi hatirlayin) Sayaci arttirin: Sayac = Sayac+1
}

```

*Birinci örnek: 1'den 5'e kadar sayıları sayaç kullanarak yazdırma*

```c
#include <stdio.h>
int main() {
    int Sayac = 1; // Dongu nerde baslasin, nerede varsin... Adımı 1 den kuralım

    // Döngü, aşağıdaki sayaç 5'e küçük veya eşit olduğu sürece çalışır.
    while (Sayac <= 5) {
        printf("Selamlar Bu benim %d 'nci Sayac Donusumimdir.. \n", Sayac);

        // Sayaç artırılmazsa değeri her turda aynı kalır ve döngü sonsuza girebilir.
        Sayac = Sayac + 1; //  Alternatifi -> Sayac++; (Kisa kullanimla +1 sayaci demektir!)
    }

    printf("Gordugunuz gibi kural yukaridan '6' diye gecemedigi isin Donguden Kirilik Asagi İndik!\n");
    return 0;
}
```
*Bu program saniyeler için de SIFIR hata ile, teker teker 5 haneyi ekranda sıralardı. Asla 6 için iş yürüttürmez alt satır printfine devam eder ve bitirirdi*

### 2.2.  `for` Döngüsü  (Önceden Belli Turlar !)
Algoritma taslağınız başlangıcı, bitiş koşulu ve artış miktarı baştan belirlenmiş bir döngü tanımlıyorsa (`1`den başlayıp `2`şer ilerlemek ve `100`de bitirmek gibi), `while` yerine bu üç bilgiyi tek satırda birleştiren `for` döngüsünü kullanabilirsiniz.
 `For `içine (  *Başlangıç Adresini ; Kosul'u  ; ArtisMiktarini* ) aynı anda sıkıştırır.

```c
#include <stdio.h>

int main() {
    int GirenGosterim;

    // Yapiyi cozelim:    (BASLANGICI YAP  ;     KOSUL BUYSA BITIR   ;    HER DÖNÜSTE BU KADAR  YUKSELT)
    // C dili sayaci i, j genelde kullanir

    for (int adimGidisi = 0; adimGidisi <= 10; adimGidisi = adimGidisi+2) {
         // adimGidisi değişkeni 0'dan başlayıp ikişer artarak 0, 2, 4, 6, 8 ve 10 değerlerini alır.
         printf("Cifter Sayim: %d \n", adimGidisi);
    }

    return 0;
}
```

---

## 3. Komutlardan Çıkışlar(Yol Kıranlar):  `break` ve `continue`
Bir döngümüzün `for` veya `while` ile 100 bin kez çalışacağını düşünelim. Ancak acil bir `if` koşulunda, çıkan numara şifre ise döngünün o tura ulaşmadan hemen sonlanmasını isteyebilirsiniz.

1. **`break`  (Kır/Dışı) :** Sistem bunu döngünün tam ortamalarındaki `if (x == durumsuresi)` benzeri kodun icine alır! O kelime "break" i okur okumaz sonsuz dönüm olsa dahi **Aynı çember döngüsünden sonsuzca Dışarı** zıplar ve parantezi terkeder(Yüz bin tur atmayacaktır hemen sonlanıp kapatılcak).

2. **`continue` (Pas Geç/ Atla) :** `break` de ki gibi döngüyü ebediyen parçalamaz. Derki, sadece bu 1 adımlıktaki (Örneğin sıra adımın= "13" ' üncü kısmındasın) turunda print veya işlem uygulama ... 13 ü iptal edip hemen Adım "14" e fırlaması yani bu dönüşü bitirmesidir..
Örn: *13 Cuma rakamıysa Pasla. (Sistem 1.. 12 .. 'yi yazar Continueyi görünce başa çıkar ve 14..  15.. ..' e yazar)*

---

## 4. Gerçeğe Yansıyan "Kodlu" Kombinasyon / Girdisi Süren Program
Bu program, kullanıcı negatif bir sayı girene kadar klavyeden aldığı sayıları toplar. Negatif sayı girildiğinde döngü sonlanır ve toplam ekrana yazdırılır.

```c
#include <stdio.h>
int main() {
    int kullanciRakam = 0;
    int depolananTutar = 0;

    // Ilk while karar sartina uyup baslamasi icin degiskeni(0) attik yukarida..
    while ( kullanciRakam >= 0 ) {

          // Kullanici sisteme rakam atti. Dongu onu kutuya cekip koydu.
          printf("Pozitif ve Toplanacak Tutar verin (Eksi girmek Sistemi Sona Eder):\n");
          scanf("%d", &kullanciRakam);

          if(kullanciRakam < 0){
                break; // Eksi (-) Girildi anında dongudeki "depolamaya ulasamadam kirmali yapi " ! (Bari son girdiği eksiyi eklemesin)
          }

          // Sistemi kiramadiysa o zaman Depoya eklenebilme onayi(Normaldongu) !
          depolananTutar = depolananTutar + kullanciRakam;
    }

    // While parcalanip terk elince alt program akisinda devam..
    printf(" Cikan sonuc Toplam Deponuz: %d\n", depolananTutar);
    return 0;
}
```

---

## 5. Haftalık Özet
Bu C kodlarıyla karar yapılarını (`if`) döngülerle (`while` ve `for`) birleştirmeyi öğrendik. Ayrıca `break` ve `continue` kullanarak bir algoritmanın akışını gerektiğinde durdurmayı veya bir turu atlamayı gördük.

**Uygulama/Alıştırma Egzersizleri:**
1. C programcılığıyla `for` veya (sayacı manuel artırılan) `while` kullanarak 0 ile 50 arasındaki 11'in tam katlarını (11, 22, 33...) ekrana yazdıran bir sistem kurun. (İpucu: `%` yani mod alma işlemini kullanın.)
2. Sistemsel bir şifre oluşturun; örneğin şifre `1234` olsun. Kullanıcı doğru şifreyi girene kadar `while` kullanarak giriş istemeye devam eden bir program yazın. `1234` girildiğinde `break` ile döngüyü sonlandırıp ekrana "ŞİFRE DOğRU, PROGRAM SONLANIYOR" yazdırın.
