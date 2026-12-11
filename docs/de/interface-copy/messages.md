---
title: 'Meldungen'
id: ui0006-de
status: DRAFT
createdAt: 2026-12-11T00:00:00.000Z
updatedAt: 2026-12-11T00:00:00.000Z
publishedAt: 2026-12-11T00:00:00.000Z
firstPublishedAt: 2026-12-11T00:00:00.000Z
contentType: trackArticle
productTeam: Localization
slugDE: meldungen
locale: de
trackId: 5PxyAgZrtiYlaYZBTlhJ2A
trackSlugDE: meldungen
---

Meldungen bestehen aus höchstens zwei Sätzen. Sie informieren über den aktuellen Zustand des Systems und geben Rückmeldung auf Aktionen. Sie stehen vor allem in Eingabefeldern, Hinweisen (Alerts), Toasts und leeren Zuständen.

## Allgemein

Formulieren Sie so kurz wie möglich, aber so eindeutig wie nötig. Eine Meldung hat höchstens 240 Zeichen. Deutsche Texte sind länger als englische, planen Sie den Platz entsprechend.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Preisliste konnte aufgrund eines technischen Fehlers nicht gespeichert werden</li><li>Wählen Sie mindestens eine Option aus</li><li>Produkte konnten nicht importiert werden, da die CSV-Datei ungültig ist</li></ul> | <ul><li>Beim Speichern der Preisliste ist ein unerwartetes Problem aufgetreten. Dafür kann es mehrere Gründe geben, zum Beispiel Serverausfälle oder Netzwerkfehler.</li><li>Mindestens eine auswählen</li><li>Etwas ist schiefgelaufen</li></ul> |

Verwenden Sie keine technische Sprache und keine Fehlercodes.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| Rechnung konnte aufgrund eines technischen Fehlers nicht gesendet werden | Fehler 298dx9283 hat das Senden der Rechnung verhindert |

Verwenden Sie für gleiche Situationen immer dieselbe Satzstruktur. Die folgende Tabelle zeigt die Standardmuster.

| Situation | Muster | Beispiel |
| :---- | :---- | :---- |
| Erfolg | [Objekt] erfolgreich [Partizip] | Regel erfolgreich gespeichert |
| Fehler mit Ursache | [Objekt] konnte nicht [Partizip] werden, da … | Produkte konnten nicht importiert werden, da die CSV-Datei ungültig ist |
| Technischer Fehler | [Objekt] konnte aufgrund eines technischen Fehlers nicht [Partizip] werden | Rechnung konnte aufgrund eines technischen Fehlers nicht gesendet werden |
| Pflichtfeld | Füllen Sie dieses Feld aus | Füllen Sie dieses Feld aus |
| Ungültiger Wert | [Feld] muss … sein / darf nicht … sein | BIS-Wert muss größer als VON-Wert sein |
| Leerer Zustand (noch nichts angelegt) | Keine [Objekte] vorhanden | Keine Banner vorhanden |
| Leerer Zustand (Suche oder Filter ohne Treffer) | Keine [Objekte] gefunden | Keine Zielgruppen gefunden |

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Kollektion erfolgreich exportiert</li><li>Preisliste konnte aufgrund eines technischen Fehlers nicht gespeichert werden</li><li>Füllen Sie dieses Feld aus</li><li>Aktivieren Sie diese Option</li><li>Wählen Sie mindestens eine Option aus</li></ul> | <ul><li>Die Kollektion wurde mit Erfolg exportiert.</li><li>Ein technisches Problem hat das Speichern der Preisliste verhindert</li><li>Dieses Feld ist erforderlich</li><li>Diese Option muss angehakt werden</li><li>Es muss mindestens eine Option ausgewählt sein</li></ul> |

Formulieren Sie Erfolgs- und Statusmeldungen ohne Personal- und Possessivpronomen. Die verkürzte Form mit Partizip ist im Deutschen natürlich und kurz.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Konto erfolgreich erstellt</li><li>Regel erfolgreich gespeichert</li></ul> | <ul><li>Ihr Konto wurde erfolgreich erstellt</li><li>Wir haben Ihre Regel gespeichert</li></ul> |

Wenn eine Meldung die Person direkt anspricht, verwenden Sie „Sie“. Verwenden Sie nie „du“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Sie nutzen jetzt das neue Design dieser Anwendung. Sie können jederzeit zur vorherigen Version zurückkehren.</li><li>Wählen Sie einen Vertriebskanal aus</li></ul> | <ul><li>Sie nutzen jetzt die neue Erfahrung dieser Anwendung. Bei Bedarf können Sie auf die vorherige Version zugreifen [Hier] .</li><li>Wähle einen Vertriebskanal aus</li></ul> |

Geben Sie der Person keine Schuld. Beschreiben Sie, was zu tun ist, nicht, was sie falsch gemacht hat.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Überprüfen Sie das Passwort</li><li>Geben Sie eine gültige E-Mail-Adresse ein</li></ul> | <ul><li>Sie haben ein falsches Passwort eingegeben.</li><li>Ihre E-Mail-Adresse ist falsch</li></ul> |

Verwenden Sie einen sachlichen und neutralen Ton. Verzichten Sie auf Ausrufe, Ausrufezeichen und Begrüßungen. Verwenden Sie „Bitte“ nur, wenn sich eine Fehlermeldung für ein Problem auf VTEX-Seite entschuldigt.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Rechnung konnte aufgrund eines technischen Fehlers nicht gesendet werden</li><li>Konto erfolgreich erstellt</li><li>Melden Sie sich im VTEX-Adminbereich an</li><li>Geben Sie diese Information ein</li><li>Der Dienst ist vorübergehend nicht verfügbar. Bitte versuchen Sie es später erneut.</li></ul> | <ul><li>Hoppla, da ist etwas schiefgelaufen und die Rechnung konnte nicht gesendet werden</li><li>Konto erfolgreich erstellt!</li><li>Hallo! Melden Sie sich im VTEX-Adminbereich an</li><li>Bitte geben Sie diese Information ein</li><li>Leider ist das Passwort falsch</li></ul> |

Verwenden Sie den Verbalstil statt des Nominalstils. Verben machen Meldungen kürzer und leichter verständlich.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Produkte konnten nicht importiert werden</li><li>Start- und Endzeitpunkt dürfen nicht gleich sein</li></ul> | <ul><li>Durchführung des Imports der Produkte nicht möglich</li><li>Gleichheit von Start- und Endzeitpunkt nicht zulässig</li></ul> |

Setzen Sie einen Punkt, wenn die Meldung aus mehr als einem Satz besteht. Eine einzelne kurze Meldung endet ohne Punkt.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Der Shop wird live bearbeitet. Änderungen werden sofort wirksam.</li><li>Datei konnte nicht verarbeitet werden, da sie größer als 10 MB ist</li><li>Kollektion erfolgreich gelöscht</li><li>Überprüfen Sie das Passwort</li><li>Laden Sie ein Bild mit höchstens 5 MB hoch</li></ul> | <ul><li>Der Shop wird live bearbeitet und Änderungen werden sofort wirksam</li><li>Entschuldigung, Ihre Datei ist zu groß. Um Fehler zu vermeiden, verwenden Sie Dateien unter 10 MB.</li><li>Kollektion erfolgreich gelöscht!</li><li>Das Passwort ist falsch, versuchen Sie es erneut.</li><li>Diese Datei ist zu groß, bitte laden Sie ein Bild mit maximal 5MB hoch.</li></ul> |

Verwenden Sie die deutsche Satzschreibung: Nur das erste Wort und Substantive werden großgeschrieben. Produktnamen behalten ihre Originalschreibung.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Kollektion erfolgreich exportiert</li><li>Indexer von Intelligent Search wird benachrichtigt</li></ul> | <ul><li>Kollektion Erfolgreich Exportiert</li><li>Indexer von intelligent search wird benachrichtigt</li></ul> |

## Spezifisch

### Fehler in Formularfeldern

Beginnen Sie Fehlermeldungen in Formularfeldern mit einem Imperativ mit „Sie“. Bei Validierungsfehlern können Sie auch beschreiben, welche Bedingung der Wert erfüllen muss.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Füllen Sie dieses Feld aus</li><li>Aktivieren Sie diese Option</li><li>Wählen Sie mindestens eine Option aus</li><li>Wählen Sie einen Vertriebskanal aus</li><li>BIS-Wert muss größer als VON-Wert sein</li><li>URL darf nicht leer sein</li></ul> | <ul><li>Dieses Feld ist erforderlich</li><li>Diese Option muss aktiviert werden</li><li>Mindestens eine Option muss ausgewählt sein</li><li>Wählen Sie eine Handelspolitik</li><li>TO value must be greater than FROM</li><li>Ungültig</li></ul> |

### Bestätigungsdialoge

In Dialogen, die eine Aktion bestätigen, können Sie „Sie“ und ein Fragezeichen verwenden. Nennen Sie zuerst die Folge und stellen Sie dann die Frage. Formulieren Sie die Frage mit „Möchten Sie … wirklich …?“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Diese Aktion kann nicht rückgängig gemacht werden. Möchten Sie dieses Produkt wirklich löschen?</li><li>Möchten Sie diese Regel wirklich speichern?</li></ul> | <ul><li>Möchten Sie dieses Produkt löschen? Das kann nicht rückgängig gemacht werden.</li><li>Sind Sie sicher, die Regel speichern zu wollen?</li></ul> |

### Erfolgsmeldungen

Stellen Sie „erfolgreich“ vor das Partizip am Satzende. Verwenden Sie keine vollständigen Passivsätze mit „wurde“.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Bestellung erfolgreich aufgegeben</li><li>Kollektion erfolgreich exportiert</li><li>Regel erfolgreich gespeichert</li></ul> | <ul><li>Ihre Bestellung wurde erfolgreich aufgegeben</li><li>Die Kollektion wurde erfolgreich exportiert.</li><li>Rules Saved Successfully</li></ul> |

### Leere Zustände

Verwenden Sie für leere Listen das Muster „Keine … vorhanden“, wenn noch nichts angelegt wurde. Verwenden Sie „Keine … gefunden“, wenn eine Suche oder ein Filter keine Ergebnisse liefert. Verwenden Sie nach „Keine“ den Plural. Den Singular verwenden Sie nur, wenn es nur ein einziges Element geben kann („Kein Hauptkriterium festgelegt“). Bei Suchen und Filtern können Sie auch das allgemeine „Keine Ergebnisse“ verwenden. So vermeiden Sie Grammatikprobleme, zum Beispiel wenn der Objekttyp wechselt. Wenn sinnvoll, fordern Sie im zweiten Satz zur ersten Aktion auf.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| <ul><li>Keine Banner vorhanden</li><li>Keine Medien vorhanden. Laden Sie die ersten Medien hoch.</li><li>Keine Bewertungen gefunden</li><li>Keine Zielgruppen gefunden</li><li>Keine Ergebnisse</li><li>Kein Hauptkriterium festgelegt</li></ul> | <ul><li>No items created</li><li>You don't have any images. Add your first image</li><li>Es sind keine Bewertungen anhängig</li><li>Kein Zielpublikum gefunden</li><li>Es gibt nichts, was angezeigt werden könnte</li></ul> |

Wenn ein leerer Zustand Folgen hat, erklären Sie sie kurz und nennen Sie die nächste Aktion.

| Richtig ✅ | Falsch ❌ |
| :---- | :---- |
| Sie haben keine Autorisierungsregeln. Preisanpassungen durch Telesales-Mitarbeitende oder Administratoren werden daher automatisch genehmigt. Erstellen Sie die erste Regel, um den Prozess zu steuern. | Sie haben keine Autorisierungsregeln. Wenn Sie also diesen Dienst aktiviert haben, werden alle manuellen Rabattfälle automatisch genehmigt. Oder, sie werden automatisch abgelehnt. |
