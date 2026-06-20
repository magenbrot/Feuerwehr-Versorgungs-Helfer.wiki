# Benutzerhandbuch: Feuerwehr-Versorgungs-Helfer (CHRIS) 🚒🥛🍔

Willkommen beim Benutzerhandbuch für den **Feuerwehr-Versorgungs-Helfer** (auch bekannt als **CHRIS** – *Cleveres Hilfssystem zur Rückverfolgung von Internverpflegung und Strichlisten*). 

Dieses System ermöglicht es Mitgliedern der Freiwilligen Feuerwehr Werdau und des Feuerwehrverein Werdau e.V., Getränke und Mahlzeiten digital über Strichlisten zu erfassen und abzurechnen.

---

## Inhaltsverzeichnis
1. [Registrierung & Anmeldung](#1-registrierung--anmeldung)
2. [Sicherheit & Passwort-Richtlinien](#2-sicherheit--passwort-richtlinien)
3. [Die E-Mail-Adresse: Zweck & Nutzen](#3-die-e-mail-adresse-zweck--nutzen)
4. [Guthaben aufladen (Zahlungsmöglichkeiten)](#4-guthaben-aufladen-zahlungsmöglichkeiten)
5. [Getränke und Verpflegung buchen (Terminals)](#5-getränke-und-verpflegung-buchen-terminals)
6. [Datenschutz & Betroffenenrechte](#6-datenschutz--betroffenenrechte)

---

## 1. Registrierung & Anmeldung

Um das System nutzen zu können, benötigst du ein Benutzerkonto.

### Registrierungsprozess (Self-Register)
1. Rufe die Web-Oberfläche der Anwendung in deinem Browser auf (die genaue Adresse erhältst du von den Verantwortlichen, z. B. intern im Feuerwehr-Netzwerk).
2. Klicke auf der Login-Seite auf **Registrieren**.
3. Trage deinen **Vornamen**, **Nachnamen** und eine gültige **E-Mail-Adresse** ein.
4. Vergebe ein sicheres Passwort (siehe [Passwort-Richtlinien](#2-sicherheit--passwort-richtlinien)).
5. Nach Absenden des Formulars wird dein Account erstellt. 
   * *Hinweis:* Ein Administrator muss deinen Account freigeben und dir einen persönlichen **Benutzer-Code** zuweisen bzw. generieren, bevor du Buchungen an den Terminals vornehmen kannst.

### Anmeldung im Web-Portal
Sobald dein Account freigegeben ist, kannst du dich mit deiner E-Mail-Adresse (oder deiner Benutzerkennung) und deinem Passwort im Web-Portal anmelden. Dort siehst du:
* Deinen aktuellen Guthabenstand.
* Deinen persönlichen QR-Code für Buchungen.
* Eine Übersicht über alle getätigten Buchungen und Einzahlungen (Historie).
* Deine hinterlegten NFC-Transponder.

---

## 2. Sicherheit & Passwort-Richtlinien

Da über das System finanzielle Guthaben verwaltet werden, ist der Schutz deines Benutzerkontos wichtig.

* **Mindestlänge**: Dein Passwort muss mindestens **8 Zeichen** lang sein.
* **Empfehlung**: Verwende eine Kombination aus Groß- und Kleinbuchstaben, Zahlen und Sonderzeichen. Vermeide leicht zu erratende Passwörter (wie deinen Namen oder dein Geburtsdatum).
* **Verschlüsselung**: Dein Passwort wird nach dem modernsten Standard (*scrypt*-Verfahren) stark gehasht in der Datenbank abgespeichert. Niemand (auch kein Administrator) kann dein Passwort im Klartext einsehen.

---

## 3. Die E-Mail-Adresse: Zweck & Nutzen

Die Angabe deiner E-Mail-Adresse im Profil ist optional, wird jedoch dringend empfohlen. Sie dient ausschließlich folgenden Zwecken:

1. **Passwort-Wiederherstellung ("Passwort vergessen")**:
   Solltest du dein Passwort einmal vergessen haben, kannst du auf der Login-Seite einen Link zur Passwort-Zurücksetzung anfordern. Dies funktioniert aus Sicherheitsgründen nur, wenn eine E-Mail-Adresse in deinem Profil hinterlegt ist.
2. **Benachrichtigung bei Transaktionen**:
   Du erhältst auf Wunsch eine E-Mail-Benachrichtigung, sobald an einem Terminal ein "Strich gemacht" (eine Buchung durchgeführt) wurde. Die Mail enthält auch die Info, an welchem Terminal gebucht wurde (z. B. "Kasse Theke").
3. **Warnung bei niedrigem Kontostand**:
   Erreicht dein Guthaben den Wert von `0,00 €` oder stößt an das vom Administrator festgelegte Systemlimit (Verzehrgrenze), wirst du automatisch per E-Mail informiert, damit du dein Konto rechtzeitig aufladen kannst.
4. **Information bei Datenschutzänderungen**:
   Änderungen an der Datenschutzerklärung werden dir per E-Mail mitgeteilt.

Deine E-Mail-Einwilligung kann jederzeit direkt in den Profileinstellungen oder per Nachricht an den Vorstand widerrufen werden.

---

## 4. Guthaben aufladen (Zahlungsmöglichkeiten)

Der Feuerwehr-Versorgungs-Helfer arbeitet auf Guthabenbasis (Prepaid). Du musst dein Konto vorab aufladen, um Verpflegung abbuchen zu können. Folgende Wege stehen zur Verfügung:

1. **Persönliche Barzahlung**:
   Du kannst Bargeld direkt bei einem der Verantwortlichen (z. B. Vereinsvorstand oder Abteilungsleiter Verpflegung) einzahlen. Das Guthaben wird dir sofort gutgeschrieben.
2. **Persönliche Zahlung per Bankkarte**:
   Bei den Verantwortlichen vor Ort ist auch eine Einzahlung mittels EC-Karte/Bankkarte über ein entsprechendes Terminal möglich.
3. **SEPA-Lastschriftverfahren**:
   Alternativ kannst du dem Feuerwehrverein ein SEPA-Lastschriftmandat erteilen. Der Einzug offener Beträge bzw. die regelmäßige Aufladung erfolgt dann bequem und bargeldlos über dein Bankkonto. Wende dich hierfür an die Verantwortlichen, um das entsprechende Mandatsformular auszufüllen.

---

## 5. Getränke und Verpflegung buchen (Terminals)

An den Verpflegungsstationen (z. B. Getränkekühlschrank, Theke) stehen Lese-Terminals bereit. Du hast zwei Möglichkeiten, kontaktlos zu buchen:

### Buchung per QR-Code
1. Logge dich auf deinem Smartphone im Web-Portal ein, um deinen persönlichen QR-Code anzuzeigen (oder drucke dir diesen aus).
2. Halte den QR-Code vor die Kamera des Terminals.
3. Das Terminal liest den Code, bucht den Standardbetrag ab und gibt ein akustisches sowie visuelles Feedback.

### Buchung per NFC-Token (Transponder)
Du kannst einen beliebigen NFC-Chip (z. B. deinen Feuerwehr-Zugangsschlüssel, einen RFID-Schlüsselanhänger oder die NFC-Schnittstelle deines Smartphones) als Buchungsmedium hinterlegen.
1. **Registrierung des Tokens**: Halte einen neuen Transponder an das Terminal. Das System erkennt, dass dieser nicht zugeordnet ist. Die Administratoren werden automatisch per E-Mail benachrichtigt und können diesen Token in der Verwaltung deinem Account zuweisen.
2. **Buchen**: Sobald der Token verknüpft ist, reicht ein kurzes Auflegen des Tokens auf den NFC-Leser des Terminals, um eine Buchung durchzuführen.
3. **Schutz vor Doppelbuchungen**: Nach einer erfolgreichen Buchung ist der Token für eine kurze Zeit (standardmäßig 3 Sekunden) für weitere Buchungen gesperrt, um versehentliche Mehrfachbuchungen zu verhindern.

---

## 6. Datenschutz & Betroffenenrechte

Der Schutz deiner persönlichen Daten ist uns ein großes Anliegen. Das Abrechnungssystem wird nach den Vorgaben der DSGVO (Art. 6 Abs. 1 lit. b, f und bei freiwilligen Angaben lit. a) betrieben.

* **Verantwortlicher**:
  Feuerwehrverein Werdau e.V.
  Sankt-Florian-Straße 1
  08412 Werdau
  E-Mail: [wda.ffw.verein@gmx.de](mailto:wda.ffw.verein@gmx.de)
* **Technische Infrastruktur & Speicherung**:
  Die Daten werden sicher im Rechenzentrum „noris RZ München Ost“ auf Servern der Firma OVTec gespeichert. Backups werden regelmäßig verschlüsselt erstellt. Passwörter sind über das *scrypt*-Verfahren geschützt und nicht lesbar.
* **Speicherdauer**:
  Buchungsdaten (inklusive des genutzten Standorts des Scanners) werden aus Gründen der Nachvollziehbarkeit und Kassenprüfung bis zum **31. März des Folgejahres** gespeichert und anschließend automatisch gelöscht.
* **Deine Rechte**:
  Du hast jederzeit das Recht auf **Auskunft**, **Berichtigung**, **Einschränkung** oder **Löschung** deiner Daten (sofern keine offenen Forderungen bestehen). Freiwillige Einwilligungen (NFC-Token, E-Mail-Benachrichtigungen) kannst du jederzeit im Web-Portal oder formlos per E-Mail an [wda.ffw.verein@gmx.de](mailto:wda.ffw.verein@gmx.de) widerrufen.