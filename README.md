# Yapay Zekâyla Trendyol Hesap Analizi

Müşteri neden almadığını sana söylemez. İlanların söyler.

Bu depo, Trendyol satıcı hesabını yapay zekâya analiz ettirmen için hazır komutları (prompt) ve adım adım rehberi içerir. Hesap bilgilerini ya da şifreni kimseyle paylaşman gerekmez; yalnızca kendi ilan listeni ve görsellerini kullanırsın.

## Ne bulur?
1. **Görseller:** Ürünü müşteriye anlatıyor mu? Ne işe yaradığını, nerede ve hangi amaçla kullanıldığını gösteriyor mu?
2. **Açıklama ve başlık:** Eksik, belirsiz ya da arama yapan müşterinin aradığı kelimeleri taşımıyor mu?
3. **Fiyat:** Aynı ürünü senden ucuza satan rakipler var mı?
4. **Kupon:** Kuponsuz kalan ürünlerin için zarar etmeden verebileceğin en yüksek kupon kaç TL?

## Hızlı başlangıç (10 dakika)
1. [REHBER.md](REHBER.md) dosyasındaki 1. ve 2. adımı yap: ilan listeni Excel olarak indir, birkaç ilanın görselini ekran görüntüsü al.
2. [prompts/01-ana-analiz.md](prompts/01-ana-analiz.md) içindeki komutu kopyala, yapay zekâya dosya ve görsellerle birlikte yapıştır.
3. Çıkan hata listesini [prompts/06-duzeltme-plani.md](prompts/06-duzeltme-plani.md) komutuyla sıraya koydur.
4. Kupon için [prompts/05-kupon-hesabi.md](prompts/05-kupon-hesabi.md), fiyat için [prompts/04-fiyat-rakip.md](prompts/04-fiyat-rakip.md) komutunu kullan.

## Dosyalar
| Dosya | İçerik |
|---|---|
| [REHBER.md](REHBER.md) | Adım adım ayrıntılı kullanım, çıktıyı nasıl okuyacağın |
| [prompts/](prompts/) | Altı hazır komut |
| [ornek/kupon_hesabi_ornek.md](ornek/kupon_hesabi_ornek.md) | Kupon hesabının elle yapılmış örneği |
| [SSS.md](SSS.md) | Sık sorulan sorular |

## Önemli
- Yapay zekâ Trendyol'daki rakip fiyatlarını ve satış rakamlarını kendisi göremez. Bunları sen yazarsın. Yazmazsan yapay zekâ tahmin yürütebilir; komutlar bunu yasaklar ama sonucu yine de kontrol et.
- Çıkan öneriler tavsiyedir, garanti değildir. Değişiklikleri önce 2–3 üründe dene.
- Müşteri adı, adresi, telefon gibi kişisel verileri yapay zekâya yükleme.

Hazırlayan: Axcorvia
