# YZP105 Quiz: Akıllı E-Posta Filtreleme Sistemi

## Sistemin Amacı
Üniversiteye gelen istenmeyen (spam) e-postaları tespit edip ayırmak; böylece kullanıcıları reklam ve dolandırıcılık iletilerinden korurken önemli e-postaların gelen kutusuna ulaşmasını sağlamak.

## Girdiler
- Gönderen adresi ve alan adı
- Konu ve ileti metni
- Bağlantılar ve ekler

## Çıktılar
- Spam skoru (%0–100)
- Karar: spam klasörü, insan kontrolü veya gelen kutusu

## Hatalı Kararlar
- **Yanlış pozitif:** Normal e-postanın spam sayılması (200 e-postada 16 tane). Önemli bir duyuru kaçabilir.
- **Yanlış negatif:** Gerçek spamin yakalanamaması (10 tane). Kullanıcı zararlı bağlantıyla karşılaşabilir.

## Dosyalar
- [Hesaplamalar](hesaplamalar.md)
- [Karar kuralları](karar_kurallari.md)
- [Prompt deneyleri](prompt_deneyleri.md)
- [Sonuç](sonuc.md)
