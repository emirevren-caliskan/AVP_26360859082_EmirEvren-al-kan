# AVP_26360859082_EmirEvren-al-kan
ALGORİTMALAR VE PROGRAMLAMA PROJE ÖDEVİ

# Isıl Deney Simülasyonu

Algoritmalar ve Programlama dersi proje ödevi, Bursa Teknik Üniversitesi, 2026-2027 Güz.

Hazırlayan: Emir Evren Çalışkan, 26360859082 

Program, bir mühendisin laboratuvarda sekiz malzeme üzerinde dokuz ısıl deney yapmasını taklit ediyor. Sadece C ile yazıldı ve konsolda çalışıyor. Malzemeler: alüminyum, bakır, demir, gümüş, altın, kurşun, titanyum, cam.

## Deneyler

| No | Deney | Girdiler | Çıktı |
|----|-------|----------|-------|
| 1 | Isı Miktarı | m, ΔT | Q (J) |
| 2 | Sıcaklık Değişimi | Q, m | ΔT (°C) |
| 3 | Kütle Ölçümü | V | m (kg) |
| 4 | Isı Sığası | V | C (J/K) |
| 5 | Boyca Uzama | L0, ΔT | ΔL (mm), L (m) |
| 6 | Hacimce Genleşme | V0, ΔT | ΔV (cm³) |
| 7 | Isı İletimi | A, d, T1, T2 | P (W) |
| 8 | Isıtıcı Süresi | m, ΔT, P | t (s ve dk:sn) |
| 9 | Isıl Denge | m1, T1, m2, T2 | T_son (°C) |

Her deneyde sekiz malzemenin sonucu alt alta yazılıyor, sonda da en yüksek ve en düşük malzeme gösteriliyor. Birimler SI, sıcaklıklar °C.

## Derleme

Linux veya macOS:

```
gcc -std=c11 -Wall -Wextra main.c -o deney
./deney
```

Windows (MinGW):

```
gcc -std=c11 -Wall -Wextra main.c -o deney.exe
deney.exe
```

Code::Blocks: Projeyi Console application (C) olarak aç, `main.c` dosyasını projeye ekle, F9 ile derleyip çalıştır.

Visual Studio:

1. Dosya > Yeni > Proje > Boş Proje (C/C++) oluştur.
2. Kaynak Dosyalar'a sağ tıkla, Ekle > Var Olan Öğe ile `main.c` dosyasını seç.
3. Ctrl + F5 ile çalıştır.

`main.c` BOM'lu UTF-8 olarak kayıtlı. Türkçe karakterler bozuk görünürse dosyayı "Unicode (UTF-8 imzalı)" olarak kaydet.

## Kullanım

1. Program önce ad soyad ve laboratuvar sicil numarasını soruyor.
2. Menüden 1 ile 9 arasında bir deney seçiliyor.
3. Deneyin istediği değerler giriliyor (ondalık için nokta veya virgül olur).
4. Sonuçlar tutanak olarak yazılıyor ve menüye dönülüyor.
5. Menüde 0 girilirse yapılan deney sayısı yazılıp program kapanıyor.

## Örnek çıktı

m = 1 kg ve ΔT = 10 °C için:

```
========== DENEY TUTANAĞI ==========
Mühendis : Emir Evren Çalışkan
Sicil No : 26360859082
Deney 1 : Isı Miktarı (m = 1.00 kg, ΔT = 10.00 °C)
------------------------------------
Alüminyum  : Q = 9000.00 J
Bakır      : Q = 3850.00 J
Demir      : Q = 4500.00 J
Gümüş      : Q = 2350.00 J
Altın      : Q = 1290.00 J
Kurşun     : Q = 1280.00 J
Titanyum   : Q = 5230.00 J
Cam        : Q = 8400.00 J
------------------------------------
En yüksek : Alüminyum (9000.00 J)
En düşük  : Kurşun (1280.00 J)
Yorum: Q > 0, cisim ısı aldı (ısındı).
```

## Hatalı girişler

- Kütle, uzunluk, alan, hacim, kalınlık ve güç negatif girilirse uyarı verip mutlak değerini alıyor.
- Sıfıra bölme olacaksa (Deney 2'de m, Deney 7'de d, Deney 8'de P, Deney 9'da m1 ve m2 birlikte sıfır) değeri tekrar istiyor.
- Deney 8'de ΔT negatif olamaz.
- Sayı olmayan girişte ve menüde olmayan numarada (örneğin 12 veya -3) uyarı veriyor.

## Kod

Tek dosya: `main.c`

- Malzeme verileri aynı sıralı beş dizide duruyor (0 Alüminyum, 7 Cam). `struct` yok.
- Her deneyin hesabı ayrı bir fonksiyonda, diziler ve değerler pointer ile gidiyor.
- Dizilere `*(dizi + i)` ile erişiliyor.
- Her deneyde 8 elemanlı sonuç dizisi `malloc` ile ayrılıyor, yazdırınca `free` ile geri veriliyor.
- `main` içindeki `switch-case` seçilen numarayı `deney1` ... `deney9` fonksiyonlarından birine gönderiyor.
- `enBuyukEnKucuk` fonksiyonu en yüksek ve en düşük sonucu buluyor. Eşitlikte küçük indisli malzeme seçiliyor.

## Yardım beyanı

Kodu ve rapor taslağını hazırlarken Claude (Anthropic) , Google. (2026). Gemini (Sürüm/Model adı) [Büyük dil modeli]. https://google.com
ve ChatGPT (OpenAI) adlı yapay zekâ araçlarından yardım aldım.
