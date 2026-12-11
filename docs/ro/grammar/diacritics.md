---
title: 'Diacritice'
id: grammar0008-ro
status: DRAFT
createdAt: 2026-12-11T00:00:00.000Z
updatedAt: 2026-12-11T00:00:00.000Z
publishedAt: 2026-12-11T00:00:00.000Z
firstPublishedAt: 2026-12-11T00:00:00.000Z
contentType: trackArticle
productTeam: Localization
slugRO: diacritice
locale: ro
trackId: 5PxyAgZrtiYlaYZBTlhJ2A
trackSlugRO: diacritice
---

Diacriticele fac parte din ortografia limbii române. Lipsa lor sau forma greșită este cea mai frecventă eroare din textele VTEX în română: în memoria de traducere există sute de texte fără diacritice sau cu sedilă în loc de virgulă sub s și t.

## Scrie întotdeauna cu diacritice

Folosește **ă, â, î, ș, ț** în toate textele: butoane, etichete, mesaje, e-mailuri, texte substituent. Un text fără diacritice este greșit, chiar dacă se înțelege. Fără diacritice, unele cuvinte își schimbă sensul („plata” și „plată”, „exista” și „există”).

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Metoda de plată</li><li>Nu există date</li><li>Vizualizează detaliile comenzii</li><li>Totalul calculat pentru comenzile plasate. Comenzile din marketplace nu sunt incluse.</li></ul> | <ul><li>Metoda de plata</li><li>Nu exista date</li><li>Vezi detalii comanda</li><li>Comenzile marketplace nu sunt incluse in total si nu apar aici.</li></ul> |

## Ș și Ț cu virgulă, nu cu sedilă

Folosește **ș și ț cu virgulă dedesubt**, singurele forme corecte în română. Nu folosi variantele cu sedilă (U+015F, U+0163), care vin din tastaturi și fonturi vechi. Arată aproape la fel, dar sunt caractere diferite: căutarea, sortarea și verificarea ortografică nu le recunosc.

| Literă | Corect ✅ | Greșit ❌ |
| :---- | :---- | :---- |
| ș mic | ș (U+0219) | ş (U+015F) |
| Ș mare | Ș (U+0218) | Ş (U+015E) |
| ț mic | ț (U+021B) | ţ (U+0163) |
| Ț mare | Ț (U+021A) | Ţ (U+0162) |

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Condiții comerciale</li><li>Performanța paginii</li><li>Versiune aplicație</li><li>Șablon nou</li><li>Hardware și electronică</li></ul> | <ul><li>Condiţii comerciale</li><li>Performanţa paginii</li><li>Versiune aplicaţie</li><li>Şablon nou</li><li>Hardware şi electronică</li></ul> |

Nu amesteca cele două forme în același text. Înainte să livrezi o traducere, caută în fișier caracterele U+015F, U+0163, U+015E și U+0162 și înlocuiește-le.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| Inteligențele tale, fluxurile create și modulul de chat funcționează din nou | Inteligențele tale, fluxurile create şi modulul de chat funcționează din nou |

## Â și Î

Urmează regula actuală a Academiei Române:

* **î** la începutul și la sfârșitul cuvântului: încarcă, înapoi, coborî, hotărî;
* **î** și după un prefix, când cuvântul de bază începe cu î: reîncarcă, neînregistrat, preîncărcat;
* **â** în interiorul cuvântului: când, până, sâmbătă, câmp;
* **â** în cuvintele din familia „român”: român, România, românesc;
* **sunt**, **suntem**, **sunteți**, nu „sînt”.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>România</li><li>în română</li><li>câmp obligatoriu</li><li>reîncarcă pagina</li><li>Produsele sunt active.</li></ul> | <ul><li>Romînia</li><li>în romînă</li><li>cîmp obligatoriu</li><li>reâncarcă pagina</li><li>Produsele sînt active.</li></ul> |

## Majusculele păstrează diacriticele

O literă mare are aceleași diacritice ca litera mică: **Ă, Â, Î, Ș, Ț**. Nu scrie „S”, „T” sau „I” în locul lor la începutul unei fraze sau al unei etichete.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Șterge</li><li>Țară</li><li>Înapoi</li><li>Încearcă din nou.</li><li>Ștergere în masă</li></ul> | <ul><li>Sterge</li><li>Tara</li><li>Inapoi</li><li>Incearca din nou.</li><li>Ştergere în masă</li></ul> |

Scrie textele în sentence case: majusculele pentru tot textul vin din CSS (vezi [Majuscule și minuscule](https://contentguide.vtex.com/ro/docs/grammar/capitalization)). Dacă un text trebuie totuși scris cu majuscule, păstrează diacriticele: „ROMÂNIA”, „SALVEAZĂ”, „ȘTERGE”.

## Diacritice în variabile și cod

Diacriticele apar numai în textul vizibil. Nu le adăuga în variabile, chei, valori de API sau URL-uri.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Comanda {orderId} a fost anulată.</li><li>URL: /orders</li></ul> | <ul><li>Comanda {comandăId} a fost anulată.</li><li>URL: /comenzi-anulate</li></ul> |
