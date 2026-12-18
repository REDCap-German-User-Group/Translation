# Übersetzungsregeln für REDCap

Die aktuellen Regeln für die deutsche Übersetzung stehen in [German.md](German.md).

## Historischer Kontext

Am 4. Oktober 2022 wurde in Commit `db46936` angeregt, die Terminologie mit anderen Sprachgemeinschaften abzustimmen. Zur Diskussion stand, welche REDCap-Begriffe sprachübergreifend im Original bleiben und welche nach gemeinsamen Kriterien übersetzt werden sollten.

### Ursprünglicher Hinweis in der Einleitung

> Diese Regeln sind nicht notwendiger Weise auf die Deutsche Community limitiert. Es sollte wohl eine breitere Community Diskussion angestoßen werden, ob manche Begriffe Sprachen-übergreifend nicht oder auf eine bestimmte Art übersetzt werden, um möglichst große Harmonisierung zu erreichen.

### Ergänzung im Abschnitt „Dinge, die NICHT übersetzt werden sollten“

> _Nicht notwendiger Weise limitiert auf Deutsch - Community Diskussion, ob manche Begriffe übergreifend nicht oder auf bestimmte Art übersetzt werden, um möglichst große Harmonisierung zu erreichen._

## Bereinigung von `Translation/German.ini`

- [ ] Im Fließtext deutsche typografische Anführungszeichen verwenden. Technisch erforderliche ASCII-Anführungszeichen beibehalten.
- [ ] Noch nicht übersetzte Texte in benutzerbezogenen HTML-Attributen prüfen, insbesondere `title`, `alt`, `placeholder` und `aria-label`.
- [ ] Kommentare zur Verkettung von Sprachstrings mit den aktuellen Verwendungsstellen in REDCap Core abgleichen. Veraltete Kommentare entfernen und verbleibende Abhängigkeiten dokumentieren.
- [ ] Die Terminologie im jeweiligen Kontext mit dem [Glossar](German.md#fixe-begriffe) abgleichen. Insbesondere folgende Fälle prüfen:
  - „Schaltfläche“ bei Buttons sowie „Bericht“ und „Berichte“ bei REDCap-Reports.
  - „Doppelte Dateneingabe“ einschließlich gebeugter Formen und Zusammensetzungen auf „Doppelerfassung“ umstellen, z. B. bei `rights_50` und `dashboard_44`.
  - Für „Full Data Set“ bei `rights_49` und `access_control_groups_62` „Vollständiger Datenbestand“ verwenden. Andere Vorkommen von „vollständiger Datensatz“ einzeln prüfen.
  - „Externe Module“ bei `global_142` durch „External Modules“ ersetzen.
  - Bei „Event“ und „Ereignis“, „Formular“ und „Instrument“ sowie „Sperre“, „Sperren“ und „Sperrung“ den Verwendungskontext berücksichtigen.
