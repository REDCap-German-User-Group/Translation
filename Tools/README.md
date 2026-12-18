# Tools

## fetch_language_json.php und update_language_header.php

Autor: **Günther Rezniczek & ChatGPT/Codex**

`fetch_language_json.php` ruft für eine REDCap-Version die öffentlichen LanguageUpdater-JSON-Endpunkte für Deutsch und Englisch ab. Das Skript prüft Sprache und Version, schreibt die im lokalen `German.ini` fehlenden englischen Strings nach `Todo/English_NEW.ini` und speichert die englischen Schlüssel temporär in `Todo/English_Keys.json`.

Nach Übersetzung und Merge aktualisiert `update_language_header.php` die Version, das Datum und die Liste der in dieser REDCap-Version ungenutzten Schlüssel. Ungenutzte Übersetzungen bleiben für LTS-Versionen erhalten.

Für die Prüfung auf fehlende Übersetzungen vergleicht das Skript nur die Schlüssel aus `Todo/English_NEW.ini` mit der lokalen `German.ini`. Fehlende Schlüssel werden mit ihrer Anzahl als Warnung ausgegeben. Die Aktualisierung bleibt erfolgreich. Bei einer leeren englischen Datei entfällt die Warnung. Mit `--batch FILE` lässt sich ein anderer Pfad für die englische Datei angeben.

```bash
php Tools/fetch_language_json.php 17.5.0
php Tools/update_language_header.php 17.5.0
```

Für einen anderen Host kann beim Abruf `--endpoint URL` verwendet werden. Das vollständige Verfahren steht in [TRANSLATE.md](../TRANSLATE.md).

## check_translation_batch.php

`check_translation_batch.php` prüft, ob PHP beide Dateien einlesen kann, alle englischen Schlüssel in der deutschen Datei vorhanden sind und die Platzhalter und Action Tags pro Schlüssel übereinstimmen.

Für eine bestimmte REDCap-Version zusätzlich `--strict` verwenden. Damit meldet das Skript auch deutsche Schlüssel, die in der aktuellen englischen Datei fehlen. Die Reihenfolge der Schlüssel spielt keine Rolle.

```bash
php Tools/check_translation_batch.php Todo/English_NEW.ini Todo/German_NEW.ini --strict
```

Bei eigenständigen Übersetzungsaufträgen ohne `--strict` bleiben zusätzliche deutsche Schlüssel zulässig.

## prepare_upload.php

Autor: **Günther Rezniczek & ChatGPT/Codex**

`prepare_upload.php` liest die gemeinsamen Einreichungsdaten aus [LANGUAGE_LIBRARY.md](../LANGUAGE_LIBRARY.md) und E-Mail/Institutions-ID aus der ignorierten lokalen Datei `UPLOAD.local.ini`. Beim ersten Einsatz muss `UPLOAD.local.ini.example` nach `UPLOAD.local.ini` kopiert und ausgefüllt werden. Das Skript ergänzt die angegebene REDCap-Version und erstellt die ebenfalls ignorierte lokale Datei `UPLOAD.local.md`. Diese enthält einen in Markdown anklickbaren, korrekt URL-kodierten Link zum vorausgefüllten REDCap-Einreichungsformular. CAPTCHA, Datei-Upload, Prüfung und Absenden erfolgen weiterhin manuell.

```bash
php Tools/prepare_upload.php 17.5.0
```

## create_debug_file.php

Autor: **Christof Meigen**

PHP Skript, das aus einem englischen und einem anderen (deutschen) Language File ein
neues Language-File zu Debug-Zwecken erzeugt, das die (deutschen) Texte anzeigt, aber ein rotes Fragezeichen voranstellt, das als Hover-Effekt den Schlüsselwert und den englischen Originaltext anzeigt.

## check_language_file.php

Autor: **Günther Rezniczek**

PHP Skript zur Prüfung eines Language Files. Bei einer erfolgreich parsbaren Datei
wird die Anzahl der Einträge ausgegeben. Wenn die Datei nicht geparst werden kann,
wird der letzte erfolgreich gelesene Schlüssel ausgegeben, um die fehlerhafte Stelle
leichter einzugrenzen.

Aufruf, wenn das aktuelle Verzeichnis das Repository-Root ist:

```bash
php Tools/check_language_file.php Translation/German.ini
```

## merge_language_file.php

Autor: **Günther Rezniczek**

Das Skript fügt neue Übersetzungen in eine bestehende Sprachdatei ein. Neue Schlüssel werden in der Nähe passender Einträge einsortiert. Numerische Bestandteile werden nach ihrem Zahlenwert geordnet (`prefix_9` vor `prefix_10`). Vor dem Schreiben prüft das Skript, ob PHP die zusammengeführte Datei einlesen kann.

Für eine bestimmte REDCap-Version `--insert-only` verwenden. Wenn mindestens ein Schlüssel aus der neuen Datei bereits in der Zieldatei vorhanden ist, meldet das Skript alle betroffenen Schlüssel und bricht ab, ohne die Zieldatei zu ändern.

```bash
php Tools/merge_language_file.php Todo/German_NEW.ini Translation/German.ini --insert-only
```

Ohne `--insert-only` ersetzt das Skript vorhandene Übersetzungen mit gleichem Schlüssel. Mit `--dry-run` lässt sich der Vorgang in beiden Modi prüfen, ohne die Zieldatei zu schreiben.

```bash
php Tools/merge_language_file.php Todo/German_NEW.ini Translation/German.ini --dry-run
```

## validate_language_file.html

Autor: **Günther Rezniczek**

Eigenständige HTML-Datei zur Prüfung eines Language Files direkt im Browser. Die
Datei benötigt keinen Webserver und keine JavaScript-Bibliotheken. Sie kann lokal
geöffnet werden und validiert per eingebettetem JavaScript eine bewusst enge REDCap-
Language-File-Syntax: flache `key = "value"` Einträge, mehrzeilige Werte,
escaped Quotes und den in REDCap-Dateien vorkommenden doppelten Quote-Stil.

Die Prüfung ist konservativ: Dateien, die erfolgreich validiert werden, sollen durch
PHPs `parse_ini_file()` parsbar sein. Nicht jede allgemein gültige INI-Datei wird
akzeptiert.

Aufruf: `Tools/validate_language_file.html` lokal im Browser öffnen und eine
`.ini` Datei auswählen oder Text einfügen.

## REDCap Translation Assistant EM

Autor: **Günther Rezniczek**

Externes Modul, das zum einen 
- die Verwaltung von Sprach-Metadaten und Übersetzungen lokal und vorbereitend für die Integration mit diesem GitHub-Repository 

und zum anderen

- die einfache Übersetzung von REDCap Strings direkt am Ort der Darstellung sowie
- die parallele Erfassung von Metadaten zu diesen Strings

unterstützen soll.

Link zum GitHub-Repository: https://github.com/grezniczek/redcap_translator

Diese Modul ist derzeit auf dem Stand einer **BETA** Version und noch nicht im REDCap Repository verfügbar.
