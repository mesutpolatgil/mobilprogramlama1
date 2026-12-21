# Flutter Internationalization (i18n) — Soru-Cevap

**Konu:** [Internationalizing Flutter apps](https://docs.flutter.dev/ui/internationalization)
**Hazırlayanlar:** Gizem Aksoy, Gaye Aksoy · 2026 Güz · Hafta 11

---

## Test Soruları

### Soru 1

Bir Flutter uygulamasına hiçbir yerelleştirme ayarı eklenmediğinde, Flutter varsayılan olarak hangi dilin yerelleştirmelerini sağlar?

- A) Cihazın sistem dili
- B) Yalnızca ABD İngilizcesi (US English)
- C) Material ve Cupertino'nun desteklediği tüm diller
- D) `supportedLocales` listesindeki ilk dil

**Cevap: B**

**Açıklama:** Flutter varsayılan olarak yalnızca ABD İngilizcesi yerelleştirmelerini sağlar. Başka diller için `flutter_localizations` paketi eklenmeli, `localizationsDelegates` ve `supportedLocales` özellikleri tanımlanmalıdır.

---

### Soru 2

`app_en.arb` dosyasında aşağıdaki mesaj tanımlanmıştır:

```json
"pronoun": "{gender, select, male{he} female{she} other{they}}"
```

`AppLocalizations.of(context)!.pronoun("Male")` çağrısı ne döndürür?

- A) `he`
- B) `she`
- C) `they`
- D) Hata verir (exception)

**Cevap: C**

**Açıklama:** `select` ifadelerinde parametre ile durum adları arasındaki karşılaştırma büyük/küçük harfe duyarlıdır. `"Male"`, `male` durumuyla eşleşmez. Bu yüzden varsayılan `other` durumuna düşer ve `they` döner.

---

## Klasik Sorular

Soru 3
gen-l10n aracı ne işe yarar ve nasıl kullanılır?

Cevap: .arb dosyalarındaki çevirileri okuyarak AppLocalizations sınıfını otomatik oluşturur. Bunun için flutter_localizations ve intl paketleri eklenir, l10n.yaml yapılandırılır ve flutter gen-l10n komutu çalıştırılır.


Soru 4
Flutter'da uygulamanın kullanacağı dil nasıl belirlenir?

Cevap: supportedLocales desteklenen dilleri belirler. Flutter önce cihaz diliyle tam eşleşme, ardından aynı dil kodunu arar. Eşleşme olmazsa listenin ilk elemanını kullanır. localeResolutionCallback ile bu davranış özelleştirilebilir.

