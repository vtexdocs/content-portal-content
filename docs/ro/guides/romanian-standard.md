---
title: 'Română standard (ro-RO)'
id: guides0003-ro
status: DRAFT
createdAt: 2026-12-11T00:00:00.000Z
updatedAt: 2026-12-11T00:00:00.000Z
publishedAt: 2026-12-11T00:00:00.000Z
firstPublishedAt: 2026-12-11T00:00:00.000Z
contentType: trackArticle
productTeam: Localization
slugRO: romana-standard
locale: ro
trackId: 5PxyAgZrtiYlaYZBTlhJ2A
trackSlugRO: romana-standard
---

Standardul VTEX pentru conținutul în limba română este **româna din România (ro-RO)**, conform normelor Academiei Române (DOOM3). Când sunt acceptate mai multe forme, urmează acest ghid și glosarul VTEX.

## Domeniu

Acest ghid se aplică **textelor din interfață**: VTEX Admin, storefront și checkout. Documentația VTEX (Help Center, Developer Portal) nu se traduce în română, așa că nu este tratată aici.

Scriem o singură versiune în română. Nu există o variantă separată pentru Republica Moldova (ro-MD).

Formatele specifice unei țări (monedă, separatori) depind de setările regionale ale magazinului, nu de textul interfeței.

## Adresarea cu „tu”

Folosește întotdeauna **„tu”**, în VTEX Admin, în storefront și în checkout. Nu folosi „dumneavoastră” și nici imperativul de politețe (Selectați, Introduceți). Nu amesteca cele două forme în același ecran.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Salvează modificările înainte de a părăsi pagina.</li><li>Adaugă produsul în coș.</li><li>Acum introdu adresa de e-mail.</li></ul> | <ul><li>Salvați modificările înainte de a părăsi pagina.</li><li>Adăugați produsul în coș.</li><li>Acum introduceți emailul dvs.</li></ul> |

Și butoanele folosesc imperativul cu „tu” (vezi [Etichete de acțiune](https://contentguide.vtex.com/ro/docs/interface-copy/action-labels)).

## Diacritice

Diacriticele sunt cea mai frecventă problemă din textele VTEX în română. Regulile complete sunt în [Diacritice](https://contentguide.vtex.com/ro/docs/grammar/diacritics). Pe scurt:

* Scrie **întotdeauna** cu diacritice: ă, â, î, ș, ț. Un text fără diacritice este greșit, chiar dacă se înțelege.
* Folosește **ș și ț cu virgulă** dedesubt (U+0219, U+021B), niciodată variantele cu sedilă (U+015F, U+0163).
* Majusculele păstrează diacriticele: Ș, Ț, Î, Â, Ă.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Metoda de plată</li><li>Nu există date</li><li>Condiții comerciale</li><li>Ștergere definitivă</li><li>Încearcă din nou.</li></ul> | <ul><li>Metoda de plata</li><li>Nu exista date</li><li>Condiţii comerciale</li><li>Ştergere definitivă</li><li>Incearca din nou.</li></ul> |

## Elemente de tipografie

Regulile detaliate sunt în [Punctuație](https://contentguide.vtex.com/ro/docs/grammar/punctuation). Iată esențialul.

Nu pune spațiu înaintea semnelor : ; ? !

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Stare: activ</li><li>Sigur dorești să continui?</li></ul> | <ul><li>Stare : activ</li><li>Sigur dorești să continui ?</li></ul> |

| Semn | Corect ✅ | Greșit ❌ |
| :---- | :---- | :---- |
| Ghilimele | Fă clic pe „Salvează”. | <ul><li>Fă clic pe "Salvează".</li><li>Fă clic pe “Salvează”.</li><li>Fă clic pe 'Salvează'.</li></ul> |
| Puncte de suspensie | Se încarcă… | Se încarcă... |
| Linie de pauză | Black Friday – 30% reducere | Black Friday - 30% reducere |

## Termeni din engleză

**Când există un termen românesc uzual, folosește-l.** Păstrează engleza pentru numele produselor VTEX și pentru termenii pe care echipele românești de e-commerce îi folosesc zilnic (SKU, checkout, marketplace). Regula completă și articularea împrumuturilor sunt în [Articole și împrumuturi din engleză](https://contentguide.vtex.com/ro/docs/grammar/articles).

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>coș</li><li>comandă</li><li>depozit</li><li>marcă</li><li>articol</li><li>setări</li><li>află mai multe</li><li>mai multe acțiuni</li></ul> | <ul><li>cart, cărucior</li><li>order</li><li>warehouse</li><li>brand</li><li>item</li><li>settings, configurări</li><li>learn more</li><li>more actions</li></ul> |

Nu conjuga verbe englezești. Folosește verbul românesc.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>încarcă un fișier</li><li>descarcă raportul</li><li>reîncarcă pagina</li><li>fă clic</li></ul> | <ul><li>uploadează un fișier</li><li>downloadează raportul</li><li>dă refresh la pagină</li><li>fă click</li></ul> |

## Texte netraduse și calcuri

Cele mai frecvente erori din VTEX Admin în română sunt textele rămase în engleză și calcurile din portugheză sau spaniolă. Tradu din textul sursă în engleză, nu din portugheză sau spaniolă.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Vei primi pe e-mail un link de descărcare. Poate dura câteva momente.</li><li>Adaugă codul de bare al coletului</li><li>Capacitate operațională estimată</li></ul> | <ul><li>A download link will be sent to your email. This may take a few moments</li><li>Add Package Barcode</li><li>Estimated Operation Capacity</li></ul> |

Unii termeni au un fals prieten sau un calc frecvent. Verifică glosarul.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>1 miliard (billion)</li><li>numerar (cash)</li><li>canal de vânzări (trade policy, sales channel)</li><li>Adaugă (Add, din PT „Cadastrar”)</li><li>Șterge (Delete, din PT „Excluir”)</li><li>vânzător (seller)</li><li>ofertă (offer)</li><li>preț întreg (full price, din PT „preço de”)</li><li>preț redus (discounted price, din PT „preço por”)</li><li>setare regională (locale)</li></ul> | <ul><li>1 bilion</li><li>cash</li><li>politică comercială, politică de vânzări</li><li>Înregistrează</li><li>Exclude</li><li>comerciant</li><li>anunț, listare</li><li>preț de la</li><li>preț până la</li><li>informații despre cultură</li></ul> |

## Numere, date și monede

Regulile detaliate sunt în [Formate de date](https://contentguide.vtex.com/ro/docs/interface-copy/data-formats).

| Format | Corect ✅ | Greșit ❌ |
| :---- | :---- | :---- |
| Numere | 1.234,56 | <ul><li>1,234.56</li><li>1234.56</li></ul> |
| Lei | <ul><li>12,50 lei</li><li>1 leu</li><li>12,50 RON (tabele și setări)</li></ul> | <ul><li>12,50 Lei</li><li>Lei 12,50</li><li>12.50 lei</li><li>1 lei</li></ul> |
| Euro | 12,50 € | <ul><li>€12.50</li><li>€ 12,50</li></ul> |
| Procent | 15% | 15 % |
| Dată | <ul><li>24.11.2026</li><li>24 noiembrie 2026</li></ul> | <ul><li>11/24/2026</li><li>24/11/2026</li><li>24 Noiembrie 2026</li></ul> |
| Oră | 14:30 | 2:30 PM |
| Zile lucrătoare | între 3 și 5 zile lucrătoare | 3-5 zile utile |
