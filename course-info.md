# CSE 101T — Computer Programming I

Akdeniz Üniversitesi Bilgisayar Mühendisliği 1. sınıf Güz dönemi temel programlama dersi (Java).

## Ders Bilgileri

| Alan | Bilgi |
|---|---|
| **Ders Kodu** | CSE 101T |
| **Ders Adı** | Computer Programming I |
| **Dönem / Sınıf** | 1. Sınıf · Güz |
| **Öğretim Üyesi** | Joseph LEDET (`josephledet@akdeniz.edu.tr`) |
| **Araştırma Görevlileri (2023 Güz)** | Berk Erçin, Doruk Başaran |
| **Programlama Dili** | Java (JDK) |
| **Ana Ders Kitabı** | Y. D. Liang, *Introduction to Java Programming, Comprehensive Version* (10th Ed.), Pearson, 2014 (ISBN-13: 978-0133761313) |
| **Resmi Syllabus** | [`resources/syllabus-2023-fall.pdf`](resources/syllabus-2023-fall.pdf) |

### Yardımcı Kitaplar
- John Lewis & William Loftus, *Java Software Solutions* (8th Ed.), Pearson, 2014
- Paul Deitel & Harvey Deitel, *Java How To Program: Early Objects* (10th Ed.), Pearson, 2014
- Walter Savitch, *Absolute Java* (6th Ed.), Pearson, 2013

## Değerlendirme (2023 Güz Syllabus)

| Bileşen | Ağırlık |
|---|---:|
| Quiz'ler (telafi yok) | %10 |
| Katılım / Yoklama (Attendance & Participation) | %10 |
| Ödevler (Assignments — geç teslimde gün başına −%10, en fazla 2 gün) | %20 |
| Vize (Midterm) | %20 |
| Final (Kapsamlı — tüm dönem konuları; Bütünleme finalin yerine geçer) | %40 |

## Haftalık Ders Planı (Syllabus)

| Hafta | Bölüm (Liang) | Konu | Etkileşimli Ders |
|---:|---|---|---|
| 1 | Chapter 1 | Introduction (Algoritmalar, bilgisayar temelleri, Java derleme) | [`intro-and-elementary`](lessons/intro-and-elementary.html) |
| 2 | Chapter 2 | Elementary Programming (Değişkenler, veri tipleri, operatörler, `Scanner`) | [`intro-and-elementary`](lessons/intro-and-elementary.html) |
| 3 | Chapter 3 | Selections (`boolean`, `if-else`, `switch`, mantıksal operatörler) | [`selections-and-logic`](lessons/selections-and-logic.html) |
| 4 | Chapter 4 | Mathematical Functions, Characters, and Strings | [`math-char-string`](lessons/math-char-string.html) |
| 5–6 | Chapter 5 | Loops (`while`, `do-while`, `for`, sentinel, nested loops) | [`loops-and-iteration`](lessons/loops-and-iteration.html) |
| 7 & 9 | Chapter 6 | Methods (İmza, call stack, pass-by-value, overloading, scope) | [`methods-and-scope`](lessons/methods-and-scope.html) |
| 8 | — | **Vize Haftası (Midterm)** | [`exams/README.md`](exams/README.md) |
| 10 | Chapter 7 | Single-Dimensional Arrays (Referanslar, arama, sıralama, `args`) | [`arrays-1d`](lessons/arrays-1d.html) |
| 11 | Chapter 8 | Multidimensional Arrays (2D matrisler, ragged arrays) | [`arrays-2d`](lessons/arrays-2d.html) |
| 12 | Chapter 12 | Exception Handling & Text File I/O (`try-catch`, `File`, `Scanner`, `PrintWriter`) | [`file-io-and-exceptions`](lessons/file-io-and-exceptions.html) |
| 13 | Chapter 18 | Recursion (Base case, recursive call, convergence, call stack) | [`recursion`](lessons/recursion.html) |
| 14 | — | Final Tekrarı (Final Review) | [`exams/README.md`](exams/README.md) |

## Sınav Formatı ve Sık Terimler

Joseph Ledet'in CSE 101T sınavları tipik olarak şu bölümlerden oluşur:
1. **Quick Answer:** Multiple Choice, True/False, Matching, boşluk doldurma
2. **Find and Fix the Error:** Derleme (*Compiler*), çalışma zamanı (*Run-time*) ve mantıksal (*Logical*) hataları satır numarasıyla bulup düzeltme
3. **What is the Output?:** Döngü ve özyineleme izleme (*trace table*)
4. **Short Program Fragment / Develop a Solution:** Kısa kod yazma veya metotlara bölünmüş tam program (örn. `divide`, `range`, Kaprekar sayıları)

### Temel İngilizce–Türkçe Sınav Terimleri
- **Identifier:** Tanımlayıcı (değişken/metot/sınıf adı)
- **Literal:** Kod içinde doğrudan yazılan sabit değer (`42`, `3.14`, `'A'`)
- **Integer division / Remainder:** Tamsayı bölmesi (`/`) ve kalan/mod (`%`)
- **Short-circuit evaluation:** Kısa devre mantıksal değerlendirme (`&&`, `||`)
- **Sentinel value:** Döngüyü sonlandıran özel giriş değeri
- **Method signature:** Metot imzası (metot adı + parametre listesi)
- **Pass-by-value:** Değerle aktarım (ilkel tip kopyalanır; dizide referans kopyalanır)
- **Overloading:** Aynı adlı, farklı parametre listeli metot tanımlama
- **Ragged array:** Satır uzunlukları farklı 2B dizi
- **Base case / Convergence:** Özyinelemenin durma koşulu ve durma koşuluna yakınsama
