---
title: 'Formate de date'
id: ui0009-ro
status: DRAFT
createdAt: 2026-12-11T00:00:00.000Z
updatedAt: 2026-12-11T00:00:00.000Z
publishedAt: 2026-12-11T00:00:00.000Z
firstPublishedAt: 2026-12-11T00:00:00.000Z
contentType: trackArticle
productTeam: Localization
slugRO: formate-de-date
locale: ro
trackId: 5PxyAgZrtiYlaYZBTlhJ2A
trackSlugRO: formate-de-date
---

Datele prezentate consecvent fac interfața clară și accesibilă. Regulile de mai jos se aplică limbii române din România (`ro-RO`) și corespund, în mare, formatului generat de `Intl` în `ro-RO`. Excepțiile sunt indicate în fiecare secțiune.

### Numere

Folosește virgula ca separator zecimal și punctul ca separator de mii.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>1.230</li><li>9,5</li><li>1.234,56</li><li>37.809.009</li></ul> | <ul><li>1,230</li><li>9.5</li><li>1,234.56</li><li>37809009</li></ul> |

Nu folosi separatorul de mii în ani, coduri poștale, ID-uri și numere de comandă.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>2026</li><li>010011</li><li>Comanda nr. 1609750500056-01</li></ul> | <ul><li>2.026</li><li>010.011</li><li>Comanda #1.609.750.500.056-01</li></ul> |

Afișează cel mult două zecimale. Afișează numerele întregi fără zecimale (cu excepția prețurilor, vezi [Monede](#monede)).

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>9</li><li>1,53</li></ul> | <ul><li>9,0</li><li>1,533</li></ul> |

Într-un tabel, reprezintă o valoare goală (null, 0 sau lipsă) cu o linie de pauză (–). Într-o frază, folosește „Niciun… găsit” sau „Nicio… găsită” (vezi [Mesaje](https://contentguide.vtex.com/ro/docs/interface-copy/messages)).

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Niciun produs găsit</li><li>Cheltuieli totale: –</li><li>Cotă din venituri: –</li></ul> | <ul><li>0 produse găsite</li><li>Cheltuieli totale: niciuna</li><li>Cotă din venituri: 0%</li></ul> |

Când nu ai spațiu, abreviază numerele mari cu **mii**, **mil.** și **mld.** (vezi [Abrevieri](https://contentguide.vtex.com/ro/docs/grammar/abbreviations)). Nu folosi „K”, „M” sau „B”. „Billion” înseamnă „miliard”: „bilion” înseamnă o mie de miliarde.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>1,5 mii</li><li>2,3 mil. lei</li><li>1,2 mld. lei</li><li>1 miliard</li></ul> | <ul><li>1,5K</li><li>2,3M lei</li><li>1,2B lei</li><li>1 bilion</li></ul> |

### Procente

Nu pune spațiu înainte de %. Atenție: `Intl.NumberFormat` în `ro-RO` adaugă un spațiu („15 %”); în textele VTEX scrie „15%”. Folosește „%” pentru o valoare procentuală și „puncte procentuale” pentru diferența dintre două procente.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>85%</li><li>85,31%</li><li>Reducere de 15%</li><li>+0,56 puncte procentuale față de ieri</li></ul> | <ul><li>85 %</li><li>85,315%</li><li>Reducere de 15 %</li><li>+0,56% față de ieri (pentru o diferență)</li></ul> |

### Plata în rate

Pentru cumpărători, scrie **„în 3 rate”**. Folosește „rată” ca substantiv. Nu folosi „x” pentru numărul de rate.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Plătește în 3 rate fără dobândă</li><li>3 rate de 33,33 lei</li><li>Până la 12 rate fără dobândă</li><li>Premium (12 rate fără dobândă)</li><li>Plătește integral</li></ul> | <ul><li>3x 33,33 lei fără dobândă</li><li>Premium (12x fără dobândă)</li><li>Credit instant până la 24x</li><li>Rate (interval: 1-8x)</li><li>Plată unică</li></ul> |

### Monede

Pentru leul românesc, scrie **„lei”** cu literă mică, după sumă, cu un spațiu, în texte și în storefront. „Lei” rămâne la plural și pentru sumele cu zecimale („1,50 lei”); singularul este „1 leu”. Folosește codul **RON** în tabelele cu mai multe monede, în setări și în rapoarte.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>12,50 lei</li><li>1,50 lei</li><li>1 leu</li><li>Monedă: RON</li><li>12,50 RON (tabel cu mai multe monede)</li></ul> | <ul><li>12,50 Lei</li><li>Lei 12,50</li><li>12.50 lei</li><li>1 lei</li><li>Lei (RON), RON - lei</li></ul> |

Pentru celelalte monede, pune simbolul sau codul ISO **după** sumă, cu un spațiu.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>12,50 €</li><li>20.000 USD</li><li>32.540,63 CHF</li></ul> | <ul><li>€12.50</li><li>€ 12,50</li><li>$20,000</li></ul> |

În checkout și în listele de prețuri, afișează întotdeauna prețurile cu două zecimale. În descrieri și în mesaje poți omite zecimalele unei sume rotunde. Într-o frază, pune „de” înainte de „lei” de la 20 în sus.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Checkout: 55,90 lei</li><li>Checkout: 100,00 lei</li><li>Descriere: Se aplică pentru comenzile de peste 100 de lei.</li></ul> | <ul><li>Checkout: 55,9 lei</li><li>Checkout: 100 lei</li><li>Descriere: Se aplică pentru comenzile de peste 100,00 lei.</li></ul> |

### Data și ora

Scrie data în ordinea zi, lună, an. În câmpuri, selectoare de dată și tabele, folosește formatul ZZ.LL.AAAA, cu puncte și cu zero în față. În text, scrie luna în litere și cu literă mică. Formatul ISO (AAAA-LL-ZZ) este rezervat contextelor tehnice (API, nume de fișiere).

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>24.11.2026</li><li>03.04.2026</li><li>24 noiembrie 2026</li><li>marți, 24 noiembrie 2026</li><li>Valabil până la 31.03.2026</li></ul> | <ul><li>11/24/2026</li><li>24/11/2026</li><li>3.4.26</li><li>Marți, 24 Noiembrie 2026</li><li>Valabil până la 03/31/2026</li></ul> |

Când nu ai spațiu, abreviază lunile cu punct: ian., feb., mar., apr., mai, iun., iul., aug., sept., oct., nov., dec. Abreviază zilele săptămânii la fel: lun., mar., mie., joi, vin., sâm., dum.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>24 nov. 2026</li><li>lun., 24 nov.</li></ul> | <ul><li>24 Nov 2026</li><li>Mon 24 Nov</li></ul> |

Folosește formatul de 24 de ore, cu două puncte: **„14:30”**, și în text.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Comandă până la ora 14:00 pentru livrare mâine.</li><li>Promoția începe la ora 14:30.</li><li>24.11.2026 14:30 (tabel)</li><li>Ora de începere: 09:00 (câmp)</li></ul> | <ul><li>Comandă până la 2:00 PM pentru livrare mâine.</li><li>Promoția începe la 14.30.</li><li>11/24/2026 2:30 PM</li><li>Ora de începere: 9 (câmp)</li></ul> |

Când un eveniment are loc la o oră locală precisă, indică orașul și decalajul UTC.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>10:30, ora Bucureștiului (UTC+2)</li><li>10:30, ora São Paulo (UTC−3)</li></ul> | <ul><li>10:30 ora României</li><li>10:30 São Paulo (GMT-3h)</li></ul> |

Pentru un moment din trecut, folosește „acum”, cu forma corectă de singular sau plural și cu „de” de la 20 în sus. Pentru o dată, folosește „la”.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>acum 1 zi</li><li>acum 3 zile</li><li>acum 20 de minute</li><li>Creat la 24.11.2026</li></ul> | <ul><li>acum 3 zi/zile</li><li>acum 20 minute</li><li>3z</li><li>Creat pe 11/24/2026</li></ul> |

Pentru termenele de livrare și de ridicare, folosește **„zile lucrătoare”**.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Livrare în 3 zile lucrătoare</li><li>În termen de 2 zile lucrătoare</li></ul> | <ul><li>Livrare în 3 zile utile</li><li>Ridicare estimată: 2 business days</li></ul> |

### Unități de măsură

Pune un spațiu între număr și unitate. Folosește simbolurile oficiale, fără punct și fără plural.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>5 kg</li><li>30 cm</li><li>60 ml</li><li>3 m²</li><li>100 km/h</li><li>1000 g</li></ul> | <ul><li>5kg</li><li>30 cm.</li><li>60 mls</li><li>3 m2</li><li>100 kmh</li><li>1000 gr</li></ul> |

Pentru un preț pe unitate de măsură, nu pune spații în jurul barei oblice.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>2,99 lei/m</li><li>5,50 lei/kg</li></ul> | <ul><li>2,99 lei / m</li><li>5,50 lei/ kg</li></ul> |

Folosește întotdeauna sistemul metric.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>10 km</li><li>800 m</li></ul> | <ul><li>6,21 mi</li><li>0,3 mile</li></ul> |

### Intervale

În text, scrie intervalele cu **„între… și…”** sau **„de la… până la…”**. În tabele și în etichetele foarte scurte, folosește linia de pauză (–) fără spații. Nu combina linia cu „între” sau „de la”.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>între 3 și 5 zile lucrătoare</li><li>Ridicare estimată: între {earlyDay} și {lateDay} zile lucrătoare</li><li>de la 10 până la 20 kg</li><li>10–20 kg (tabel)</li><li>între 24 și 28 noiembrie 2026</li></ul> | <ul><li>3-5 zile</li><li>între 3–5 zile lucrătoare</li><li>Ridicare estimată: {earlyDay}-{lateDay} zile lucrătoare</li><li>de la 10–20 kg</li><li>10 - 20 kg</li><li>24-28.11.2026</li></ul> |

> ℹ️ Linia de pauză (–) este mai lungă decât cratima (-).

### Adrese

O adresă din România conține numele destinatarului, strada și numărul, eventual blocul, scara și apartamentul, apoi codul poștal din șase cifre și localitatea. Pentru o expediere în străinătate, țara se scrie pe ultimul rând, cu majuscule.

```
Maria Popescu
Str. Victoriei nr. 12, bl. A1, sc. 2, ap. 14
010011 București
```

În formularele de adresă generale, pentru mai multe țări, folosește „Regiune” pentru stat, provincie sau județ. În formularele numai pentru România, folosește „Județ”. Folosește „Cod poștal”, niciodată „Cod ZIP”. Pentru informații precum etajul sau interfonul, folosește „Informații suplimentare”.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Regiune (formular general)</li><li>Județ (formular pentru România)</li><li>Cod poștal</li><li>Informații suplimentare</li></ul> | <ul><li>Stare, Stat / Provincie / Regiune</li><li>Cod ZIP</li><li>Complement</li></ul> |

### Numele țărilor

Folosește numele țărilor în română. Pentru coduri, folosește standardul ISO 3166-1 alpha-2. Tradu integral listele de țări din meniurile derulante.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>România</li><li>Republica Moldova</li><li>Regatul Unit</li><li>Statele Unite ale Americii</li><li>RO, MD, GB</li></ul> | <ul><li>Romania</li><li>Moldova, Republic of</li><li>United Kingdom</li><li>USA</li><li>ROU, MDA</li></ul> |

### Coduri de limbă

Identifică limbile și regiunile cu un cod de limbă din două litere mici, o cratimă și un cod de țară din două litere mari, conform standardului [IETF BCP 47](https://www.rfc-editor.org/rfc/rfc5646). În interfață, câmpul se numește „Setare regională”.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>ro-RO</li><li>en-US</li></ul> | <ul><li>Ro-RO</li><li>RO</li><li>ro_ro</li></ul> |
