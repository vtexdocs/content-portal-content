---
title: 'Punctuație'
id: grammar0007-ro
status: DRAFT
createdAt: 2026-12-11T00:00:00.000Z
updatedAt: 2026-12-11T00:00:00.000Z
publishedAt: 2026-12-11T00:00:00.000Z
firstPublishedAt: 2026-12-11T00:00:00.000Z
contentType: trackArticle
productTeam: Localization
slugRO: punctuatie
locale: ro
trackId: 5PxyAgZrtiYlaYZBTlhJ2A
trackSlugRO: punctuatie
---

Într-o interfață, punctuația trebuie să ghideze fără să distragă. Folosește-o cu măsură, dar întotdeauna după regulile tipografiei românești.

## Spații

Nu pune spațiu înaintea semnelor : ; ? ! Pune un spațiu după ele.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Stare: activ</li><li>Sigur dorești să continui?</li><li>Comandă anulată. Clientul a fost anunțat.</li></ul> | <ul><li>Stare : activ</li><li>Sigur dorești să continui ?</li><li>Comandă anulată . Clientul a fost anunțat .</li></ul> |

## Punctul final

Nu pune **punct** la sfârșitul butoanelor, titlurilor, etichetelor, antetelor de coloană, elementelor de meniu, textelor substituent și linkurilor izolate.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Invită primul vânzător</li><li>Redirecționare nouă</li><li>Află mai multe</li><li>Șterge utilizatorul</li></ul> | <ul><li>Invită primul vânzător.</li><li>Redirecționare nouă.</li><li>Află mai multe.</li><li>Șterge utilizatorul?</li></ul> |

În descrieri, în tooltipuri și în mesaje, **punctul final urmează textul sursă**: dacă textul în engleză se termină cu punct, se termină cu punct și traducerea. Dacă nu are, nu-l adăuga.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>EN: Activate to add a label to products in this collection. → Activează pentru a adăuga o etichetă produselor din această colecție.</li><li>EN: All orders in the selected period → Toate comenzile din perioada selectată</li></ul> | <ul><li>EN: Activate to add a label to products in this collection. → Activează pentru a adăuga o etichetă produselor din această colecție</li><li>EN: All orders in the selected period → Toate comenzile din perioada selectată.</li></ul> |

## Semnul exclamării și semnul întrebării

Nu folosi semnul exclamării în VTEX Admin, chiar dacă textul sursă are unul. Folosește semnul întrebării numai în ferestrele de confirmare și în întrebările reale.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Comandă anulată</li><li>Atenție: modul „Suprascrie” este activat.</li><li>Sigur dorești să ștergi această promoție?</li></ul> | <ul><li>Comanda ta a fost modificată!</li><li>ATENȚIE: modul 'SUPRASCRIE' este activat!</li><li>Ștergi promoția?</li></ul> |

## Ghilimele

Folosește **ghilimelele românești „ ”**: cele de deschidere jos, cele de închidere sus, fără spații în interior. Păstrează ghilimelele drepte " numai în cod, în variabile și în valorile API. Nu folosi ghilimelele englezești “ ” sau apostroful ' pentru citare.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Fă clic pe „Salvează”.</li><li>Niciun rezultat găsit pentru „{searchTerm}”</li><li>Sigur dorești să ștergi colecția „{collectionName}”?</li><li>Departamentul „{name}” a fost eliminat.</li></ul> | <ul><li>Fă clic pe "Salvează".</li><li>Niciun rezultat găsit pentru “{searchTerm}”</li><li>Rolul '2 - Televendas': denumire schimbată în 'Telesales'.</li><li>Departamentul "{name}" a fost eliminat</li></ul> |

## Puncte de suspensie

Folosește **caracterul unic** … (U+2026), lipit de cuvântul dinainte. Nu scrie trei puncte. Caracterul unic nu se desparte la capăt de rând.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Caută…</li><li>Selectează…</li><li>Se încarcă…</li><li>Se creează organizația…</li></ul> | <ul><li>Caută...</li><li>Selectează ...</li><li>Se încarcă..</li><li>Se creează organizația...</li></ul> |

## Linii și cratime

Pentru o pauză sau o separare în interiorul frazei, folosește **linia de pauză** (–) cu un spațiu înainte și după, nu cratima (-).

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Black Friday – 30% reducere</li><li>Limită – 100%</li></ul> | <ul><li>Black Friday - 30% reducere</li><li>Limită - 100 %</li></ul> |

Cratima rămâne în formele legate (s-a, n-a, într-un), în articolul împrumuturilor (SKU-ul, vezi [Articole și împrumuturi din engleză](https://contentguide.vtex.com/ro/docs/grammar/articles)) și în compuse (e-mail, public-țintă). Pentru intervale, vezi [Formate de date](https://contentguide.vtex.com/ro/docs/interface-copy/data-formats).

## Virgula

Textele traduse din engleză preiau adesea virgula engleză. În română:

* nu pune virgulă înainte de „și” într-o enumerare (fără „Oxford comma”);
* nu pune virgulă înainte de „etc.”;
* pune virgulă după scopul sau condiția de la începutul frazei.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Caută după ID, nume, e-mail sau canal de vânzări</li><li>albastru, roșu etc.</li><li>Pentru a activa promoția, selectează un canal de vânzări.</li></ul> | <ul><li>Caută după ID, nume, e-mail, sau canal de vânzări</li><li>albastru, roșu, etc.</li><li>Pentru a activa promoția selectează un canal de vânzări.</li></ul> |

## Procente, monede și unități

Nu pune spațiu înainte de %. Pune un spațiu între număr și monedă sau unitatea de măsură. Pentru detalii, vezi [Formate de date](https://contentguide.vtex.com/ro/docs/interface-copy/data-formats).

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>15%</li><li>12,50 lei</li><li>5 kg</li></ul> | <ul><li>15 %</li><li>12,50lei</li><li>5kg</li></ul> |
