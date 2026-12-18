# Rehber: Trendyol hesabını yapay zekâya analiz ettirmek

## Başlamadan önce
- Yanında olması gerekenler: Trendyol satıcı paneli girişin, bir yapay zekâ sohbet aracı (dosya ve görsel yükleyebilen), 15 dakika.
- Amaç: ürünlerin neden satmadığını sırayla öğrenmek ve ilk düzeltmeyi yapmak.

## 1. Adım: İlan listeni indir
1. Satıcı panelinde **Ürün → Ürün Listesi**'ne gir.
2. **Aktif Ürünler** sekmesini seç.
3. Sağ üstte **Excel ile İndir**'e bas.
4. İndirdiğin dosya yapay zekâya yükleyeceğin ilan listendir. Dosyada müşteri bilgisi yoktur, yine de açıp kontrol et.

## 2. Adım: Görselleri hazırla
Excel dosyası görselleri göstermez. Bu yüzden:
- En çok bakılmasını istediğin **3–5 ilanı** seç (satmayan ya da en çok reklam verdiğin).
- Her ilanın ilk 3–4 görselinin ekran görüntüsünü al.
- Dosya adlarına ilanın adını yaz (ör. `tisort-1.png`), karışmasın.

## 3. Adım: Ana analizi çalıştır
1. Yapay zekâya Excel dosyasını ve görselleri yükle.
2. [prompts/01-ana-analiz.md](prompts/01-ana-analiz.md) içindeki komutu yapıştır.
3. Cevabı bekle. Hataları ilan bazında, sırayla listelemesi gerekir.

### Cevabı nasıl okuyacaksın?
- Hata somutsa ("ana görselde ürün tek başına duruyor, kullanım ortamı yok") güven.
- Hata genelse ("görselleri iyileştirin") komutu tekrar yazdırıp "hangi ilanda, hangi görselde?" diye sor.
- Yapay zekâ görmediği bir şeyi söylüyorsa ("yorumların olumsuz") ve dosyada bu bilgi yoksa, o maddeyi sil.

## 4. Adım: Görsel, açıklama ve başlığı ayrı ayrı derinleştir
- Görsel için: [prompts/02-gorsel-analiz.md](prompts/02-gorsel-analiz.md)
- Açıklama ve başlık için: [prompts/03-aciklama-baslik.md](prompts/03-aciklama-baslik.md)

Önce görsellerden başla. Müşteri ilanı açtığında ilk onları görür.

## 5. Adım: Fiyatı rakiple karşılaştır
Yapay zekâ rakip fiyatını görmez, sen getireceksin.
1. Trendyol'da ürününü arat, aynı ürünü satan ilk 3 rakibe bak.
2. Her rakip için fiyat, yorum sayısı ve puanı not et.
3. [prompts/04-fiyat-rakip.md](prompts/04-fiyat-rakip.md) komutuna bu notları ekleyip çalıştır.

## 6. Adım: Kuponu hesapla
Kupon vermeden önce ürünün başına kaç lira kaldığını bil.
1. Elinde şunlar olsun: satış fiyatı, alış fiyatı, komisyon oranı, kargo bedeli, paketleme gideri.
2. Komisyon oranını panelde **Ürün Listesi**'nde ürünün satırındaki "Komisyon" alanından okuyabilirsin.
3. [prompts/05-kupon-hesabi.md](prompts/05-kupon-hesabi.md) komutuna rakamlarını yaz.
4. Elle kontrol için [ornek/kupon_hesabi_ornek.md](ornek/kupon_hesabi_ornek.md) dosyasına bak.

Not: Panelde ürün satırında "Komisyonun Hesaplandığı Fiyat" ile "Müşterinin Gördüğü Fiyat" ayrı yazar. Kuponlu fiyatta komisyonun hangi fiyat üzerinden alındığını kendi panelinde kontrol et; örnek hesap komisyonun ödenen fiyat üzerinden alındığını varsayar.

## 7. Adım: Düzeltme planı çıkar
[prompts/06-duzeltme-plani.md](prompts/06-duzeltme-plani.md) komutu tüm hataları önem sırasına koyar. Önerilen sıra:
1. Görseller
2. Fiyat
3. Kupon
4. Açıklama ve başlık

## 8. Adım: Önce 2–3 üründe dene
Tüm hesabı bir anda değiştirme. 2–3 ürünü düzelt, bir hafta bekle, satış ve tıklama değişimini karşılaştır. İşe yarayanı diğerlerine yay.

## Sık yapılan hatalar
- Yapay zekâya "satışlarım düşük, ne yapayım?" diye genel sormak. Sonuç genel olur; komutları kullan.
- Rakip fiyatını yazmadan "fiyatım yüksek mi?" diye sormak. Yapay zekâ tahmin eder.
- Kuponu hesaplamadan açmak. Kupon zarar yazdırabilir.
- Tüm ilanları aynı gün değiştirmek. Neyin işe yaradığını bilemezsin.
