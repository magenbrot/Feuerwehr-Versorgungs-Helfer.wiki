## Willkommen im Wiki zum Feuerwehr-Versorgungs-Helfer (FVH)!

Der FVH ist eine digitale Strichliste z.B. für Getränke und Mahlzeiten, Entstanden für den Gebrauch in unserer Feuerwehr.

Funktionen:
* Striche auf der virtuellen Liste machen via
  * NFC-Token, z.B. das Handy, ein Tür-Chip oder auch ein RFID-Tag
  * QR-Codes, die als Bild auf dem Handy gespeichert oder ausgedruckt sind
* Webinterface zur Verwaltung
  * neue Benutzer anlegen und deren NFC-Token registrieren
  * ein systemweites Limit hinterlegen, ab dem ein Benutzer nichts mehr buchen kann
  * eine Einstellung wie viel Guthaben beim Scannen abgezogen wird
  * API-Benutzer und API-Keys verwalten
  * Self-Register von Benutzern
  * "Passwort vergessen"-Funktion (nur für Benutzer, die eine Emailadresse hinterlegt haben)
* Emailbenachrichtigungen bei
  * Ausführung einer Transaktion (Strich gemacht) und an welchem Client
  * wenn das Guthaben 0 erreicht
  * wenn das vom Administrator festgelegte Systemlimit erreicht wurde
* API Application Programming Interface
  * die server-seitige Schnittstelle um die Clients für NFC/RFID- und QR-Code-Reader anzubinden