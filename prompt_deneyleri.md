# Prompt Deneyleri

> Aşağıdaki yanıtlar Claude ile hazırlanmış örnek taslaklardır. Teslimden önce iki promptu kendin çalıştırıp gerçek yanıtlarla değiştir.

## Kurgusal E-postalar
1. **Gönderen:** odul@kazandin.example — "Tebrikler! Telefon kazandınız. 1 saat içinde linke tıklayıp kart bilginizi girin."
2. **Gönderen:** ogrisleri@universite.example — "Ders kayıtları pazartesi başlayacaktır. Ayrıntılar öğrenci sisteminde."
3. **Gönderen:** destek@universite-hesap.example — "Posta kotanız dolmak üzere. Hesabınız kapanmasın diye şifrenizi doğrulayın."

## Temel Prompt
    Bu e-posta spam mı? [e-posta]

## İyileştirilmiş Prompt
    Sen bir üniversitenin e-posta güvenliği asistanısın.
    Aşağıdaki e-postayı gönderen adresi, aciliyet baskısı,
    bilgi talebi ve bağlantılar açısından incele.
    Şu biçimde yanıt ver:
    1) Karar: Spam / Normal / İnsan kontrolü
    2) Spam skoru: %0-100
    3) En fazla 3 gerekçe
    4) Kullanıcıya öneri
    Emin değilsen "İnsan kontrolü" de. Bilgi uydurma.
    E-posta: [e-posta]

## Örnek Sonuçlar

| E-posta | Temel prompt | İyileştirilmiş prompt |
|---|---|---|
| 1 | Evet, spam. | Spam, %97: ödül vaadi, süre baskısı, kart bilgisi talebi. Linke tıklama. |
| 2 | Hayır, normal görünüyor. | Normal, %10: beklenen içerik, bilgi talebi yok. Öğrenci sisteminden teyit et. |
| 3 | Spam olabilir. | Spam, %90: şüpheli alan adı, şifre talebi, kapatma tehdidi. Bilgi işleme bildir. |

## Karşılaştırma ve Yorum
İyileştirilmiş prompt gerekçe, skor ve öneri verdiği için sonucu denetlemek daha kolaydır. Temel prompt kısa ve belirsiz kalabilir. Ancak ayrıntılı yanıt da yanlış olabilir; skor, ölçülmüş bir olasılık değil modelin tahminidir.
