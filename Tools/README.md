# Tools

Die folgenden Befehle werden im Stammverzeichnis des Repositorys ausgeführt. Ersetze `X.Y.Z` durch die gewünschte REDCap-Version. Den vollständigen Ablauf einschließlich der Prüfschritte beschreibt [TRANSLATE.md](../TRANSLATE.md). Für eigenständige Übersetzungsaufträge gilt [AGENTS.md](../AGENTS.md).

## fetch_language_json.php

Autor: **Günther Rezniczek & ChatGPT/Codex**

```bash
php Tools/fetch_language_json.php X.Y.Z
```

Das Skript ruft die deutschen und englischen Sprachdaten über die LanguageUpdater-JSON-Endpunkte ab und prüft Sprache und Version. Mit `--endpoint URL` lässt sich ein anderer Endpunkt angeben.

Für `Todo/English_NEW.ini` vergleicht das Skript die englischen Schlüssel der gewünschten Version mit der lokalen Datei `Translation/German.ini`. Es überschreibt `Todo/English_NEW.ini` mit den fehlenden englischen Einträgen. Die Angaben der installierten deutschen Übersetzung dienen nur zur Information.

Die vollständige Liste der englischen Schlüssel wird zusammen mit der Version in `Todo/English_Keys.json` gespeichert. Diese temporäre Datei wird von Git ignoriert und für die Aktualisierung des Dateikopfs benötigt.

## check_translation_batch.php

Das Skript prüft, ob PHP beide Dateien einlesen kann, alle englischen Schlüssel in der deutschen Datei vorhanden sind und die Platzhalter und Action Tags pro Schlüssel übereinstimmen. Die Reihenfolge der Schlüssel spielt keine Rolle.

Bei einer versionsbezogenen Übersetzung prüft `--strict` zusätzlich, ob die deutsche Datei überzählige Schlüssel enthält. Beachte bei ausdrücklich genehmigten Auslassungen Schritt 3 in [TRANSLATE.md](../TRANSLATE.md).

```bash
php Tools/check_translation_batch.php Todo/English_NEW.ini Todo/German_NEW.ini --strict
```

Führe den Befehl für eigenständige Übersetzungsaufträge ohne `--strict` aus. Zusätzliche deutsche Schlüssel sind dann zulässig.

## merge_language_file.php

Autor: **Günther Rezniczek**

```bash
php Tools/merge_language_file.php Todo/German_NEW.ini Translation/German.ini --insert-only
```

Verwende für versionsbezogene Übersetzungen `--insert-only`. Wenn mindestens ein Schlüssel aus der neuen Datei bereits in der Zieldatei vorhanden ist, meldet das Skript die betroffenen Schlüssel und bricht ab, ohne die Zieldatei zu ändern. Vor dem Schreiben prüft es, ob PHP die zusammengeführte Datei einlesen kann und ob alle vorhandenen und neuen Werte erhalten bleiben.

Das Skript fügt neue Schlüssel in der Nähe passender Einträge ein und ordnet numerische Bestandteile nach ihrem Zahlenwert (`prefix_9` vor `prefix_10`).

Ohne `--insert-only` ersetzt das Skript vorhandene Übersetzungen mit gleichem Schlüssel. Mit `--dry-run` lässt sich der Vorgang in beiden Modi prüfen, ohne die Zieldatei zu schreiben.

## update_language_header.php

Autor: **Günther Rezniczek & ChatGPT/Codex**

```bash
php Tools/update_language_header.php X.Y.Z
```

Das Skript aktualisiert den Dateikopf von `Translation/German.ini` auch dann, wenn keine neuen Übersetzungen erforderlich waren. Es setzt die REDCap-Version und das aktuelle Datum (Europe/Berlin) und verwendet zwei verschiedene Schlüsselvergleiche.

- **Ungenutzte Übersetzungen** stehen in der deutschen Datei, fehlen aber in der vollständigen Schlüsselliste aus `Todo/English_Keys.json`. Das Skript führt sie im Dateikopf auf und behält sie für LTS-Versionen bei.
- **Fehlende Übersetzungen** prüft das Skript nur für die Schlüssel aus der ursprünglichen `Todo/English_NEW.ini`. Es gibt die Anzahl und die betroffenen Schlüssel als Warnung aus. Die Aktualisierung bleibt erfolgreich. Bei einer leeren Eingabedatei entfällt die Warnung. Mit `--batch FILE` lässt sich ein anderer Pfad für die englische Eingabedatei angeben.

## check_language_file.php

Autor: **Günther Rezniczek**

```bash
php Tools/check_language_file.php Translation/German.ini
```

Das Skript prüft, ob PHP die gesamte Sprachdatei einlesen kann. Bei Erfolg gibt es die Anzahl der Einträge aus. Bei einem Fehler nennt es nach Möglichkeit den letzten erfolgreich eingelesenen Schlüssel, um die Fehlersuche einzugrenzen.

## prepare_upload.php

Autor: **Günther Rezniczek & ChatGPT/Codex**

Kopiere beim ersten Einsatz [UPLOAD.local.ini.example](../UPLOAD.local.ini.example) nach `UPLOAD.local.ini` im Stammverzeichnis des Repositorys. Trage dort die E-Mail-Adresse unter `translator_email` und die numerische Institutions-ID unter `lead_site` ein.

```bash
php Tools/prepare_upload.php X.Y.Z
```

Das Skript erstellt `UPLOAD.local.md` mit einem Link zum vorausgefüllten Einreichungsformular. Es verwendet die angegebene Version, die gemeinsamen Angaben aus [LANGUAGE_LIBRARY.md](../LANGUAGE_LIBRARY.md) und die lokalen Werte aus `UPLOAD.local.ini`.

Git ignoriert beide lokalen Dateien. Veröffentliche weder die Dateien noch den vorausgefüllten Link. Der Maintainer löst das CAPTCHA, lädt das Release-Archiv `German_X.Y.Z.zip` hoch, prüft die Angaben und sendet das Formular manuell ab.

## create_debug_file.php

Autor: **Christof Meigen**

Das Skript erzeugt aus der englischen und einer übersetzten Sprachdatei eine separate Datei zur Fehlersuche. Vor jedem übersetzten Text erscheint ein rotes Fragezeichen. Beim Überfahren mit der Maus werden der Sprachschlüssel und der englische Originaltext angezeigt.

## validate_language_file.html

Autor: **Günther Rezniczek**

Öffne [validate_language_file.html](validate_language_file.html) lokal im Browser und wähle eine INI-Datei aus oder füge den Text ein. Das Werkzeug benötigt weder einen Webserver noch externe JavaScript-Bibliotheken.

Die Prüfung unterstützt eine bewusst eingeschränkte REDCap-Syntax mit flachen Einträgen der Form `key = "value"`, mehrzeiligen Werten sowie maskierten und verdoppelten Anführungszeichen. Sie kann daher auch Einträge beanstanden, die PHP akzeptiert. Für die Übersetzung gelten die [deutschen Übersetzungsregeln](../Rules/German.md). Die Prüfung mit `check_language_file.php` bleibt erforderlich.

## REDCap Translation Assistant EM

Autor: **Günther Rezniczek**

Das [External Module REDCap Translation Assistant](https://github.com/grezniczek/redcap_translator) soll die lokale Verwaltung von Übersetzungen und Sprachmetadaten für die Integration in dieses Repository unterstützen. Es soll außerdem ermöglichen, REDCap-Texte direkt am Anzeigeort zu übersetzen und dabei Metadaten zu erfassen.

Der ursprüngliche Hinweis vom November 2022 beschrieb das Modul als **Beta-Version**, die damals noch nicht im REDCap Repository verfügbar war.
