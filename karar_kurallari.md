# Karar Kuralları

| Skor | Karar |
|---|---|
| %80 ve üzeri | Spam klasörüne gönder |
| %40 – %80 (80 hariç) | İnsan kontrolüne yönlendir |
| %40 altı | Gelen kutusunda bırak |

| E-posta | Skor | Karar |
|---|---|---|
| A | %95 | Spam klasörü |
| B | %72 | İnsan kontrolü |
| C | %42 | İnsan kontrolü |
| D | %15 | Gelen kutusu |
| E | %83 | Spam klasörü |

## Eşikleri Neden Seçtim?
- **%80:** Normal bir e-postayı yanlışlıkla spam klasörüne atmamak için otomatik karar yalnızca yüksek skorlarda verilsin istedim.
- **%40–80:** Sistemin kararsız kaldığı bölgede son kararı insan vermeli.
- **%40 altı:** Spam belirtisi zayıf olduğu için e-posta engellenmemeli.

Eşikler düşürülürse daha çok spam yakalanır ama yanlış alarm artabilir. Gerçek bir sistemde eşikler test verisiyle ayarlanmalıdır.
