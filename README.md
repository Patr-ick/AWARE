# AWARE – Smart Home Notification Sensor

**Ein subtiler, unaufdringlicher Benachrichtigungssensor für dein Smart Home**

<img width="1448" height="1086" alt="aware-title-image" src="https://github.com/user-attachments/assets/e1a28f01-5c8b-4afc-abc3-c2e6785b1275" />


> This image was created by using AI


## Was ist AWARE?

AWARE ist ein Open-Source Smart Home Sensor, der wichtige Ereignisse in deinem Alltag auf eine ruhige, nicht aufdringliche Weise sichtbar macht – ohne Piepen, ohne blinkende LEDs, ohne Push-Benachrichtigungen auf dem Smartphone.

Inspiriert von [Google Little Signals](https://littlesignals.withgoogle.com) – einem Designexperiment das untersucht wie Technologie im Hintergrund bleiben kann und nur dann in den Vordergrund tritt wenn es wirklich nötig ist – nutzt AWARE die sanfte Bewegung eines Servomotors um auf Ereignisse aufmerksam zu machen. Ein kleiner Stift fährt aus einem kompakten 3D-gedruckten Gehäuse heraus und signalisiert damit: etwas hat sich verändert. Kein Lärm. Keine grellen Signale. Nur eine dezente, physische Geste.

## Anwendungsbeispiele

AWARE lässt sich in Kombination mit nahezu jedem Smart Home Sensor, Gerät oder Automation einsetzen:

- **Post im Briefkasten** – Briefkastensensor meldet Einwurf → AWARE fährt aus
- **Mülltonne vergessen** – Kalenderautomation erinnert am Abend vorher
- **Waschmaschine fertig** – Stromverbrauchssensor erkennt das Ende des Programms
- **Fenster offen beim Verlassen** – Fensterkontakte lösen AWARE aus
- **Paket angekommen** – Türklingel oder Kamerasystem gibt Signal
- **Jemand ist zuhause** – Präsenzerkennung steuert AWARE als Begrüßungsgeste

Die Möglichkeiten sind unbegrenzt – AWARE reagiert auf jeden Zustand oder jedes Ereignis das dein Smart Home erkennen kann.

## Features

**Apple HomeKit** – AWARE integriert sich nativ in Apple Home. Steuerung per Siri, Automationen direkt in der Home App, kein zusätzlicher Hub erforderlich.

**Home Assistant** – Vollständige Integration über die ESPHome API. AWARE erscheint automatisch unter „Entdeckte Geräte" und lässt sich in jede Automation einbinden.

**Web-Interface** – AWARE ist direkt über den Browser erreichbar unter `http://aware.local`. Kein App-Download nötig.

**WLAN-Setup ohne Computer** – Nach dem ersten Einschalten öffnet AWARE einen eigenen WLAN-Hotspot. Heimnetz auswählen, Passwort eingeben – fertig.

**OTA-Updates** – Firmware-Updates werden drahtlos eingespielt.

**Vollständig Open Source** – Code, 3D-Druckdateien und Dokumentation frei verfügbar.

## Benötigte Hardware

**Microcontroller:**
Waveshare ESP32-S3-Zero mit vorgelöteten Stiftleisten
https://amzn.eu/d/01d0tAqe

**Servo:**
MG90S Servo mit Metallgetriebe
https://amzn.eu/d/06pK5EWt


Außerdem: M3 Gewindehülse zum einlöten, M3 Gewindeschraube, USB-C Kabel (Datenkabel), USB-Netzteil 5V/1A, 3 Jumper-Kabel

**Verdrahtung:**

| Servo Kabel | ESP32-S3-Zero Pin |
|---|---|
| Rot (VCC) | 5V |
| Braun (GND) | GND |
| Orange/Gelb (Signal) | GPIO4 |




## Software & Firmware

AWARE verwendet **ESPHome** als Firmware-Basis mit dem **HAP-ESPHome** Component für native HomeKit-Integration. Die vollständige Flash-Anleitung liegt dem Projekt bei.

> [!IMPORTANT]
> Bei sehr schnellen, aufeinanderfolgenden Schaltungen kann der Servo auf dem ESP32-S3 kurz pausieren. Für den typischen AWARE-Einsatz (gelegentliche Benachrichtigungen) ist das nicht relevant. Im Repository liegt zusätzlich ein Arduino-Sketch der dieses Problem vollständig umgeht.

## 3D Settings

Drucke das Gehäuse auf dem Kopf und aktiviere Stützstrukturen (tree) für das Schraubenloch.
Alle anderen Teile benötigen keine Stützen.

## Lizenz

MIT License – freie Nutzung, Modifikation und Weitergabe.
