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
  - Bei `rights_61` „Nur Lesen“ durch „Schreibgeschützt“ ersetzen und weitere Berechtigungsbezeichnungen auf einheitliche Verwendung prüfen.
  - Für das Bild einer Unterschrift bei `survey_1147` „Unterschrift“ statt „Signatur“ verwenden. Dabei E-Signaturen und kryptografische Signaturen gesondert behandeln.
  - Die Funktionsbezeichnung „Wiederholte Instrumente und Events“ auf „Wiederholbare Instrumente und Events“ umstellen, insbesondere bei `setup_146` und `rep_forms_events_01`. Verweise, gebeugte Formen und Einzahlvarianten (u. a. `design_1105`, `design_1106`) im Kontext prüfen. Zwischen der Möglichkeit einer Wiederholung und einer tatsächlich erfolgten Wiederholung unterscheiden.
  - Zusammensetzungen mit „Survey“ auf einheitliche Verwendung von „Fragebogen“ und „Umfrage“ im jeweiligen Kontext prüfen.
    - [ ] „Survey Queue“ und „Umfrage-Warteschlange“ als „Fragebogenliste“ bezeichnen. Auch Links und Verweise prüfen (`survey_505`, `survey_512`, `piping_16`, `multilang_458`).
    - [ ] „Fragebogenlink“ statt „Umfragelink“ verwenden, einschließlich „Öffentlicher Fragebogenlink“ (`survey_124`, `api_58`, `survey_1118`, `survey_279`).
    - [ ] „Fragebogen-Zugangscode“ (`survey_628`), „Fragebogen-Login“ (`survey_573`) und „Umfrage-Verteilungstools“ (`app_24`) samt Verweisen vereinheitlichen.
    - [ ] „Fragebogenstatus“ für den Aktiv- oder Offline-Status verwenden (`survey_374`). „Umfrageeinstellungen“ beibehalten (`survey_314`, `multilang_63`).
    - [ ] „Fragebogenteilnehmer“ bei `dashboard_73` durch „Umfrageteilnehmer“ ersetzen. „Fragebogenantwort“ und „Fragebogenabschluss“ auch in Zusammensetzungen prüfen (`survey_1497`, `survey_747`).
  - [ ] Bei `api_97` die Gruppenbeschriftung „Arms“ im API Playground auf „Arme“ umstellen. Technische Bezeichner und API-Parameter unverändert lassen.
  - [ ] Die zehn Fundstellen von „Datenwörterbuch“ im CDIS-Projekt-Setup prüfen und „Data Dictionary“ verwenden, auch in Zusammensetzungen wie „Data-Dictionary-Import“.
  - [ ] „Feldanmerkung“ und „Feldanmerkungen“ bei `syntax_editor_100`, `syntax_editor_101` und `syntax_editor_115` durch die passenden Formen von „Feldannotation“ ersetzen. „Feldnotiz“ weiterhin für „Field Note“ verwenden.
  - [ ] „Feldbeschriftung“ bei `report_builder_30`, `report_builder_206`, `report_builder_208`, `identifier_check_06` und `multilang_unique_data_entry_field_conflict_prompt` im Kontext auf „Feldlabel“ umstellen. Platzhalter unverändert lassen.
  - [ ] Bei Feld- und Variablennamen sowie Datensatz-ID, Datensatzname und Datensatzlabel die begriffliche Zuordnung mit dem englischen Original abgleichen.
  - [ ] Auch außerhalb der Funktionsbezeichnung zwischen wiederholbaren Instrumenten oder Events und konkreten Wiederholungsinstanzen unterscheiden. Insbesondere `global_138`, `design_1105` und `design_1106` prüfen.
  - [ ] „Branching Logic“ und „Branching-Logic-“ in Benutzertexten durch „Verzweigungslogik“ ersetzen. Zusammensetzungen wie bei `design_1056` bei Bedarf auflösen, z. B. „Syntaxfehler in der Verzweigungslogik“.
  - [ ] „Berechnungsgleichung“ durch „Berechnungsformel“ ersetzen, auch in Zusammensetzungen (z. B. `design_163`, `design_1057` und `form_renderer_67`).
  - [ ] Im Data Resolution Workflow „Datenabfrage“ und „Datenabfragen“ auf „Datenrückfrage“ und „Datenrückfragen“ umstellen (z. B. `dataqueries_264`, `dataqueries_318` und `dataqueries_321`). Bei Datenbankabfragen und Datenabrufen „Datenabfrage“ beibehalten.
  - [ ] „Stop-Aktion“, „Stopp-Aktion“ und „Stoppaktion“ auf „Stop Action“ bzw. „Stop Actions“ vereinheitlichen (z. B. `multilang_260`, `econsent_stop_action_notice` und `info_data_collection_features`).
  - [ ] „Echtzeitausführung“ bei `data_quality_import_invalid_realtime` an „Echtzeit-Ausführung“ bei `dataqueries_123` und `dataqueries_337` angleichen. Bei `syntax_editor_247` und `dataqueries_79` prüfen, ob „Spezialfunktion“ bzw. „Spezialfunktionen“ wie bei `design_839` gemeint ist.
  - [ ] „Project Revision History“ in der Navigation und in allen Verweisen einheitlich mit „Projektänderungsverlauf“ übersetzen (`app_18`, `design_689` und `design_691`).
  - [ ] „Draft Mode“ in den Benutzertexten durch „Entwurfsmodus“ ersetzen (z. B. `multilang_221`, `system_config_199` und `rewards_project_draft_mode_disabled_criterion_title`). Bei `design_148` prüfen, ob das Satzfragment „dem Entwurfsmodus vorhanden sind“ noch zum Verwendungskontext passt.
  - [ ] Für den Wechsel in den Projektstatus „Produktion“ die Beschriftung „In Produktion verschieben“ verwenden. Varianten wie „In Produktionsstatus verschieben“ bei `edit_project_09` und `setup_141` mit `edit_project_07` und `setup_43` abgleichen.
  - [ ] „Datenansichtsrechte“ an „Datenanzeigerechte“ bei `rights_373` angleichen (z. B. `access_control_groups_122`, `design_1362` und `draft_mode_31`).
  - [ ] „Benutzerablauf“ und „Projektablauf des Benutzers“ durch eindeutige Angaben zum Ablauf des Zugriffs ersetzen (z. B. `rights_201`, `rights_203`, `rights_204` und `rights_425`). Vom Ablauf oder der Sperrung des Benutzerkontos unterscheiden.
  - [ ] „Benutzerberechtigungen“ durch „Benutzerrechte“ ersetzen, wo „User Privileges“ und „User Rights“ dieselben REDCap-Rechte bezeichnen (z. B. `rights_153`, `rights_178` und `rights_390`).
  - [ ] „Datensatz“ für „Data Set“ bzw. „Dataset“ insbesondere in der API-Dokumentation und beim Datenimport prüfen (z. B. `api_docs_085` und `data_import_tool_296`). Bei einer Gesamtheit von Datensätzen je nach Kontext „Datenbestand“ oder „Daten“ verwenden, z. B. „die Daten eines Reports“. „Datenreihen“ bei `syntax_catalog_35` beibehalten.
  - [ ] Verweise auf das „Data Comparison Tool“ wie „Datenvergleichs-Tool“ bei `data_comp_tool_48` an die Menübezeichnung „Datenvergleich“ bei `app_02` angleichen.
  - [ ] „Report-Name“ bei `report_builder_42` und weiteren Vorkommen auf „Reportname“ vereinheitlichen (vgl. `rewards_report_report_name_optional`).
  - [ ] „Datei-Upload“ und „Datei-Download“ einheitlich schreiben (vgl. `info_29` und `sendit_41`). Auch Feldtypen und Zusammensetzungen prüfen, z. B. „File-Upload-Felder“ bei `alerts_166` in „Datei-Upload-Felder“ ändern.
  - [ ] „Rich Text Editor“ bei `design_783` und weiteren Vorkommen an „Rich-Text-Editor“ bei `multilang_90` angleichen.
  - [ ] „Identifier“ im Kontext prüfen. Zwischen „Identifikator“ bei identifizierenden Informationen (z. B. `data_export_tool_92`) und technischen Bezeichnungen wie „Kennung“ (z. B. `cdis_pm_ehr_manager_review_field_identifier`) unterscheiden.
  - [ ] „Mehrsprachenverwaltung“ durch „Multi-Language Management“ ersetzen, wenn die REDCap-Funktion gemeint ist (z. B. `syntax_diag_26`, `syntax_diag_27` und `syntax_diag_28`).
  - [ ] „eConsent“ in Benutzertexten auf „e-Consent“ vereinheitlichen, auch in Zusammensetzungen (z. B. `multilang_194` und `multilang_395`).
  - [ ] „REDCap Consortium“ wie bei `shared_library_36` mit „REDCap-Konsortium“ übersetzen. Auch `dashboard_53` und Zusammensetzungen wie bei `check_056` prüfen.
  - [ ] „Scheduling-Modul“ bei `training_res_19` und weiteren Vorkommen an „Planungsmodul“ bei `define_events_19` angleichen.
  - [ ] „Feldmapping“ durch „Feldzuordnung“ ersetzen (vgl. `ws_44` und `data_export_tool_241`). Zusammensetzungen bei Bedarf auflösen und auch die zugehörigen Verben prüfen.
  - [ ] „Mapping Helper“ bei `control_center_4894` als „Mapping-Hilfe“ bezeichnen. Bei „EHR Mapping Helper“ die Bezeichnung „EHR-Mapping-Hilfe“ wie bei `mapping_helper_01` verwenden.
  - [ ] In CDP, DDP und DTS die Bezeichnungen für „Adjudication“, „Adjudicate Data“ und „Instant Adjudication“ auf „Adjudizierung“, „Daten adjudizieren“ und „Sofort-Adjudizierung“ abstimmen (z. B. `home_28`, `data_entry_378`, `ws_20`, `cdp_review_unavailable` und `cc_cdp_auto_adjudication_label`). In Statusangaben und Erläuterungen zwischen ausstehenden, übernommenen und ausgeschlossenen Werten unterscheiden (vgl. `ws_360`, `ws_368` und `ws_369`).
  - [ ] „Datenerfassungsinstrument“ bei `global_35` und weiteren Vorkommen an „Datenerhebungsinstrument“ bei `dashboard_36` angleichen. Datenerhebung und Dateneingabe im jeweiligen Kontext unterscheiden.
  - [ ] „Datensatz-Startseite“ und noch unübersetzte Verweise auf „Record Home Page“ durch „Datensatz-Übersicht“ ersetzen (z. B. `grid_42`, `grid_53`, `data_entry_55` und `data_access_groups_18`). Verweise auf das Datensatzstatus-Dashboard getrennt behandeln.
  - [ ] „Mehrfachauswahl“ bei „Multiple Choice“ prüfen. Die Feldtypen bei `design_65`, `design_66` und `design_67` als „Einzelauswahl – Radio-Buttons“, „Einzelauswahl – Dropdown-Liste“ und „Mehrfachauswahl – Checkboxen“ bezeichnen. Für den Oberbegriff „Multiple-Choice-Feld“ verwenden.
  - [ ] „Drop-down-Liste“ und „Dropdown-Liste“ auf „Dropdown-Liste“ vereinheitlichen (vgl. `design_66` und `setup_117`).
  - [ ] Im Online Designer, in MLM und im Syntaxeditor „Option“, „Optionscode“ und „Optionslabel“ einheitlich verwenden. Insbesondere „Auswahlcode“ und „Auswahl-Label“ prüfen (vgl. `design_1482`, `design_1309`, `multilang_790` und `syntax_editor_34`).
  - [ ] „Matrix-Gruppenname“ bei `database_mods_132` an „Matrixgruppenname“ bei `design_300` angleichen.
  - [ ] „Umfragetitel“ bei `survey_49` und weiteren Vorkommen auf „Fragebogentitel“ umstellen (vgl. `design_407` und `multilang_268`).
  - [ ] „Umfrage-Rückkehrcode“ durch „Fragebogen-Rückkehrcode“ ersetzen (z. B. `api_60` und `api_docs_154`). Bei eindeutigem Bezug „Rückkehrcode“ wie bei `survey_118` beibehalten.
  - [ ] Die Bezeichnungen für die automatische Datensatznummerierung vereinheitlichen (z. B. `edit_project_43`, `setup_94` und `data_import_tool_385`).
  - [ ] „Super API Token“ und „Super API Tokens“ an die Schreibweise „Super-API-Token“ bzw. „Super-API-Tokens“ angleichen (vgl. `control_center_4515`, `control_center_4523` und `api_docs_208`).
  - [ ] Schreibweise von „REDCap SHARE“ und Bindestriche in Zusammensetzungen prüfen, z. B. „REDCap-SHARE-Projekt“ bei `cdis_pm_project_orgs_fallback_project_title` und „REDCap-SHARE-Mappings“ bei `cdis_pm_export_mappings_label`.
  - [ ] „Teilnehmende“, „Nutzende“ und ähnliche Formen einschließlich ihrer Flexionsformen im Kontext prüfen, insbesondere in MyCap, bei Umfragen, in Rewards und bei e-Consent (z. B. `mycap_mobile_app_01`, `survey_230`, `rewards_stats_total_participants_compensated` und `econsent_131`). Für allgemeine Personenbezeichnungen „Teilnehmer“, „Benutzer“ usw. gemäß Glossar verwenden. Adjektivische Verwendungen wie „nutzende Institutionen“ bei `cdis_pm_fhir_23` davon unterscheiden.
- [ ] Bei `multilang_200` den Tippfehler `@LANUGAGE-CURRENT-FORM` zu `@LANGUAGE-CURRENT-FORM` korrigieren. `@LANGUAGE-CURRENT-SURVEY` unverändert lassen.
- [ ] `docs_1161` und `docs_1162` mit dem englischen Original der Zielversion abgleichen. In `Todo/English.ini` ist `docs_1161` eine Überschrift ohne Platzhalter, in `Translation/German.ini` enthält der Schlüssel einen Erklärungstext mit `{0}` und `{1}`. Prüfen, ob dieser Text nur zu `docs_1162` gehört.
