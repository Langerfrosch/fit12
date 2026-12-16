# Fit in 12 Wochen

Deine Trainings-, Schlaf- und Körper-Tracker-App als Web-App für GitHub Pages: kostenlos, installierbar, offline nutzbar, mit Benachrichtigung nach jeder Satzpause.

## Dateien

| Datei | Wofür |
|---|---|
| `index.html` | Die ganze App |
| `manifest.webmanifest` | Damit sie sich wie eine App installieren lässt |
| `sw.js` | Offline-Modus und Benachrichtigungen |
| `icons/` | App-Symbole |

## Auf GitHub Pages bringen (ca. 5 Minuten)

1. Auf **github.com** ein kostenloses Konto anlegen und einloggen.
2. Oben rechts **+ → New repository**. Name z. B. `fit12`, **Public** auswählen, **Create repository**.
3. Auf der Repo-Seite **„uploading an existing file“** anklicken (oder **Add file → Upload files**).
4. Alle Dateien **und den Ordner `icons`** ins Fenster ziehen. Unten **Commit changes**.
5. **Settings → Pages**. Bei „Branch“ **main** und **/ (root)** wählen, **Save**.
6. Nach 1–2 Minuten steht oben der Link: `https://DEIN-NAME.github.io/fit12/`

Das Repo ist öffentlich, aber **deine Trainingsdaten nicht**. Sie liegen nur auf deinem Handy, nie auf GitHub.

## Aufs Handy installieren

- **iPhone (Safari):** Link öffnen → Teilen-Symbol → **Zum Home-Bildschirm**. Danach die App **immer über das Symbol** öffnen. Nur so gehen Benachrichtigungen (ab iOS 16.4).
- **Android (Chrome):** Link öffnen → **⋮ → App installieren** (oder „Zum Startbildschirm hinzufügen“).

Dann in der App unter **Profil → Benachrichtigungen erlauben** tippen und mit **Test senden** prüfen.

## Daten aus der Claude-Version mitnehmen

1. In der Claude-Version: **Profil → Daten kopieren**.
2. In der neuen App: **Profil → Daten einfügen** → einfügen → **Übernehmen**.

## Trainings-Erinnerung im Kalender

Unter **Plan → Startdatum → Trainings in den Kalender** lädst du eine Datei `fit12-training.ics` herunter. Öffnen → „Alle hinzufügen“. Jedes Training erinnert dich 4 Stunden und 30 Minuten vorher – auch wenn die App zu ist. Nach dem Verschieben von Trainings die Datei einfach neu exportieren.

## Passwortschutz & Verschlüsselung

Unter **Profil → Verschlüsselung** ein Passwort (mind. 8 Zeichen) festlegen. Ab dann:

- Alle Daten auf dem Handy und jede Sicherungsdatei sind mit **AES-256-GCM** verschlüsselt. Der Schlüssel wird mit PBKDF2-SHA-256 (600.000 Runden) aus deinem Passwort erzeugt.
- **Einmal eingeben reicht:** Das Handy merkt sich den Schlüssel (nicht das Passwort). Danach öffnet sich die App ohne Abfrage.
- **Jetzt sperren** → beim nächsten Öffnen wird wieder nach dem Passwort gefragt.
- Eine verschlüsselte Sicherung lässt sich auf jedem Gerät mit dem Passwort laden.
- **Passwort vergessen = Daten weg.** Es gibt keinen Weg zurück.

## Daten auf GitHub speichern (übersteht Cache löschen & Handywechsel)

1. Neues Repository **fit12-daten** anlegen, **Private** wählen, Häkchen bei „Add a README“ setzen.
2. Profilbild → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
3. Name: `Fit12`. Ablauf: lang wählen (z. B. 1 Jahr oder ohne Ablauf) – sonst sind es nur 30 Tage.
4. **Repository access** → **Only select repositories** → `fit12-daten`.
5. **Permissions** → **Repository permissions** → **Contents** → **Read and write**. Sonst nichts.
6. **Generate token** und den Token kopieren (er wird nur einmal angezeigt).
7. In der App: Profil → Verschlüsselung (Passwort festlegen) → „Auf GitHub speichern“: Benutzername, `fit12-daten` und Token eintragen → **Verbinden**.

Ab dann sichert die App jede Änderung verschlüsselt im privaten Repository. Neues Handy oder Cache gelöscht: App öffnen → Profil → Benutzername, Repository, Token eintragen → **Von GitHub laden** → Passwort.

## Sicherung

Die Daten liegen nur auf diesem einen Gerät. Speichere einmal pro Woche unter **Profil → Sicherung als Datei speichern** eine Datei, z. B. in iCloud Drive oder Google Drive. Mit **Sicherung laden** holst du alles zurück, auch auf einem neuen Handy.

## Updates

Neue Version von `index.html` einfach im Repo hochladen und ersetzen. Die App lädt sie beim nächsten Öffnen mit Internet. Wenn du `sw.js` änderst, erhöhe dort `fit12-v1` auf `fit12-v2`.
