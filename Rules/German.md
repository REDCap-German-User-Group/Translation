# Übersetzungsregeln / Guidelines

## Allgemein

Verwende eine natürliche, präzise und gut verständliche deutsche Sprache. Bewahre die fachliche Bedeutung des englischen Originals und berücksichtige den jeweiligen Verwendungskontext in REDCap.

Bevorzuge bei mehreren gleichwertigen Übersetzungsmöglichkeiten eine Formulierung, die das englische Original erkennen lässt. Dies erleichtert den Wechsel zwischen Sprachversionen sowie die Nutzung englischsprachiger Dokumentation, Schulungsmaterialien und Community-Beiträge.

Übersetze sinngemäß. Vermeide unnötig wörtliche Übersetzungen, englische Satzstrukturen und unübliche deutsche Wortschöpfungen.

Verwende für gleiche Konzepte möglichst einheitliche Begriffe. Berücksichtige dabei die festgelegte Terminologie und den bestehenden deutschen Sprachbestand. Übernimm offensichtlich fehlerhafte oder unpassende frühere Übersetzungen nicht ungeprüft.

- Verwende für handlungsbezogene Beschriftungen von Buttons, Menüpunkten, Links und vergleichbaren Bedienelementen den Infinitiv. Vermeide imperative Formulierungen und direkte Anreden.
- Verwende bei direkter Anrede durchgehend die höfliche Sie-Form („Sie“, „Ihnen“, „Ihr“). Verwende keine Du-Form.
- Bevorzuge natürliche und verständliche Formulierungen. Übersetze englische Konstruktionen mit „you“ nicht zwangsläufig durch direkte Anrede. Unpersönliche Formulierungen sind zulässig, wenn sie im Deutschen natürlicher wirken. In Anleitungen, Hilfetexten und Meldungen sind höfliche Aufforderungen in der Sie-Form häufig sinnvoll, z. B. „Wählen Sie ein Projekt aus.“
- Bewahre bei Aussagen aus der Perspektive des Benutzers die Ich-Form, z. B. „Ich stimme zu“.
- Verwende bei allgemeinen Personenbezeichnungen das generische Maskulinum, z. B. „Benutzer“, „Teilnehmer“, „Patienten“ und „Administratoren“.
- Vermeide Gendersternchen, Gender-Doppelpunkte, Binnen-I, Paarformen und substantivierte Partizipien als Ersatz für etablierte Personenbezeichnungen (z. B. „Teilnehmende“ statt „Teilnehmer“ oder „Nutzende“ statt „Benutzer“).
- Bewahre geschlechtsspezifische Angaben, wenn sie im englischen Original ausdrücklich enthalten oder für die fachliche Bedeutung relevant sind.
- Berücksichtige den verfügbaren Platz in der REDCap-Benutzeroberfläche. Halte insbesondere Beschriftungen von Buttons, Menüpunkten, Tabs, Spaltenüberschriften und anderen kompakten Bedienelementen möglichst kurz. Strebe eine dem englischen Original vergleichbare oder geringere Länge an, sofern Bedeutung und Verständlichkeit erhalten bleiben.
- Verwende gebräuchliche und eindeutig verständliche Abkürzungen, wenn der verfügbare Platz dies erfordert. Vermeide ungewöhnliche oder eigens konstruierte Abkürzungen.
- Prüfe bei Zweifeln den tatsächlichen Verwendungskontext im REDCap-Quellcode. Bei Fließtexten, Hilfetexten und längeren Meldungen haben Verständlichkeit und sprachliche Natürlichkeit Vorrang vor der Zeichenanzahl.
- Verwende die deutsche Rechtschreibung nach den in Deutschland geltenden Regeln. Schreibe Umlaute und ß direkt (ä, ö, ü, Ä, Ö, Ü, ß). Verwende bei vollständiger Großschreibung ebenfalls Umlaute und ersetze ß durch SS.
- Richte die Groß- und Kleinschreibung nach den deutschen Rechtschreibregeln aus. Übernimm die englische Großschreibung von Überschriften und Beschriftungen (Title Case) nicht automatisch. Behalte bewusst eingesetzte Hervorhebungen durch Großbuchstaben bei, sofern sie im Deutschen sinnvoll sind.
- Übernimm alle Platzhalter wie `{0}`, `{1:With Context Indicator}` und `{2}` vollständig und unverändert. Dies gilt auch für enthaltene Kontexthinweise. Anzahl und Häufigkeit der einzelnen Platzhalter müssen mit dem englischen Original übereinstimmen.
- Die Reihenfolge der Platzhalter darf und soll an die deutsche Satzstellung angepasst werden. Bewahre dabei die inhaltliche Zuordnung der dynamisch eingesetzten Werte.
- Behalte auch Platzhalter bei, die im Deutschen sprachlich überflüssig erscheinen, beispielsweise englische Pluralendungen. Wähle gegebenenfalls eine alternative Formulierung, die alle Platzhalter sinnvoll integriert.
- Berücksichtige bei der Formulierung mögliche dynamisch eingesetzte Werte. Vermeide nach Möglichkeit Konstruktionen, die eine bestimmte grammatische Form, ein bestimmtes Geschlecht oder einen bestimmten Numerus des eingesetzten Wertes voraussetzen. Prüfe bei Unklarheiten den tatsächlichen Verwendungskontext im REDCap-Quellcode.
- Übernimm REDCap Action Tags (z. B. `@PLACEHOLDER`, `@HIDDEN`, `@READONLY`, `@LANGUAGE-FORCE`) vollständig und unverändert. Bewahre Groß- und Kleinschreibung, Bindestriche, Unterstriche und die zugehörige Syntax.
- Dies gilt ebenso für Smart Variables, Feldreferenzen, Piping-Ausdrücke, Funktionsnamen, technische Parameter und andere syntaktische Bestandteile von REDCap-Ausdrücken.
- Übersetze in Codebeispielen ausschließlich eindeutig als frei wählbare, menschenlesbare Beispieltexte erkennbare Inhalte, sofern dadurch die technische Korrektheit und der demonstrierte Sachverhalt erhalten bleiben. Lasse im Zweifel das gesamte Beispiel unverändert.
- Verwende in INI-Dateien die von den REDCap-Übersetzungswerkzeugen unterstützte Maskierung. Maskiere doppelte ASCII-Anführungszeichen innerhalb eines Wertes mit `\"` und wörtliche Backslashes mit `\\`. Verwende keine verdoppelten Anführungszeichen (`""`) als Ersatz für die Maskierung.
- Achte darauf, dass der von PHP eingelesene Wert dem beabsichtigten Text entspricht. Eine syntaktisch gültige INI-Datei allein gewährleistet dies nicht.
- Bevorzuge im Fließtext deutsche typografische Anführungszeichen („…“). Behalte gerade ASCII-Anführungszeichen bei, wo sie technisch erforderlich sind, etwa in Codebeispielen, HTML-Attributen und REDCap-Ausdrücken.
- Bewahre HTML-Tags, deren Verschachtelung und Funktion sowie sonstige Markup-Strukturen. Übersetze den für Benutzer bestimmten Text einschließlich Linkbeschriftungen und textueller Attributwerte wie `title`, `alt`, `placeholder` und `aria-label`.
- Lasse technisch relevante Attributwerte wie URLs, IDs, CSS-Klassen, Styles, JavaScript-Code und technische Parameter unverändert. Beachte für Codebeispiele und REDCap-spezifische Ausdrücke die entsprechenden Übersetzungsregeln.
- Passe die Position von Markup-Elementen bei Bedarf an die deutsche Satzstellung an. Achte darauf, dass Hervorhebungen, Links und andere Formatierungen weiterhin die inhaltlich entsprechenden Textteile umfassen und die Markup-Struktur gültig bleibt.
- Wenn REDCap eine Meldung aus mehreren Sprachstrings und/oder dynamisch eingefügten Werten zusammensetzt, prüfe den tatsächlichen Verwendungskontext im REDCap-Quellcode. Übersetze die beteiligten Fragmente im Zusammenhang und berücksichtige ihre Reihenfolge sowie die Position und Bedeutung dynamischer Werte.
- Stelle sicher, dass die zusammengesetzte Ausgabe grammatisch korrekt und verständlich ist. Berücksichtige insbesondere notwendige Leerzeichen, Satzzeichen, Groß- und Kleinschreibung sowie die grammatischen Anschlüsse zwischen den Fragmenten. Akzeptiere bei Bedarf eine weniger natürliche Wortstellung, wenn die technische Zusammensetzung dies erfordert.
- Dokumentiere solche Abhängigkeiten unmittelbar oberhalb jedes betroffenen Sprachstrings durch einen englischsprachigen INI-Kommentar nach dem etablierten Muster (`; key_a is concatenated with strings key_b, key_c, ...`). Benenne die beteiligten Sprachschlüssel und gegebenenfalls die dynamisch eingefügten Werte.
- Kommentiere ausschließlich tatsächliche Abhängigkeiten zwischen Satzfragmenten. Eigenständige semantische Einheiten, die lediglich gemeinsam ausgegeben werden, benötigen keinen solchen Kommentar.
- Prüfe bei mehrfach verwendeten Sprachstrings die relevanten Verwendungsstellen. Die Übersetzung muss in allen betroffenen Kontexten funktionieren. Weise auf unauflösbare Konflikte hin, anstatt stillschweigend einen Verwendungskontext zu bevorzugen.

## Fixe Begriffe

Die Glossareinträge legen die bevorzugte Terminologie für die jeweiligen REDCap-Konzepte fest. Passe Groß- und Kleinschreibung, Flexion, Numerus und Satzbau an den jeweiligen Kontext an. Verwende bei zusammengesetzten Begriffen die festgelegte Terminologie sinngemäß. Übersetze nicht mechanisch anhand einzelner Wortbestandteile. Bei abweichender fachlicher Bedeutung hat der tatsächliche Verwendungskontext Vorrang.

Bei Verweisen auf Menüpunkte, Tabs und andere Navigationselemente immer die tatsächlich verwendete deutsche Beschriftung übernehmen.

Behalte die Eigennamen von Produkten, Diensten, Organisationen und Integrationen einschließlich ihrer offiziellen Schreibweise bei, sofern das Glossar keine abweichende Übersetzung vorgibt. Dies gilt beispielsweise für Twilio, Mosio, SendGrid, DocuSign und Google reCAPTCHA. Übersetze beschreibende Bestandteile außerhalb des Eigennamens und beachte bei deutschen Zusammensetzungen die Bindestrichregeln.

Unterscheide zwischen dem Ablauf eines Benutzerkontos, dem Ablauf des Zugriffs auf ein bestimmtes Projekt und der Sperrung eines Benutzerkontos. Verwende „Benutzerablauf“ und vergleichbare missverständliche Verkürzungen nicht.

| Englisch | Deutsch | Hinweise |
|---|---|---|
| Access Control Group | Access Control Group | Abkürzung ACG beibehalten. Zusammensetzungen mit Bindestrich, z. B. ACG-Zuweisung, ACG-Konformität, ACG-Name. |
| Account Expiration | Kontoablauf | Vom Ablauf des Projektzugriffs unterscheiden. |
| Action Tag | Action Tag | Plural: Action Tags. |
| Adjudicate Data | Daten adjudizieren | |
| Adjudication | Adjudizierung | Verwende im Kontext von CDP, DDP und DTS einheitlich „Adjudizierung“ und „adjudizieren“. In erläuternden Texten kann der Vorgang zusätzlich als Prüfung und Entscheidung über die Übernahme externer Daten beschrieben werden. Unterscheide zwischen zur Prüfung ausstehenden, übernommenen und ausgeschlossenen Datenwerten. |
| Advanced Logic | Erweiterte Logik | |
| Alert | Alarm | Im Zusammenhang mit der REDCap-Funktion „Alerts & Notifications“ als „Alarm“ übersetzen. Bei allgemeinen Warnmeldungen kontextabhängig übersetzen. Alert logs → Alarm-Logs. |
| Allocation Table | Zuteilungstabelle | Im Kontext der Randomisierung. |
| Analysis/Cleanup | Analyse/Bereinigung | |
| API Request | API-Anfrage | Von „API Call“ („API-Aufruf“) unterscheiden. |
| API Token | API-Token | Plural: API-Tokens. |
| Arm | Arm | Plural: Arme. Technische Bezeichner und API-Parameter unverändert lassen. |
| Automated Survey Invitations | Automatisierte Umfrageeinladungen | |
| Base Language | Basissprache | |
| Branching Logic | Verzweigungslogik | Auch in Zusammensetzungen verwenden, z. B. „Verzweigungslogik-Editor“. |
| Button | Button | „Schaltfläche“ vermeiden. |
| Calculated Field | Berechnetes Feld | |
| Calculation | Berechnung | |
| Calculation Equation | Berechnungsformel | |
| Checkbox | Checkbox | Plural: Checkboxen. Feldtyp: „Mehrfachauswahl – Checkboxen“. |
| Choice | Option | Bei Bedarf auch „Auswahloption“. |
| Choice Code | Optionscode | |
| Choice Label | Optionslabel | |
| Classic Project | Klassisches Projekt | |
| Clinical Data Interoperability Services | Clinical Data Interoperability Services | Abkürzung CDIS beibehalten. |
| Clinical Data Mart | Clinical Data Mart | Abkürzung CDM beibehalten. |
| Clinical Data Pull | Clinical Data Pull | Abkürzung CDP beibehalten. |
| Codebook | Codebook | |
| Complete | Vollständig | Als Formularstatus. Vom Projektstatus „Completed“ (Abgeschlossen) unterscheiden. |
| Completed | Abgeschlossen | Als Projektstatus großschreiben. |
| Conditional Logic | Bedingte Logik | |
| Consent Form | Einwilligungsformular | |
| Control Center | Control Center | |
| CSV Delimiter | CSV-Trennzeichen | |
| Custom Rule | Benutzerdefinierte Regel | |
| DAG Switcher | DAG Switcher | |
| Data Access Group | Zugriffsgruppe | Abkürzungen DAG und DAGs beibehalten. |
| Data Collection | Datenerhebung | |
| Data Collection Instrument | Datenerhebungsinstrument | Unterscheide zwischen „Datenerhebung“ (Data Collection) und „Dateneingabe“ (Data Entry). Verwende „Datenerfassung“ nicht als beliebig austauschbares Synonym. |
| Data Comparison Tool | Datenvergleich | |
| Data Dictionary | Data Dictionary | REDCap-spezifischen Begriff unverändert beibehalten. In Zusammensetzungen Bindestriche verwenden, z. B. Data-Dictionary-Import. |
| Data Entry | Dateneingabe | |
| Data Entry Form | Eingabeformular | |
| Data Entry Trigger | Dateneingabe-Trigger | Abkürzung DET beibehalten, wo sie im Original verwendet wird. |
| Data Export | Datenexport | |
| Data Export Rights | Datenexportrechte | |
| Data Exports, Reports, and Stats | Datenexporte, Reports und Statistiken | Bezeichnung in der Navigation. |
| Data History | Datenhistorie | |
| Data Import | Datenimport | |
| Data Import Tool | Datenimport-Tool | |
| Data Quality | Datenqualität | |
| Data Quality Rule | Datenqualitätsregel | |
| Data Query | Datenrückfrage / Datenabfrage | „Datenrückfrage“ im Data Resolution Workflow (DRW). „Datenabfrage“ bei Datenbankabfragen oder beim Abrufen von Daten. |
| Data Resolution Workflow | Data Resolution Workflow | Abkürzung DRW beibehalten. |
| Data Set / Dataset | Datenbestand | Verwende „Datensatz“ für „Record“ und „Datenbestand“ für „Data Set“ bzw. „Dataset“. Je nach Kontext kann auch „Datenmenge“, „Daten“ oder ein spezifischerer Begriff wie „Datenreihe“ bei Diagrammen angemessen sein. Vermeide Verwechslungen zwischen einem einzelnen Datensatz und einer Gesamtheit von Datensätzen. |
| Data Transfer Service(s) | Data Transfer Service(s) | Abkürzung DTS beibehalten. |
| Data Validation | Datenvalidierung | |
| Data Viewing Rights | Datenanzeigerechte | |
| Define My Events | Events definieren | |
| De-Identified | De-identifiziert | Substantiv: De-Identifizierung. Nicht durch „anonymisiert“ oder „pseudonymisiert“ ersetzen. |
| Descriptive Field | Beschreibendes Feld | |
| Designate Instruments for My Events | Instrumente den Events zuweisen | |
| Development | Entwicklung | Als Projektstatus. |
| Discrepancy | Diskrepanz | |
| Display Language | Anzeigesprache | |
| Double Data Entry | Doppelerfassung | |
| Draft Mode | Entwurfsmodus | |
| Draft Preview Mode | Entwurfsvorschau-Modus | Von „Draft Mode“ (Entwurfsmodus) unterscheiden. |
| Drop-down List | Dropdown-Liste | Feldtyp: „Einzelauswahl – Dropdown-Liste“. |
| Dynamic Data Pull | Dynamic Data Pull | Abkürzung DDP beibehalten. |
| e-Consent | e-Consent | Schreibweise einschließlich Groß- und Kleinschreibung beibehalten. |
| e-Consent Form | e-Consent-Formular | |
| e-Consent Framework | e-Consent Framework | |
| EHR | EHR | Abkürzung beibehalten, z. B. EHR-Zugriff. |
| EHR Launch | EHR-Launch | |
| Enter Draft Mode | Entwurfsmodus starten | |
| E-signature | E-Signatur | Plural: E-Signaturen. |
| Event | Event | Plural: Events. Im Kontext der longitudinalen Projektstruktur immer „Event“ verwenden. Bei allgemeinen Ereignissen kontextabhängig übersetzen. |
| Event Name | Eventname | |
| Expiration Date | Ablaufdatum | |
| External Module | External Module | Plural: External Modules. |
| FHIR Endpoint | FHIR-Endpunkt | |
| FHIR Resource | FHIR-Ressource | |
| Field | Feld | |
| Field Annotation | Feldannotation | Von „Field Note“ (Feldnotiz) unterscheiden. |
| Field Comment | Feldkommentar | Von „Field Note“ (Feldnotiz) und „Field Annotation“ (Feldannotation) unterscheiden. |
| Field Comment Log | Feldkommentar-Log | |
| Field Embedding | Feldeinbettung | |
| Field Label | Feldlabel | |
| Field Mapping | Feldzuordnung | „Map a field“ mit „Ein Feld zuordnen“ übersetzen, „Mapped fields“ mit „Zugeordnete Felder“. „Mapping“ in etablierten Funktionsnamen wie „EHR-Mapping-Hilfe“ beibehalten. |
| Field Name | Feldname | Die Unterscheidung zwischen „Field Name“ und „Variable Name“ im englischen Original beibehalten. |
| Field Note | Feldnotiz | Von „Field Annotation“ (Feldannotation) unterscheiden. |
| Field Type | Feldtyp | |
| Field Validation | Feldvalidierung | |
| File Download | Datei-Download | Aktion: „Datei herunterladen“. |
| File Repository | Datei-Repository | |
| File Upload | Datei-Upload | Aktion: „Datei hochladen“. |
| File Upload Field | Datei-Upload-Feld | |
| Filter Logic | Filterlogik | |
| Form | Formular | Die im englischen Original verwendete Unterscheidung zwischen „Form“ und „Instrument“ beibehalten. Die Begriffe nicht eigenmächtig vereinheitlichen. |
| Form Display Logic | Form Display Logic | Abkürzung FDL beibehalten. |
| Form Name | Formularname | Von „Instrument Name“ (Instrumentname) unterscheiden. |
| Form Status | Formularstatus | |
| Full Access | Vollzugriff | |
| Full Data Set | Vollständiger Datenbestand | |
| Home | Start | Im Menü „Projektverwaltung“. |
| Identifier | Identifikator | Verwende „Identifikator“ im Kontext identifizierender Informationen und der De-Identifizierung. Bei technischen Kennzeichnungen je nach Kontext „Kennung“, „ID“ oder den etablierten Fachbegriff verwenden. |
| Identifier Field | Identifikatorfeld | |
| Incomplete | Unvollständig | Als Formularstatus. |
| Instance | Instanz | |
| Instant Adjudication | Sofort-Adjudizierung | |
| Instrument | Instrument | Siehe auch „Form“. |
| Instrument Name | Instrumentname | |
| Language File | Sprachdatei | |
| Language File Updater | Sprachdatei-Updater | |
| Language ID | Sprach-ID | |
| Language Preference | Sprachpräferenz | |
| Language Selector | Sprachauswahl | |
| Live Filter | Live-Filter | |
| Lock / Locking | Sperre / Sperren | Aktion: „Sperren“ / „Entsperren“ (Lock / Unlock). Zustand: „Gesperrt“ / „Entsperrt“ (Locked / Unlocked). Substantiv: „Sperre“ (Lock). Vorgang: „Sperrung“ oder „Sperren“ (Locking). |
| Logging | Logging | Zusammensetzungen mit „-Log“, z. B. E-Mail-Log. |
| Logic Editor | Logik-Editor | |
| Longitudinal Project | Longitudinales Projekt | |
| Mapping Helper | Mapping-Hilfe | „EHR Mapping Helper“ als „EHR-Mapping-Hilfe“ übersetzen. |
| Matrix Group | Matrixgruppe | „Matrix Group Name“ als „Matrixgruppenname“ übersetzen. |
| Matrix of Fields | Feldmatrix | |
| Metadata | Metadaten | |
| Missing Data Code | Missing Data Code | Plural: Missing Data Codes (MDCs). |
| Missing Value | Fehlender Wert | |
| Mobile App | Mobile App | Bei Zusammensetzungen mit Bindestrichen, z. B. Mobile-App-Übersicht. |
| Move to Production | In Produktion verschieben | |
| Multi-Language Management | Multi-Language Management | Abkürzung MLM beibehalten. |
| Multiple Choice Field | Multiple-Choice-Feld | Verwende „Multiple-Choice-Feld“ als Oberbegriff für Felder mit vorgegebenen Auswahloptionen. Unterscheide zwischen „Einzelauswahl“ (Single Answer) und „Mehrfachauswahl“ (Multiple Answers). Übersetze „Multiple Choice“ nicht pauschal mit „Mehrfachauswahl“. |
| My Projects | Meine Projekte | |
| MyCap | MyCap | |
| MyCap Mobile App | MyCap Mobile App | |
| No Access | Kein Zugriff | |
| Notification | Benachrichtigung | Die Unterscheidung zwischen „Alert“ (Alarm) und „Notification“ (Benachrichtigung) beibehalten. „Alerts & Notifications“ als „Alarme & Benachrichtigungen“ übersetzen. |
| Online Designer | Online Designer | |
| Outlier | Ausreißer | |
| P.I. | P.I. | Abkürzung beibehalten. |
| Participant | Teilnehmer | |
| Participant List | Teilnehmerliste | |
| PDF Auto-Archiver | PDF Auto-Archiver | Funktionsbezeichnung beibehalten. |
| PDF Snapshot | PDF-Snapshot | |
| Piping | Piping | Nicht übersetzen. |
| Playground | Playground | Insbesondere „API Playground“ unverändert beibehalten. |
| Pre-defined Rule | Vordefinierte Regel | |
| Production | Produktion | Als Projektstatus. |
| Project | Projekt | |
| Project Administrator Group | Projektadministratorgruppe | Abkürzungen PAG und PAGs beibehalten. |
| Project Dashboard | Projekt-Dashboard | |
| Project Design and Setup | Projektdesign und -einrichtung | Bezeichnung des Benutzerrechts. |
| Project Home | Projektstart | |
| Project Home and Design | Projektverwaltung | |
| Project ID | Projekt-ID | |
| Project Owner | Projektverantwortlicher | Im Sinne von REDCap ein Benutzer mit Rechten für das Projektdesign oder die Verwaltung der Benutzerrechte. |
| Project Purpose | Projektzweck | |
| Project Revision History | Projektänderungsverlauf | |
| Project Settings | Projekteinstellungen | |
| Project Setup | Projekt-Setup | |
| Project Status | Projektstatus | |
| Project Title | Projekttitel | |
| Project XML File | Projekt-XML-Datei | |
| Public Report | Öffentlicher Report | |
| Public Survey Link | Öffentlicher Fragebogenlink | |
| Radio Button | Radio-Button | Plural: Radio-Buttons. Feldtyp: „Einzelauswahl – Radio-Buttons“. |
| Randomization | Randomisierung | |
| Randomization Model | Randomisierungsmodell | |
| Rapid Retrieval | Rapid Retrieval | Nicht übersetzen. |
| Raw Data | Rohdaten | |
| Raw Data Value | Rohdatenwert | |
| Raw Value | Rohwert | |
| Read Only | Schreibgeschützt | Bei Zugriffsrechten und Berechtigungen. |
| Real-time Execution | Echtzeit-Ausführung | |
| Record | Datensatz | Plural: Datensätze. |
| Record Auto-Numbering | Automatische Datensatznummerierung | |
| Record Home Page | Datensatz-Übersicht | Übersicht über einen einzelnen Datensatz. Vom Datensatzstatus-Dashboard unterscheiden. |
| Record ID | Datensatz-ID | Die Unterscheidung zwischen „Record ID“, „Record Name“ und „Record Label“ im englischen Original beibehalten, auch wenn sich die Begriffe im jeweiligen Kontext auf denselben Datensatz beziehen. |
| Record Label | Datensatzlabel | Siehe auch „Record ID“. |
| Record List Cache | Datensatzlisten-Cache | |
| Record Name | Datensatzname | Siehe auch „Record ID“. |
| Record Status Dashboard | Datensatzstatus-Dashboard | |
| REDCap Community | REDCap Community | |
| REDCap Consortium | REDCap-Konsortium | |
| REDCap Messenger | REDCap Messenger | |
| REDCap Mobile App | REDCap Mobile App | |
| REDCap SHARE | REDCap SHARE | Groß- und Kleinschreibung beibehalten. |
| REDCap Shared Library | REDCap Shared Library | |
| Remove All Identifier Fields | Alle Identifikatorfelder entfernen | Bezeichnung des Exportrechts. |
| Repeat Instance | Wiederholungsinstanz | Unterscheide zwischen der Wiederholbarkeit eines Instruments oder Events und einer konkreten Wiederholungsinstanz. Verwende „wiederholbar“ für die konfigurierte Eigenschaft und „Wiederholungsinstanz“ für eine konkrete Instanz. |
| Repeating Event | Wiederholbares Event | Siehe auch „Repeat Instance“. |
| Repeating Instrument | Wiederholbares Instrument | Siehe auch „Repeat Instance“. |
| Repeating Instruments and Events | Wiederholbare Instrumente und Events | |
| Report | Report | Plural: Reports. Bei REDCap-Reports „Bericht“ vermeiden. |
| Report ID | Report-ID | |
| Report Name | Reportname | |
| Required Field | Pflichtfeld | |
| Rich Text Editor | Rich-Text-Editor | |
| Role | Rolle | |
| Scheduling Module | Planungsmodul | |
| Secondary Unique Field | Sekundäres eindeutiges Feld | |
| Section Header | Abschnittsüberschrift | |
| Send-It | Send-It | |
| Setup | Setup | Im Menü „Projektverwaltung“. |
| Signature | Unterschrift | Von „E-Signatur“ (E-signature) und „digitale Signatur“ (cryptographic signature) unterscheiden. |
| Smart Variables | Smart Variables | Singular: Smart Variable. |
| Snapshot | Snapshot | Plural: Snapshots. |
| Special Function | Spezialfunktion | |
| Stop Action | Stop Action | Plural: Stop Actions. „Stop-Aktion“ vermeiden. |
| Submit Changes for Review | Änderungen zur Prüfung einreichen | |
| Super API Token | Super-API-Token | Plural: Super-API-Tokens. |
| Survey | Fragebogen / Umfrage | Verwende „Fragebogen“, wenn das konkrete, als Survey bereitgestellte Instrument gemeint ist. Verwende „Umfrage“, wenn die Durchführung, Organisation, Teilnahme oder der allgemeine Vorgang einer Befragung im Vordergrund steht. Berücksichtige bei zusammengesetzten Begriffen die etablierte REDCap-Terminologie. |
| Survey Access Code | Fragebogen-Zugangscode | |
| Survey Completion | Fragebogenabschluss | |
| Survey Distribution Tools | Umfrage-Verteilungstools | |
| Survey Invitation | Umfrageeinladung | |
| Survey Link | Fragebogenlink | |
| Survey Login | Fragebogen-Login | |
| Survey Page | Fragebogenseite | |
| Survey Participant | Umfrageteilnehmer | |
| Survey Queue | Fragebogenliste | |
| Survey Queue Link | Link zur Fragebogenliste | |
| Survey Response | Fragebogenantwort | |
| Survey Response Status | Status der Fragebogenantwort | Von „Survey Status“ (Fragebogenstatus) unterscheiden. |
| Survey Return Code | Fragebogen-Rückkehrcode | Bei eindeutigem Bezug genügt „Rückkehrcode“. |
| Survey Settings | Umfrageeinstellungen | |
| Survey Status | Fragebogenstatus | Aktiv- oder Offline-Status des Fragebogens. Vom Bearbeitungsstatus einer einzelnen Antwort unterscheiden. |
| Survey Title | Fragebogentitel | |
| Syntax Error | Syntaxfehler | |
| Text Validation | Textvalidierung | |
| Tool | Tool | In Zusammensetzungen mit Bindestrich, z. B. Datenimport-Tool. Gegebenenfalls weglassen, z. B. Datenimport oder Datenvergleich. |
| Tutorials | Tutorials | Singular: Tutorial. |
| Two-Factor Authentication | Zwei-Faktor-Authentifizierung | Abkürzung 2FA beibehalten. |
| Unique Event Name | Eindeutiger Eventname | |
| Unverified | Ungeprüft | Als Formularstatus. |
| User | Benutzer | |
| User Access | Benutzerzugriff | |
| User Access Dashboard | User Access Dashboard | Etablierte Funktionsbezeichnung beibehalten. |
| User Account | Benutzerkonto | |
| User Expiration | Ablauf des Benutzerzugriffs | Bei projektbezogenem Zugriff „Ablauf des Projektzugriffs“. Je nach Kontext auch „Zugriff läuft ab am“ oder „Ablaufdatum“, sofern der Bezug eindeutig ist. |
| User Privileges | Benutzerrechte | Wie „User Rights“. |
| User Rights | Benutzerrechte | |
| User Role | Benutzerrolle | |
| Username | Benutzername | |
| Validation | Validierung | |
| Validation Error | Validierungsfehler | |
| Validation Type | Validierungstyp | |
| Variable Name | Variablenname | Siehe auch „Field Name“. |
| View & Edit | Anzeigen & Bearbeiten | Bei Zugriffsrechten und Berechtigungen. |

## Technische Begriffe und Fehlermeldungen

- Übersetze technische Erläuterungen, Hinweise und Fehlermeldungen, die für Benutzer oder Administratoren bestimmt sind, in verständliches Deutsch. Verwende dabei die etablierte Fachterminologie.
- Behalte technische Bezeichner wie Dateinamen, Pfade, Funktionsnamen, API-Parameter, SQL-Anweisungen, Konfigurationsoptionen, Konfigurationswerte und Fehlercodes unverändert bei.
- Behalte wörtlich wiedergegebene Fehlermeldungen externer Systeme, Bibliotheken und Laufzeitumgebungen unverändert bei. Übersetze den erläuternden Begleittext.
- Lasse ausschließlich für Entwickler oder die technische Fehlerdiagnose bestimmte Meldungen, insbesondere API-Fehlermeldungen, im englischen Original. Dies erleichtert die internationale Kommunikation, die Fehlersuche und die Erstellung von Bug Reports.
