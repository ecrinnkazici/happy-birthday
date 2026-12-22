# Happy Birthday 🎂

Python ve Turtle ile yazılmış bir doğum günü animasyonu. Farklı dillerdeki "doğum günün kutlu olsun" yazıları üç katlı bir pasta oluşturur. Mumlar tek tek söner, ardından pasta ısırık ısırık yenir.

## Gereksinimler

- Python 3
- Tkinter ve Turtle (`pip` ile ek paket gerekmez)

Linux'ta Tkinter ayrıca kurulmalı olabilir (Debian/Ubuntu):

```bash
sudo apt install python3-tk
```

## Çalıştırma

Dosya adı `birthday.py` varsayılmıştır.

```bash
python birthday.py
```

800×800 boyutunda bir pencere açılır. Animasyon kendiliğinden oynar; çıkmak için pencereyi kapatın.

## Animasyon Akışı

1. Pasta, tabak, kirazlar ve yanan beş mum görünür.
2. Yaklaşık 2. saniyeden itibaren mumlar soldan sağa söner, duman çıkar ve mumlar kaybolur.
3. Yaklaşık 5,5. saniyeden itibaren pasta rastgele yönlerden ısırılır.
4. Pasta bitince tabak da düşerek kaybolur.

Süreler yaklaşıktır; bilgisayarın hızına göre uzayabilir.

## Ayarlar

| Sabit | Varsayılan | Açıklama |
|---|---|---|
| `OY` | `56` | Pastanın dikey konumu (büyük değer yukarı taşır) |
| `TICK` | `16` | Kareler arasındaki bekleme süresi (ms) |
| `INTRO` | `120` | İlk mum sönmeden önceki bekleme (kare) |
| `BLOW_GAP` | `40` | İki mum arasındaki süre (kare) |
| `BLOW_N` | `26` | Bir alevin sönme süresi (kare) |
| `BITE_GAP` | `46` | İki ısırık arasındaki süre (kare) |
| `GAP` | `7` | Yazılar arasındaki yatay boşluk |
| `SIZES` | `(9, 10, 11, 12)` | Yazı boyutları |
| `FONT` / `BG` | `"Arial"` / `"#060208"` | Yazı tipi ve arka plan rengi |

## Özelleştirme

- **Yazılar:** `PHRASES` listesine kendi mesajınızı veya bir isim ekleyebilirsiniz, örneğin `"İyi ki doğdun Ayşe"`.
- **Mum sayısı:** `CANDLE_X` listesindeki her değer bir mumun yatay konumudur.
- **Renkler:** Pasta katlarının renkleri `PAL` sözlüğündedir.
- **Pasta şekli:** Katların genişlik ve yükseklikleri `PARTS` listesindedir.

## Sorun Giderme

- **Bazı diller kutucuk olarak görünüyor:** Sistemde o alfabeyi içeren bir yazı tipi eksiktir. Linux'ta `fonts-noto` paketini kurabilirsiniz.
- **Arapça veya Farsça harfler ayrık ya da ters görünüyor:** Bu, bazı sistemlerde Tkinter'ın sınırlamasından kaynaklanır. İsterseniz bu ifadeleri `PHRASES` listesinden çıkarın.
- **Pencere açılmıyor veya hemen kapanıyor:** Sondaki `try / except` bloğu hatayı gizliyor olabilir. Bloğu geçici olarak `cv.after(300, tick)` ve `t.done()` satırlarıyla değiştirin.
