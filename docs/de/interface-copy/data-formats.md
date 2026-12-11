---
title: 'Datenformate'
id: ui0009-de
status: DRAFT
createdAt: 2026-12-11T00:00:00.000Z
updatedAt: 2026-12-11T00:00:00.000Z
publishedAt: 2026-12-11T00:00:00.000Z
firstPublishedAt: 2026-12-11T00:00:00.000Z
contentType: trackArticle
productTeam: Localization
slugDE: datenformate
locale: de
trackId: 5PxyAgZrtiYlaYZBTlhJ2A
trackSlugDE: datenformate
---

Einheitlich formatierte Daten sorgen für eine klare, übersichtliche und barrierefreie Oberfläche. Die folgenden Regeln gelten für Deutsch in Deutschland (`de-DE`) und orientieren sich an DIN 5008 und am Duden.

> ℹ️ Zwischen Zahl und Einheit, Währung oder Prozentzeichen steht ein geschütztes Leerzeichen (Unicode U+00A0). So werden „12,50“ und „€“ nicht auf zwei Zeilen getrennt.

### Zahlen

Verwenden Sie den Punkt als Tausendertrennzeichen und das Komma als Dezimaltrennzeichen.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>1.230</li><li>9,5</li><li>1.234,56</li><li>37.809.009</li></ul> | <ul><li>1,230</li><li>9.5</li><li>1,234.56</li><li>37809009</li></ul> |

Setzen Sie keine Tausendertrennzeichen in Jahreszahlen, Postleitzahlen, IDs und Bestellnummern.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>2026</li><li>10115</li><li>Bestellung 1609750500056-01</li></ul> | <ul><li>2.026</li><li>10.115</li><li>Bestellung 1.609.750.500.056-01</li></ul> |

Verwenden Sie höchstens zwei Nachkommastellen. Zeigen Sie ganze Zahlen ohne Nachkommastellen an (Ausnahme: Preise im Checkout, siehe [Währung](#währung)).

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>9</li><li>1,53</li></ul> | <ul><li>9,0</li><li>1,533</li></ul> |

Stellen Sie leere Werte (null, 0 oder leer) in Tabellen mit einem Gedankenstrich (–) dar. Formulieren Sie im Fließtext einen Satz mit „Keine …“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Keine Produkte vorhanden</li><li>Budget-Gesamtausgaben: –</li><li>Umsatzanteil: –</li></ul> | <ul><li>0 Produkte vorhanden</li><li>Budget-Gesamtausgaben: Keine</li><li>Umsatzanteil: 0 %</li></ul> |

Kürzen Sie große Zahlen nur bei wenig Platz ab, zum Beispiel in Dashboards, und verwenden Sie dafür die deutschen Abkürzungen „Mio.“, „Mrd.“ und „Bio.“. Tausender schreiben Sie als volle Zahl aus. Verwenden Sie keine Kurzformen wie „23k“, „55m“, „3b“ oder „5MM“: Sie sind für viele Menschen schwer verständlich, und das englische „billion“ entspricht der deutschen „Milliarde“, nicht der „Billion“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>23.000</li><li>55 Mio.</li><li>3,4 Mio.</li><li>3 Mrd.</li></ul> | <ul><li>23k, 23K</li><li>55m, 55M</li><li>5MM EUR</li><li>3b, 3B</li></ul> |

Schreiben Sie Telefonnummern nach DIN 5008: Vorwahl und Rufnummer durch ein Leerzeichen getrennt, ohne Klammern und Schrägstriche. Im internationalen Format entfällt die erste Null der Vorwahl.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>030 12345678</li><li>030 12345-67 (mit Durchwahl)</li><li>+49 30 12345678</li></ul> | <ul><li>(030) 12345678</li><li>030/12345678</li><li>+49 (0)30 12345678</li><li>0049-30-12345678</li></ul> |

Verwenden Sie „%“ für einen Prozentwert (einen Anteil) und „Prozentpunkte“ für die Differenz zwischen zwei Prozentwerten. Setzen Sie zwischen Zahl und Prozentzeichen ein geschütztes Leerzeichen (DIN 5008). Verwenden Sie keine oder zwei Nachkommastellen.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>85 %</li><li>85,31 %</li><li>+0,56 Prozentpunkte gegenüber gestern</li><li>+0,56 PP gegenüber gestern (bei Platzmangel)</li></ul> | <ul><li>85%</li><li>85,315 %</li><li>+0,56 % gegenüber gestern (für eine Differenz)</li><li>0,56 p.p. vs. gestern</li></ul> |

### Ratenzahlung

Schreiben Sie bei Ratenzahlungen die Anzahl der Raten als Ziffer und das Wort „Raten“ aus. Wenn Sie den Ratenbetrag nennen, verwenden Sie „zu je“. Verwenden Sie nicht „x“ als Abkürzung für „Raten“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>In 3 Raten zahlen</li><li>3 Raten zu je 33,33 €</li><li>Bis zu 12 Raten</li></ul> | <ul><li>In 3x zahlen</li><li>3x 33,33 €</li><li>3 Raten à 33,33 €</li><li>Bis 12x</li></ul> |

Verwenden Sie für Staffelpreise „ab“ und die Mengeneinheit.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| 9,99 € ab 3 Stück | 9,99 € für 3 oder mehr Artikel |

### Währung

Stellen Sie das Währungssymbol oder den ISO-Code hinter den Betrag, getrennt durch ein geschütztes Leerzeichen. Verwenden Sie den ISO-Code, wenn Eindeutigkeit wichtig ist (zum Beispiel bei mehreren Währungen oder in Berichten). Verwenden Sie das Symbol, wenn die Lesbarkeit wichtiger ist, zum Beispiel in der Storefront.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>12,50 €</li><li>12,50 EUR</li><li>20.000 USD</li><li>32.540,63 CHF</li></ul> | <ul><li>€12,50</li><li>12,50€</li><li>€ 12,50 EUR</li><li>$20.000</li><li>20 Tsd. USD (in Preisen)</li></ul> |

Zeigen Sie Preise im Checkout und in Preislisten immer mit zwei Nachkommastellen an. In Beschreibungen und Meldungen können Sie bei ganzen Beträgen die Nachkommastellen weglassen.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Checkout: 55,90 €</li><li>Checkout: 100,00 €</li><li>Beschreibung: Gilt für Bestellungen ab 100 €.</li></ul> | <ul><li>Checkout: 55,9 €</li><li>Checkout: 100 €</li><li>Checkout: 100,– €</li><li>Beschreibung: Gilt für Bestellungen ab 100,00 Euro.</li></ul> |

Bei sehr kleinen Beträgen mit vielen Nachkommastellen (zum Beispiel Kosten pro Anfrage) gilt weiterhin das Komma als Dezimaltrennzeichen. Gliedern Sie die Nachkommastellen nicht.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| 0,006653 € | <ul><li>0.006653 €</li><li>0,006.653 €</li></ul> |

Setzen Sie das Plus- oder Minuszeichen ohne Leerzeichen direkt vor den Betrag. Verwenden Sie für negative Beträge das Minuszeichen (−) oder einen Gedankenstrich (–), nicht den Bindestrich.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>+45,00 €</li><li>−6,99 €</li></ul> | <ul><li>+ 45,00 €</li><li>- 6,99 €</li><li>6,99- €</li></ul> |

### Datum und Uhrzeit

Verwenden Sie die Reihenfolge Tag, Monat, Jahr. In der Kurzform trennen Punkte die Teile (TT.MM.JJJJ). In der Langform steht der Tag als Ordinalzahl mit Punkt, der Monat wird ausgeschrieben. Ein Wochentag steht vor dem Datum, gefolgt von einem Komma.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>24.11.2026</li><li>24. November 2026</li><li>Dienstag, 24. November 2026</li><li>Di., 24.11.2026</li></ul> | <ul><li>11/24/2026</li><li>24/11/2026</li><li>November 24, 2026</li><li>24. November, 2026</li><li>Dienstag 24.11.2026</li></ul> |

Verwenden Sie in Formularen, Datumsauswahlen und Tabellen das Format TT.MM.JJJJ mit führenden Nullen. Das ISO-Format (JJJJ-MM-TT) ist nur in technischen Kontexten wie APIs und Dateinamen zulässig.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>03.04.2026</li><li>Startdatum: 01.12.2026</li></ul> | <ul><li>3.4.26</li><li>04/03/2026</li><li>2026-04-03 (in der Oberfläche)</li></ul> |

Kürzen Sie Monatsnamen bei wenig Platz mit den ersten drei Buchstaben und einem Punkt ab. „März“, „Mai“, „Juni“ und „Juli“ werden nicht abgekürzt. Für September ist „Sept.“ üblich.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>22. Okt. 2026</li><li>3. Mai 2026</li><li>Jan., Feb., März, Apr., Mai, Juni, Juli, Aug., Sept., Okt., Nov., Dez.</li></ul> | <ul><li>22. Okt 2026</li><li>3. Mai. 2026</li><li>Jan, Feb, Mär, Mai.</li></ul> |

Kürzen Sie Wochentage mit zwei Buchstaben und einem Punkt ab. In Kalenderköpfen mit wenig Platz können Sie den Punkt weglassen.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Mo., Di., Mi., Do., Fr., Sa., So.</li><li>Kalenderkopf: Mo Di Mi Do Fr Sa So</li></ul> | <ul><li>Mon., Die., Mit.</li><li>M D M D F S S</li></ul> |

Verwenden Sie das 24-Stunden-Format mit Doppelpunkt. Im Fließtext steht „Uhr“ nach der Uhrzeit. In Feldern, Tabellen, Labels und Zeitauswahlen entfällt „Uhr“. Schreiben Sie die Stunde dort immer zweistellig mit führender Null (09:00), damit das 24-Stunden-Format eindeutig erkennbar ist. Bei vollen Stunden können Sie im Fließtext die Minuten weglassen.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Die Promotion beginnt um 14:30 Uhr.</li><li>Die Promotion beginnt um 14 Uhr.</li><li>Startzeit: 09:00</li><li>Endzeit: 18:00</li></ul> | <ul><li>Die Promotion beginnt um 2:30 PM.</li><li>Die Promotion beginnt um 14h30.</li><li>Die Promotion beginnt um 14.30 Uhr.</li><li>Startzeit: 9:00 Uhr</li><li>Endzeit: 6:00 PM</li></ul> |

Wenn ein Ereignis zu einer bestimmten Ortszeit stattfindet, nennen Sie die Stadt und die Zeitzone als UTC-Abweichung.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>10:30 Uhr Berlin (UTC+1)</li><li>10:30 Uhr São Paulo (UTC−3)</li></ul> | <ul><li>10:30 Uhr deutscher Zeit</li><li>10:30 São Paulo (GMT-3h)</li></ul> |

Verwenden Sie für Restzeiten und Dauern Ziffern mit den Abkürzungen „Std.“, „Min.“ und „Sek.“. Schreiben Sie „Tag“ und „Tage“ aus. Nennen Sie nur die Einheiten, die Sie brauchen.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>2 Std. 30 Min.</li><li>2 Tage 5 Std.</li><li>45 Min. 10 Sek.</li></ul> | <ul><li>150 Minuten</li><li>2d 5h</li><li>45m 10s</li><li>00:45:10</li></ul> |

Formulieren Sie vergangene Zeitpunkte (zum Beispiel „Erstellt“ oder „Letzte Änderung“) mit „vor“ und dem Dativ. Verwenden Sie die korrekte Singular- oder Pluralform statt Klammern.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Vor 1 Tag</li><li>Vor 3 Tagen</li><li>Vor 15 Minuten</li></ul> | <ul><li>Vor 3 Tag(en)</li><li>3 Tage her</li><li>3T</li></ul> |

### Maßeinheiten

Setzen Sie ein geschütztes Leerzeichen zwischen Zahl und Einheit. Verwenden Sie die offiziellen Einheitenzeichen. Einheitenzeichen haben keinen Plural und keinen Punkt.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>5 kg</li><li>30 cm</li><li>60 ml</li><li>3 m²</li><li>100 km/h</li></ul> | <ul><li>5kg</li><li>30 cm.</li><li>60 mls</li><li>3 qm</li><li>100 kmh</li></ul> |

Setzen Sie bei Preisen pro Einheit keine Leerzeichen vor oder nach dem Schrägstrich.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>2,99 €/m</li><li>5,50 €/kg</li><li>3,00 €/Stück</li></ul> | <ul><li>2,99 € / m</li><li>5,50 €/ kg</li><li>3,00 € pro St</li></ul> |

Schreiben Sie Mengenangaben mit Ziffern und Einheiten.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>5 m</li><li>15 cm</li></ul> | <ul><li>fünf Meter</li><li>fünfzehn Zentimeter</li></ul> |

Verwenden Sie für Entfernungen immer Kilometer oder Meter.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>10 km</li><li>0,5 km</li><li>800 m</li></ul> | <ul><li>6,21 mi</li><li>0,3 Meilen</li></ul> |

### Bereiche

Verwenden Sie für Bereiche den Halbgeviertstrich (–) als Bis-Strich. Stehen auf beiden Seiten nur Zahlen oder kurze Angaben, setzen Sie keine Leerzeichen. Enthalten die Angaben selbst Leerzeichen (zum Beispiel ausgeschriebene Daten), setzen Sie Leerzeichen vor und nach dem Strich. Kombinieren Sie den Strich nicht mit „von“ oder „bis“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>1–30 Suchergebnisse</li><li>1–4 kg</li><li>24.–28.11.2026</li><li>4. April – 6. Juni 2026</li><li>10115–14199</li><li>von 10 bis 20 Stück</li></ul> | <ul><li>1 - 30 Suchergebnisse</li><li>1kg-4kg</li><li>24-28.11.2026</li><li>4. April-6. Juni 2026</li><li>von 10–20 Stück</li></ul> |

> ℹ️ Der Halbgeviertstrich (–) ist länger als der Bindestrich (-) und kürzer als der Geviertstrich (—).

### Adressen

Eine deutsche Adresse besteht aus dem Empfänger, der Straße mit Hausnummer und der Zeile mit Postleitzahl und Ort. Die Hausnummer steht nach dem Straßennamen. Die Postleitzahl hat in Deutschland fünf Ziffern und steht ohne Komma vor dem Ort. Bei Sendungen ins Ausland steht das Land in Großbuchstaben in der letzten Zeile.

```
Max Mustermann
Musterstraße 12
10115 Berlin
```

Wenn die Adresse in einer Zeile stehen muss, trennen Sie die Straße und den Ort mit einem Komma.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Musterstraße 12, 10115 Berlin</li><li>Hauptstraße 5a, 80331 München</li></ul> | <ul><li>12 Musterstraße, Berlin 10115</li><li>Musterstraße 12, Berlin, 10115</li><li>Musterstraße 12, D-10115 Berlin</li></ul> |

Für Sonderfälle gelten die Vorgaben der [Deutschen Post](https://www.deutschepost.de). Für Adressen in anderen Ländern gelten die Vorgaben des jeweiligen nationalen Postdienstes. Österreich und die Schweiz verwenden vierstellige Postleitzahlen (1010 Wien, 8001 Zürich).

Verwenden Sie in Adressformularen das Label „Region“ für Bundesland, Kanton oder Staat. So funktioniert das Formular auch für Adressen in anderen Ländern. Verwenden Sie „Postleitzahl“ oder kurz „PLZ“, nie „ZIP-Code“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Region</li><li>Postleitzahl</li><li>PLZ</li></ul> | <ul><li>Bundesland, Staat, Kanton</li><li>ZIP-Code</li><li>Postcode</li></ul> |

Für einen ungefähren Standort können Sie die Postleitzahl, den Ort oder beides angeben. Die Postleitzahl steht dabei vor dem Ort, ohne Komma.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>10115</li><li>10115 Berlin</li><li>Berlin</li></ul> | <ul><li>Berlin, 10115</li><li>D-10115</li><li>Musterstraße</li></ul> |

### Ländernamen

Verwenden Sie die deutschen Kurzformen der Ländernamen (nach dem Länderverzeichnis des Auswärtigen Amts). Für Codes verwenden Sie ISO 3166-1 Alpha-2. Übersetzen Sie Länderlisten in Dropdowns vollständig.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Deutschland</li><li>Österreich</li><li>Vereinigtes Königreich</li><li>Tschechien</li><li>USA</li><li>DE, AT, CH</li></ul> | <ul><li>Germany</li><li>Austria</li><li>United Kingdom</li><li>Czech Republic</li><li>United States</li><li>GER, AUT, SUI</li></ul> |

### Sprachcodes

Kennzeichnen Sie Sprachen und Regionen (Locales) mit einem zweistelligen Sprachcode in Kleinbuchstaben, einem Bindestrich und einem zweistelligen Ländercode in Großbuchstaben. Das entspricht dem Standard [IETF BCP 47](https://www.rfc-editor.org/rfc/rfc5646). In der Oberfläche heißt das Feld „Sprache“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>de-DE</li><li>de-AT</li><li>de-CH</li></ul> | <ul><li>De-DE</li><li>DE</li><li>de_de</li></ul> |

### Zahlen im Fließtext

Schreiben Sie im Fließtext die Zahlen von eins bis zwölf aus. Verwenden Sie ab 13 Ziffern. Ausnahmen: Zahlen mit Einheit, Prozent- und Geldbeträge, Zahlen in Tabellen sowie unbestimmte Mengenangaben wie „tausend“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Dieser Filter überschreitet den maximalen Zeitraum von sechs Monaten.</li><li>Wenn Suchanfragen für einen Index häufig mehr als tausend Dokumente zurückgeben, …</li><li>Die Datei darf höchstens 5 MB groß sein.</li></ul> | <ul><li>Dieser Filter überschreitet den maximalen Zeitraum von 6 Monaten.</li><li>Wenn Suchanfragen für einen Index häufig mehr als 1.000 Dokumente zurückgeben, …</li><li>Die Datei darf höchstens fünf MB groß sein.</li></ul> |

Nennen Sie bei Uhrzeiten von Ereignissen die Stadt und die UTC-Abweichung. Ist das Ereignis an keinen Ort gebunden, nennen Sie nur die UTC-Abweichung.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Die Wartung ist für Montag, 14. April 2025, um 10:30 Uhr São Paulo (UTC−3) geplant.</li><li>Letzte Aktualisierung: 06:42 (UTC+1)</li></ul> | <ul><li>Die Wartung ist für Montag, 14. April 2025, um 10:30 Uhr Ortszeit geplant.</li><li>Letzte Aktualisierung: 6:42 a.m.</li><li>Letzte Aktualisierung: 6:42 Uhr</li></ul> |
