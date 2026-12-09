# Yado

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · Deutsch · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md)

Offizielle Anleitungen und Feedback für **Yado**, eine native Mac-App, mit der dein Mac dein iPhone verwaltet und dein iPhone deinen Mac steuert: Fotos ordnen, doppelte Fotos, große Videos und ungenutzte Apps entfernen, den Home-Bildschirm ordnen, Dateien übertragen, lokale Backups behalten, Kabel-Wattzahl und E-Marker prüfen, Updates zurückhalten sowie Beim Weggehen sperren, Mit iPhone entsperren und Fernbedienung nutzen.

Yado ist eine kostenpflichtige App, und jeder Kauf finanziert ihre Entwicklung und Updates. Dieses Repository ist für Anleitungen, Fragen und Feedback. Es enthält nicht den Quellcode der App.

## Yado holen

| Voraussetzungen | Download | Anleitung |
| --- | --- | --- |
| macOS 14 oder neuer, Apple Chip oder Intel, und ein iPhone | [yado.house](https://yado.house/de/?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) | [Hilfe](https://yado.house/de/help?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) |

Yado wird von [Tw93](https://github.com/tw93) entwickelt und gepflegt und funktioniert per Kabel oder, einmal gekoppelt, über dasselbe WLAN. Ein Jailbreak oder eine Anmeldung mit dem Apple Account ist nicht nötig. Die Kernfunktionen auf dem Mac funktionieren ohne App auf dem iPhone, während die kostenlose Begleit-App [**Yado: iPhone Companion for Mac**](https://apps.apple.com/app/id6835864021) Beim Weggehen sperren, Mit iPhone entsperren, Fernbedienung (mit iOS-Kontrollzentrum-Steuerelementen und Siri/Spotlight-Kurzbefehlen), An iPhone senden und das Bereinigen direkt in der Mediathek ermöglicht.

![Yado Übersicht auf dem Mac](https://yado.house/img/shots/overview-en.webp)

| Tab | Was du tun kannst |
| --- | --- |
| Übersicht | Akkuzustand und Hardwareprüfung, aktuelle Ladeleistung in Watt, Speicherbelegung, Kabelgeschwindigkeit und E-Marker-Leistung (60W/100W/240W samt Hub-Tempo), Updates zurückhalten, Beim Weggehen sperren (bleibt nach Fensterschließen in der Menüleiste) und Mit iPhone entsperren; gerahmte Bildschirmfotos und Aufnahmen im Menü **iPhone** |
| Bereinigen | Duplikate, App-Caches (Apps über 1 GB), große und überflüssige Videos, unscharfe Fotos, alte Bildschirmfotos und Sonstiges wie Belege und Parkplätze an einem Ort prüfen, jeweils mit Bestätigung |
| Fotos | Nach Album oder Ortekarte stöbern, nach Motiven, Objekten oder Städten suchen, im Vollbild mit automatisch ausblendender Leiste ansehen, Originale oder JPG (standardmäßig `~/Downloads`) exportieren oder vom Mac hinzufügen |
| Apps | Apps finden, die seit Wochen nicht geöffnet, aus dem App Store verschwunden oder seit einem Jahr nicht aktualisiert wurden, sie deinstallieren und den Home-Bildschirm in Ordner sortieren |
| Dateien | Medien und App-Dokumente per USB oder WLAN durchsuchen, Dateien in beide Richtungen ziehen und mit An iPhone senden in den Yado-Ordner der iPhone-Dateien-App senden |
| Backups | Nach Zeitplan auf den Mac oder ein externes Laufwerk sichern, Kontakte, Notizen und Nachrichten lesen, Chats als HTML oder PDF samt Anhängen exportieren und auf dasselbe oder ein anderes iPhone wiederherstellen |

### Start

1. Lade Yado von der Website oben herunter, ziehe es in den Ordner „Programme“ und öffne es.
2. Verbinde das iPhone per Kabel, entsperre es und tippe auf „Vertrauen“. Um später über WLAN zu verbinden, öffne in der **Übersicht** **Verbindung** (oder das Menüleistenmenü **iPhone**) und aktiviere **Über WLAN verbinden**.
3. Jede Aktion, die das iPhone verändert, funktioniert vor dem Kauf zweimal kostenlos, während Stöbern, Scannen, lokale Backups, Beim Weggehen sperren, Mit iPhone entsperren und Fernbedienung dauerhaft kostenlos bleiben. Nach dem Kauf klicke auf der Kaufseite auf **In Yado aktivieren** oder drücke `⇧⌘L` (bzw. Einstellungen > Allgemein > **Yado aktivieren**) und füge den Schlüssel aus der Dodo-Payments-Mail ein.

[Blog](https://yado.house/de/blog?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) · [Versionen](https://yado.house/de/releases?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)

**Kostenlose Browser-Tools**: [yado.house/de/tools](https://yado.house/de/tools?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme) (HEIC zu JPG, MOV zu MP4, Foto-Metadaten und EXIF-Standort entfernen, VCF zu CSV, iCloud-Speicherrechner).

**Chrome-Erweiterungen**: [Yado Photo Lens](https://chromewebstore.google.com/detail/yado-photo-lens/ggopopabiabgakhaffjiamjidnkmmidl?hl=de) liest EXIF, entfernt GPS, rahmt iPhone-Screenshots und wandelt HEIC oder Live Photos in der Seitenleiste um, und [Yado An iPhone senden](https://chromewebstore.google.com/detail/yado-send-to-iphone/pfejcmeaeencnpjhmchammcggiffnjpn?hl=de) schickt Webseite, Text oder WLAN per lokalem QR-Code aufs iPhone.

### Ausgewählte Anleitungen

- [iPhone am Mac verwalten: Apple und iTunes-Alternativen](https://yado.house/de/blog/manage-iphone-from-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme): was Finder, Fotos und Digitale Bilder leisten und wann eine andere App hilft.
- [iMazing-Alternativen für den Mac: was du vor dem Wechsel vergleichen solltest](https://yado.house/de/blog/imazing-alternative?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme)
- [Doppelte Fotos auf dem iPhone finden und löschen](https://yado.house/de/blog/delete-duplicate-photos-iphone?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme): zuerst mit der Fotos-App, dann weiter vom Mac aus.
- [iPhone-Backup am Mac ansehen und Nachrichten exportieren](https://yado.house/de/blog/view-iphone-backup-on-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme): Nachrichten und Kontakte lesen und exportieren.
- [iPhone-Fotos am Mac auf externe Festplatte übertragen](https://yado.house/de/blog/move-photos-iphone-to-external-drive?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme): ohne den Mac vollzumachen.
- [Den iPhone-Home-Bildschirm ordnen: Namen, Ordner, meistgenutzte Apps](https://yado.house/de/blog/organize-iphone-home-screen?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme): nach Namen, in Ordner oder die meistgenutzten zuerst.
- [Mac automatisch sperren, wenn du dich mit dem iPhone entfernst](https://yado.house/de/blog/lock-mac-when-walk-away-iphone?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme): per Kabel gekoppelte Bluetooth-LE-Sperre mit Rücksicht auf Videoanrufe und Wachhalte-Apps.
- [Am Mac prüfen, ob ein USB-C-Kabel 60W, 100W oder 240W liefert](https://yado.house/de/blog/check-usb-c-cable-wattage-emarker-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme): E-Marker-Leistung auslesen und sehen, warum ein USB-Hub das iPhone bremst.
- [iPhone-MOV-Videos auf dem Mac ohne Qualitätsverlust in MP4 umwandeln](https://yado.house/de/blog/convert-iphone-mov-to-mp4-mac?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme): verlustfrei umpacken oder lokal in H.264 umwandeln.

## Feedback

- [Einen Fehler melden](https://github.com/tw93/Yado-App/issues/new?template=bug.yml)
- [Eine Funktion vorschlagen](https://github.com/tw93/Yado-App/issues/new?template=feature_request.yml)
- [Eine Frage stellen oder diskutieren](https://github.com/tw93/Yado-App/discussions)

Issues und Diskussionen sind öffentlich. Bei Fragen zu Kauf, Aktivierung oder Erstattung schreib an [hi@yado.house](mailto:hi@yado.house). Sicherheitsmeldungen schickst du über den [privaten Meldeweg](.github/SECURITY.md).

## FAQ

### Heißt ein öffentliches GitHub-Repository, dass Yado Open Source ist?

Nein. Dieses Repository enthält Dokumentation und Community-Feedback, und der Quellcode der App ist privat.

### Was kostet Yado?

15,20 $ Frühbucherpreis bis 30. Dezember (20 % Rabatt auf 19 $), einmalig für zwei Macs, ohne Abo und mit kostenlosen Updates. Innerhalb von 14 Tagen nach dem Kauf schreibst du von deiner Zahlungs-E-Mail an [hi@yado.house](mailto:hi@yado.house) und bekommst den vollen Betrag erstattet.

### Könnte Yado die falschen Fotos löschen?

Ein gelöschtes Foto landet auf dem iPhone unter Zuletzt gelöscht und lässt sich dort 30 Tage lang wiederherstellen. Fotos, die Bereinigen auf den Mac bewegt, verlassen das iPhone erst, wenn die Kopie als vollständiges Original geprüft ist, und in jeder Duplikatgruppe bleibt zunächst das beste Foto erhalten.

### Geht Yado online und was wird gesendet?

Fotos, Dateien und Backups verlassen deinen Mac niemals. Yado geht nur online, um die App-Kategorienliste, Apples iOS-Versionsliste sowie auf Wunsch optionale lokale Modelle und die Profil-Liste zu laden, fremdschriftliche Ortsnamen ohne Treffer in der Offline-Tabelle allein per Koordinaten über Apples `CLGeocoder` zu lokalisieren, deine Lizenz zu prüfen und nach Updates zu suchen. Es gibt weder Analyse noch Absturzberichte. Die Apps auf deinem iPhone werden nie gesendet. Die Details stehen in den [Datenschutzhinweisen](https://yado.house/de/privacy?utm_source=github.com&utm_medium=referral&utm_campaign=yado-app-readme).

### Wo ist mein Lizenzschlüssel und wie ziehe ich damit auf einen neuen Mac um?

Dodo Payments schickt den Schlüssel an die E-Mail-Adresse, die du beim Bezahlen eingegeben hast; suche in deinem Postfach und im Spam-Ordner nach Dodo. Ist er nicht dort, schreib von der E-Mail-Adresse, mit der du bezahlt hast, oder mit der Payment ID an [hi@yado.house](mailto:hi@yado.house) und poste diese Angaben nicht in öffentlichen Issues. Eine Lizenz gilt für zwei Macs: Sind beide Plätze belegt, zeigt Yado sie auf dem neuen Mac an, und wenn du einen deaktivierst, bekommt der neue Mac seinen Platz.

### Welche Website ist die offizielle?

**yado.house** ist die einzige Website von Yado, und die offizielle Begleit-App heißt **Yado: iPhone Companion for Mac** im App Store. „Yado: Claude Code & Codex“ ist eine App eines anderen Entwicklers und hat nichts damit zu tun.
