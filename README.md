# BIL207 Sayısal Mantık Tasarımı – Proje 9: Atölyede Ortak Emiş Fanı

**İstanbul Kent Üniversitesi – Bilgisayar Mühendisliği Bölümü**

| Grup üyeleri | Öğrenci no |
|---|---|
| Mohamad Hasan Darwish | 2507020062 |
| Abdullah Halidi | 2507020031 |
| Eman Nafis | 2507020021 |

**CircuitVerse bağlantısı:** [https://circuitverse.org/users/501486/projects/proje-9-atolyede-ortak-emis-fani](https://circuitverse.org/users/501486/projects/proje-9-atolyede-ortak-emis-fani)

---

## 1. Problem Analizi

İki çalışma tezgâhı ortak bir toz emiş fanı kullanmaktadır. Tasarlanacak devre, dört girişin o anki değerine göre iki çıkış üretir:

- **Fanı çalıştır:** En az bir tezgâh çalışıyorsa fan çalışır. Filtre tıkanıklığı bildirildiğinde fanın çalışabilmesi için yedek filtre hattının da hazır olması gerekir.
- **Bakım ekibini çağır:** Tıkanıklık varsa; yedek hat hazır değilse **veya** iki tezgâh birlikte çalışıyorsa ekip çağrılır.

Devre **kombinasyoneldir**: çıkışlar yalnızca girişlerin o andaki değerlerine bağlıdır, bellek elemanı (flip-flop) kullanılmaz.

> **Yorum notu:** "Bakım ekibini çağır" koşulunda tıkanıklık ana şart olarak alınmıştır. Yani ekip, *tıkanıklık varken* yedek hat hazır değilse veya iki tezgâh birlikte çalışıyorsa çağrılır. Tıkanıklık yoksa ekip çağrılmaz.

## 2. Değişken Tanımları

| Simge | Tür | Anlamı (1 olduğunda) |
|:---:|:---:|---|
| **A** | Giriş | Birinci tezgâh çalışıyor |
| **B** | Giriş | İkinci tezgâh çalışıyor |
| **C** | Giriş | Filtre tıkanıklığı bildirildi |
| **D** | Giriş | Yedek filtre hattı hazır |
| **Y1** | Çıkış | Fanı çalıştır |
| **Y2** | Çıkış | Bakım ekibini çağır |

Koşulların mantıksal karşılığı:

- Y1: "En az bir tezgâh çalışıyor" → **(A + B)**; "tıkanıklık yok ya da yedek hat hazır" → **(C' + D)**. İkisi birlikte sağlanmalı.
- Y2: "Tıkanıklık var" → **C**; "yedek hat hazır değil" → **D'**; "iki tezgâh birlikte" → **AB**. Yani **C · (D' + AB)**.

## 3. Doğruluk Tablosu

| m | A | B | C | D | Y1 | Y2 | Y1 çarpım terimi | Y2 çarpım terimi |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:--|:--|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | – | – |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 | – | – |
| 2 | 0 | 0 | 1 | 0 | 0 | 1 | – | A'B'CD' |
| 3 | 0 | 0 | 1 | 1 | 0 | 0 | – | – |
| 4 | 0 | 1 | 0 | 0 | 1 | 0 | A'BC'D' | – |
| 5 | 0 | 1 | 0 | 1 | 1 | 0 | A'BC'D | – |
| 6 | 0 | 1 | 1 | 0 | 0 | 1 | – | A'BCD' |
| 7 | 0 | 1 | 1 | 1 | 1 | 0 | A'BCD | – |
| 8 | 1 | 0 | 0 | 0 | 1 | 0 | AB'C'D' | – |
| 9 | 1 | 0 | 0 | 1 | 1 | 0 | AB'C'D | – |
| 10 | 1 | 0 | 1 | 0 | 0 | 1 | – | AB'CD' |
| 11 | 1 | 0 | 1 | 1 | 1 | 0 | AB'CD | – |
| 12 | 1 | 1 | 0 | 0 | 1 | 0 | ABC'D' | – |
| 13 | 1 | 1 | 0 | 1 | 1 | 0 | ABC'D | – |
| 14 | 1 | 1 | 1 | 0 | 0 | 1 | – | ABCD' |
| 15 | 1 | 1 | 1 | 1 | 1 | 1 | ABCD | ABCD |

Satır yorumlarına örnekler:

- **m6 (0110):** İkinci tezgâh çalışıyor ama tıkanıklık var ve yedek hat hazır değil → fan çalışmaz (Y1 = 0), ekip çağrılır (Y2 = 1).
- **m15 (1111):** İki tezgâh çalışıyor, tıkanıklık var, yedek hat hazır → fan çalışır (Y1 = 1). İki tezgâh birlikte çalıştığı için ekip de çağrılır (Y2 = 1).
- **m3 (0011):** Tıkanıklık var, yedek hat hazır, hiçbir tezgâh çalışmıyor → fan da ekip de pasif.

## 4. Kanonik Boolean Denklemleri (Çarpımların Toplamı)

Çıkışın 1 olduğu satırların çarpım terimleri toplanır:

**Y1** = Σm(4, 5, 7, 8, 9, 11, 12, 13, 15)

```
Y1 = A'BC'D' + A'BC'D + A'BCD + AB'C'D' + AB'C'D + AB'CD + ABC'D' + ABC'D + ABCD
```

**Y2** = Σm(2, 6, 10, 14, 15)

```
Y2 = A'B'CD' + A'BCD' + AB'CD' + ABCD' + ABCD
```

## 5. Karnaugh Haritaları ve Sadeleştirme

Satırlar AB, sütunlar CD olarak Gray kodu sırasıyla (00, 01, 11, 10) dizilmiştir.

![Karnaugh haritaları](gorseller/kmap.png)

### Y1 – Fanı çalıştır

|AB \ CD| 00 | 01 | 11 | 10 |
|:-:|:-:|:-:|:-:|:-:|
| **00** | 0 | 0 | 0 | 0 |
| **01** | 1 | 1 | 1 | 0 |
| **11** | 1 | 1 | 1 | 0 |
| **10** | 1 | 1 | 1 | 0 |

Dörtlü gruplar:

| Grup | Hücreler | Terim |
|:-:|:-:|:-:|
| G1 | m4, m5, m12, m13 | BC' |
| G2 | m8, m9, m12, m13 | AC' |
| G3 | m5, m7, m13, m15 | BD |
| G4 | m9, m11, m13, m15 | AD |

```
Y1 = AC' + BC' + AD + BD
```

Ortak çarpan parantezine alınarak:

```
Y1 = C'(A + B) + D(A + B) = (A + B)(C' + D)
```

### Y2 – Bakım ekibini çağır

|AB \ CD| 00 | 01 | 11 | 10 |
|:-:|:-:|:-:|:-:|:-:|
| **00** | 0 | 0 | 0 | 1 |
| **01** | 0 | 0 | 0 | 1 |
| **11** | 0 | 0 | 1 | 1 |
| **10** | 0 | 0 | 0 | 1 |

| Grup | Hücreler | Terim |
|:-:|:-:|:-:|
| G1 | m2, m6, m10, m14 (CD = 10 sütunu) | CD' |
| G2 | m14, m15 | ABC |

```
Y2 = CD' + ABC
```

### Sonuç denklemleri

| Çıkış | Sadeleştirilmiş denklem |
|:-:|:-:|
| **Y1** | **(A + B)(C' + D)** |
| **Y2** | **CD' + ABC** |

Sadeleştirilmiş denklemler, 16 giriş birleşiminin tamamında doğruluk tablosuyla aynı sonucu verir.

## 6. Devre Tasarımı

![Devre şeması](gorseller/devre.png)

CircuitVerse üzerindeki devre ([bağlantı](https://circuitverse.org/users/501486/projects/proje-9-atolyede-ortak-emis-fani)):

![CircuitVerse devresi](gorseller/circuitverse.png)

Kullanılan kapılar (tek devrede, iki çıkış):

| Kapı | Adet | Görevi |
|---|:-:|---|
| NOT | 2 | C' ve D' üretimi |
| OR (2 girişli) | 3 | A + B, C' + D, Y2 çıkışı |
| AND (2 girişli) | 2 | Y1 çıkışı, CD' |
| AND (3 girişli) | 1 | ABC |

### CircuitVerse üzerinde kurulum

1. 4 adet **Input** ekleyin ve A, B, C, D olarak etiketleyin.
2. C ve D girişlerine birer **NOT** kapısı bağlayın (C', D').
3. **Y1:** A ve B'yi bir OR kapısına, C' ve D'yi ikinci bir OR kapısına bağlayın. İki OR çıkışını bir AND kapısına verin ve çıkışa **Output (Y1)** bağlayın.
4. **Y2:** C ve D'yi bir AND kapısına, A, B ve C'yi 3 girişli bir AND kapısına bağlayın. İki AND çıkışını bir OR kapısına verin ve çıkışa **Output (Y2)** bağlayın.
5. Girişleri değiştirerek doğruluk tablosundaki satırları (özellikle m6, m7, m14, m15) deneyin.

## 7. Sunum Planı (öneri)

| Üye | Bölüm |
|---|---|
| Mohamad Hasan Darwish | Problem analizi, değişken tanımları, doğruluk tablosu |
| Abdullah Halidi | Kanonik denklemler ve Karnaugh haritaları ile sadeleştirme (tahtada) |
| Eman Nafis | CircuitVerse devresinin canlı gösterimi ve örnek giriş denemeleri |
