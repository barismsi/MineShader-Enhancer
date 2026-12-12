<img src="docs/mineshader.svg" width="100%" alt="MineShader Enhancer · Subsurface controls for Blender" />

[English](README.md) · **Türkçe** &nbsp; / &nbsp; [Python dosyasını indir](https://github.com/barismsi/MineShader-Enhancer/raw/refs/heads/main/MineShader%20Enhancer.py) &nbsp; · &nbsp; [Kaynak kodu](MineShader%20Enhancer.py)

Minecraft materyallerinde yüzey altı ışık saçılımını Blender’da tek panelden ayarla. MineShader **Principled BSDF** düğümlerini düzenler. Diskteki doku görselleri aynı kalır.

> [!IMPORTANT]
> Önce sahnenin bir kopyasını kaydet. **Apply Texture Settings** seçili mesh nesnelerinin materyallerini işaretler. Ardından seçili olmayan nesneler de dahil, dosyadaki **tüm eşleşen materyalleri** günceller. Her kaydırıcı değişikliği aynı taramayı tekrarlar.

## Görsel karşılaştırma

| Weight 0 | Weight 1 |
| :---: | :---: |
| ![Robotların opak dış gövdeleri](docs/opaque.jpg) | ![Yüzey altı ışık saçılımı uygulandıktan sonra robotlar](docs/scatter.jpg) |

İkinci görüntüde üç robotun renkli gövde materyallerine aynı ayarlar uygulandı. Üç Radius değeri de 0,5 ve Scale değeri 0,65 olarak ayarlandı. Kamera ve ışıklar sabit tutuldu. İki kare de Blender 5.2.2 LTS üzerinde Cycles ile alındı.

**0.1.1 sürümü**, Blender 5.2.2’de sırası değişen düğüm girişlerini adlarına göre bulur.

## Kurulum

1. [Python dosyasını indir](https://github.com/barismsi/MineShader-Enhancer/raw/refs/heads/main/MineShader%20Enhancer.py). Tarayıcı kodu açarsa **Farklı Kaydet** ile `MineShader Enhancer.py` adıyla kaydet. Uzantının `.py` olarak kaldığını kontrol et.
2. **Edit → Preferences → Add-ons → Install from Disk** yolunu izle ve dosyayı seç.
3. **MineShader Minecraft Texture Editor** eklentisini etkinleştir.
4. 3D Viewport’ta **N** tuşuna bas ve **MineShader** sekmesini aç.

## Küçük bir deneme

1. Bir mesh nesnesine Principled BSDF içeren materyal ata. Deneme için yüzey altı girişleri başka düğümlere bağlı olmayan bir materyal kullan.
2. Nesneyi seç ve **Apply Texture Settings** düğmesine bas. Örneğin `Stone` adı `Minecraft_Stone` olur.
3. Cycles önizlemesinde **Weight** değerini sıfırdan başlayarak artır. Sonra Radius ve Scale değerlerini karşılaştır.

| Ayar | Varsayılan | Aralık | İşlev |
| --- | ---: | ---: | --- |
| Weight | 1,0 | 0–1 | Yüzey altı saçılımının etkisi |
| Radius X / Y / Z | Her biri 0,5 | 0–100 | Kırmızı, yeşil ve mavi kanalların saçılım mesafeleri |
| Scale | 0,31 | 0–10 | Üç mesafeye birden uygulanan çarpan |

## Hangi materyaller değişir?

- İşlem seçili mesh nesnelerinin materyal yuvalarını tarar. Adında büyük veya küçük harfle `minecraft` geçen materyaller mevcut adını korur.
- Güncelleme, dosyada adı bu koşula uyan ve düğüm kullanan bütün materyallerdeki üst düzey Principled BSDF düğümlerini kapsar.
- Ortak materyal kullanan nesneler birlikte değişir. Bağlı girişlerin değeri kaynak düğümden gelir. Düğüm gruplarının içindeki gölgelendiriciler taranmaz.

[Sorun bildir](https://github.com/barismsi/MineShader-Enhancer/issues) &nbsp; · &nbsp; [Diğer projeler](https://github.com/barismsi)
