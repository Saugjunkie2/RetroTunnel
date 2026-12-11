# BASE-000 (SQL-FIRST-GRUNDLAGE), FASSUNG v1.8 - SCHMALE BESTAETIGUNG (P007)

Datum: 2026-12-10
Pruefgegenstand: Modul BASE-000 (base/BASE-000_SQL_FIRST/), Fassung v1.8, Commit 0d9dd8a (Lesestand W = scratchpad/gate/wt31). Bestaetigung der Einarbeitung von BF-0145 (Rest F-G005-04) und BF-0146 (F-G006-01 bis -11) und Suche nach neuen Fehlern aus der Einarbeitung.
Kennungen: Urteile BF-0145-P007, BF-0146-P007; neue Befunde F-G007-01 ff.
Zeilenangaben: "010" = BASE-000_010_DATENBANK_UND_SICHERHEITSZONEN.txt, "000" = BASE-000_000_INDEX.txt, "050" = BASE-000_050_INVARIANTEN.txt, "060" = BASE-000_060_TESTS_UND_VALIDIERUNG.txt, alle am Lesestand W (Endstand v1.8). Beurteilt wird am Text, nicht am Changelog.

## LESEBELEG
- VOLLSTAENDIG gelesen: 010 (Z.1-1376, zwei Aufrufe Z.1-690 und 691-1376), 000 (755 Z.), 050 (171 Z.), 060 (475 Z.).
- IN TEILEN gelesen: governance/pruefungen/BASE-000_BESTAETIGUNG_V17_2026-12-10.md Z.43-183; 03_CHANGELOG.txt Z.17-87; REVIEW_STANDARD.txt Z.283-347 und 650-757.
- NACHGESCHLAGEN (gezielt): G/P007_DIFF.txt (Suche nach fuenf Mustern mit vier Zeilen Umgebung; Treffer Z.378-393 und Z.819-849; nur um zu sehen, was sich geaendert hat); base/BASE-005_PLATFORM_CORE/BASE-005_060_SECRET_MANAGEMENT.txt Z.85-140; BASE-005_095_TESTS_UND_VALIDIERUNG.txt Z.96-107.
- NICHT gelesen: die 14 unveraenderten Dateien des Moduls, BASE-005_070, BASE-020_030 Abschnitt 7, 04_PHASE_PLAN. Aussagen ueber sie sind Schluesse. Die Formpruefungen (Nummerierung, Verweise, Zaehlbereiche) habe ich nicht wiederholt.

## 1. GESAMTURTEIL
Der Rest von F-G005-04 und der MAJOR F-G006-01 sind behoben: Nach einem Abbruch in W3 oder W4 steht die Marke im Buch, Schritt 5 entfaellt, und eine neue Wiederherstellung von W1 an fuehrt heraus; sonst sichert der Ablauf "soweit system_backup lesen darf", ohne dass die Mindestregel oder "nie als Quelle" fallen. Von F-G006-01 bis -11 sind 8 behoben und 3 teilweise (-05, -08, -09). Die Einarbeitung hat keinen BLOCKER und keinen MAJOR erzeugt, aber 3 MINOR und 4 NICE neue Befunde; der gewichtigste ist die Vorsorge fuer Ereignisse in SS-3 Schritt 3, die vor PRUEFEN (4) abschaltet und am Zustandsvergleich scheitern wuerde, sobald es ein Ereignis gibt. Das Modul ist patch-reif mit Notes, aber nicht [DONE] nach REVIEW_STANDARD 10.2.

## 2. FAKTEN (am Text gelesen)
- Sicherung ohne Marke: 010 SS-3 (5) Z.842-849 ("soweit system_backup lesen darf"; bei stehender Marke oder ohne Tabelle entfaellt sie), §2.6 Z.504-513, SS-4 Ruecknahme (3) Z.1042-1043, 000 ANF-SQL-02 b Z.473-476, 060 T-SQL-17 (h) Z.324-326, (l) Z.355-359, (m) Z.360-363. Die Mindestregel (010 Z.524-529) und "nie als Quelle" (Z.845-846, 1043) bleiben.
- Signatur: 010 W1 Z.1132-1134, §2.6 Z.516-518, 000 ANF-SQL-02 g Z.511-514, 060 T-SQL-20 Z.459-462.
- Angleichen von system_schema: 010 ROOT a Z.585-592 ("gleichen sie schon der neuen, bleibt es dabei"), SS-3 f (5) Z.913-915 (Massstab "zuletzt gesetzte ZG-5"), 000 ANF-SQL-02 a Z.433-437, 060 (p) Z.396-408.
- Erneuern: 010 ROOT g Z.613-614 und ROOT h Z.616-623, MA-20 Z.1364-1366, 000 ANF-SQL-02 a Z.442-446, 060 (p) Z.392-396; BASE-005_060 Z.128-130 und T-PF-19 (BASE-005_095 Z.104-106) verlangen "altes invalidieren, kein paralleler Betrieb".
- Aufzeichnung: 010 ROOT Z.631-638, ANGLEICHEN Z.685-687, 000 ANF-SQL-02 a Z.446-452.
- Warteregel je Halter: 010 SS-3 a Z.864-877; PLANMAESSIG Z.944-957; START Z.930-943; 060 (k) Z.341-352, (n) Z.364-371.
- Ereignisse: 010 SS-3 (3) Z.836-839 (Vorsorge), (4) Z.840-841, BESCHREIBUNG Z.974-976 ("Zeitplan und Zustand"), W5 Z.1166-1167 und Z.1176.
- Abbruch der Ruecknahme: 010 SS-4 Z.1050-1058, Lesehilfe Z.1227-1228, 060 (h) Z.320-326.
- Restrisiko der Sperre: 010 MA-7 Z.1277-1286.
- 000 INDEX §4 v1.8 (Z.147-164) und Changelog v2.9.61 (Z.17-61) stimmen mit dem Text bis auf die in Abschnitt 6 genannten Stellen. 010 hat jetzt 1376 Zeilen (v1.7: 1343); T-SQL-17 umfasst Z.262-414.

## 3. ANNAHMEN (nicht am Text belegt; gekennzeichnet als meine)
- A-1 (mein Wissen ueber MariaDB 11.8): CREATE USER ... ACCOUNT LOCK in einer Anweisung, ALTER USER ohne Wirkung auf offene Verbindungen, GET_LOCK ohne Recht und ohne Fremd-Freigabe, KILL einer fremden Verbindung durch root, REVOKE je Ebene mit Fehler bei nicht erteiltem Recht, SHOW CREATE mit Sitzungswerten, ALTER EVENT ... DISABLE, DROP und DELETE unter foreign_key_checks = 0 sind machbar wie beschrieben. Unsicher: Verhalten von Rollen und PUBLIC bei offenen Verbindungen (MA-16), Definierer bei ALTER EVENT ohne DEFINER (MA-17), Folgeaktionen bei foreign_key_checks = 0 (MA-18).
- A-2: Ein Dump-Werkzeug mit REPEATABLE READ und START TRANSACTION WITH CONSISTENT SNAPSHOT kann bei einer Tabelle ohne SELECT-Recht fortfahren (Fehler je Tabelle, kein Abbruch) und die fehlenden Tabellen nennen. Das Werkzeug legt der Owner der Sicherung fest (010 Z.494-495).
- A-3: Die Plattform fuehrt die "zuletzt gesetzte ZG-5" an einem Ort, den die Regel nicht nennt (Aufzeichnung oder eigener Stand).
- A-4: "Lag sie ausserhalb des Servers" (W1) bestimmt die Plattform nach dem Ort der Ablage, nicht die Sicherung selbst.

## 4. SCHLUSSFOLGERUNGEN
- S-1: Die Regel "Sicherung nur, soweit system_backup lesen darf; bei stehender Marke Entfall" schliesst die Sackgasse aus F-G006-01: Nach Abbruch in W2 bis W7 sichert der naechste Ablauf nicht, die Quelle bleibt durch die Mindestregel geschuetzt, kein Konto bekommt ein Recht mehr. Die Ruecknahme (3) laeuft bei Drift an system_backup durch und meldet die fehlenden Tabellen; (4) stellt das Recht her.
- S-2: Die Randfaelle dieser Regel sind nicht an allen Stellen gleich gefasst (Stand 0, Ruecknahme bei stehender Marke, Dump-Werkzeug): F-G007-03.
- S-3: Die Vorsorge fuer Ereignisse (F-G006-09) steht an einer Stelle, an der sie den Zustandsvergleich von PRUEFEN (4) bricht: F-G007-01.
- S-4: Der Massstab "zuletzt gesetzte ZG-5" ist als Regel richtig (er traegt Auslieferung, Angleichen, Wiederholen, Zuruecksetzen, neuen Server), hat aber keinen benannten Traeger und ist in den Invarianten nicht nachgezogen: F-G007-02.
- S-5: Alle 12 Kennungen sind an den tragenden Stellen selbst gelesen; die Teilurteile unten nennen, was fehlt.

## 5. URTEILE ZU DEN BEFUNDEN (beurteilt am Endstand v1.8)

F-G005-04 (Rest)  BEHOBEN.
 Tragend: 010 SS-3 (5) Z.842-849 (Entfall bei stehender Marke, "soweit"), §2.6 Z.511-513, SS-4 (3) Z.1042-1043, W2 Z.1138-1143 (Marke zuerst), Abbruchsatz Z.1190-1200; 060 (m) Z.360-363 ("ihr Schritt 5 sichert nicht, die Marke steht"). Nach Abbruch in W3 oder W4 ist die Marke gesetzt, der naechste Ablauf sichert nicht (kein Leserecht noetig), und die Quelle der neuen Wiederherstellung ist durch Z.524-529 geschuetzt. Notes: F-G007-03.

F-G006-01 (MAJOR)  BEHOBEN.
 Tragend: dieselben Stellen wie oben, dazu 000 ANF-SQL-02 b Z.473-476, 060 (h) Z.324-326 (Drift an system_backup: Sicherung (3) ohne die Tabellen ohne Leserecht, Meldung, die Ruecknahme stellt das Recht her), (l) Z.355-359. Fix-Intention erreicht: Weg nach Abbruch in W3/W4, bei Drift an system_backup, bei Neuanlage; keine neue Ausnahme fuer root; Mindestregel und "nie als Quelle" bleiben. Notes: F-G007-03 (Randfaelle, Annahme A-2).

F-G006-02  BEHOBEN.
 Tragend: W1 Z.1132-1134 (Signatur zuerst, sonst keine Aenderung), §2.6 Z.516-518, 000 ANF-SQL-02 g Z.511-514, 060 T-SQL-20 Z.459-462 (Gegenprobe), 000 INDEX Z.153. Note: Das Kriterium "lag ausserhalb des Servers" fuehrt die Plattform (A-4), F-G007-07 (f).

F-G006-03  BEHOBEN.
 Tragend: ROOT a Z.585-592, ZG-5 Z.208-213 ("unter der Bedingung von ROOT a"), 050 SQL-13 Z.101-104, 000 ANF-SQL-02 a Z.433-437, SS-3 f (5) Z.913-915, 060 (p) Z.396-408 (Wiederholen nach FAILED, taegliches PRUEFEN vor dem Angleichen, neuer Server, aelterer Stand). Beide Teile der Fix-Intention (Fall "gleicht schon der neuen"; Massstab von PRUEFEN) erreicht. Rest: Traeger und Nachzug in den Invarianten, F-G007-02.

F-G006-04  BEHOBEN.
 Tragend: ROOT g Z.613-614 ("nach dem Erneuern ... jede noch offene Verbindung des Kontos"), ROOT h Z.616-623, MA-20 Z.1364-1366, 000 ANF-SQL-02 a Z.442-446, 060 (p) Z.392-396 (Gegenprobe mit altem Passwort). Stimmt mit BASE-005_060 Z.128-130 und T-PF-19 (altes abgewiesen). ROOT g, h und die Liste "nur a), d), e), f) aendern ... b) allein die Sperre, h) allein Zugangsdaten" (Z.624-626) sind stimmig. Note: Neustart und Reihenfolge, F-G007-05.

F-G006-05  TEILWEISE.
 Getan: haengender Halter (060 (k) Z.348-351); Neuanlage (l) Z.355-359; stehende Marke (m) Z.360-363; Abbruch der Ruecknahme in (1) und (2) bis (5) ((h) Z.320-326); Traeger der ZG-5 auf neuem Server und aelterem Stand ((p) Z.405-408).
 Fehlt: (i) Sicherung ohne Marke bei UNBESTIMMTEM Stand im gewoehnlichen Ablauf (Wiederholen nach FAILED oder RUNNING; SS-3 (5) Z.844-846): (b) Z.265-268 sagt nichts dazu, (g) Z.304-305 deckt nur Drift; (ii) Abbruch der Ruecknahme in (6) und (7) einzeln, wie F-G006-05 (3) es verlangte ((h) nennt (1) und (2) bis (5); SS-4 Z.1056-1058 beschreibt (7)); (iii) "ohne Tabelle entfaellt die Sicherung" nur als "keine Sicherung verlangt" in (a) Z.263-264. Klein, aber die Fix-Intention nennt diese Faelle.

F-G006-06  BEHOBEN.
 Tragend: SS-4 Z.1050-1058 (in (1): nichts, Dienste laufen; nach (2) und vor (6): Dienste angehalten, neue Ruecknahme ab (1); nach (6) behoben; nur (7): Sperre endet), Lesehilfe Z.1227-1228, 060 (h) Z.322-324. Formrest: F-G007-07 (c).

F-G006-07  BEHOBEN.
 Tragend: ROOT Z.631-638 (Eintrag vor der Anweisung bei Anlegen und Entfernen, Ergebnis danach, letzter Eintrag je Name und Host, Nachtragen nach dem Zustand des Kontos), ANGLEICHEN Z.685-687, 000 ANF-SQL-02 a Z.446-452 (beide fehlenden Angaben), 060 (p) Z.385-388. Restpunkte als Formreste: F-G007-07 (b), (d).

F-G006-08  TEILWEISE.
 Getan: Warteregel je Halter in SS-3 a Z.864-875 (Ablauf: Wartezeit, dann Ende ohne Aenderung; Sicherungslauf ohne Warten und ohne Sicherung; Ruecknahme, Erneuern, Angleichen: hoechstens die Wartezeit; Start der Plattform: begrenzt; planmaessiges PRUEFEN: ohne Warten, holt nach); Einrichtung ohne Sperre begruendet Z.875-877 (Luecke: F-G007-04).
 Fehlt: Die Klammer in 060 (k) Z.347-348 ("jedes wartet hoechstens seine Wartezeit, das PRUEFEN holt nach") ist im Diff nur umbrochen und widerspricht SS-3 a Z.874-875 und PLANMAESSIG Z.946-949 (das planmaessige PRUEFEN nimmt die Sperre ohne zu warten); das Erneuern fehlt in (k). Genau das hatte F-G006-08 ("Klammer in (k) genau fassen") verlangt.

F-G006-09  TEILWEISE.
 Getan: Vorsorge in SS-3 (3) Z.836-839 (Ereignisse abschalten, Zustand vor Schritt 7 herstellen).
 Falsch: Das Abschalten steht vor PRUEFEN (4) Z.840-841, das den Zustand der Ereignisse gegen die BESCHREIBUNG vergleicht (Z.974-976); nach einem Abbruch zwischen (3) und (7) bleiben sie abgeschaltet, ohne dass ein Ort den festgehaltenen Zustand fuehrt; "ruhen alle Dienste und Laeufe" (Z.856-857) ist nicht ergaenzt; kein Test des Falls im gewoehnlichen Ablauf ((g) nennt Ereignisse nur fuer W5). Neuer Fehler aus der Behebung: F-G007-01.

F-G006-10  BEHOBEN.
 Tragend: MA-19 Z.1358-1363 (Passwort aus dem Secret-Inventar oder ungueltiger Hash), ROOT a Z.583-584, 050 SQL-11 Z.66-79 ("allein die BESCHREIBUNG des erreichten Stands noch nennt"), 060 Schlusssatz Z.412-414 ("Fuer alle Faelle (a) bis (p) gilt"). Der Satz gilt nach meiner Lesung fuer alle Faelle: nach jedem Fall ausser (i) bleibt system_schema gesperrt (Sperre unmittelbar nach dem Verbinden, §2.4 Z.364-365).

F-G006-11  BEHOBEN.
 Tragend: MA-7 Z.1280-1285 (Restrisiko Verfuegbarkeit, nicht Vertraulichkeit; Ausweg ROOT g auf Entscheidung des Betreibers; die Plattform meldet den Halter), ROOT g Z.614-615, 060 (k) Z.348-351 (Halter auch als Betriebszugang, aufgezeichnet). Die Fix-Intention ("in §2.5 oder MA-7") ist erreicht; §2.5 (Z.390-417) nennt es weiter nicht. Note: Der Ausweg gilt fuer einen haengenden, nicht fuer einen erneut nehmenden Halter, F-G007-06.

Summe: F-G005-04 (Rest): 1 behoben / 0 teilweise / 0 nicht behoben. F-G006-01 bis -11: 8 behoben (-01, -02, -03, -04, -06, -07, -10, -11) / 3 teilweise (-05, -08, -09) / 0 nicht behoben.

## 6. NEUE BEFUNDE (Massstab REVIEW_STANDARD 10.2; am Endstand v1.8; keiner mit fertigem Ersatztext)
BLOCKER: keiner.
MAJOR: keiner.
MINOR: 3 (F-G007-01 bis -03).
NICE: 4 (F-G007-04 bis -07).
"Gelesen" = am Text belegt; "Schluss" = von mir gefolgert; "Annahme" = nicht am Text belegt (A-1 bis A-4, Abschnitt 3).

--- MINOR ---

F-G007-01  MINOR  Vorsorge fuer Ereignisse in Schritt 3 steht vor PRUEFEN (4) und bricht dessen Zustandsvergleich
 Stelle: 010 SS-3 (3) Z.836-839, (4) Z.840-841, Einleitung Z.856-857, f (2) Z.904-906, BESCHREIBUNG Z.974-976 und Z.983-985, W5 Z.1166-1167 und Z.1175-1177; 060 (g) Z.293-297.
 Problem: Gelesen: Schritt 3: "legt eine [Migration ein Ereignis] an, schaltet system_schema sie hier ab und stellt ihren Zustand vor Schritt 7 her (wie in W5)". Schritt 4: PRUEFEN, "weicht etwas ab, endet der Ablauf" (ausser Wiederherstellung und Neuanlage). Die BESCHREIBUNG fuehrt je Ereignis "Zeitplan und Zustand", PRUEFEN (2) vergleicht sie. Schluss: Sobald ein Ereignis besteht, sieht PRUEFEN (4) es abgeschaltet und meldet Drift; der gewoehnliche Ablauf endet dort, gerade der, den die Vorsorge schuetzen soll. Der Zustand "wird vor Schritt 7 hergestellt", also nach (4) und (5). Bricht der Ablauf zwischen (3) und (7) ab, bleiben die Ereignisse abgeschaltet; "ihren Zustand haelt er fest" (W5) hat keinen Ort ausserhalb des Ablaufs; der naechste Ablauf und PRUEFEN beim Start der Plattform melden Drift, heraus fuehrt die Ruecknahme von Hand (die die BESCHREIBUNG kennt). Der Fehler schliesst fail-closed (kein offenerer Zustand), ist aber ein Widerspruch zwischen zwei Regeln. Kein Test: (g) nennt Ereignisse nur fuer W5.
 Warum relevant: Pflichtumfang a und e. Heute legt keine Migration ein Ereignis an (Z.1182-1184), die Regel ist Vorsorge; sie sollte aber fuer den ersten Fall tragen.
 Fix-Intention: Ziel: Abschalten und Herstellen so ordnen, dass PRUEFEN (4) und (7) den Soll-Zustand sehen und ein Abbruch dazwischen einen beschriebenen Weg hat. Delta: das Abschalten nach (4) und vor (6) setzen (Zustand vor (7) herstellen) oder PRUEFEN (4) den Zustand der Ereignisse aus dem Vergleich nehmen; ein Satz zum Abbruch (naechster Ablauf oder Ruecknahme stellen den Zustand der BESCHREIBUNG her); "ruhen alle Dienste und Laeufe" um Ereignisse ergaenzen. Grenze: keine neue Ausnahme fuer root.
 Validierung: T-SQL-17: Testmigration mit Ereignis im gewoehnlichen Ablauf (PRUEFEN (4) besteht; das Ereignis laeuft nicht waehrend (6); Zustand in (7) gleich Soll) und Abbruch zwischen Abschalten und (7).
 Patch-Reife: patch-reif. Herkunft: durch die Einarbeitung v1.8 entstanden (Behebung F-G006-09).

F-G007-02  MINOR  "Zuletzt gesetzte ZG-5": Traeger unbenannt, Invarianten und Anker nicht nachgezogen
 Stelle: 010 ROOT a Z.585-592, SS-3 f (5) Z.913-915; dagegen 010 §2.4 Z.361-364, SS-3 (1) Z.824-826, (2) Z.829-832, SS-7 Z.1125-1126; 050 SQL-11 Z.72-73; 060 T-SQL-08 Z.108-109, T-SQL-10 Z.156-157; 000 ANF-SQL-02 a Z.433-437.
 Problem: Gelesen: PRUEFEN (5) misst system_schema an "der ZG-5, nach der root seine Rechte zuletzt gesetzt hat". Aufbewahrt wird nach ROOT a Z.589-590 und ANF-SQL-02 a Z.435-436 allein die BESCHREIBUNG der zuletzt EINGESPIELTEN Fassung; die Aufzeichnung (Z.631-638) fuehrt Zeitpunkt, Schritt, Anlass, Ergebnis, nicht die ZG-5. Schluss: "Zuletzt gesetzt" ist zwischen dem Angleichen und dem Einspielen der neuen Fassung die neue ZG-5, sonst die der zuletzt eingespielten, auf einem neuen Server die der laufenden Fassung; woher die Plattform das liest (Annahme A-3), steht nicht da; BASE-005 wuerde es verschieden bauen. Zweitens sagen SQL-11, T-SQL-08, T-SQL-10, §2.4, SS-3 (1), (2) und SS-7 weiter "ZG-5" ohne Massstab; zwischen Auslieferung einer Fassung, die ZG-5 aendert, und dem Angleichen verletzen die Rechte von system_schema diese Stellen wortgetreu, und SQL-11 nennt PRUEFEN (SS-3 f (5)) als seine Pruefung, die einen anderen Massstab hat.
 Warum relevant: PRUEFEN ist die Drift-Erkennung; eine Invariante darf ihrer Pruefung nicht widersprechen; (p) testet das Fenster nur gegen PRUEFEN, nicht gegen T-SQL-08.
 Fix-Intention: Ziel: der Massstab hat einen benannten Traeger, und alle Stellen nennen ihn gleich. Delta: ein Satz in ROOT a oder ANF-SQL-02 a, wo die Plattform die zuletzt gesetzte ZG-5 fuehrt (etwa mit der Aufzeichnung des Angleichens); SQL-11, T-SQL-08, T-SQL-10, §2.4, SS-3 (1) und (2), SS-7: "ZG-5 (in der Fassung, die root zuletzt gesetzt hat, §2.7 ROOT a)" oder Verweis. Grenze: keine neue Ausnahme, Bedingung von ROOT a bleibt.
 Validierung: (p) um den Fall "zwischen Auslieferung und Angleichen" mit T-SQL-08 (erwartet: kein Fehler) und mit der Aufzeichnung als Traeger.
 Patch-Reife: patch-reif mit Notes (der Traeger ist bei BASE-005 zu bestimmen). Herkunft: durch die Einarbeitung v1.8 (Behebung F-G006-03; der Massstab ist neu).

F-G007-03  MINOR  Sicherung ohne Marke: Best-Effort ohne gekennzeichnete Annahme und Grenze; die Regel ist nicht an allen Stellen gleich
 Stelle: 010 SS-3 (5) Z.842-849, §2.6 Z.484-486 und Z.504-513, SS-4 (3) Z.1042-1043, Z.1048-1050, Lesehilfe Z.1229-1230 und Z.1235-1236, MA-8 Z.1287-1295; 000 ANF-SQL-02 b Z.473-476, INDEX §4 Z.151-152; 060 (a) Z.263-264, (g) Z.304-305, (h) Z.324-326, (l) Z.355-359, T-SQL-20 Z.441-449.
 Problem: Gelesen/Schluss:
 (1) "Soweit system_backup lesen darf; was es nicht lesen darf, fehlt in ihr, und die Plattform meldet es" setzt voraus, dass das Dump-Werkzeug bei einer verweigerten Tabelle fortfaehrt und die fehlenden Tabellen benennt (Annahme A-2). Das steht nicht als Annahme (MA-8 nennt nur SELECT), und nur (h) prueft es. Der Text trennt nicht, was ein technisches Scheitern in Schritt 5 (Platte voll, Werkzeug, system_backup fehlt oder gesperrt) bewirkt: Ende des Ablaufs oder Fortsetzung. Die Sicherung ohne Marke traegt keine Angabe, welche Tabellen fehlen; die "Zahl der Zeilen je Tabelle" (Z.485-486) fehlt fuer eine nicht lesbare, und das "Nachsehen" kann eine leere nicht von einer nicht lesbaren Tabelle unterscheiden.
 (2) Stand 0 mit Tabellen: 060 (l) (Z.355-359, neu in v1.8) verlangt bei der Neuanlage mit Tabellen eine Sicherung ohne Marke; SS-3 (5) nennt Stand 0 nicht (ohne Marke nur nach abweichendem PRUEFEN oder bei UNBESTIMMTEM Stand), §2.6 Z.505 sagt fuer den planmaessigen Lauf "bei Stand 0 sichert er nicht", ANF-SQL-02 b sagt allgemein "sonst ohne Marke".
 (3) SS-4 (3) kennt den Entfall bei stehender Marke nicht, obwohl INDEX §4 Z.151-152 SS-4 dafuer nennt; die Ruecknahme ist bei stehender Marke zulaessig (Z.1048-1050): Sichert sie dann oder nicht? (l) fuehrt "soweit system_backup lesen darf" nicht.
 (4) Der Entfall bei stehender Marke unterscheidet nicht eine echte Marke (Zwischenstand) von einer von Hand eingetragenen (Drift im Buch, SS-3 d Z.892-898, Lesehilfe Z.1229-1230): Dann ist die Datenbank der Livestand, und das Zuruecksetzen leert sie ohne Sicherung zum Nachsehen, anders als bei jeder anderen Drift ((g) Z.304-305). Selten, aber der Schutz, den F-G005-04 wollte, entfaellt dort.
 Warum relevant: Das ist die Regel, die den MAJOR F-G006-01 behebt; ihre Randfaelle entscheiden, ob ein Ablauf sichert, endet oder Daten ohne Kopie loescht. Pflichtumfang a, d, e.
 Fix-Intention: Ziel: eine Regel mit gleichen Grenzen an allen Stellen. Delta: Annahme zum Best-Effort-Dump (neu oder in MA-8) mit Test; ein Satz, was bei technischem Scheitern geschieht (Ablauf endet, ausser die Marke steht) und dass die Sicherung die nicht gelesenen Tabellen nennt; Stand 0 mit Tabellen in SS-3 (5), §2.6 und ANF-SQL-02 b gleich (l); SS-4 (3) "bei stehender Marke nach SS-3 (5)"; zu (4): Entfall nur, wenn die Marke zu einer vorhandenen Sicherungsdatei passt (checksum, SS-2), oder als Restrisiko ausweisen. Grenzen: Mindestregel und "nie als Quelle" bleiben.
 Validierung: (h), (l), (m) um: Sicherung mit verweigerter Tabelle nennt sie; Neuanlage bei Stand 0 mit Zeilen; Ruecknahme bei stehender Marke; Wiederholen nach FAILED (siehe F-G006-05).
 Patch-Reife: patch-reif mit Notes (bei (4) waehlt der Autor Entfall mit Pruefung der Marke oder Ausweis). Herkunft: durch die Einarbeitung v1.8 entstanden ((1), (3), (4) aus der Regel von F-G006-01; (2) aus dem neuen Test (l)).

--- NICE ---

F-G007-04  NICE  Einrichtung ohne Sperre: die Begruendung deckt nur "system_schema fehlt"
 Stelle: 010 SS-3 a Z.875-877; ROOT a Z.580-583; SS-7 Z.1121-1123.
 Problem: Gelesen: "Die Einrichtung nimmt keine Sperre: Solange system_schema fehlt, laeuft kein Ablauf, und sie aendert keine Daten." ROOT a nennt als Anlass auch "wo die Datenbank ... fehlt". Schluss: Fehlt nur die Datenbank (von Hand geloescht, Drift) und besteht system_schema samt Rechten (MA-12: Rechte bleiben nach dem Loeschen), kann ein Ablauf laufen, waehrend die Einrichtung ohne Sperre die Datenbank neu anlegt; Wirkung gering (Stand 0, fail-closed).
 Fix-Intention: Begruendung auf beide Anlaesse fassen oder die Einrichtung nimmt die Sperre, sobald system_schema besteht. Validierung: (p) oder (k) um den Fall. Patch-Reife: patch-reif. Herkunft: Einarbeitung v1.8 (Behebung F-G006-08).

F-G007-05  NICE  Erneuern von Zugangsdaten: Reihenfolge des Beendens und Neustart der Dienste nicht benannt
 Stelle: 010 ROOT g Z.613-614, ROOT h Z.616-623; SS-3 f START Z.930-933; SS-4 (6) Z.1044-1047; 000 ANF-SQL-02 a Z.442-446.
 Problem: Gelesen: Dienste und Zeitgeber "startet allein die Plattform, bei ihrem Start oder in Schritt 8" (Z.930-933), in der Ruecknahme nach (6). Das Erneuern ist keiner dieser Plaetze; "danach" in ROOT g sagt nicht, ob das Beenden vor dem Neustart liegt. Schluss: Liegt das Beenden nach dem Neustart, trifft es die neuen Verbindungen; ob der Neustart PRUEFEN und die Sperre verlangt, ist offen.
 Fix-Intention: ein Satz in ROOT h und ANF-SQL-02 a: Beenden vor dem Neustart; Neustart wie bei ihrem Start (unter der Sperre) oder ausdruecklich ohne PRUEFEN (Wahl des Autors). Validierung: (p). Patch-Reife: patch-reif. Herkunft: Beenden neu in v1.8 (Behebung F-G006-04); die Luecke des Neustarts bestand in v1.7.

F-G007-06  NICE  Ausweg der Sperre gilt nur fuer einen haengenden, nicht fuer einen erneut nehmenden Halter
 Stelle: 010 MA-7 Z.1280-1285, ROOT g Z.614-615, ROOT h Z.616-617 ("unter der Sperre"), SS-3 a Z.872-874; 060 (k) Z.348-351.
 Problem: Gelesen: Der Ausweg ist das Beenden des Halters auf Entscheidung des Betreibers; das Erneuern (ROOT h) braucht die Sperre und endet nach der Wartezeit ohne Aenderung. Schluss/Annahme A-1: Ein uebernommener Betriebszugang kann die Sperre nach dem Beenden sofort erneut nehmen; das Mittel gegen die Quelle, das Erneuern seiner Zugangsdaten, braucht dieselbe Sperre. Die Aussage "Gegenmittel allein ROOT g" (Auftrag 3 g) loest daher nur den Fall ohne aktiven Gegner; die Meldung der Plattform schuetzt vor stillem Ausfall. Das Restrisiko "Verfuegbarkeit, nicht Vertraulichkeit" bleibt richtig (kein Betriebszugang kann Struktur oder Rechte aendern, ZG-5).
 Fix-Intention: ein Satz in MA-7: Das Beenden loest einen haengenden Halter; bei einem erneut nehmenden nimmt der Betreiber zuerst den Dienst des Kontos aus dem Betrieb (die Plattform haelt ihn an), dann beendet root die Verbindung; oder ROOT h nimmt fuer das Konto eines gemeldeten Halters keine Wartezeit. Validierung: (k) um den Fall der erneuten Sperrnahme. Patch-Reife: patch-reif mit Notes. Herkunft: Einarbeitung v1.8 (Behebung F-G006-11).

F-G007-07  NICE  Formreste der Einarbeitung (Sammelbefund; jede Kennung einzeln zu beheben)
 (a) 000 INDEX §4 Z.154-155 "Angleichen ... auch, wenn die Rechte schon der neuen gleichen" liest sich, als werde dann angeglichen; ROOT a Z.590-591 sagt "bleibt es dabei".
 (b) ROOT Z.631-633 nennt die Entscheidung des Betreibers "bei e)"; ANF-SQL-02 a (000 Z.447-449) auch beim Beenden eines haengenden Halters (ROOT g); (k) 060 Z.350-351 verlangt "aufgezeichnet".
 (c) SS-4 Z.1053 und Lesehilfe Z.1227-1228 sagen "nach (2)", 060 (h) Z.323-324 und Changelog Z.40-41 "(2) bis (5)"; ein Abbruch in (6) ist nicht beschrieben (Z.1056-1058 nennt nach (6) und (7)).
 (d) Wirkung eines nachgetragenen "Entfernen, Konto besteht" auf ANGLEICHEN (Z.683-687: "laut dem letzten Eintrag ... angelegt") ist nicht benannt; (p) Z.385-388 nennt den Fall, nicht das Ergebnis danach (sicherer Ausgang: das Konto bleibt, T-SQL-08 meldet es).
 (e) SS-3 (2) Z.829-832 "denn die Verbindung traegt die Rechte ihrer Anmeldung" stimmt nach MA-16 Z.1328-1331 nur fuer globale Rechte; Tabellen- und Spaltenrechte wirken sofort. Folge gleich (der Ablauf endet); nur die Begruendung ist ungenau.
 (f) W1 Z.1132 "lag sie ausserhalb des Servers": die Sicherung zeigt das nicht (A-4); das Kriterium steht nicht da. BASE-005_060 Z.93-98 legt Dumps "auf Backup-Storage" ab und nennt keine Signatur; ANF-SQL-02 g stellt sie.
 (g) MA-18 Z.1352-1357 nennt DELETE und Laden unter foreign_key_checks = 0; W3 Z.1155-1156 loescht auch Tabellen unter derselben Einstellung (DROP einer referenzierten Tabelle): nach meinem Wissen zulaessig (A-1), ungekennzeichnet.
 Fix-Intention: je ein Wort oder Halbsatz. Patch-Reife: patch-reif. Herkunft: (a) bis (d), (f) Einarbeitung v1.8; (e) v1.7; (g) v1.5 oder frueher.

## 7. ABDECKUNG

Pflichtumfang a bis e (je eine Zeile)
 a) In sich und mit dem Modul: Sicherung ohne Marke (SS-3 (5), §2.6, SS-4 (3), ANF-SQL-02 b, (g), (h), (l), (m), INDEX §4); Signatur (W1, §2.6, ANF-SQL-02 g, T-SQL-20); Angleichen und ZG-5 (ROOT a, ZG-5, SQL-13, SS-3 f (5), ANF-SQL-02 a, (p)); Erneuern und Beenden (ROOT g, h, MA-20, ANF-SQL-02 a, (p)); Aufzeichnung (ROOT, ANGLEICHEN, ANF-SQL-02 a, (p)); Warteregel (SS-3 a, §2.6, ROOT a und h, PLANMAESSIG, START, (k), (n)); Abbruch der Ruecknahme (SS-4, Lesehilfe, (h)). Ergebnis: F-G007-01, -02, -03, -07 und der Rest von F-G006-08.
 b) Nachbarn und Quellen: BASE-005_060 Z.93-98 (Dumps verschluesselt auf Backup-Storage, keine Signatur genannt; ANF-SQL-02 g stellt sie), Z.128-130 (kein paralleler Betrieb), BASE-005_095 T-PF-18 und T-PF-19 (Z.100-106): Die Zitate des Moduls stimmen mit dem heutigen Text; Zielzustaende stehen als ANF-SQL-02 a, b, g (Meldeweg, Wartezeiten, Aufzeichnungsformat und Traeger der zuletzt gesetzten ZG-5 fuehrt BASE-005 heute nicht; Letzteres ist nicht als Anforderung gestellt: F-G007-02). BASE-005_070, BASE-020_030 und der Phasenplan nicht gelesen; v1.8 aendert nichts an deren Zitaten (Schluss).
 c) Invarianten und Tests, Grenz- und Gegenfall: SQL-11, SQL-13, SQL-16 gegen T-SQL-08, -10, -13, -17 (b), (g), (h), (j), (k), (l), (m), (p), -18, -20 geprueft; Luecken: F-G006-05 (Rest), F-G006-08 (Klammer), F-G007-01 (kein Test), F-G007-02, F-G007-03.
 d) Umsetzbarkeit in MariaDB 11.8: CREATE USER ... ACCOUNT LOCK, ALTER USER, GET_LOCK(.,0) und IS_USED_LOCK, KILL, REVOKE je Ebene, SHOW CREATE, ALTER EVENT, foreign_key_checks = 0, Dump im Schnappschuss: nach meinem Wissen machbar (A-1). Nicht gekennzeichnet: Best-Effort-Dump (A-2; F-G007-03), DROP unter foreign_key_checks = 0 (F-G007-07 (g)).
 e) Abbruch, Wiederholung, Reihenfolge, Ausfall, Wiederherstellung: geprueft Abbruch in W2 bis W7 und in der Neuanlage, Ruecknahme (1) bis (7), ANGLEICHEN (vor und nach Anlegen und Entfernen, Eintrag ohne Ergebnis), Einrichtung (wiederholt), Erneuern, Verlust der Verbindung und Serverausfall (die Sperre endet mit der Verbindung, system_schema bleibt gesperrt, der Start der Plattform prueft), Angleichen bei belegter Sperre (die Wiederholung beginnt wieder mit dem Angleichen). Kein Zustand wird offener als zuvor, kein Dauerzustand ohne Ausweg; Ausnahme im Wortlaut: Ereignisse (F-G007-01, fail-closed, Ausweg Ruecknahme von Hand).

Antworten auf P-1 bis P-3
 P-1 (Sicherung ohne Marke, Abbrueche): Befund F-G007-03, kein Befund zum Weg. Gelesen und durchgegangen: Abbruch in W2 bis W7 (Marke steht, Schritt 5 entfaellt, neue Wiederherstellung von W1 an; Quelle durch Z.524-529 geschuetzt), abgebrochene Neuanlage (Marke steht, dasselbe), Ruecknahme (Abbruch in (1), nach (2) vor (6), nach (6), nur (7)), Drift an den Rechten von system_backup (Ruecknahme (3) und Zuruecksetzen Schritt 5 sichern, soweit sie lesen duerfen; die Ruecknahme (4) stellt das Recht her), fehlendes oder gesperrtes system_backup (Sicherung fehlt, Plattform meldet). "Soweit system_backup lesen darf" ist pruefbar nur ueber den Fehler je Tabelle und die Meldung der Plattform; was eine unvollstaendige Sicherung ist, kennzeichnet der Text nicht an der Sicherung (F-G007-03 (1)); die Grenze zum technischen Scheitern fehlt. Schutz geht nur im Fall F-G007-03 (4) verloren (von Hand eingetragene Marke).
 P-2 (ZG-5, Erneuern, Aufzeichnung): Befunde F-G007-02, -05, -07 (d). Der Massstab "zuletzt gesetzte ZG-5" traegt als Regel auf allen Wegen (Auslieferung: alte ZG-5; Angleichen: neue; Wiederholen nach FAILED: schon die neue, "bleibt es dabei"; Zuruecksetzen: W3 laesst system_schema unberuehrt; neuer Server: Einrichtung setzt die der laufenden Fassung), hat aber keinen benannten Traeger. Das Beenden offener Verbindungen nach dem Erneuern ist mit ROOT g, h und der Liste der Schritte stimmig; Reihenfolge zum Neustart offen. Das Nachtragen eines Eintrags ohne Ergebnis traegt auf allen Wegen (Anlegen mit und ohne Konto, Entfernen mit Konto, Entfernen ohne Konto, fehlende Aufzeichnung); die Wirkung von "Entfernen, Konto besteht" auf ANGLEICHEN ist ein Formrest.
 P-3 (Sperre, Halter, Ereignisse, Annahmen): Befunde F-G007-01, -04, -06 und der Rest von F-G006-08. Warteregel je Halter vollstaendig bis auf die Einrichtung (F-G007-04) und widerspruchsfrei bis auf die Klammer in (k). Restrisiko richtig ausgewiesen (Verfuegbarkeit, nicht Vertraulichkeit), Ausweg traegt nur fuer einen haengenden Halter (F-G007-06). Vorsorge fuer Ereignisse traegt nicht (F-G007-01). MA-16 bis MA-21: nach meinem Wissen fuer 11.8 plausibel bis zutreffend (Tabelle unten), je ein Test.

Annahmen MA-1 bis MA-21 (Verweis an den Stellen; Test; mein Urteil als Annahme A-1)
 MA-1  KO-2 010 Z.45-46; T-SQL-12; zutreffend (PAD SPACE der _bin-, nicht der _nopad_bin-Kollationen).
 MA-2  ZG-4 Z.181; T-SQL-09 Gegenproben; plausibel.
 MA-3  §2.2 Z.237; T-SQL-02; plausibel.
 MA-4  ZG-3 Z.146, ZG-5 Z.221; T-SQL-18; zutreffend (SET USER).
 MA-5  VR-3 Z.80, ENTSTEHUNG Z.673; T-SQL-10; plausibel.
 MA-6  §2.4 Z.365; T-SQL-17 (c), T-SQL-18; zutreffend.
 MA-7  §2.6 Z.500, SS-3 (1) Z.822, a) Z.862-863, SS-4 Z.1054; T-SQL-17 (c), (e), (k), (n); zutreffend; Restrisiko ausgewiesen, Ausweg: F-G007-06.
 MA-8  §2.6 Z.494 und Z.503; T-SQL-20, T-SQL-17 (k); plausibel; die Befehlszeile des Werkzeugs ist die offene Stelle (F-G007-03 (1)).
 MA-9  §2.6 Z.538; T-SQL-20; zutreffend.  MA-10  §2.6 Z.546-547; T-SQL-20; plausibel.
 MA-11 §2.7 Z.571; T-SQL-08; plausibel fuer Debian.
 MA-12 W3 Z.1160; T-SQL-17 (g), (h); zutreffend.
 MA-13 SS-3 f Z.923; T-SQL-13, T-SQL-18; plausibel.
 MA-14 ZG-4 Z.185; T-SQL-09 [K]; zutreffend (Fehler 1062).
 MA-15 §2.7 Z.576, SS-3 f (5) Z.919, W3 Z.1152; T-SQL-08, (g); plausibel (PUBLIC seit MariaDB 10.11).
 MA-16 §2.4 Z.366-367, SS-3 (1) Z.826, (2) Z.832, (3) Z.836, SS-4 (2) Z.1041 (Verweis seit v1.8), ROOT g Z.613; T-SQL-17 (e), (g); Tabellen-, Spalten-, Datenbank- und globale Rechte wie beschrieben nach der Dokumentation, Rollen und PUBLIC plausibel, nicht sicher; der Test prueft die Folgen. Ungenau in (2): F-G007-07 (e).
 MA-17 SS-3 f Z.969 (Verweis seit v1.8), W5 Z.1178-1179; T-SQL-13, (g); plausibel; ALTER EVENT ohne DEFINER ist ausdruecklich offen.
 MA-18 W5 Z.1181; T-SQL-17 (g), T-SQL-20; plausibel (Folgeaktionen sind die unsichere Stelle; W6 faengt Fremdschluessel).
 MA-19 ROOT a Z.584, ANGLEICHEN Z.680-681; T-SQL-17 (p), T-SQL-18; plausibel (Wortlaut deckt jetzt beide Faelle).
 MA-20 ROOT h Z.620-621; T-SQL-17 (p); zutreffend.
 MA-21 W3 Z.1150; T-SQL-17 (g); zutreffend; "nur bestehende Rechte" ist als Umsetzungshinweis aufgenommen.
 Jede Annahme hat einen Test; jede gelesene Stelle verweist auf ihre Annahme. Ungekennzeichnete Annahmen: Best-Effort-Dump (A-2, F-G007-03), DROP unter foreign_key_checks = 0 (F-G007-07 (g)), Kriterium "ausserhalb des Servers" (A-4, F-G007-07 (f)), Traeger der zuletzt gesetzten ZG-5 (A-3, F-G007-02).

Freiraum
 - Entscheidungen des Autors (Auftrag 3): a) traegt, mit den Randfaellen aus F-G007-03. b) traegt; das Kriterium "ausserhalb" ist Sache der Plattform (A-4). c) traegt als Regel; Traeger offen (F-G007-02). d) traegt; Neustart offen (F-G007-05). e) traegt; Formrest (d). f) traegt nicht ganz: Die Vorsorge steht vor PRUEFEN (F-G007-01). g) traegt fuer einen haengenden Halter; nicht fuer einen erneut nehmenden (F-G007-06).
 - Zu viel oder zu wenig festgelegt: 010 ist auf 1376 Zeilen gewachsen (v1.7: 1343); root hat acht Schritte (a bis h) mit Aufzeichnung, Beenden von Verbindungen und Erneuern. Das ist Betriebsverfahren in einer Grundlage; vertretbar, weil jede Abweichung eine Rechte-Ausnahme oeffnet. Die Anregung der Vorrunde (eigene Datei fuer die Ablaeufe) gilt weiter; ich wiederhole sie nicht als Befund.
 - Lesbarkeit: ANF-SQL-02 a (000 Z.430-466) ist weiter ein Satz von rund 37 Zeilen; T-SQL-17 umfasst jetzt 153 Zeilen mit 16 Faellen (v1.7: rund 130). Wer BASE-005 baut, kann die Pflichten nicht je Schritt abhaken; als nummerierte Liste lesbar, gleicher Inhalt.
 - BASE-005 und MOD-008 koennen aus dem Text ablesen: Reihenfolge, Halter und Warteregel, Aufzeichnung, Marke und Mindestregel, Signatur. Offen fuer sie: Wartezeiten, Format von Aufzeichnung, Marke und BESCHREIBUNG, Meldeweg ("meldet": an wen), Traeger der zuletzt gesetzten ZG-5, Kriterium "ausserhalb des Servers", Verhalten des Dump-Werkzeugs bei verweigerter Tabelle, Abstand der Sicherung (K-PH6-03).
 - Widersprueche zweier Regeln: SS-3 (3) gegen (4) (F-G007-01); 060 (k)-Klammer gegen SS-3 a (F-G006-08 Rest); 060 (l) gegen SS-3 (5) bei Stand 0 (F-G007-03 (2)); INDEX §4 gegen SS-4 (3) zum Entfall (F-G007-03 (3)); SQL-11 gegen SS-3 f (5) im Fenster vor dem Angleichen (F-G007-02). Sonst keine gefunden.
 - Keine Wiedereroeffnung: Die in v1.7 bestaetigten Kennungen F-G005-01 bis -12 (ausser -04 Rest) habe ich an den geaenderten Stellen (Lesehilfe-Schluss Z.1239-1243, SS-3 a, ROOT a, SQL-11, Aufzeichnung, Abbruchsatz, Marke, ROOT h, MA-17, MA-19, MA-21) auf Wiedereroeffnung durchgesehen und keine gefunden.
 - Ehrliche Grenze: Ich habe keinen MAJOR gefunden; die Erfahrung des Projekts (jede Einarbeitung erzeugte neue Fehler) hat sich in 3 MINOR und 4 NICE bestaetigt. Das Urteil beruht auf den vier vollstaendig gelesenen Dateien und den genannten Nachschlagestellen; die 14 unveraenderten Dateien habe ich nicht erneut gegen v1.8 gelesen.

## 8. URTEILE ZU DEN BEFUNDEN DES REGISTERS

BF-0145-P007  BESTAETIGT. Der Rest von F-G005-04 (Schritt 5 nach Abbruch in W3 oder W4 nicht ausfuehrbar) ist behoben: SS-3 (5) Z.842-849, §2.6 Z.511-513, SS-4 (3) Z.1042-1043, 060 (m) Z.360-363. Die uebrigen elf Kennungen sind von v1.7 her bestaetigt und durch v1.8 nicht wieder geoeffnet. Notes zu den Randfaellen der Regel: F-G007-03.

BF-0146-P007  TEILWEISE. Behoben: F-G006-01, -02, -03, -04, -06, -07, -10, -11 (8 von 11). Teilweise: F-G006-05 (Tests: Wiederholen nach FAILED ohne Marke; Abbruch der Ruecknahme in (6) und (7)), F-G006-08 (Klammer in (k) widerspricht SS-3 a), F-G006-09 (die Vorsorge steht vor PRUEFEN (4); F-G007-01). Nicht behoben: keine.

## 9. PATCH-REIFE-STATUS des Moduls in der Fassung v1.8
patch-reif mit Notes. Es gibt keinen BLOCKER und keinen MAJOR, also nichts, was die Patch-Arbeit sperrt (REVIEW_STANDARD Abschnitt 6). Offen sind 3 teilweise Kennungen, 3 MINOR und 4 NICE; sie sperren das Paket nach 10.2 ([DONE] verlangt keinen offenen Befund gleich welcher Klasse), und BF-0145 und BF-0146 bleiben bis zur naechsten Bestaetigung offen. Einzelfile-Reife (010, 000, 050, 060) und Paket-Reife des Moduls fallen hier zusammen; Nachbarmodule sind nicht betroffen, soweit die Anforderungen ANF-SQL-01 bis -12 sie tragen; F-G007-02 verlangt eine Klaerung bei BASE-005 (Traeger der zuletzt gesetzten ZG-5).

## 10. KURZFASSUNG
Der MAJOR aus v1.7 ist behoben: Nach einem Abbruch in W3 oder W4 steht die Marke, Schritt 5 entfaellt, und eine neue Wiederherstellung fuehrt heraus; sonst sichert der Ablauf, soweit system_backup lesen darf, ohne dass Mindestregel oder "nie als Quelle" fallen. Von den elf Kennungen aus BF-0146 sind acht behoben und drei teilweise (Testluecken -05, Klammer in (k) -08, Vorsorge fuer Ereignisse -09); die Behebung von -09 hat einen Widerspruch zu PRUEFEN (4) erzeugt (F-G007-01). Neu sind kein BLOCKER, kein MAJOR, 3 MINOR (Ereignisse; Traeger der zuletzt gesetzten ZG-5; Randfaelle der Sicherung ohne Marke) und 4 NICE. Das Modul ist patch-reif mit Notes, aber nicht [DONE]; empfohlen ist eine weitere schmale Einarbeitung und Bestaetigung.
Zahl meiner Arbeitsschritte: 7 (S1 Auftragsdatei; S2 Pflichtlektuere in einer Nachricht mit 9 parallelen Aufrufen; S3 eine Nachschlagerunde mit 3 parallelen Aufrufen; drei Schreibschritte; die Rueckgabe), zusammen 17 Aufrufe.
