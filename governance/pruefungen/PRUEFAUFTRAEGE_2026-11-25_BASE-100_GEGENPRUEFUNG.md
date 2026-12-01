# Prüfaufträge im Wortlaut: erste unabhängige Gegenprüfung BASE-100 v1.6 (2026-11-25)

Zweck und Regeln wie in PRUEFAUFTRAEGE_2026-11-13_BIS_2026-11-15.md: Die Aufträge an die unabhängigen Prüfer stehen
hier so, wie sie gestellt wurden (REVIEW_STANDARD 10.3 d und e). Diese Datei ist KEIN Prüfbericht. Die Zeile
"- Bericht: <Datei>" ordnet einem Auftrag seinen Bericht zu. Pfade unter /tmp/... sind Arbeitsverzeichnisse der
Sitzung und bestehen nicht dauerhaft.

Gegenstand: base/BASE-100_POLICY_CORE/ in der Fassung v1.6 am Commit 0a11081 - die erste unabhängige Prüfung des
Moduls (Schritt 4 des Qualitäts-Gates; CLAUDE_BRIEFING Regel 10, REVIEW_STANDARD 10.3). Zwei Prüfer nacheinander, je
mit der gemeinsamen Grundlage (Abschnitt 1) und einem eigenen Auftrag (Abschnitte 2 und 3); Ablauf in Abschnitt 4.
Gelesen wird VOLLSTÄNDIG: Das Modul wurde noch nie unabhängig geprüft; eine schmale Prüfung am Diff setzt eine
Vorrunde voraus.

STAND 2026-12-01: Beide Teile sind abgeschlossen. Teil A lief am 2026-11-25. Der erste Lauf des Teils B wurde am
2026-12-01 nach rund einer Minute durch eine Unterbrechung der Sitzung beendet, bevor ein Bericht entstand; der
zweite Lauf mit demselben Auftrag und demselben Ablaufskript am selben Lesestand ist am selben Tag abgeschlossen
(Abschnitt 3).

Einzige Abweichung vom Wortlaut: In den Ablaufskripten (Abschnitte 4 und 5) ist die Modellangabe durch einen
Platzhalter ersetzt (das Repository nennt keine Modellkennungen).

---

## 1. Gegenprüfung BASE-100 v1.6: gemeinsame Grundlage

Auftragsdatei für beide Prüfer.

~~~~
GEGENPRUEFUNG BASE-100 (POLICY-KERN: RECHTE UND LIMITS DER KUNDEN), FASSUNG v1.6 - GEMEINSAME GRUNDLAGE FUER BEIDE PRUEFER
(2026-11-25)

Diese Datei gilt fuer Pruefer A und Pruefer B. Deine Leseliste, deine Prueffragen und deine Berichtsdatei stehen in
deiner Auftragsdatei (G100_AUFTRAG_A.md bzw. G100_AUFTRAG_B.md im selben Ordner).

1. PROJEKT-KONTEXT

RetroTunnel ist ein reines KONZEPT-Repository (Textdateien, keine Implementierung) fuer einen VPN-Dienst mit zwei
Tunneln: L2TP/IPsec (strongSwan, accel-ppp, FreeRADIUS) und WireGuard/AmneziaWG (Schnittstelle awg0). SQL (MariaDB) ist
die massgebliche Quelle; der Kernel (nftables, Peers, Sitzungen) ist abgeleiteter Zustand. Ziel sind mindestens 1.000
gleichzeitige Verbindungen; die Module rechnen mit 5.000 Connections. Kern-Module liegen unter base/, Fachmodule unter
modules/; aeltere eigene Modell-Dateien (model/, DEPRECATED) und Entscheidungen (decisions/D002 bis D004) sind Quellen.

Kunden haben eine ROLLE (USER, VIP, MODERATOR, ADMIN) und Connections (eine je Geraet). BASE-100 (Policy-Kern) legt
fest, WELCHE Rechte und Limits es gibt (Katalog der Policy-Keys, etwa Zahl der Connections und Datenvolumen), WO ihre
Werte liegen (drei Ebenen: Ausnahme des Kunden, PLAN, Standard der Rolle), WIE daraus je Kunde genau ein wirksamer
Wert wird (Auskunft AW), WIE das Verbindungsbudget im Augenblick einer Zulassung geprueft wird (Auskunft BA), WAS der
Bewerter von BASE-080 ueber Kontingent, Plan-Limit und Plan-Pflicht erfaehrt (Auskuenfte AK-2, AK-1, AK-6) und WER
einen Wert auf welchem Weg aendert (Schreibkern). Es setzt die Entscheidung D003 um (eigenes Policy-System, getrennt
von den Settings) und legt die Nahtstelle zu den Plaenen fest, die MOD-010 fuellt.

2. PRUEFGEGENSTAND UND UMFANG

Lesestand W = /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/wt19  (Git-Arbeitskopie am Commit 0a11081; lies NUR dort, nicht unter /home/user/RetroTunnel).
Vorgaenger XPN: /home/user/xp-vpn-stack (nur lesen; fuer dieses Modul kaum von Belang).

Gegenstand ist das Modul base/BASE-100_POLICY_CORE/ in der Fassung v1.6 (11 Dateien, 4.373 Zeilen):
  BASE-100_INDEX.txt (330), _010_ARCHITEKTUR_UND_ENTSCHEIDUNGEN (720), _020_KATALOG_UND_WERTE (297), _030_AUFLOESUNG (261),
  _040_VERBINDUNGSBUDGET (292), _050_KONTINGENT_UND_PLAN_NAHTSTELLE (482), _060_SCHREIBKERN_UND_EINSPIELUNG (319),
  _070_KEY_VERZEICHNIS_UND_BETRIEB (460), _080_OWNER_GRENZEN (450), _090_INVARIANTEN (308), _095_TESTS (454).
Das Modul ist ein ENTWURF (alle Dateien tragen "IN ARBEIT"), geschrieben vom 2026-11-24 bis 2026-11-25 in sechs
Fassungen, und wurde noch NIE unabhaengig geprueft. Dies ist die Gegenpruefung nach Schritt 4 des Qualitaets-Gates
(CLAUDE_BRIEFING.txt Regel 10; REVIEW_STANDARD.txt Abschnitt 10.3).

NACHBARN: MOD-010 (Plaene, Fassung v0.4) ist selbst ein Entwurf ohne unabhaengige Pruefung; es wird gesondert
geprueft - hier zaehlt nur, ob BEIDE Seiten der Nahtstelle dasselbe sagen. Was BASE-100 von den uebrigen Nachbarn
braucht, steht als ANFORDERUNG in BASE-100_080 Abschnitt 6 (ANF-PO-01 bis ANF-PO-13); KEINE davon ist beim Nachbarn
umgesetzt (BASE-010, BASE-070, BASE-080 und BASE-090 nennen noch den Stand davor; BASE-110, MOD-001, MOD-003, MOD-006,
MOD-007, MOD-008 sind nicht geschrieben). Pruefe deshalb auch: Was gilt nach dem HEUTIGEN Text beider Seiten, und ist
ehrlich ausgewiesen, was bis zum Nachzug NICHT gilt (vor allem: Bis dahin setzt kein Programm die Plan-Pflicht durch,
BASE-100_080 OPEN-PO-07)?

AUFTEILUNG: Die zwei Pruefer teilen das Modul. Jeder liest die Dateien SEINER Leseliste vollstaendig und verantwortet
sie ganz (Normtext, zugehoerige Entscheidungen, Invarianten, Tests, Schnittstellen). Die Dateien des anderen Pruefers
liest du NICHT vollstaendig; wo eine deiner Pruefungen von ihnen abhaengt, schlaegst du gezielt nach (Kennung suchen,
Zeilenbereich lesen). BASE-100_010 (Schutzziele, Begriffe, Entscheidungen) lesen beide ganz.

3. EINGEFLOSSENE ENTSCHEIDUNGEN UND RAHMENBEDINGUNGEN (nicht Gegenstand der Pruefung; an ihnen wird gemessen)

Entscheidungen des Betreibers bzw. des Bestands:
- D003 (decisions/): Rechte und Limits je Rolle, Plan und Kunde bilden ein eigenes Policy-System, getrennt von den
  Settings; die Rolle gehoert zum Kunden; Aufloesung Ausnahme vor Plan vor Rolle; nur USER ist planbasiert; Zaehlregel
  des Verbindungsbudgets; zwei Verbindungslimits waren uebergangsweise Settings.
- D004-E04, -E05, -E08: gebucht wird je Connection; die Quota-Periode ist der Kalendermonat; ein Planwechsel setzt
  den Verbrauch nicht zurueck. D002 Abschnitt 7: Rollenwechsel am Kunden.
- BM-0027, BM-0028 (governance/register/BETREIBERMITTEILUNGEN.yaml): Ein Kunde der Rolle USER ohne gueltigen Plan
  erreicht nur die internen Dienste - von Anfang an, ohne Schalter. Datenvolumen der Rollen: USER 100 GB im Monat;
  VIP, MODERATOR und ADMIN unbegrenzt (vom Betreiber dem Autor ueberlassen).
- BM-0029, BM-0030: Die Ausarbeitung der Plaene liegt beim Autor (MOD-010). Kunden koennen Datenvolumen nachkaufen;
  der Betreiber kann den Verbrauch eines Kunden im Panel zuruecksetzen.
- 02_ASSUMPTIONS_AND_RULES.txt: R-07 (Sicherheit ist kein Planmerkmal), R-08 (ADMIN wird nie eingeschraenkt), R-15
  (Owner und Runner), R-17 (Panel-Consumability), R-03 (wirksamer Wert mit Quelle).
TRAGENDE ENTSCHEIDUNGEN DES AUTORS (er ist Hauptarchitekt; technische und funktionale Architekturentscheidungen trifft
er selbst). Zu pruefen ist, ob sie TRAGEN, vollstaendig durchgehalten und als Abweichung von den Quellen richtig
AUSGEWIESEN sind - nicht, wer sie haette treffen muessen:
    DEC-PO-02  Der Katalog der Policy-Keys ist eine Datei der Auslieferung; SQL fuehrt eine Kopie.
    DEC-PO-03  Die ERSTE vorhandene Ebene entscheidet; ist ihre Zeile ungueltig, gibt es keinen Wert - kein
               Ausweichen auf die naechste Ebene.
    DEC-PO-04  "Unbegrenzt" ist ein Wert, den nur eine vorhandene Zeile tragen kann.
    DEC-PO-05  Ein Fehlerverhalten: Ohne gueltigen Wert gibt es keinen Wert - daraus folgt weder ein Recht (SZ-2)
               noch eine Einschraenkung (SZ-3).
    DEC-PO-09  Das Verbindungsbudget wird am gespeicherten Zustand gezaehlt, unter der Sperre der Kundenzeile.
    DEC-PO-10  Ein gesenktes Limit nimmt nichts weg; es laesst nur nichts Neues zu (Ausnahme: Plan-Limit).
    DEC-PO-11  Kontingent: Limit je Connection, Deckel je Kunde (Aktiv-Budget mal Limit); Zusatzvolumen erhoeht
               Limit und Deckel der Periode; zurueckgesetzt wird allein durch die Verwaltung.
    DEC-PO-12  Fuenf Auskuenfte (AW, BA, AK-2, AK-1, AK-6), jede genau einmal implementiert.
    DEC-PO-13  Schreiben nur ueber den Schreibkern, nur die Verwaltung, immer mit Grund und Vorschau.
    DEC-PO-14  Eine Ausnahme gehoert zum Kunden und ueberdauert einen Rollenwechsel.
    DEC-PO-15  Die zwei Verbindungslimits der Settings gehen in dieses Modul ueber.
    DEC-PO-16  Plaene: Dieses Modul legt die Nahtstelle fest, nicht den Plan (NP-1 bis NP-11).
    DEC-PO-18  Plan-Pflicht ohne Schalter; ausgesetzt werden kann sie nur beim Bewerter (BASE-080 AK-5).
Offene Pflicht aus dem Befundregister (governance/register/BEFUNDE.yaml): BF-0065 (das Modul fehlte; "mit M2-100
erledigen").
Rahmen: Es gibt keine Implementierung und keinen ausgefuehrten Test; alle Tests sind Abnahmekriterien. Annahmen
stehen als E-PO-01 bis E-PO-05 in BASE-100_080 Abschnitt 7, offene Punkte in Abschnitt 8.

4. QUELLEN

W/decisions/D003_POLICY_SYSTEM_UND_ROLLE_AM_CUSTOMER.txt (339 Zeilen), W/model/DOMAIN_MODEL.txt Abschnitt 6 (Zeilen
577-790), W/decisions/D004_RUNTIME_TRUTH_VS_SQL_PERSISTENZ.txt (E04, E05, E08: Zeilen 95-155),
W/decisions/D002_ROLLENWECHSEL_INPLACE.txt Abschnitt 7 (ab Zeile 156). Die Rueckverfolgung je Quellaussage liegt unter
W/governance/register/trace/ (RT_D003.yaml, RT_DOMAIN_MODEL.yaml; NEU_BEGRUENDET.yaml fuer 31 der 52 Invarianten) -
nur gezielt lesen (Kennung suchen). Deine Auftragsdatei nennt die GESCHLOSSENE Leseliste.

5. ERGEBNISSE DER GATE-SCHRITTE 1 BIS 3 (Eigenpruefung des Autors; 03_CHANGELOG.txt v2.9.26, v2.9.27, v2.9.37)

Fassung v1.3 (2026-11-24): Eigenpruefung im Zusammenhang (alle Dateien gelesen). Fassung v1.4: jede Aussage von D003
und DOMAIN_MODEL Abschnitt 6 zurueckverfolgt; jede Invariante hat eine Herkunft. DANACH geaendert und NICHT mehr im
Ganzen gelesen: Fassung v1.5 (Anpassung an das Planmodell von MOD-010: laufende Buchung statt plan_id, Plan-Stand,
zwei Gruende) und Fassung v1.6 (Zusatzvolumen, Zuruecksetzen des Verbrauchs: KQ-2a, KQ-3a, QA-2a, NP-11, PO-51,
PO-52). Eigenkontrolle vom 2026-11-25: BASE-100_050 im Endstand gelesen, die uebrigen Aenderungen seit v1.4 am Diff;
dabei berichtigt, dass eine nicht lesbare Tabelle des Zusatzvolumens auch Kunden ohne laufenden Plan getroffen haette.
Die Aenderungen der Fassungen v1.5 und v1.6 hat ausser dem Autor niemand gelesen.
Maschinell geprueft ist allein die FORM (qa/pruefe_register.py: Nummerierung, Verweise, Zitate der Rueckverfolgung,
jede Invariante mit Test und Herkunft) - diese Formpruefungen wiederholst du NICHT. Die Schritte 1 bis 3 sind KEIN
unabhaengiger Beleg.

6. PFLICHTUMFANG DEINER PRUEFUNG

Massstab ist W/REVIEW_STANDARD.txt - lies davon NUR diese Bereiche: Zeilen 86-171 (Abschnitt 3: acht Pruefebenen A bis
H; Abschnitt 4: 10-Punkte-Checkliste), 283-347 (Abschnitt 6: Form des Berichts), 403-432 (Abschnitt 9: Pattern-
Bibliothek mit PATTERN-01, fuer ein Kern-Modul Pflicht) und 650-757 (Abschnitt 10.2: Schweregrade). Deine Pruefung deckt
fuer deinen Teil des Moduls ALLE acht Ebenen, ALLE zehn Punkte der Checkliste und den Pattern-Check ab; sage im Bericht
je Ebene und je Punkt in EINER Zeile, was du geprueft hast - auch wenn du nichts gefunden hast. Dazu kommen die gezielten
Prueffragen deiner Auftragsdatei UND der Freiraum-Block (Abschnitt 8). Miss das Modul an seinen Quellen, an den
Entscheidungen des Betreibers, an den Nachbarmodulen und an sich selbst - nicht an diesem Auftrag und nicht an der
Darstellung des Autors.
BESONDERER BLICK (beide Pruefer): (1) KEIN RECHT AUS UNWISSEN, KEINE EINSCHRAENKUNG AUS UNWISSEN (SZ-2, SZ-3) - gibt
es einen Zustand der Daten (fehlend, ungueltig, nicht lesbar, widerspruechlich, halb eingerichtet), in dem ein Kunde
mehr darf, als eingetragen ist, oder eingeschraenkt bzw. abgewiesen wird, obwohl nichts gegen ihn vorliegt? (2)
GLEICHZEITIGKEIT - haelt jede Zusage, wenn zwei Vorgaenge fuer denselben Kunden zugleich laufen? (3) MASSE - kann eine
einzelne Handlung der Verwaltung oder eine Stoerung viele Kunden zugleich treffen, ohne dass es vorher sichtbar ist?

7. REGELN

- Du pruefst nur. Du aenderst NICHTS am Lesestand, nichts unter /home/user/RetroTunnel und nichts unter
  /home/user/xp-vpn-stack. Schreiben darfst du allein deine Berichtsdatei (Pfad in deiner Auftragsdatei).
- Starte keine weiteren Agenten. Lies selbst.
- Belege jede Aussage mit Datei und Zeile (bzw. Abschnitt) am Lesestand. Trenne, was du am Text gelesen hast, von dem,
  was du schliesst oder annimmst. Behaupte keine Lektuere, die nicht stattfand: Der Bericht nennt, welche Dateien du
  VOLLSTAENDIG und welche du in Teilen (mit Zeilenbereichen) gelesen hast.
- Kein erfundener Test, kein erfundenes Messergebnis. Wo eine Aussage des Moduls nur eine Annahme ist, sage das.
- Sprache: Deutsch. Der Bericht nennt kein Sprachmodell und keine Modellkennung.

ARBEITSWEISE (verbindlich; sie spart Kontingent, nicht Gruendlichkeit). Jeder deiner Arbeitsschritte - jede Nachricht
mit Werkzeugaufrufen - schickt ALLES bisher Gelesene erneut. Die Kosten sind also "Zahl der Schritte mal Kontext".
Arbeite deshalb in WENIGEN, GROSSEN Schritten:
  S1  Lies diese Grundlage und deine Auftragsdatei (ist mit dem Start bereits geschehen, wenn du das hier liest).
  S2  Lies die GESAMTE Pflichtlektuere deiner Leseliste in EINER Nachricht mit parallelen Read-Aufrufen (je Datei bzw.
      je Zeilenbereich ein Aufruf, mit offset/limit, wo ein Bereich genannt ist). Lies keine Datei zweimal und nichts
      "zur Sicherheit" ueber die Liste hinaus.
  S3  Denke und pruefe am Gelesenen. Sammle, was du nachschlagen musst, und stelle es GEBUENDELT (mehrere Read-, Grep-
      oder Bash-Aufrufe in einer Nachricht) - nicht jede Frage einzeln. Gezieltes Nachschlagen ueber die Liste hinaus
      ist erlaubt und erwuenscht, wenn eine Prueffrage oder ein Verdacht es verlangt: mit Zeilenbereich, nicht ganze
      Dateien.
  S4  Schreibe den Bericht in hoechstens drei Teilen und HAENGE jeden Teil an die Berichtsdatei AN (Bash:
      cat >> <Berichtsdatei> <<'EOF' ... EOF). Schreibe die Datei nie ein zweites Mal ganz neu. Sichere den ersten Teil
      (Kopf, Lesebeleg, Befundkandidaten in Stichworten), sobald deine Pruefung im Kern steht - dann kostet ein Abbruch
      nichts.
Richtwert: rund 12 Schritte insgesamt. Brauchst du fuer eine saubere Pruefung mehr, nimm sie dir - die Gruendlichkeit
geht vor; aber kein Schritt ohne Grund.
ANTWORT AM ENDE: nur drei Zeilen - Stand (ABGESCHLOSSEN oder TEILWEISE mit Grund), Zahl der Befunde je Schweregrad,
Pfad der Berichtsdatei. Gib den Bericht NICHT noch einmal als Antwort aus.

8. FREIRAUM-BLOCK

Ueber die Pflichtpunkte und die gezielten Fragen hinaus bist du frei: Setze eigene Schwerpunkte, verfolge, was dir
auffaellt, und stelle Annahmen dieses Auftrags und die tragenden Entscheidungen des Autors (Abschnitt 3) selbst in
Frage. Nenne auch, was dich an Aufbau, Verstaendlichkeit oder Tragfaehigkeit des Moduls stoert, und was fehlt, obwohl
niemand danach gefragt hat. Nicht entweder-oder, sondern beides: die Pflichtpunkte UND dein eigener Blick.

9. FORM DES BERICHTS (REVIEW_STANDARD Abschnitt 6)

Knapp und belegt: keine Nacherzaehlung des Moduls, je Befund das Noetige.
Kopf: Titel, Pruefer (A oder B), Datum, Pruefgegenstand mit Commit 0a11081, Lesebeleg (Dateien vollstaendig / in
Teilen).
1. GESAMTURTEIL (zwei bis drei Saetze)
2. FAKTEN
3. ANNAHMEN
4. SCHLUSSFOLGERUNGEN
5. BEFUNDE nach Schweregrad BLOCKER / MAJOR / MINOR / NICE - auch leere Kategorien ausdruecklich nennen. Je Befund:
   Fund-ID (Pruefer A: F-G100-A-01 ..., Pruefer B: F-G100-B-01 ...), Pruefebene (A bis H), Stelle (Datei, Abschnitt,
   Zeile), Problem, Warum relevant, Fix-Intention (Ziel, Delta, Grenzen - KEIN fertiger Ersatztext), Validierung (woran
   man die Behebung erkennt), Patch-Reife des Befunds (patch-reif / patch-reif mit Notes / nicht patch-reif).
6. ABDECKUNG: je Pruefebene A bis H und je Punkt a bis j der Checkliste eine Zeile (geprueft an ..., Ergebnis);
   Pattern-Check; Antworten auf die gezielten Prueffragen (je Frage: Befund oder begruendet kein Befund); die drei
   Punkte des BESONDEREN BLICKS; Freiraum.
7. URTEIL ZUM BEFUND DES REGISTERS unter der URTEILSKENNUNG BF-0065-G100 (schreibe sie genau so): BESTAETIGT (das
   Modul liegt vor und traegt in deinem Teil) / TEILWEISE / NICHT BESTAETIGT, mit Begruendung.
8. PATCH-REIFE-STATUS deines Teils des Moduls (patch-reif / patch-reif mit Notes / nicht patch-reif; was blockiert)
9. KURZFASSUNG (drei bis vier Saetze)
Findest du nichts, sage das ausdruecklich und nenne die Pruefungen, die du durchgefuehrt hast.
~~~~

---

## 2. Gegenprüfung BASE-100 v1.6: Auftrag A (Vertrag der Werte: Architektur, Katalog, Auflösung, Schreibkern, Betrieb)

- Zeitpunkt: 2026-11-25, 06:40 bis 07:00 UTC
- Art: unabhängiger Prüfer in getrenntem Kontext, nur lesend
- Modell: eine Stufe unter dem Modell der Hauptsitzung, mit dem das Modul geschrieben wurde. Grund: ein anderes
  Modell als das des Verfassers ist die unabhängigere Sicht; die Aufgabe (Lesen, Vergleichen, Zustände und
  Übergänge durchdenken) verlangt nicht das Modell der Hauptsitzung.
- Denkaufwand: xhigh. Grund: erste Prüfung eines Kern-Moduls, an dem jede Zulassung und das Kontingent hängen; es
  wurde noch nie von jemand anderem als dem Autor gelesen.
- Laufdaten kontrolliert: Modellstufe und Denkaufwand wie gewählt; 13 Arbeitsschritte, 53 Werkzeugaufrufe.
- Bericht: BASE-100_GEGENPRUEFUNG_V16_A_VERTRAG_DER_WERTE_2026-11-25.md

~~~~
PRUEFAUFTRAG A - GEGENPRUEFUNG BASE-100: KATALOG UND WERTE, AUFLOESUNG, SCHREIBKERN UND EINSPIELUNG, BETRIEB (2026-11-25)

Lies ZUERST vollstaendig die gemeinsame Grundlage:
/tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/G100_GRUNDLAGE.md
(Kontext, Pruefgegenstand, Regeln, ARBEITSWEISE, Form des Berichts). Sie gilt fuer dich unveraendert.

DEINE BERICHTSDATEI: /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/G100_BERICHT_A.md
KENNUNGEN DEINER BEFUNDE: F-G100-A-01, F-G100-A-02, ...

1. DEIN TEIL DES MODULS UND DEINE LESELISTE (geschlossen)

W = /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/wt19

Du verantwortest den VERTRAG DER WERTE: BASE-100_010 (Schutzziele SZ-1 bis SZ-10, Begriffe, Entscheidungen DEC-PO-01
bis DEC-PO-18), _020 (Katalog-Definition, Felder, Typen, "unbegrenzt", Standard einer Rolle, Tabellen der Werte,
Pruefung beim Laden), _030 (Auskunft AW: Vertrag, Ablauf AF-1 bis AF-9, Abgrenzungen, was der Verbraucher mit dem
Ergebnis tut), _060 (Schreibkern, Ablehnungsgruende, Vorschau der Folgen, Einspielung, was nach dem Schreiben
geschieht, Schreiben am Schreibkern vorbei), _070 (Verzeichnis der Keys mit den Standards der Rollen, Werkzeuge,
Rechte in der Datenbank, Prueflauf, Gruende und Ereignisse, Auskunft fuer Verwaltung und Kunden, Einrichtung,
Stoerungen) - mit den Invarianten PO-01 bis PO-19 und PO-35 bis PO-47 in _090 und ihren Tests in _095.

PFLICHTLEKTUERE (alles in EINER Nachricht, parallele Read-Aufrufe):
 a) Massstab: W/REVIEW_STANDARD.txt Zeilen 86-171, 283-347, 403-432, 650-757.
 b) Modul, vollstaendig - W/base/BASE-100_POLICY_CORE/:
      BASE-100_010_ARCHITEKTUR_UND_ENTSCHEIDUNGEN.txt, BASE-100_020_KATALOG_UND_WERTE.txt,
      BASE-100_030_AUFLOESUNG.txt, BASE-100_060_SCHREIBKERN_UND_EINSPIELUNG.txt,
      BASE-100_070_KEY_VERZEICHNIS_UND_BETRIEB.txt;
    dazu BASE-100_090_INVARIANTEN.txt nur Zeilen 1-115 (Katalog, Aufloesung) und 195-259 (Schreiben, Beobachtbarkeit
    und Grenzen); BASE-100_095_TESTS.txt - die Tests T-PO-01 bis T-PO-19 und T-PO-35 bis T-PO-47 (die Datei folgt der
    Reihenfolge der Invarianten; suche die Kennungen); BASE-100_080_OWNER_GRENZEN.txt nur Zeilen 70-123 (Grenzregeln,
    Lese- und Schreibgrenzen) und 244-255 (ANF-PO-05 an BASE-090).
 c) Quellen:
      W/decisions/D003_POLICY_SYSTEM_UND_ROLLE_AM_CUSTOMER.txt (339), vollstaendig;
      W/model/DOMAIN_MODEL.txt nur Zeilen 577-740 (Abschnitte 6.1 bis 6.7).
 d) Nachbarmodule - W/:
      base/BASE-000_SQL_FIRST/BASE-000_010_DATENBANK_UND_SICHERHEITSZONEN.txt nur Zeilen 26-136 (Benutzer, Rechte,
        Zonen, Prefixe);
      base/BASE-090_SETTINGS_CORE/BASE-090_010_ARCHITEKTUR_UND_ENTSCHEIDUNGEN.txt nur die Entscheidungen DEC-ST-02 bis
        DEC-ST-06 (suche "DEC-ST-02"; der Katalog als Datei, erste vorhandene Ebene, Klassen - das Vorbild, an dem
        sich BASE-100 misst und von dem es abweicht);
      base/BASE-090_SETTINGS_CORE/BASE-090_060_KEY_VERZEICHNIS.txt nur Zeilen 273-303 und 607-680 (Keys ohne
        Eigentuemer, angekuendigte Keys - dort stehen die Verbindungslimits, die nach DEC-PO-15 uebergehen);
      modules/MOD-010_PLANS/MOD-010_020_PLAENE_STUFEN_UND_ANGEBOT.txt (200), vollstaendig (Plaene, ihre Werte, wer sie
        schreibt, Loeschen eines Plans);
      modules/MOD-010_PLANS/MOD-010_060_PLAN_AUSKUNFT.txt nur Zeilen 15-92 (Form der Plan-Auskunft, Zustaende, PA-1
        bis PA-5).
 e) Register: W/governance/register/BEFUNDE.yaml Zeilen 1703-1716 (BF-0065).

NICHT Pflicht, nur gezielt (Kennung suchen, Zeilenbereich lesen): BASE-100_040, _050, der Rest von _080, _090 und _095
(verantwortet Pruefer B); BASE-090_020, _030, _050 (Katalog, Aufloesung und Schreibkern der Settings zum Vergleich);
BASE-080_020 Zeilen 47-190 (was der Bewerter mit den Auskuenften tut); BASE-010_010 und BASE-010_080 (Kundenkonto,
Schreibwege); W/governance/register/BETREIBERMITTEILUNGEN.yaml ab "id: BM-0027"; die Rueckverfolgung (RT_D003.yaml,
RT_DOMAIN_MODEL.yaml, NEU_BEGRUENDET.yaml).

2. GEZIELTE PRUEFFRAGEN (zusaetzlich zu Pflichtumfang, BESONDEREM BLICK und Freiraum)

A-1  AUFLOESUNG (AF-1 bis AF-9, AB-1 bis AB-5; DEC-PO-03, -04, -05): Spiele den Ablauf fuer JEDE Kombination durch:
     Zeile der Ausnahme / des Plans / der Rolle vorhanden, fehlend, ungueltig; Rolle USER oder eine andere; laufender
     Plan vorhanden, keiner, nicht bestimmbar, nicht lesbar (die Zustaende der Plan-Auskunft); Key erlaubt
     "unbegrenzt" oder nicht; Datenbank bzw. Katalog nicht lesbar; MOD-010 noch nicht in Betrieb; Bezug CUSTOMER oder
     ROLE. Ist das Ergebnis je Kombination EINDEUTIG, deterministisch und nie ein Recht oder eine Einschraenkung aus
     Unwissen? Was tut JEDER Verbraucher mit "kein Wert" (Abschnitt 3 von _030; Budgetpruefung, AK-2, AK-1, Anzeige) -
     ist "kein Ausweichen auf die naechste Ebene" ueberall durchgehalten, und was kostet es (eine ungueltige Ausnahme
     sperrt einem Kunden jede neue Connection)? Traegt der "Schnappschuss" in AF-3, wenn der laufende Plan aus einer
     eigenen Auskunft mit eigenem "jetzt" kommt? Stimmen Vertrag (Abschnitt 1), Ablauf und Gruende woertlich ueberein?
A-2  KATALOG UND WERTE (BASE-100_020; DEC-PO-02, -04, -06, -07, -08): Ist jede Pruefung beim Laden (LP-) noetig,
     hinreichend und pruefbar; was gilt, wenn Definition und Kopie in SQL auseinanderfallen, waehrend Dienste laufen?
     Ist "unbegrenzt" in jeder Tabelle, in der Aufloesung und im Schreibkern gleich gefasst (nur eine VORHANDENE
     Zeile; nie ein leeres Feld als Recht)? Wie entsteht der Standard einer Rolle (Abschnitt 4) - kann eine Rolle ohne
     Standard in Betrieb gehen, und was folgt daraus fuer ihre Kunden? Tabellen der Werte (Abschnitt 5) einschliesslich
     policy_plan_values: Passen Schluessel, Fremdschluessel und Rechte zu MOD-010_020 (wer legt die Tabelle an, wer
     schreibt, was geschieht beim Loeschen eines Plans)? "Mehr ist mehr" (DEC-PO-07): fuer jeden Typ wohldefiniert?
A-3  SCHREIBKERN, VORSCHAU, EINSPIELUNG (BASE-100_060; DEC-PO-13, -14): Gleichzeitige Vorgaenge am selben Wert und an
     Werten desselben Kunden; die Pruefung "zuletzt gesehener Wert"; Protokoll in derselben Transaktion; Loeschen
     einer Zeile; "einen Standard ausdruecklich einsetzen". VORSCHAU DER FOLGEN (FV-): Nennt sie fuer JEDE Ebene, wen
     eine Verschaerfung trifft - auch fuer einen Plan-Wert (Kunden mit laufender UND mit kuenftiger Buchung dieses
     Plans) und fuer den Standard einer Rolle (alle Kunden ohne Ausnahme und ohne Plan-Wert)? Kann eine einzelne
     Aenderung viele Kunden zugleich treffen, ohne dass die Vorschau es zeigt? EINSPIELUNG einer Auslieferung mit
     engeren Grenzen, entfallenem oder neuem Key: Was liefert die Aufloesung dazwischen? WAS NACH DEM SCHREIBEN
     GESCHIEHT (NF-): Stimmt es mit MOD-010 ("gilt sofort in jeder Auskunft; eingeschraenkt wird mit dem naechsten
     Lauf des Bewerters") und mit BASE-080 ueberein? Schreiben am Schreibkern vorbei (UW-): wird es erkannt, auch
     gegenueber der Aufbewahrung des Protokolls?
A-4  VERZEICHNIS UND BETRIEB (BASE-100_070): Stimmen die Standards der Rollen im Verzeichnis mit den Entscheidungen
     ueberein (D003; BM-0027/BM-0028: Datenvolumen USER 100 GB, sonst unbegrenzt; Zahl der Connections je Rolle) und
     mit sich selbst (Grenzen, "unbegrenzt erlaubt", Sichtbarkeit)? Rechte in der Datenbank gegen BASE-000_010 (was
     darf der Webprozess HEUTE an den Tabellen der Zone policy_)? Prueflauf PC-1 bis PC-9: vollstaendig, ohne
     Nebenwirkung, mit Ergebnis auch ohne Datenbank? Gruende und Ereignisse: jeder Zustand der Aufloesung hat genau
     einen Grund und ein Ereignis der passenden Stufe? Einrichtung EB-1 bis EB-4 gegen BASE-090 und MOD-010_070
     Regel EB-2: Gibt es eine Reihenfolge, die traegt, und ist gesagt, was vor dem Abschluss gilt? Verhalten bei
     Stoerungen: jede Zeile der Tabelle gegen den Normtext.
A-5  ABGRENZUNG ZU DEN SETTINGS (DEC-PO-01, -08, -15; BASE-100_030 Abschnitt 6; ANF-PO-05): Ist die Grenze zwischen
     Policy-Wert und Setting scharf und mit D003 und BASE-090 vereinbar? Die zwei Verbindungslimits, die nach
     DEC-PO-15 uebergehen: Was sagt BASE-090_060 HEUTE ueber sie, und gibt es bis zum Nachzug zwei Quellen fuer
     dasselbe Limit? Wo weicht BASE-100 vom Vorbild BASE-090 ab (Fehlerklassen, Notwert, Halten bei nicht lesbarer
     Datenbank) - ist jede Abweichung begruendet, und traegt "ein Fehlerverhalten" (DEC-PO-05) fuer JEDEN Key des
     Verzeichnisses?
A-6  QUELLEN, INVARIANTEN, TESTS: Geht gegenueber D003 (E01 bis E08, seine Tests) und DOMAIN_MODEL 6.1 bis 6.7 etwas
     verloren oder wird geaendert, ohne dass BASE-100 es ausweist (BASE-100_080 Abschnitt 9; BASE-100_030 Abschnitt
     6)? Prueft jeder Test deines Teils wirklich seine Invariante, vollstaendig und mit pruefbarem Ergebnis? Welche
     Regel deines Teils hat keine Invariante oder keinen Test, obwohl ihre Verletzung ein Recht, eine Einschraenkung
     oder viele Kunden betraefe?

3. URTEIL ZUM BEFUND DES REGISTERS (Eintrag: Leseliste e) - mit der URTEILSKENNUNG BF-0065-G100.
~~~~

---

## 3. Gegenprüfung BASE-100 v1.6: Auftrag B (Budget, Kontingent und Nahtstelle zu den Plänen, Grenzen, Invarianten, Tests)

- Zeitpunkt des ersten Laufs: 2026-12-01, 09:20 bis 09:22 UTC - ABGEBROCHEN durch eine Unterbrechung der Sitzung
  (2 Arbeitsschritte, 29 Werkzeugaufrufe; kein Bericht, kein Urteil).
- Zeitpunkt des zweiten Laufs: 2026-12-01, 15:14 bis 15:33 UTC - derselbe Auftrag, dasselbe Ablaufskript
  (Abschnitt 5), derselbe Lesestand.
- Art wie Auftrag A. Modell und Denkaufwand wie Auftrag A (beide Teile einer Prüfung mit derselben Einstellung).
  Seit dem 2026-12-01 arbeitet die Hauptsitzung mit eben diesem Modell; das Modul selbst wurde mit dem früheren
  Modell der Hauptsitzung geschrieben - die Sicht des Prüfers bleibt damit eine andere als die des Verfassers.
- Laufdaten kontrolliert (zweiter Lauf): Modellstufe und Denkaufwand wie gewählt; 13 Arbeitsschritte,
  60 Werkzeugaufrufe.
- Bericht: BASE-100_GEGENPRUEFUNG_V16_B_BUDGET_KONTINGENT_NAHTSTELLE_2026-12-01.md

~~~~
PRUEFAUFTRAG B - GEGENPRUEFUNG BASE-100: VERBINDUNGSBUDGET, KONTINGENT, PLAN-NAHTSTELLE UND PLAN-PFLICHT, OWNER-GRENZEN
(2026-11-25)

Lies ZUERST vollstaendig die gemeinsame Grundlage:
/tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/G100_GRUNDLAGE.md
(Kontext, Pruefgegenstand, Regeln, ARBEITSWEISE, Form des Berichts). Sie gilt fuer dich unveraendert.

DEINE BERICHTSDATEI: /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/G100_BERICHT_B.md
KENNUNGEN DEINER BEFUNDE: F-G100-B-01, F-G100-B-02, ...

1. DEIN TEIL DES MODULS UND DEINE LESELISTE (geschlossen)

W = /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/wt19

Du verantwortest, was die anderen Module von BASE-100 ERFRAGEN und was es von ihnen VERLANGT: BASE-100_040
(Verbindungsbudget: Zaehlung, Budgets, Auskunft BA und Pruefung in der Transaktion, Rate der Anlagen, Ueberbelegung),
_050 (Kontingent, Kundenverbrauch, Auskunft AK-2 mit Zusatzvolumen und Zuruecksetzen, Auskunft AK-1 Plan-Limit,
Auskunft AK-6 Plan-Pflicht, Nahtstelle zu Plaenen NP-1 bis NP-11), _080 (Besitz, Grenzregeln, Antworten, ANF-PO-01
bis ANF-PO-13, Annahmen, offene Punkte, Verbleib der Quellen) - mit den Invarianten PO-20 bis PO-34 und PO-48 bis
PO-52 in _090 und ihren Tests in _095. BASE-100_010 liest du ganz; die Entscheidungen DEC-PO-09 bis DEC-PO-12 und
DEC-PO-16 bis DEC-PO-18 gehoeren zu deinem Teil.

PFLICHTLEKTUERE (alles in EINER Nachricht, parallele Read-Aufrufe):
 a) Massstab: W/REVIEW_STANDARD.txt Zeilen 86-171, 283-347, 403-432, 650-757.
 b) Modul, vollstaendig - W/base/BASE-100_POLICY_CORE/:
      BASE-100_010_ARCHITEKTUR_UND_ENTSCHEIDUNGEN.txt, BASE-100_040_VERBINDUNGSBUDGET.txt,
      BASE-100_050_KONTINGENT_UND_PLAN_NAHTSTELLE.txt, BASE-100_080_OWNER_GRENZEN.txt,
      BASE-100_090_INVARIANTEN.txt, BASE-100_INDEX.txt;
    dazu BASE-100_095_TESTS.txt - die Tests T-PO-20 bis T-PO-34 und T-PO-48 bis T-PO-52 (die Datei folgt der
    Reihenfolge der Invarianten; suche die Kennungen); BASE-100_030_AUFLOESUNG.txt nur Zeilen 14-129 (Vertrag und
    Ablauf der Auskunft AW).
 c) Quellen:
      W/model/DOMAIN_MODEL.txt nur Zeilen 637-790 (Abschnitte 6.4 bis 6.8: Rolle am Kunden, Zaehlregel, SimUse,
        Interim-Regelung, Plaene);
      W/decisions/D003_POLICY_SYSTEM_UND_ROLLE_AM_CUSTOMER.txt - suche "E06" (Zaehlregel des Aktiv-Budgets) und lies
        den Abschnitt samt den Tests T-D003;
      W/decisions/D004_RUNTIME_TRUTH_VS_SQL_PERSISTENZ.txt nur Zeilen 95-155 (E04, E05, E08).
 d) Nachbarmodule - W/:
      base/BASE-080_POLICY_APPLY_CORE/BASE-080_020_BEWERTUNG_UND_LIFECYCLE_LAUF.txt nur Zeilen 47-190
        (Bedingungsquellen mit AK-1 bis AK-5, Zielzustand) und 751-768 (Quota: Wirkung und Messgrenze);
      base/BASE-070_SESSION_CORE/BASE-070_050_VERBRAUCHSBUCHUNG_UND_QUOTA_PERIODE.txt nur Zeilen 15-130 (Spalten,
        Buchungsregeln) und 386-569 (Quota-Periode, Periodenwechsel, log_quota_period, Bewertung);
      base/BASE-010_IDENTITY_CORE/BASE-010_070_CONNECTION_LIFECYCLE.txt (219), vollstaendig (Zustaende, Uebergaenge
        T-01 bis T-09, Bestellprozess);
      base/BASE-010_IDENTITY_CORE/BASE-010_010_WEB_CUSTOMERS.txt nur Zeilen 17-141 (Schema mit plan_id, Invarianten);
      base/BASE-010_IDENTITY_CORE/BASE-010_050_REASON_REGISTRY.txt (143), vollstaendig (Verzeichnis der Gruende);
      modules/MOD-010_PLANS/MOD-010_060_PLAN_AUSKUNFT.txt (vollstaendig; die Gegenseite der Nahtstelle);
      modules/MOD-010_PLANS/MOD-010_040_BESTELLUNG_UND_ZAHLUNG.txt - die Abschnitte 6 und 7 (suche "6) ZUSATZVOLUMEN";
        Zusatzvolumen ZV-1 bis ZV-8, Zuruecksetzen RS-1 bis RS-6);
      modules/MOD-010_PLANS/MOD-010_030_BUCHUNG_UND_BUCHUNGSKERN.txt nur Zeilen 132-174 (Buchungskern: Sperre der
        Kundenzeile) und der Abschnitt 5 (suche "5) GUTSCHRIFT"; Gutschrift im Claim vor der Budgetpruefung).
 e) Register: W/governance/register/BEFUNDE.yaml Zeilen 1703-1716 (BF-0065).

NICHT Pflicht, nur gezielt (Kennung suchen, Zeilenbereich lesen): BASE-100_020, _060, _070 und der Rest von _030 und
_095 (verantwortet Pruefer A); BASE-080_060 (Rollenwechsel; Vorpruefung RC1 ab Zeile 86), BASE-080_050 (Reihenfolge
der Sperren), BASE-080_080 Zeilen 405-420 (ANF-PA-02) und 749-800 (Arten des Uebergangs); BASE-070_060
(Adressvergabe, Loeschwege), BASE-070_080 Zeilen 371-385 (ANF-SC-12); BASE-090_060 (Settings-Verzeichnis: Puffer,
vpn_policy_eval_sources_off, vpn_quarantine_days); MOD-010_010 (Entscheidungen des Planmodells);
W/decisions/D002_ROLLENWECHSEL_INPLACE.txt ab Zeile 156; W/governance/register/BETREIBERMITTEILUNGEN.yaml ab
"id: BM-0027"; die Rueckverfolgung.

2. GEZIELTE PRUEFFRAGEN (zusaetzlich zu Pflichtumfang, BESONDEREM BLICK und Freiraum)

B-1  VERBINDUNGSBUDGET (BASE-100_040; DEC-PO-09, DEC-PO-10; SZ-7): Was zaehlt aktiv, was gesamt - fuer JEDEN Zustand
     einer Connection (aktiv, eingeschraenkt, gesperrt, im Restore-Fenster, widerrufen, in Quarantaene, ohne Kunden)?
     Welche Vorgaenge sind Zulassungen (Anlage, Claim, Wiederherstellen, Rollenwechsel), welche nicht - und prueft
     JEDER von ihnen in SEINER Transaktion unter der Sperre der Kundenzeile? Gleichzeitig: zwei Anlagen; Claim und
     Rollenwechsel; Budgetpruefung und ein Vorgang des Buchungskerns von MOD-010 (dieselbe Sperre) - in welcher
     Reihenfolge wird gesperrt, kann sich etwas gegenseitig blockieren? Darf die Gutschrift von MOD-010 im Claim VOR
     der Budgetpruefung buchen, und rechnet diese dann wirklich mit den Werten des neuen Plans? UEBERBELEGUNG: Wie
     entsteht sie (gesenkter Standard, geloeschte Ausnahme, kleinerer Plan - auch als Anschlussbuchung, die niemand
     schreibt), was folgt fuer wen (DEC-PO-10 gegen das Plan-Limit AK-1), und ist das mit MOD-010 DEC-PL-15
     deckungsgleich? RATE DER ANLAGEN: traegt sie als einzige Bremse, wo es keinen Deckel gibt? Ohne Wert keine
     Zulassung (ZL-7): fuer jeden Vorgang durchgehalten?
B-2  KONTINGENT UND AUSKUNFT AK-2 (BASE-100_050 Abschnitte 1 bis 3; DEC-PO-11): Rechne die Regeln QA-1 bis QA-7 mit
     QA-2a in ihrer Reihenfolge fuer JEDE Kombination: L unbegrenzt / endlich / ohne Wert; N unbegrenzt / endlich /
     ohne Wert; Connection mit und ohne Kunden; Kunde mit und ohne laufenden Plan, Rolle USER oder andere; Geltung
     DEDICATED oder SHARED; Zusatzvolumen null, vorhanden (einer Connection zugeordnet oder nicht), nicht lesbar; nach
     einem Zuruecksetzen; mit einer in der Periode geloeschten Connection; waehrend des Periodenwechsels (Connections
     desselben Kunden kurz in verschiedenen Perioden - was ist dann U(k, P(c))?). Ist das Ergebnis eindeutig, ist
     "erschoepft" nie von der Reihenfolge der Abfrage abhaengig, und laesst sich der Deckel durch Loeschen und
     Neuanlegen, durch Zuordnen von Zusatzvolumen, durch einen Wechsel der Geltung mitten in der Periode oder durch
     das Zuruecksetzen umgehen? Stimmt die Definition des Kundenverbrauchs U mit dem, was BASE-070 HEUTE fuehrt
     (quota_used, log_quota_period, Folgenummer; die Luecke bei physisch geloeschten Connections; das Zuruecksetzen
     gibt es dort noch nicht) - und ist ehrlich gesagt, was bis zum Nachzug fehlt? Zahlenbereich (KQ-5), Frische
     (KQ-9), Zahl der Abfragen (KQ-10)?
B-3  PLAN-LIMIT, PLAN-PFLICHT UND NAHTSTELLE (Abschnitte 4, 4a und 6; DEC-PO-16, DEC-PO-18) GEGEN MOD-010 UND
     BASE-080: Gehe JEDEN Stand der Plan-Auskunft durch (kein Plan je gebucht; laufend; abgelaufen; vorlaeufig; nicht
     bestimmbar; nicht lesbar; MOD-010 nicht in Betrieb): Was liefern AW (Ebene PLAN), AK-1, AK-2 und AK-6, und was
     tut der Bewerter nach dem HEUTIGEN Text von BASE-080_020 damit? Sagen NP-1 bis NP-11 und MOD-010_060 dasselbe -
     Name fuer Name, Zustand fuer Zustand? Ist "wen es nie trifft" (LM-1, PF-4, Zusatzvolumen null ohne zu lesen) in
     allen Auskuenften gleich gefasst, auch fuer eine Connection ohne Kunden? DIE PLAN-PFLICHT "OHNE SCHALTER": Der
     Betreiber hat entschieden, dass sie von Anfang an gilt. HEUTE gibt es weder die zwei Gruende (BASE-010_050) noch
     die Bedingungsquelle (BASE-080_020) noch den Wert PLAN_REQUIRED fuer vpn_policy_eval_sources_off - bis zu diesen
     Nachzuegen setzt kein Programm sie durch (OPEN-PO-07). Ist das an jeder Stelle, die die Plan-Pflicht nennt,
     richtig und unuebersehbar ausgewiesen? Und der Uebergang: Wenn die Aussetzung endet, trifft die Regel alle
     Kunden der Rolle USER ohne laufenden Plan zugleich - wer sieht es vorher, und greift der Schutz vor
     Massenfolgen von BASE-080?
B-4  OWNER-GRENZEN (BASE-100_080): Pruefe JEDE Anforderung ANF-PO-01 bis ANF-PO-13 am heutigen Text des Nachbarn:
     Stimmt, was BASE-100 ueber dessen Stand sagt? Ist die Anforderung vollstaendig und ohne Rueckfrage umsetzbar?
     Ist fuer jede gesagt, was bis zum Nachzug gilt (BASE-100 hat keine Tabelle der Uebergaenge wie BASE-080_080
     Abschnitt 6a - fehlt sie)? Welche Stelle des Moduls benutzt eine Leistung eines Nachbarn, fuer die es KEINE
     Anforderung gibt? Sind die Antworten auf Anforderungen AN dieses Modul vollstaendig (suche "BASE-100" und
     "ANF-PA-02", "ANF-SC-12" ueber W/base/ und "ANF-PL-05" in MOD-010_080)? Tragen die Annahmen E-PO-01 bis E-PO-05
     (vor allem: sperrendes Lesen und die Sperre EINER Kundenzeile in MariaDB) die Zusagen zur Gleichzeitigkeit?
     Verbleib von DOMAIN_MODEL Abschnitt 6 und D003 (Abschnitt 9): vollstaendig und richtig?
B-5  INVARIANTEN UND TESTS (ALLE 52 Invarianten liest du; fuer PO-20 bis PO-34 und PO-48 bis PO-52 pruefst du auch die
     Tests): Ist jede Invariante pruefbar, widerspruchsfrei zu den anderen und vom Normtext gedeckt? Prueft jeder Test
     deines Teils wirklich seine Invariante, vollstaendig und mit pruefbarem Ergebnis? Welche Regel deines Teils (ZL-,
     BU-, BZ-, BP-, RT-, UE-, ZR-, KQ-, QA-, LM-, PF-, NP-, GP-) hat keine Invariante oder keinen Test, obwohl ihre
     Verletzung ein Recht, eine Einschraenkung oder viele Kunden betraefe? Nennt der INDEX (Zusagen, Belegstand)
     nichts, was das Modul nicht haelt?

3. URTEIL ZUM BEFUND DES REGISTERS (Eintrag: Leseliste e) - mit der URTEILSKENNUNG BF-0065-G100.
~~~~

---

## 4. Gegenprüfung BASE-100 v1.6: Ablaufskript Teil A (ein Prüfer zur Zeit)

~~~~
export const meta = {
  name: 'base100-v16-gegenpruefung-a',
  description: 'Erste unabhaengige Gegenpruefung BASE-100 v1.6, Teil A (ein Pruefer, nur lesend)',
  phases: [
    { title: 'Pruefer A', detail: 'Architektur, Katalog, Aufloesung, Schreibkern, Betrieb: Gegenpruefung nach Schritt 4 des Qualitaets-Gates', model: '<eine Stufe unter dem Modell der Hauptsitzung>' },
  ],
}

const G = '/tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate'

function auftrag(teil) {
  return `Du bist unabhaengiger Pruefer ${teil} in der ersten Gegenpruefung des Moduls BASE-100 (Policy-Kern: Rechte und Limits der Kunden, Fassung v1.6) des Konzept-Repositorys RetroTunnel.

Dein vollstaendiger Auftrag steht in zwei Dateien. Lies zuerst BEIDE vollstaendig (ein Schritt, zwei parallele Read-Aufrufe) und fuehre den Auftrag dann genau so aus, wie er dort steht:
  1. ${G}/G100_GRUNDLAGE.md
  2. ${G}/G100_AUFTRAG_${teil}.md

Du pruefst nur: Du aenderst nichts ausser deiner Berichtsdatei (Pfad in der Auftragsdatei) und startest keine weiteren Agenten. Halte die ARBEITSWEISE der Grundlage ein (wenige grosse Schritte; Pflichtlektuere in EINER Nachricht mit parallelen Read-Aufrufen; Bericht per "cat >>" anhaengen). Antworte am Ende nur mit den Zeilen, die die Grundlage verlangt.`
}

phase('Pruefer A')
log('Pruefer A startet (eine Stufe unter dem Modell der Hauptsitzung, Denkaufwand xhigh)')
const a = await agent(auftrag('A'), { label: 'gegenpruefung-b100:A', phase: 'Pruefer A', model: '<eine Stufe unter dem Modell der Hauptsitzung>', effort: 'xhigh' })
log('Pruefer A fertig: ' + String(a || '(kein Ergebnis)').slice(0, 300))

return { a }
~~~~

---

## 5. Gegenprüfung BASE-100 v1.6: Ablaufskript Teil B (ein Prüfer zur Zeit; beide Läufe)

~~~~
export const meta = {
  name: 'base100-v16-gegenpruefung-b',
  description: 'Erste unabhaengige Gegenpruefung BASE-100 v1.6, Teil B (ein Pruefer, nur lesend)',
  phases: [
    { title: 'Pruefer B', detail: 'Verbindungsbudget, Kontingent, Plan-Nahtstelle und Plan-Pflicht, Owner-Grenzen: Gegenpruefung nach Schritt 4 des Qualitaets-Gates', model: '<eine Stufe unter dem Modell der Hauptsitzung>' },
  ],
}

const G = '/tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate'

function auftrag(teil) {
  return `Du bist unabhaengiger Pruefer ${teil} in der ersten Gegenpruefung des Moduls BASE-100 (Policy-Kern: Rechte und Limits der Kunden, Fassung v1.6) des Konzept-Repositorys RetroTunnel.

Dein vollstaendiger Auftrag steht in zwei Dateien. Lies zuerst BEIDE vollstaendig (ein Schritt, zwei parallele Read-Aufrufe) und fuehre den Auftrag dann genau so aus, wie er dort steht:
  1. ${G}/G100_GRUNDLAGE.md
  2. ${G}/G100_AUFTRAG_${teil}.md

Du pruefst nur: Du aenderst nichts ausser deiner Berichtsdatei (Pfad in der Auftragsdatei) und startest keine weiteren Agenten. Halte die ARBEITSWEISE der Grundlage ein (wenige grosse Schritte; Pflichtlektuere in EINER Nachricht mit parallelen Read-Aufrufen; Bericht per "cat >>" anhaengen). Antworte am Ende nur mit den Zeilen, die die Grundlage verlangt.`
}

phase('Pruefer B')
log('Pruefer B startet (dasselbe Modell und derselbe Denkaufwand wie Teil A: eine Stufe unter dem Modell, mit dem das Modul geschrieben wurde; xhigh)')
const b = await agent(auftrag('B'), { label: 'gegenpruefung-b100:B', phase: 'Pruefer B', model: '<eine Stufe unter dem Modell der Hauptsitzung>', effort: 'xhigh' })
log('Pruefer B fertig: ' + String(b || '(kein Ergebnis)').slice(0, 300))

return { b }
~~~~
