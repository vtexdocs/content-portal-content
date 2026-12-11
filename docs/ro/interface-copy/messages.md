---
title: 'Mesaje'
id: ui0006-ro
status: DRAFT
createdAt: 2026-12-11T00:00:00.000Z
updatedAt: 2026-12-11T00:00:00.000Z
publishedAt: 2026-12-11T00:00:00.000Z
firstPublishedAt: 2026-12-11T00:00:00.000Z
contentType: trackArticle
productTeam: Localization
slugRO: mesaje
locale: ro
trackId: 5PxyAgZrtiYlaYZBTlhJ2A
trackSlugRO: mesaje
---

Mesajele au cel mult două fraze. Ele informează despre starea sistemului și răspund la acțiunile persoanei. Apar mai ales în câmpurile formularelor, în alerte, în notificări (toast) și în stările goale.

## General

Fii cât mai scurt posibil, dar atât de clar cât e nevoie. Un mesaj are cel mult 240 de caractere. Româna este mai lungă decât engleza: prevede spațiul necesar.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Lista de prețuri nu a putut fi salvată din cauza unei erori tehnice.</li><li>Selectează cel puțin o opțiune.</li><li>Produsele nu au putut fi încărcate: fișierul CSV nu este valid.</li></ul> | <ul><li>A apărut o problemă neprevăzută în timpul salvării listei de prețuri. Cauzele pot fi diverse, de exemplu o defecțiune a serverului sau o eroare de rețea.</li><li>Cel puțin unul/una</li><li>Ceva nu a mers bine</li></ul> |

Nu folosi limbaj tehnic sau coduri de eroare.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| Factura nu a putut fi trimisă din cauza unei erori tehnice. | Eroarea 298dx9283 a împiedicat trimiterea facturii. |

Folosește întotdeauna aceeași structură pentru aceleași situații. Tabelul de mai jos prezintă modelele standard.

| Situație | Model | Exemplu |
| :---- | :---- | :---- |
| Succes | [Obiect] [participiu] | Promoție salvată |
| Eroare cu cauză | [Obiect] nu a putut fi [participiu]: [cauză]. | Produsele nu au putut fi încărcate: fișierul CSV nu este valid. |
| Eroare tehnică | [Obiect] nu a putut fi [participiu]. Încearcă din nou. | Modificările nu au putut fi salvate. Încearcă din nou. |
| Eroare necunoscută | A apărut o eroare. Încearcă din nou. | A apărut o eroare. Încearcă din nou. |
| Câmp obligatoriu | Completează acest câmp. | Completează acest câmp. |
| Valoare nevalidă | Introdu [valoarea așteptată]. / [Câmp] trebuie să… | Introdu o adresă de e-mail validă. |
| Confirmare | Sigur dorești să [verb] [obiect]? | Sigur dorești să ștergi această promoție? |
| Stare goală | Niciun/Nicio [obiect] găsit/găsită | Nicio comandă găsită |
| Încărcare | Se [verb]… | Se încarcă… |

Nu da vina pe persoană. Spune ce trebuie făcut, nu ce a greșit.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Promoția nu a putut fi salvată. Verifică datele și încearcă din nou.</li><li>Introdu o adresă de e-mail validă.</li><li>Verifică parola.</li></ul> | <ul><li>Ai introdus date greșite.</li><li>E-mail invalid!</li><li>Parola ta este greșită.</li></ul> |

Folosește un ton neutru și factual, fără exclamații și fără saluturi.

Nu începe un mesaj cu o interjecție sau o scuză („Ne pare rău”, „Hopa”), chiar dacă textul sursă în engleză o face. Spune problema, apoi soluția.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>A apărut o eroare. Încearcă din nou.</li><li>Colecția nu a putut fi actualizată. Încearcă din nou.</li><li>Vânzătorul nu a putut fi salvat. Încearcă din nou mai târziu.</li><li>Niciun articol găsit</li></ul> | <ul><li>Ne pare rău, dar se pare că a intervenit o eroare necunoscută.</li><li>Ne pare rău, a apărut o eroare în încercarea de a actualiza colecția. Încearcă din nou.</li><li>Ne pare rău, ceva nu a mers bine în timpul salvării acestui comerciant. Încearcă din nou mai târziu.</li><li>Ne pare rău, nu s-a găsit niciun articol</li></ul> |

Folosește „Te rugăm să…” **numai în mesajele de eroare care îi cer persoanei să rezolve problema** făcând ceva diferit. Nu-l folosi în erorile de câmp, în instrucțiuni, în mesajele de încărcare și nici cu „Încearcă din nou”. Nu folosi niciodată „vă rugăm”.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Plata a fost refuzată. Te rugăm să folosești altă metodă de plată.</li><li>Marca nu este validă. Te rugăm să selectezi altă marcă sau să verifici maparea mărcilor.</li><li>Selectează cel puțin o metodă de plată.</li><li>Importul nu a reușit. Încearcă din nou.</li><li>Se procesează…</li></ul> | <ul><li>Plata a fost refuzată. Vă rugăm să utilizați altă metodă de plată.</li><li>Brand is invalid. Please select another brand.</li><li>Te rugăm să selectezi cel puțin o metodă de plată</li><li>Ceva nu a mers bine la import. Te rugăm să încerci din nou.</li><li>În procesare. Te rugăm să aștepți...</li></ul> |

Când un mesaj se adresează direct persoanei, folosește „tu”. Evită formele cu gen (vezi [Limbaj incluziv](https://contentguide.vtex.com/ro/docs/guides/inclusive-language)).

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Folosești noua experiență a acestei aplicații. Poți reveni oricând la versiunea anterioară.</li><li>Dorești să salvezi modificările înainte de a părăsi pagina?</li><li>Te redirecționăm pentru a finaliza plata.</li></ul> | <ul><li>Folosiți noua experiență a acestei aplicații. Dacă este necesar, puteți accesa versiunea anterioară [aici].</li><li>Doriți să salvați modificările înainte de a ieși?</li><li>Veți fi redirecționat pentru a finaliza plata.</li></ul> |

Când VTEX vorbește despre sine, folosește „noi”.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| Am actualizat setările de plată. | VTEX a actualizat setările de plată. |

Punctul final urmează textul sursă (vezi [Punctuație](https://contentguide.vtex.com/ro/docs/grammar/punctuation)). Nu folosi semnul exclamării.

## Specific

### Erori în câmpurile formularelor

Începe erorile de câmp cu acțiunea de făcut, la imperativ. Pentru o eroare de validare, poți descrie și condiția pe care trebuie să o îndeplinească valoarea.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Completează acest câmp.</li><li>Introdu o adresă de e-mail validă.</li><li>Introdu un cod poștal valid, din 6 cifre.</li><li>Selectează cel puțin o opțiune.</li><li>Selectează un canal de vânzări.</li><li>Valoarea „Până la” trebuie să fie mai mare decât valoarea „De la”.</li></ul> | <ul><li>Necesar</li><li>E-mail invalid</li><li>Introduceți un cod poștal valid (ex: 06600)</li><li>Cel puțin unul/una</li><li>Selectează o politică comercială</li><li>TO value must be greater than FROM</li></ul> |

### Mesaje de eroare

Spune ce s-a întâmplat, apoi ce poate face persoana. Pentru o eroare cu cauză necunoscută, folosește „A apărut o eroare.”, niciodată „Ceva nu a mers bine” sau „A intervenit o eroare”.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Modificarea nu a putut fi finalizată. Încearcă din nou.</li><li>Raportul nu a putut fi descărcat. Încearcă din nou.</li><li>Setările de preț nu au putut fi încărcate. Încearcă din nou mai târziu.</li></ul> | <ul><li>Nu a fost posibilă finalizarea modificării. Te rugăm să încerci din nou.</li><li>Descărcarea raportului a eșuat.</li><li>A intervenit o eroare în încărcarea setărilor prețului</li></ul> |

Pentru a cere o nouă încercare, scrie **„Încearcă din nou.”** în mesaj și **„Încearcă din nou”** pe buton.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Mesaj: Modificările nu au putut fi salvate. Încearcă din nou.</li><li>Mesaj: Tranzacția a fost refuzată. Încearcă din nou mai târziu.</li><li>Buton: Încearcă din nou</li></ul> | <ul><li>Mesaj: Modificările nu au putut fi salvate. Te rugăm să încerci din nou.</li><li>Mesaj: Tranzacție refuzată. Vă rugăm să reîncercați mai târziu.</li><li>Buton: Reîncercați</li></ul> |

### Mesaje de succes

Mesajele de succes sunt scurte: numele obiectului urmat de participiu, acordat cu obiectul. Nu adăuga „cu succes”, pronume sau semne de exclamare.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Promoție salvată</li><li>Modificări salvate</li><li>Raport descărcat</li><li>Cheie ștearsă</li><li>Politică de expediere ștearsă</li><li>Comandă anulată</li></ul> | <ul><li>Promoție salvată cu succes</li><li>Modificările tale au fost salvate</li><li>Raport descărcat cu succes</li><li>Cheie ștearsă cu succes</li><li>Politica de livrare a fost ștearsă cu succes</li><li>Comandă anulată!</li></ul> |

### Ferestre de confirmare

Pune întrebarea cu **„Sigur dorești să…?”**. Aici „sigur” este adverb și nu se acordă, așa că formula este aceeași pentru toți. Nu folosi „Ești sigur că dorești să…?”, care are gen (sigur/sigură). Dacă acțiunea este ireversibilă, spune mai întâi consecința, apoi pune întrebarea.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Sigur dorești să ștergi această campanie?</li><li>Sigur dorești să arhivezi acest cupon?</li><li>Sigur dorești să anulezi această factură?</li><li>Această acțiune nu poate fi anulată. Sigur dorești să ștergi acest criteriu?</li></ul> | <ul><li>Ești sigur că dorești să ștergi această campanie?</li><li>Vrei să arhivezi acest cupon?</li><li>Ești sigur/ă că dorești să anulezi această factură?</li><li>Această acțiune nu poate fi anulată. Ești sigur că vrei să ștergi acest criteriu?</li></ul> |

Butonul de confirmare repetă verbul din întrebare.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Întrebare: Sigur dorești să ștergi această promoție?</li><li>Butoane: Șterge, Anulează</li></ul> | <ul><li>Întrebare: Sigur dorești să ștergi această promoție?</li><li>Butoane: Da, Nu</li></ul> |

### Stări goale

În stările goale, folosește **„Niciun… găsit”** pentru substantivele masculine și neutre și **„Nicio… găsită”** pentru cele feminine, cu substantivul la singular. Dacă se poate, propune o acțiune într-o a doua frază.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Niciun rezultat găsit</li><li>Nicio comandă găsită</li><li>Niciun SKU găsit</li><li>Niciun rezultat găsit pentru „{searchValue}”. Verifică ortografia sau încearcă alt termen.</li><li>Nicio ofertă găsită. Selectează o foaie de calcul care conține oferte.</li></ul> | <ul><li>Nu s-au găsit rezultate</li><li>Nicio comandă găsit</li><li>Niciun SKU!</li><li>Nu a fost găsit niciun rezultat pentru căutarea ta</li><li>Niciun anunț găsit</li></ul> |

Dacă o stare goală are consecințe, explică-le pe scurt și indică acțiunea următoare.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| Nicio regulă de autorizare găsită. Modificările de preț făcute de operatori sunt aprobate automat. Creează o regulă pentru a controla acest proces. | Nu ai reguli de autorizare. Așadar, dacă ai activat acest serviciu, toate cazurile de reducere manuală vor fi aprobate automat. Sau vor fi respinse automat. |

### Încărcare și progres

Pentru o încărcare sau o acțiune în curs, folosește **„Se” + verbul la prezent**, urmat de punctele de suspensie (caracterul unic …, lipit de cuvânt). Nu adăuga „în curs” sau „te rugăm să aștepți”.

| Corect ✅ | Greșit ❌ |
| :---- | :---- |
| <ul><li>Se încarcă…</li><li>Se salvează…</li><li>Se încarcă cupoanele…</li><li>Se creează organizația…</li></ul> | <ul><li>Încărcare…</li><li>Se încarcă...</li><li>Încărcare cupoane în curs...</li><li>Loading</li></ul> |
