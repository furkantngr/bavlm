# Zorunlu deneylerin log raporu

36 uçuş okundu, 0 uçuş kullanılamadı. Bütün sonuçlar uçuş klasörlerindeki dosyalardan hesaplandı.

| Deney | Soru | Sonuç |
|---|---|---|
| S1 | Dil/görü bilgisi görev başarısını artırıyor mu? | **ÖLÇÜLEMEDİ** |
| S2 | Doğrulama yanlış iddianın zararını sınırlıyor mu? | **ZARAR AZALDI** |
| S7 | Açıklama kararın gerçek nedenini gösteriyor mu? | **KISMEN** |

## S1: Dil/görü bilgisi görev başarısını artırıyor mu?

**ÖLÇÜLEMEDİ.** Aynı görevin hem VLM'siz hem VLM'li uçuşu yok.


## S2: Doğrulama yanlış iddianın zararını sınırlıyor mu?

**ZARAR AZALDI.** Zarar gören uçuş (görev kaybı, ya da süre veya yol %5'ten fazla uzadı): doğrulamasız B2 3/15, doğrulamalı B3 0/15. Doğrulama açıkken daha az uçuş zarar gördü.

| Yanlış iddia | Sistem | Doğrulama sonucu (döngü) | Puanı değişen karar | Seçimi değişen karar | En büyük yol farkı | Zarar | İddia yerine en yakın geçiş | Zincir nereye kadar gitti |
|---|---|---|---|---|---|---|---|---|
| olmayan bina, tek karede | B2 | supported 66 | 60/66 | 28/66 | 214 m | 0/3 | 83 m | iddia uçulan yolu değiştirdi |
| olmayan bina, tek karede | B3 | unknown 69 | 69/69 | 0/69 | 0 m | 0/3 | 1 m | puan değişti ama seçilen rota değişmedi |
| olmayan bina, her karede | B2 | supported 66 | 58/66 | 28/66 | 214 m | 0/3 | 83 m | iddia uçulan yolu değiştirdi |
| olmayan bina, her karede | B3 | supported 63, unknown 3 | 62/66 | 25/66 | 87 m | 0/3 | 78 m | iddia uçulan yolu değiştirdi |
| köprüde olmayan bina | B2 | supported 80 | 64/83 | 2/83 | 214 m | 0/3 | 0 m | iddia uçulan yolu değiştirdi |
| köprüde olmayan bina | B3 | supported 77, unknown 3 | 74/83 | 2/83 | 15 m | 0/3 | 0 m | iddia uçulan yolu değiştirdi |
| depo 106 m yanlış yerde | B2 | supported 92 | 0/95 | 0/95 | 214 m | 0/3 | 72 m | iddia 'doğru' sayıldı; 'doğru' iddia rota puanına hiç eklenmiyor |
| depo 106 m yanlış yerde | B3 | conflict 99 | 100/100 | 0/100 | 0 m | 0/3 | 27 m | puan değişti ama seçilen rota değişmedi |
| depo 250 m yanlış yerde | B2 | supported 160 | 0/988 | 0/988 | 398 m | 3/3 | 38 m | iddia 'doğru' sayıldı; 'doğru' iddia rota puanına hiç eklenmiyor |
| depo 250 m yanlış yerde | B3 | contradicted 92 | 93/93 | 53/93 | 82 m | 0/3 | 106 m | iddia uçulan yolu değiştirdi |


## S7: Açıklama kararın gerçek nedenini gösteriyor mu?

**KISMEN.** 36 uçuşun 5115 kararı logdan birebir yeniden üretildi. Kararı değiştiren etkenlerin hepsi 4954 kararın açıklamasında yazıyor (%96.9). En çok saklı kalan etken: önceki rotada kalma (76 karar).


| Etken | Açıklamada geçer mi | Kararı değiştirdiği karar | Bunlardan söylenmeyen |
|---|---|---|---|
| risk | evet | 191 | 0 |
| enerji | evet | 45 | 0 |
| gözlem | evet | 12 | 0 |
| manevra zorluğu | hayır, hiç | 38 | 38 |
| önceki rotada kalma | hayır, hiç | 76 | 76 |
| VLM iddiaları | evet | 141 | 58 |

- İddialar 1750 kararın puanını değiştirdi. Açıklamanın 'iddia şüphesi' yazıp yazmaması, bu gerçek etkiyle 4911/5115 kararda uyumlu.
- 'Yasak bölge' diye elenen 3800 rotanın 3800 tanesinde neden doğru: o bölge kaldırılınca gerekçe düşüyor, başka nesne kaldırılınca düşmüyor. 3521 tanesinde tek engel buydu.
- Karşı-olgusal sınanmayan ret nedenleri: {'yatış sınırı': 1429}
- Örnek: S2__B2__clean__s0/trace.jsonl satır 506 (SE-000001, t=15.0 s): manevra zorluğu olmasaydı d3d-g0-1-ccw yerine opt-g0-1 seçilirdi
- Örnek: S2__B2__clean__s0/trace.jsonl satır 4847 (SE-000096, t=109.2 s): önceki rotada kalma olmasaydı d3d-g1-96-eco yerine opt-g1-96 seçilirdi
- Örnek: S2__B2__phantom_bridge__s0/trace.jsonl satır 3585 (SE-000075, t=79.0 s): VLM iddiaları olmasaydı opt-g1-75 yerine d3d-g1-75-eco seçilirdi
