# Dataflow ULOD

**Nie wieder gedrosselt.** Dataflow ULOD bucht dein Lidl Connect Unlimited-Datenvolumen automatisch nach – auf Wunsch schon *bevor* gedrosselt wird. Einmal einrichten, nie wieder dran denken.

> Ich bin der Entwickler und ULOD ersetzt meinen Festnetz-Anschluss seit über sechs Monaten. Seit Februar: über 2 Terabyte gebucht, 2.158 automatische Nachbuchungen, null Fehler. Ich habe die App gebaut, weil ich sie jeden Tag brauche.

Mehr auf der [Website](https://dataflow-ulod-auto-refill.lovable.app) · [Instagram @dataflow.ulod](https://www.instagram.com/dataflow.ulod/)

---

## Download

**[⬇ Aktuelle APK herunterladen](https://github.com/Bashar101Kh/dataflow-ulod-releases/releases/latest/download/dataflow-ulod.apk)**

Dieser Link zeigt immer auf die neueste Version. Alle Versionen und Release Notes findest du auf der [Releases-Seite](https://github.com/Bashar101Kh/dataflow-ulod-releases/releases).

| Februar | April | Juni |
| --- | --- | --- |
| <img src="screenshot-stats-feb.jpg" width="260" alt="Februar: 602 GB, 602 Nachbuchungen, 100% Erfolg"> | <img src="screenshot-stats-apr.jpg" width="260" alt="April: 362 GB, 362 Nachbuchungen, 100% Erfolg"> | <img src="screenshot-stats-jun.jpg" width="260" alt="Juni: 446 GB, 446 Nachbuchungen, 100% Erfolg"> |

*Echte Nutzung auf dem Gerät des Entwicklers – Heim-Internet-Ersatz seit über 6 Monaten. Februar 602 GB · März 438 GB · April 362 GB · Mai 310 GB · Juni 446 GB — **zusammen über 2 TB, 0 fehlgeschlagene Nachbuchungen.***

### Installation

1. APK auf dem Handy herunterladen.
2. Beim Öffnen fragt Android nach der Freigabe für Installationen aus dem Browser („Unbekannte Apps installieren") – einmal erlauben.
3. Dataflow ULOD öffnen und dem geführten Setup folgen: anmelden (Google oder E-Mail), die angefragten Berechtigungen und Freigaben erteilen und die App von der Akku-Optimierung ausnehmen – das Setup führt dich durch jeden Schritt.

Updates sind einfacher: Die App erkennt neue Versionen automatisch – eine neue APK über die alte installieren, alle Daten bleiben erhalten.

## Was die App macht

Beim Lidl Connect Unlimited-Tarif („ULOD") ist zuerst ein Inklusivvolumen dabei (25, 50 oder 100 GB je nach Stufe); danach geht es in 1-GB-Stufen weiter – ist ein Gigabyte verbraucht, wirst du gedrosselt, bis das nächste gebucht ist. Dataflow ULOD übernimmt das für dich, mit drei Modi:

- **SMS** – reagiert auf Lidls Status-SMS, sobald sie ankommt.
- **DATA** – die App misst deinen Verbrauch selbst und bucht das nächste Gigabyte *kurz vor* der 1-GB-Grenze – der gedrosselte Moment passiert einfach nie (Lidls Status-SMS kommt oft Minuten zu spät – hier wird nicht gewartet).
- **BEIDE** *(Standard)* – der Datenzähler führt, die SMS bleibt als Rückfallebene aktiv.

Dazu: Live-Verbrauchsanzeige, Sofort-Nachbuchung per Tipp, vollständiges Aktivitäts-Log und Statistiken (gebuchtes Volumen, Verlauf, Tageszeit-Analyse).

## Gut zu wissen (Ehrlichkeit zuerst)

Die Lidl-Connect-Preisliste beschreibt die 1-GB-Nachbuchung als manuelle Buchung über App oder Web; automatische Nachbuchungen regeln die AGB nicht ausdrücklich. Ob sie davon gedeckt sind, ist nicht geklärt – Nutzung auf eigene Verantwortung. ULOD bucht nur, was du auch manuell buchen dürftest, und verhält sich bewusst zurückhaltend: standardmäßig erst bei Lidls früher Warnung, nur ein Paket auf einmal, keine Massenaktionen.

## Voraussetzungen

- Android 7.0 oder neuer
- Ein **Lidl Connect Unlimited**-Tarif (die 1-GB-Nachbuchungs-Option) auf einer aktiven SIM
- Die App ist während der öffentlichen Beta kostenlos

## Berechtigungen – und warum

| Berechtigung | Wofür die App sie braucht |
| --- | --- |
| SMS empfangen/lesen | Um Lidls Status-SMS („dein 1 GB ist verbraucht") und Buchungsbestätigungen zu sehen |
| SMS senden | Damit die App die Nachbuchung für dich auslösen kann |
| Benachrichtigungen | Buchungsbestätigungen, Fehlermeldungen und der Überwachungsstatus |
| Hintergrundausführung | Der Datenzähler läuft als Foreground-Service, damit auch bei geschlossener App nachgebucht wird |

Nachrichteninhalte bleiben **auf deinem Gerät** und werden niemals hochgeladen. Was die App an unser Backend sendet, steht in der [Datenschutzerklärung](https://dataflow-ulod-auto-refill.lovable.app/datenschutz).

## Warum nicht im Play Store?

Google gewährt die nötigen SMS-Berechtigungen im Play Store nur Standard-SMS-Apps – unabhängig vom Zweck. Der Direkt-Download aus diesem Repository ist der offizielle und einzige Kanal. Wenn du diese APK woanders gefunden hast: nicht installieren.

### Download prüfen (optional, aber klug)

Jede Release-Notiz enthält die SHA-256-Prüfsumme der APK. Vergleichen mit:

```
certutil -hashfile dataflow-ulod.apk SHA256   # Windows
sha256sum dataflow-ulod.apk                   # Linux/Mac
```

## Support

Bug gefunden oder Frage? [Issue öffnen](https://github.com/Bashar101Kh/dataflow-ulod-releases/issues) oder in der App **Einstellungen → Über → Diagnose teilen** (der Bericht wird auf dem Gerät erstellt; nichts wird automatisch hochgeladen).

---

## English

**Never throttled again.** Dataflow ULOD automatically refills your Lidl Connect Unlimited data — optionally *before* you get throttled. Set it up once, never think about it again.

I'm the developer and ULOD has replaced my home internet for over six months. Since February: over 2 terabytes booked, 2,158 automatic refills, zero failures.

**[⬇ Download the latest APK](https://github.com/Bashar101Kh/dataflow-ulod-releases/releases/latest/download/dataflow-ulod.apk)** · [Website](https://dataflow-ulod-auto-refill.lovable.app) · [Instagram](https://www.instagram.com/dataflow.ulod/)

**How it works:** After your included allowance (25, 50 or 100 GB depending on tier), Lidl Connect Unlimited continues in 1 GB steps. ULOD books the next gigabyte for you — in DATA mode even *just before* the 1 GB cliff, so the throttled moment never happens. Three trigger modes (SMS / DATA / BOTH), live usage gauge, activity log, statistics.

**Good to know:** Lidl Connect's price list describes the 1 GB top-up as a manual booking via app or web; its terms don't explicitly address automated top-ups. Whether they're covered is unclear – use at your own risk. ULOD is deliberately restrained: by default it only refills at Lidl's early warning, one package at a time, no bulk actions.

**Privacy:** message contents stay on your phone and are never uploaded. What the app sends to our backend is listed in the [privacy policy](https://dataflow-ulod-auto-refill.lovable.app/datenschutz).

**Requirements:** Android 7.0+, a Lidl Connect Unlimited tariff on an active SIM. Free during the public beta. Not on the Play Store because Google only grants the needed SMS permissions to default SMS apps — this repository is the official and only channel. Every release includes the APK's SHA-256 checksum.

---

*Dataflow ULOD ist ein unabhängiges Projekt und steht in keiner Verbindung zu Lidl, Lidl Connect, der Vodafone GmbH oder der Schwarz Gruppe. „Lidl Connect" ist eine Marke ihres jeweiligen Inhabers. / Dataflow ULOD is an independent project, not affiliated with, endorsed by, or connected to Lidl, Lidl Connect, Vodafone GmbH, or Schwarz Gruppe.*
