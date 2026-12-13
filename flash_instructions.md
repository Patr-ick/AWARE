# AWARE – Flash-Anleitung für Einsteiger

**Firmware auf den ESP32-S3-Zero spielen | ESPHome**

---

## Was du brauchst

- Waveshare ESP32-S3-Zero
- USB-C Kabel (muss Daten übertragen – kein reines Ladekabel)
- Mac, Windows oder Linux Computer
- Die AWARE Firmware-Datei (`servo-s3-zero.yaml`) aus dem GitHub Repository

---

## Schritt 1 – ESPHome Desktop App installieren

1. Öffne [esphome.io](https://esphome.io) im Browser
2. Klicke auf **Install** → **Desktop App**
3. Für Mac: `.dmg` herunterladen und installieren
4. Für Windows: `.exe` herunterladen und installieren
5. App starten – es öffnet sich das ESPHome Dashboard im Browser unter `http://localhost:6052`

---

## Schritt 2 – YAML-Datei vorbereiten

1. Öffne `servo-s3-zero.yaml` in einem Texteditor (z.B. TextEdit auf Mac, Notepad auf Windows)
2. Passe diese Werte oben in der Datei an:

```yaml
substitutions:
  homekit_code: "461-53-287"   # ← Deinen eigenen Code eintragen (Format: XXX-XX-XXX)
  ota_password: "dein-passwort" # ← Beliebiges Passwort setzen
  api_key: "BASE64_KEY"         # ← Siehe unten
```

**API-Key generieren** (Terminal/Eingabeaufforderung):
```bash
python3 -c "import secrets, base64; print(base64.b64encode(secrets.token_bytes(32)).decode())"
```
Den ausgegebenen Schlüssel kopieren und als `api_key` eintragen.

---

## Schritt 3 – ESP32-S3-Zero in Flash-Modus versetzen

Der ESP32-S3-Zero muss beim ersten Flash manuell in den Bootloader-Modus:

1. **BOOT-Taste** auf dem Board gedrückt halten
2. USB-C Kabel einstecken (während BOOT gedrückt bleibt)
3. BOOT-Taste loslassen

> Der Chip ist jetzt bereit zum Flashen. Dieser Schritt ist nur beim allerersten Flash nötig – danach funktioniert OTA drahtlos.

---

## Schritt 4 – Firmware flashen

1. ESPHome Dashboard öffnen: `http://localhost:6052`
2. Klicke auf **+ New Device**
3. Wähle **Continue** → gib z.B. `aware-sensor` als Namen ein
<img width="512" height="495" alt="Bildschirmfoto 2026-12-11 um 15 21 49" src="https://github.com/user-attachments/assets/54680e64-7d2f-4af1-bd29-3d22444f226d" />

4. Wähle als Board: **ESP32-S3** und klicke "Select"
<img width="738" height="436" alt="Bildschirmfoto 2026-12-11 um 15 21 32" src="https://github.com/user-attachments/assets/e3f35cc5-1459-462f-8795-d29a4a0ff65b" />

5. Klicke auf **Skip** (wir nutzen unsere eigene YAML)
6. Klicke auf das neue Gerät → **Edit** → lösche den gesamten Inhalt
7. Füge den Inhalt deiner angepassten `servo-s3-zero.yaml` ein
8. Klicke **Save** → dann **Install** → **Plug into this computer**
9. Wähle den USB-Port aus (meist `/dev/cu.usbmodem...` auf Mac, `COM3` o.ä. auf Windows)
10. Warten – der Flash-Vorgang dauert ca. 2–3 Minuten

Fertig! Das Board startet automatisch neu.

---

## Schritt 5 – WLAN einrichten

1. Auf deinem Smartphone: WLAN-Einstellungen öffnen
2. Netzwerk **„Servo Setup"** auswählen (kein Passwort nötig)
3. Browser öffnet sich automatisch (Captive Portal)
4. Dein Heimnetz auswählen und WLAN-Passwort eingeben
5. AWARE verbindet sich und ist ab jetzt unter `http://aware.local` erreichbar

---

## Schritt 6a – Apple HomeKit einrichten

1. iPhone: **Home App** öffnen
2. **+** → **Zubehör hinzufügen**
3. **Mehr Optionen** → AWARE erscheint automatisch in der Liste
4. Tippen → HomeKit-Code eingeben (der Code den du in der YAML eingetragen hast)
5. Fertig – AWARE erscheint als Schalter in der Home App

---

## Schritt 6b – Home Assistant einrichten

1. Home Assistant öffnen
2. **Einstellungen** → **Geräte & Dienste**
3. AWARE erscheint automatisch unter **Entdeckte Integrationen**
4. Klicken → API-Key eingeben (der Key aus der YAML)
5. Fertig – AWARE erscheint als Entität in HA

---

## Servo kalibrieren (optional)

Falls der Servo nicht exakt in die gewünschte Position fährt:

In der YAML diese Werte anpassen und neu flashen (OTA – kein USB mehr nötig):

```yaml
substitutions:
  servo_target_pct: "50.0"   # Zielwinkel EIN: 0%=0° | 50%=90° | 100%=180°
  servo_min_level:  "3.0%"   # Feinabstimmung 0°-Position
  servo_max_level:  "12.0%"  # Feinabstimmung 180°-Position
  servo_speed:      "3000ms" # Bewegungsgeschwindigkeit (größer = langsamer)
```

---

## OTA-Updates (nach dem ersten Flash)

Nach dem ersten Flash kannst du Firmware-Updates drahtlos einspielen:

1. ESPHome Dashboard öffnen: `http://localhost:6052`
2. AWARE wird automatisch erkannt (grüner Punkt)
3. **Install** → **Wirelessly**
4. Fertig – kein USB mehr nötig

---

## Fehlerbehebung

**Board wird nicht erkannt:**
- Anderes USB-C Kabel versuchen (viele Kabel sind nur Ladekabel)
- BOOT-Taste-Prozedur wiederholen (Schritt 3)
- USB-Hub umgehen, direkt an den Computer anschließen

**AWARE erscheint nicht im WLAN:**
- 30 Sekunden warten nach dem Einschalten
- Falls kein Hotspot erscheint: Board kurz vom Strom trennen

**HomeKit findet AWARE nicht:**
- Sicherstellen dass iPhone und AWARE im selben WLAN sind
- Home App schließen und neu öffnen
- AWARE einmal neu starten (Strom kurz trennen)
