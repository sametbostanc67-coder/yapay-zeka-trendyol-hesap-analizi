# Kupon hesabı: elle yapılmış örnek

Bu bir **örnek hesaptır**. Rakamlar uydurmadır, kendi ürününe göre değiştir. Tüm rakamlar KDV dahil, KDV oranı %20, alış faturalı varsayılmıştır.

| Kalem | Tutar |
|---|---|
| Satış fiyatı | 500 TL |
| Alış fiyatı | 200 TL |
| Komisyon | %20 |
| Kargo | 100 TL |
| Paketleme | 10 TL |

## 1. Kuponsuz net kâr
- Komisyon: 500 × 0,20 = 100 TL
- Kâr (KDV dahil): 500 − 200 − 100 − 100 − 10 = **90 TL**
- KDV'yi düşünce: 90 ÷ 1,2 = **75 TL**

## 2. 50 TL kuponla
- Müşterinin ödediği fiyat: 450 TL
- Komisyon (450 üzerinden): 90 TL
- Kâr (KDV dahil): 450 − 200 − 90 − 100 − 10 = **50 TL**
- KDV'yi düşünce: 50 ÷ 1,2 ≈ **42 TL**

## 3. Zarar etmeden en yüksek kupon
Kâr sıfır olacak fiyat: `(alış + kargo + paket) ÷ (1 − komisyon)` = (200 + 100 + 10) ÷ 0,80 = **387,50 TL**.
En yüksek kupon: 500 − 387,50 = **112,50 TL**. Bu sınırda kâr sıfırdır; pratikte bunun altında bir kuponla dene.

## Excel / Sheets formülü
Hücreler: A1 satış, A2 alış, A3 komisyon (0,20 gibi), A4 kargo, A5 paket, A6 KDV oranı (0,20), A7 kupon.
- Net kâr: `=((A1-A7)-A2-(A1-A7)*A3-A4-A5)/(1+A6)`
- En yüksek kupon: `=A1-(A2+A4+A5)/(1-A3)`

## Dahil olmayanlar
Stopaj, platform hizmet bedeli, reklam gideri, iade ve değişim kayıpları bu hesapta yoktur. Komisyonun kuponlu fiyat üzerinden alındığı varsayılmıştır; kendi panelinde doğrula.
