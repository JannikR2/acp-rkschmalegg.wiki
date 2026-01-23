# Welcome to the acp-rkschmalegg wiki!

# Vereinsmanager rk-schmalegg

# Vision Board:
[rkschmalegg_The_Product_Vision_Board-acp - Vereinsmanager (Event_Arbeitstunden)_Anika_Jannik.pdf](https://github.com/user-attachments/files/23821463/rkschmalegg_The_Product_Vision_Board-acp.-.Vereinsmanager.Event_Arbeitstunden._Anika_Jannik.pdf)
### Persona
Persona 1: „Der überlastete Vorstand“ (Thomas, 52): organisiert die Vereinsverwaltung mit Excel/Papier/E-Mail, hat hohen manuellen Aufwand und wünscht sich eine zentrale Lösung, bei der er Stundenlisten nur noch prüfen und verteilen (teilen/drucken) muss. 

Persona 2: „Das engagierte Mitglied“ (Laura, 23): erledigt alles gern am Smartphone, möchte sich schnell digital für Events/Zeit-Slots anmelden, um anschließend auf einen Blick zu sehen, wo sie angemeldet ist und zu welchen Terminen – ohne Papier und Rückfragen.

# Zeitmanagement
##  Stundenmanagement

| Teammitglied | Geplante Stunden (40h) | Verbrauchte Stunden | Verfügbar | Kommentar |
|--------------|-------------------------|----------------------|-----------|-----------|
| Anika        | 40h                     |          39h         |    1h     |           |
| Jannik       | 40h                     |          39h         |    1h     |           |
| **Gesamt**   | **80h**                 |                      |           |           |

# Anforderungserhebung und Reviews

## Umfrage im Verein
Ergebnisse/Unterlagen zur Vereinsumfrage:
[Aufbau und Ergebnisse der Umfrage.pdf](https://github.com/user-attachments/files/24509039/Aufbau.und.Ergebnisse.der.Umfrage.pdf)


## Erste Vorstands-Review: Aktueller Stand & Anforderungs-Priorisierung
Im Austausch mit einem Vorstandsmitglied wurde der erste, aktuelle Stand vorgestellt und gemeinsam geprüft, ob die Anforderungen korrekt priorisiert sind und ob wichtige Punkte fehlen oder ergänzt werden müssen.

[Neue Anforderungen nach erster Absprache mit Vorstand.pdf](https://github.com/user-attachments/files/24409156/Neue.Anforderungen.nach.erster.Absprache.mit.Vorstand.pdf)

## Zweite Vorstands-Review: Aktueller Stand & Anforderungs-Priorisierung

Nach Inkrement 1 wurde erneut ein Review mit dem Vorstand durchgeführt; dabei wurde festgestellt, dass die für Inkrement 2 geplanten User Stories mit den Anforderungen und Vorstellungen der Vorstandschaft übereinstimmen.

## Drittes Vorstands-Review: Erweiterungen & neue Anforderungen

Im dritten Austausch mit dem Vorstand wurde der aktuelle Stand besprochen und es wurden weitere Anforderungen ergänzt: Die Idee, Kategorien innerhalb eines Events für Timeslots einzuführen, wurde vorgeschlagen und vom Vorstand sehr positiv aufgenommen, da dadurch mehr Struktur und Übersichtlichkeit entsteht. Zusätzlich wurde das Thema Zeitbetrug angesprochen, weshalb eine neue User Story zur Änderungssperre nach Eventende für die weiteren Inkremente aufgenommen wurde.

# User Stories

## Epic 1: Mitgliederverwaltung

| User Story | Beschreibung | Inkrement | Status |
|-----------|--------------|-----------|--------|
| **1.1 – Mitgliederübersicht** | Als Admin/Vorstand möchte ich eine Liste aller Mitglieder sehen, damit ich Änderungen schnell überblicken kann. | 1 | DONE |
| **1.2 – Gesamtstunden pro Mitglied** | Als Admin/Vorstand möchte ich die Gesamtzahl der geleisteten/geplanten Stunden je Mitglied sehen. | 2 | DONE |
| **1.3 – Detailansicht eines Mitglieds** | Als Admin/Vorstand möchte ich durch Anklicken eines Mitglieds eine Detailansicht öffnen, um Eventteilnahmen und Stunden einzusehen. | 3 |   |
| **1.4 – Filter nach Jahr** | Als Admin/Vorstand möchte ich die Mitgliederübersicht nach Jahr filtern können, um Berichte einfacher zu erstellen. | 2 | DONE |
| **1.5 – Jahres- & Monatsübersicht (Mitglied)** | Als Mitglied möchte ich meine geleisteten Stunden nach Monat und Jahr filtern können. | 3 |   |
| **1.6 – Mitglieder per Excel importieren** | Als Admin/Vorstand möchte ich Mitglieder per Excel-Datei importieren können, damit ich Personen nicht manuell anlegen muss. | 3 |   |
| **1.7 – Filter nach Jahr** | Als Mitglied möchte ich die Events nach Jahr filtern können, um schnell den Überblick über anstehende Events in einem bestimmten Jahr zu erhalten. | 2 | DONE |

---

## Epic 2: Stundenerfassung & Genehmigung

| User Story | Beschreibung | Inkrement | Status |
|-----------|--------------|-----------| -----------| 
| ( **2.1 – Stunden eintragen** )| Als Mitglied möchte ich meine Arbeitsstunden online eintragen können. |  |   |
| (**2.2 – Stunden genehmigen**) | Als Admin/Vorstand möchte ich eingereichte Stunden mit einem Klick genehmigen oder ablehnen können. |  |   |
| **2.3 – Statusanzeige** | Als Mitglied möchte ich den aktuellen Status meiner angemeldeten Zeitslots sehen können. | 1 | DONE |
| **2.4 – Benachrichtigung** | Als Mitglied möchte ich eine Benachrichtigung erhalten, sobald meine Stunden genehmigt oder abgelehnt wurden. |  |   |
| **2.5 – Kommentar bei Ablehnung** | Als Admin/Vorstand möchte ich beim Ablehnen von Stunden einen Kommentar hinterlassen können. |  |   |
| **2.6 – Erinnerung für fehlende Stundeneinträge** | Als Mitglied möchte ich automatische Erinnerungen erhalten, wenn Stunden nach einem Event fehlen. |  |   |

---

## Epic 3: Veranstaltungen, Slots & Anmeldungen (Admin-Workflow)

| User Story | Beschreibung | Inkrement | Status |
|-----------|--------------|-----------| -----------| 
| **3.1 – Veranstaltung als Entwurf anlegen** | Als Admin möchte ich neue Events als Entwurf anlegen können, damit ich sie erst intern vorbereiten kann. | 1 | DONE |
| **3.2 – Slots mit Zeitangaben definieren** | Als Admin möchte ich zu einem Event vordefinierte Slots mit genauer Zeitangabe anlegen können (z. B. „Küche 08:00–13:00“), damit die Planung klar ist. | 1 | DONE |
| **3.3 – Vorab-Reservierungen im Entwurf** | Als Admin möchte ich mich selbst oder bestimmte Personen schon im Entwurf auf Slots eintragen können, damit wichtige Rollen frühzeitig abgedeckt sind. | 1 | DONE |
| **3.4 – Event freigeben/veröffentlichen** | Als Admin möchte ich ein vorbereitetes Event freigeben/veröffentlichen können, damit Mitglieder es sehen und sich anmelden können. | 1 | DONE |
| **3.5 – Eventliste für Mitglieder (nach Freigabe)** | Als Mitglied möchte ich freigegebene Events sehen können, damit ich mich für Slots eintragen kann. | 1 | DONE |
| **3.6 – Für freien Slot anmelden (Anfrage)** | Als Mitglied möchte ich mich für einen freien Slot anmelden können, damit ich eine Schicht übernehmen kann. | 1 | DONE  |
| (**3.7 – Slot-Anmeldungen genehmigen/ablehnen**) | Als Admin möchte ich Slot-Anmeldungen genehmigen oder ablehnen können, damit Eintragungen erst nach Prüfung verbindlich sind. |  |  |
| **3.8 – Teilnehmer- & Slotliste einsehen** | Als Admin möchte ich pro Event eine Übersicht aller Slots und Eintragungen sehen, damit ich den Planungsstand schnell erkenne. | 2 | DONE |
| **3.9 – Event-Kategorien** | Als Admin möchte ich Events kategorisieren (Arbeitseinsatz, Veranstaltung, Versammlung), damit sie übersichtlich sind. | 3 |  |
| **3.10 – Dokumente zu Events hochladen** | Als Admin möchte ich Dokumente wie Helferlisten oder Ablaufpläne zu Events hochladen können, damit alles zentral verfügbar ist. |  |  |
| **3.11 – Kalenderansicht der Events** | Als Mitglied möchte ich alle freigegebenen Events in einer Kalenderansicht sehen und beim Anklicken direkt zu den Details gelangen, damit ich Termine schnell finde. |  |  |
| **3.12 – Zugriff per Link (WhatsApp)** | Als Mitglied möchte ich ein freigegebenes Event über einen Link öffnen können, damit es einfach in einer WhatsApp-Gruppe geteilt werden kann. | 3 | in progress |
| **3.13 – Event-Kategorien mit Slots** | Als Admin möchte ich innerhalb eines Events Kategorien anlegen können und darunter mehrere Zeitslots erstellen können, um Einsätze übersichtlich zu strukturieren und die Anmeldung für Helfer:innen zu vereinfachen. | 2 | DONE |
| **3.14 – Änderungssperre für Mitglied nach Eventende** | Als Admin möchte ich nach dem Ende eines Turniers/Events verhindern, dass Mitglieder ihre Einträge noch ändern können, sodass nachträgliche Manipulationen und Zeitbetrug vermieden werden.| 3 |  |
---

## Epic 4: Berichte & Exporte

| User Story | Beschreibung | Inkrement | Status |
|-----------|--------------|-----------| -----------| 
| **4.1 – CSV-Export** | Als Admin/Vorstand möchte ich Mitglieder- oder Stundenlisten als CSV/Excel exportieren können. | 2 | DONE |
| **4.2 – Einfache Berichte** | Als Admin/Vorstand möchte ich einfache Auswertungen sehen (z. B. Gesamtstunden je Mitglied), damit ich einen schnellen Überblick habe. | 2 | DONE |
| **4.3 – Jahresstatistik** | Als Admin/Vorstand möchte ich eine Jahresstatistik inkl. Gesamtstunden, Eventbeteiligung und Aktivität pro Mitglied einsehen können. | 3 |  |
| **4.4 – Eventliste als PDF/Excel exportieren** | Als Admin möchte ich pro Event eine Liste (Slots + Eintragungen + Status) als PDF exportieren können, damit ich sie teilen oder ausdrucken kann. | 2 | DONE |

---

## Epic 5: Mobile Nutzung & Zugriff

| User Story | Beschreibung | Inkrement | Status |
|-----------|--------------|-----------| -----------| 
| **5.1 – Mobile-optimierte Nutzung** | Als Mitglied möchte ich die Anwendung bequem am Smartphone nutzen können, damit ich mich unterwegs für Slots anmelden und den Status prüfen kann. | 3 | in progress |
| **5.2 – Login mit Mitgliedskonto** | Als Mitglied möchte ich mich mit meinem Mitgliedskonto anmelden können, damit nur berechtigte Personen Zugriff haben. | 2 | DONE |
| **5.3 – Login mit Admin-Konto** | Als Admin möchte ich mich mit meinem Admin-Konto anmelden können, damit nur berechtigte Personen Zugriff auf den Administrationsbereich haben. | 2 | DONE |
| **5.4 – Mitgliedsprüfung & Name erfassen** | Als Nutzer möchte ich bei der Anmeldung **oder** spätestens bei der Eintragung in ein Event meinen Namen angeben, damit geprüft werden kann, ob ich als Mitglied in der Mitgliederliste vorhanden bin und damit ich in Listen korrekt angezeigt werde. | 1 | DONE |


Durch die Einbindung des Vereinslogos sowie angepasster Funktionalitäten nach den Wünschen des Vereins wird dem User eine individualisierte Lösung geboten.

## User Stories Version 1:
[Version 1: Anforderungen zu Beginn.docx](https://github.com/user-attachments/files/24315981/Anforderungen.zu.Beginn.docx)

# KPI Berechnung
In dieser Datei sind die Kennzahlen zur Zeitersparnis (Bearbeitungszeit der Stundenliste je Event) inkl. Annahmen, Berechnungslogik und jährlicher Hochrechnung zusammengefasst; die finalen Werte werden nach Verfügbarkeit noch durch den Vorstand validiert.

[KPI_Berechnung.pdf](https://github.com/user-attachments/files/24695344/KPI_Berechnung.pdf)


# Umsetzung Hilfsmittel
- Für die Ausformulierung der Anforderungen und die Auswertung der Umfrage wurde ChatGPT unterstützend genutzt, um die selbst erarbeiteten Inhalte sprachlich klar und verständlich auszuformulieren.
- Für die Programmierung und die Umsetzung der Inkremente werden Copilot und ChatGPT unterstützend eingesetzt. Sie helfen bei Vorschlägen zur Umsetzung, beim Coding sowie bei der Fehleranalyse und Fehlerbehebung.

[Dokumentation_KI_Einsatz_Vereinsmanager_RK_Schmalegg.pdf](https://github.com/user-attachments/files/24816593/Dokumentation_KI_Einsatz_Vereinsmanager_RK_Schmalegg.pdf)


