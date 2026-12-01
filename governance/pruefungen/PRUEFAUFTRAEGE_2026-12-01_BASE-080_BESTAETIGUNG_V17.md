# Prüfaufträge im Wortlaut: schmale Bestätigung BASE-080 v1.7 (2026-12-01)

Zweck und Regeln wie in PRUEFAUFTRAEGE_2026-11-13_BIS_2026-11-15.md: Die Aufträge an die unabhängigen Prüfer stehen
hier so, wie sie gestellt wurden (REVIEW_STANDARD 10.3 d und e). Diese Datei ist KEIN Prüfbericht. Die Zeile
"- Bericht: <Datei>" ordnet einem Auftrag seinen Bericht zu. Pfade unter /tmp/... sind Arbeitsverzeichnisse der
Sitzung und bestehen nicht dauerhaft.

Gegenstand: base/BASE-080_POLICY_APPLY_CORE/ in der Fassung v1.7 am Commit ad992f6 - unabhängige Bestätigung der
Einarbeitung der Befunde der schmalen Bestätigung der Fassung v1.6 (12 neue Funde, 16 Reste der Vorrunden; BF-0134,
BF-0135) nach REVIEW_STANDARD 10.3 g; zugleich Schritt 4 des Qualitäts-Gates für die seit dem Commit 422199b
geänderten Stellen. Zwei Prüfer nacheinander, je mit der gemeinsamen Grundlage (Abschnitt 1) und einem eigenen
Auftrag (Abschnitte 2 und 3); Ablauf in Abschnitt 4.

Zuschnitt (Betreiberentscheidung BM-0026; REVIEW_STANDARD 10.3, ZUSCHNITT DER AUFTRAEGE): SCHMAL wie in den
Vorrunden - Pflichtlektüre ist der Bericht der Vorrunde, die Darstellung des Autors und der DIFF des eigenen Teils mit
Umgebung (2.989 und 1.910 Zeilen) statt der vollständigen Dateien; beurteilt wird am Endstand, gezielt nachgelesen.

STAND 2026-12-01: Beide Teile sind abgeschlossen.

FEHLER IM AUFTRAG A (vom Autor): Die Leseliste nennt für BASE-050 den Pfad "BASE-050_FIREWALL/..."; richtig ist
base/BASE-050_FIREWALL_CORE/. Der Prüfer hat das im Lesebeleg seines Berichts vermerkt und die richtige Datei an den
genannten Zeilen gelesen. Der Wortlaut unten bleibt unverändert.

Einzige Abweichung vom Wortlaut: Im Ablaufskript (Abschnitt 4) ist die Modellangabe durch einen Platzhalter ersetzt
(das Repository nennt keine Modellkennungen).

---

## 1. Schmale Bestätigung BASE-080 v1.7: gemeinsame Grundlage

Auftragsdatei für beide Prüfer.

~~~~
SCHMALE BESTAETIGUNG BASE-080 (POLICY-APPLY-KERN), FASSUNG v1.7 - GEMEINSAME GRUNDLAGE FUER BEIDE PRUEFER (2026-12-01)

Diese Datei gilt fuer Pruefer A und Pruefer B. Deine Leseliste, deine Prueffragen und deine Berichtsdatei stehen in
deiner Auftragsdatei (BEST5_AUFTRAG_A.md bzw. BEST5_AUFTRAG_B.md im selben Ordner).

1. PROJEKT-KONTEXT

RetroTunnel ist ein reines KONZEPT-Repository (Textdateien, keine Implementierung) fuer einen VPN-Dienst mit zwei
Tunneln: L2TP/IPsec (strongSwan, accel-ppp, FreeRADIUS) und WireGuard/AmneziaWG (Schnittstelle awg0). SQL (MariaDB) ist
die massgebliche Quelle; der Kernel (nftables, Peers, Sitzungen) ist abgeleiteter Zustand. Ziel sind mindestens 1.000
gleichzeitige Verbindungen; die Module rechnen mit 5.000 WireGuard-Peers. Das Konzept ueberfuehrt einen Vorgaenger
(Repository xp-vpn-stack, "XPN") und aeltere eigene Modell-Dateien (Ordner model/, DEPRECATED) in Kern-Module unter base/.

BASE-080 (Policy-Apply-Kern) BEWERTET, welchen Status eine Connection haben muss (ACTIVE, RESTRICTED, DISABLED mit Grund)
und STELLT diesen Status im Kernel HER (Sperr-Sets, WireGuard-Peers, L2TP-Freigabe, beendete Fluesse) - bei jedem
Verbindungsaufbau, bei jedem Statuswechsel und durch einen regelmaessigen Abgleich.

2. WAS VORAUSGING UND WAS DU PRUEFST

Das Modul ist FUENFMAL von je zwei unabhaengigen Pruefern gelesen worden:
 - Fassung v1.2 am 2026-11-17 (vollstaendig): 45 Befunde (F-G80-...).
 - Fassung v1.3 am 2026-11-18 (vollstaendig): 23 behoben, 22 teilweise; 25 neue Befunde (F-G81-...).
 - Fassung v1.4 am 2026-11-24 (schmal): von 47 Kennungen 36 behoben, 11 teilweise; 20 neue Befunde (F-G82-...).
 - Fassung v1.5 am 2026-11-24 (schmal): von 33 Kennungen 9 behoben, 24 teilweise; 14 neue Befunde (F-G83-..., davon
   1 MAJOR).
 - Fassung v1.6 (Commit 422199b) am 2026-11-25 (schmal; Pflichtlektuere war der Diff mit Umgebung): Von 38 Kennungen
   22 BEHOBEN, 16 TEILWEISE, keine unbehoben; der MAJOR der Vorrunde ist behoben; dazu 12 NEUE Befunde (F-G84-A-01 bis
   -07, F-G84-B-01 bis -05; kein MAJOR, 9 MINOR, 3 NICE). Berichte:
     governance/pruefungen/BASE-080_BESTAETIGUNG_V16_A_HERSTELLUNG_UND_ABGLEICH_2026-11-25.md
     governance/pruefungen/BASE-080_BESTAETIGUNG_V16_B_BEWERTUNG_UND_GRENZEN_2026-11-25.md
Der Autor hat danach die Fassung v1.7 geschrieben (Commits eea0d3b, 36006b4, 3379360, ad992f6). Was er geaendert hat und
wohin jeder Befund gegangen ist, steht in 03_CHANGELOG.txt, Eintrag v2.9.42 (je Kennung der "Verbleib", dazu "EIGENE
ENTSCHEIDUNGEN" und "EIGENKONTROLLE"). Diese Angaben sind die DARSTELLUNG DES AUTORS, kein Beleg.

Dies ist eine SCHMALE Bestaetigung. Du fuehrst ZWEI Dinge aus - beide sind Pflicht:
 (I)  BESTAETIGUNG: Fuer JEDEN Befund der Runde vom 2026-11-25 (Fassung v1.6), der zu deinem Teil gehoert - die neuen
      (F-G84-...) und die Reste mit dem Urteil TEILWEISE (F-G83-..., F-G82-..., F-G81-..., F-G80-..., E-...) -, stellst
      du am Text der Fassung v1.7 fest, ob er behoben ist. BEHOBEN heisst: Die Fix-Intention des Pruefers ist erreicht
      (oder das Ziel auf einem anderen, tragfaehigen Weg), die Behebung stimmt in sich und mit den Nachbarstellen, und
      Invarianten und Tests tragen sie. Eine Behebung, die nur umformuliert, an einer Stelle behebt und an einer
      anderen stehen laesst oder einen neuen Fehler erzeugt, ist TEILWEISE bzw. NICHT BEHOBEN. Bei einem Rest
      beurteilst du genau das, was der Bericht vom 2026-11-25 (Fassung v1.6) als fehlend oder falsch nannte.
 (II) NEUE FEHLER AUS DER EINARBEITUNG: Die Fassung v1.7 hat gegenueber v1.6 rund 941 Zeilen eingefuegt und 542
      entfernt. Erfahrung in diesem Projekt: JEDE Einarbeitung hat bisher neue Fehler erzeugt - die vorletzte einen
      MAJOR, die letzte 9 MINOR. Diesmal sind drei Mechanismen NEU GEBAUT (eine Startregel des Abgleichs mit zwei
      Aufrufformen; eine Zaehlung in zwei Durchgaengen; ein Pruefvermerk je Restore-Fenster an Stelle der Marken eines
      Stillstands). Suche NEUE Fehler in den Stellen deines Teils, die sich seit 422199b GEAENDERT haben, und in dem, was
      unmittelbar an ihnen haengt (Nachbarstellen im Modul, Invarianten, Tests, Aussagen ueber Nachbarmodule). Eine
      weitere Vollpruefung des unveraenderten Bestands ist NICHT verlangt; was dir dabei trotzdem auffaellt, meldest du.

Lesestand W = /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/wt21  (Git-Arbeitskopie am
Commit ad992f6; lies NUR dort, nicht unter /home/user/RetroTunnel). Vorgaenger XPN: /home/user/xp-vpn-stack (nur lesen).

Gegenstand: base/BASE-080_POLICY_APPLY_CORE/ in der Fassung v1.7 (11 Dateien, 10.039 Zeilen). Das Modul ist ein
ENTWURF (alle Dateien tragen "IN ARBEIT").

SO LIEST DU (der unveraenderte Bestand ist fuenfmal unabhaengig gelesen):
 - PFLICHT ist der DIFF deines Teils mit Umgebung, als fertige Datei (mechanisch erzeugt mit
     git -C W diff -U12 422199b ad992f6 -- <Dateien deines Teils>; Pfad in deiner Auftragsdatei).
   Er zeigt jede geaenderte Stelle mit zwoelf Zeilen davor und danach.
 - Der Diff dient dazu, die Stellen zu FINDEN. Beurteile sie am ENDSTAND im Zusammenhang: Wo zwoelf Zeilen Umgebung
   fuer ein Urteil nicht reichen (eine Regel, auf die verwiesen wird; der Rest eines Schritts; ein Test; eine
   Invariante), liest du die Stelle am Lesestand nach - gezielt, mit Zeilenbereich. Fuer JEDES Urteil BEHOBEN hast du
   die tragenden Stellen am Endstand gelesen, nicht nur im Diff.
 - Ganze Dateien liest du nur, wenn du es fuer noetig haeltst; dann sage im Lesebeleg, welche und warum.

NACHBARMODULE: BASE-010, -030, -040, -050 und -070 sind seit der letzten Runde NICHT geaendert. Wo die Fassung v1.7 von
ihnen etwas verlangt, steht das als ANFORDERUNG in BASE-080_080 Abschnitt 6 (ANF-PA-nn). Abschnitt 6a "Uebergang" nennt
je offener Anforderung, was der Nachbar HEUTE festlegt und was bis zum Nachzug gilt - in DREI Arten: V = Voraussetzung
(der Teil dieses Moduls geht ohne den Nachzug nicht in Betrieb), R = Rueckfall (bis dahin gilt das Genannte, nie
offener), L = Luecke (bis zum Nachzug fehlte eine schliessende Wirkung oder traete verspaetet ein; das System geht mit
der betroffenen FUNKTION nicht in Betrieb - Tabelle "WAS DIE ART L SPERRT" in 6a und INDEX Abschnitt 9).
BASE-090 (Settings-Kern, Entwurf v1.2), BASE-100 (Policy-Kern, Entwurf v1.6; seine erste unabhaengige Pruefung liegt
vor und ist noch nicht eingearbeitet) und MOD-010 (Plaene, Entwurf v0.4) zaehlen hier nur mit dem, was BASE-080 von
ihnen behauptet. HINWEIS: Die "Plan-Pflicht" aus BASE-100 (neue Gruende, Auskunft AK-6, Plan-Stand) ist in BASE-080
v1.7 bewusst NOCH NICHT enthalten und kommt mit dem Nachzug (BASE-100_080 ANF-PO-04 g). Ihr Fehlen ist kein Befund
dieser Runde.

AUFTEILUNG: wie in den frueheren Runden. Jeder Pruefer verantwortet seinen Teil ganz. Die Dateien des anderen schlaegst
du nur gezielt nach (Kennung suchen, Zeilenbereich lesen). BASE-080_010, _080 Abschnitt 6a und _090 betreffen beide.

3. EINGEFLOSSENE ENTSCHEIDUNGEN UND RAHMENBEDINGUNGEN (nicht Gegenstand der Pruefung; an ihnen wird gemessen)

- R-08 (02_ASSUMPTIONS_AND_RULES.txt): Eine ADMIN-Connection wird nie eingeschraenkt; ihr Notaus ist das Sperren.
  R-11 (ein Schreiber, ein Lock), R-15 (Owner und Runner), R-17 (Panel-Consumability) ebenda.
- D002: Rollenwechsel aendert die bestehenden Connections eines Customers (Kaskade, alles oder nichts, Commit vor dem
  Schnitt). D003: Settings und Policy sind getrennte Domaenen. D004: Laufzeit-Wahrheit liegt bei Daemon und Kernel.
- BASE-050 (Firewall): dynamische Sets restricted_v4/_v6, connect_pending_v4/_v6 (Gate des WireGuard-Pfads, laeuft nie
  ab), allowed_l2tp_v4 (Positivliste: eine L2TP-Sitzung ist bis zur Freigabe vollstaendig gesperrt); Zustaende
  KEIN_REGELWERK, RIEGEL, VERSIEGELT, BETRIEB; das Siegel loest nur vpn-fw-load unseal.
- BASE-040 (WireGuard): Der WG-Treiber laeuft IN vpn-policy-apply. BASE-070 (Session-Kern): Laufzeit-Adapter,
  Hard-Cut-Kern, Sperrvertrag vpn_session_locks, Allokator, Quarantaene, Drift-Waechter, Tabelle vpn_runtime_marks.
  BASE-010 (Identitaet): Statusmodell, Uebergaenge T-01 bis T-09, Gruende, Fristfelder, Lifecycle-Log.
- BASE-005 PF-18: Abweichungen der Firewall werden vom Abgleich nach hoechstens Takt plus 60 s behoben; fuer jede
  Adresse, die er (wieder) in das Sperr-Set einfuegt, werden die bestehenden Fluesse geschnitten.
- ENTSCHEIDUNGEN DES AUTORS IN DIESER RUNDE (er ist Hauptarchitekt; technische Architekturentscheidungen trifft er
  selbst). Zu pruefen ist, ob sie TRAGEN und richtig AUSGEWIESEN sind - nicht, wer sie haette treffen muessen:
    a) F-G84-A-01 bis -03: EINE Startregel des Abgleichs, nur in _040 Abschnitt 2 (F-1 SOFORT, F-2 NACH DEM ABSTAND,
       F-3 TAKT). Starts unterscheiden sich an den ANFORDERUNGEN, nicht am Aufrufer: --reconcile-all legt zuerst die
       Anforderung direct an und fuehrt so immer zu einem Lauf; --reconcile-all --if-due ist der Aufruf der Units;
       neuer Ergebniscode 9 NOT_DUE. V0 erwirbt ZUERST den Lauf-Lock; die Statusdatei schreibt ALLEIN der Abgleich
       (monotone Uhr); ohne festgehaltenen Beginn kein Lauf. Nachbarn stossen den Abgleich nur ueber eine Anforderung
       an (neu ANF-PA-07 k; ANF-PA-08 b); der Auftragslauf startet ihn nur, wo er selbst anfordert, und meldet sein
       Ausbleiben. Das Raster des Zeitgebers des Abgleichs ist jetzt 10 s (vorher 30 s).
    b) F-G84-A-04: Das Vormerken beim Hard-Cut-Kern bleibt UNTER dem Kernel-Lock - als einzige, begrenzte Ausnahme von
       NB-8 (reine Buchung, Zeitlimit 1 s; der Kern haelt seinen Lock nie ueber ein kill() oder ein Warten). Antwortet
       der Kern nicht: an L2TP-Zielen ohne Auftrag nichts Schliessendes, eigenes Ereignis, Lauf gescheitert.
    c) F-G84-A-05, F-G84-B-03: Art L sperrt je Eintrag eine FUNKTION, die fuer sich in Betrieb geht (WireGuard-Tunnel;
       Hard-Cut samt allem, was an ihm haengt; L2TP-Tunnel; privilegierter Auftragsweg) - nicht einen einzelnen
       Aufruf. Die Last am Kernel-Lock ist als Spanne beziffert.
    d) F-G84-A-07: Die Zahl in Folge unterscheidet weiter keine Ursachen; ihr Preis ist ausgewiesen.
    e) F-G84-B-01: ZWEI DURCHGAENGE fuer jeden Aufruf, der Unumkehrbares ausfuehren kann: Der erste zaehlt mit
       derselben Lesung je Connection, ohne Sperre und ohne zu schreiben; die Mengengrenze prueft diese Zahl; der
       zweite fuehrt aus und laesst liegen, was der erste nicht gezaehlt hat.
    f) F-G84-B-02: Statt der Marken eines Stillstands ein PRUEFVERMERK JE RESTORE-FENSTER (neue Tabelle
       vpn_policy_restore_checks): Ein abgelaufenes Fenster wird nur widerrufen, wenn ein Aufruf es in seiner
       Nachfrist mit bestaetigter Zeit, lesbaren Auskuenften und ausserhalb eines Halts geprueft hat; sonst erhaelt es
       die Nachfrist zurueck. E4 a und a2 laufen nur mit bestaetigter Zeit.
Rahmen: Es gibt keine Implementierung und keinen ausgefuehrten Test; alle Tests sind Abnahmekriterien. Annahmen ueber
fremde Software stehen als E-PA-01 bis E-PA-11 in BASE-080_080 Abschnitt 7.

4. ERGEBNISSE DER GATE-SCHRITTE 1 BIS 3 FUER DIE FASSUNG v1.7 (Eigenkontrolle des Autors; 03_CHANGELOG v2.9.42)

Der Autor hat die Aenderungen jedes Zwischenstands im Endstand gegengelesen (nicht noch einmal alle elf Dateien) und
dabei drei Dinge nachgeschaerft (Absatz EIGENKONTROLLE des Changelog-Eintrags). Das ist KEIN unabhaengiger Beleg.
Maschinell geprueft ist allein die FORM (qa/pruefe_register.py: Nummerierung, Verweise, Zitate der Rueckverfolgung,
jede Invariante mit Test und Herkunft); diese Formpruefungen wiederholst du NICHT.

5. QUELLEN

Deine Auftragsdatei nennt die GESCHLOSSENE Leseliste mit Pfad und Zeilenbereich. Die Quellen des Vorgaengers (XPN,
nachlieferung/, model/) haben die ersten Runden gegen das Modul gehalten; sie stehen NICHT in der Pflichtlektuere.
Schlage dort nur nach, wo ein Befund sich auf eine Quelle stuetzt oder dir eine Aussage der Fassung v1.7 ueber den
Vorgaenger zweifelhaft erscheint. Die Rueckverfolgung liegt unter W/governance/register/trace/ (grosse Dateien; nur
gezielt: Kennung suchen).

6. PFLICHTUMFANG

Massstab ist W/REVIEW_STANDARD.txt - lies davon NUR die Zeilen 283-347 (Abschnitt 6: Form des Berichts) und 650-757
(Abschnitt 10.2: Schweregrade). Fuer Teil (II) pruefst du JEDE geaenderte Stelle deines Teils mindestens darauf:
  a) Stimmt sie in sich und mit den anderen Dateien des Moduls (gleiche Regel an mehreren Stellen: gleicher Wortlaut,
     gleiche Grenzen, gleiche Ausnahmen)?
  b) Stimmt, was sie ueber ein Nachbarmodul sagt, mit dessen heutigem Text - und ist ein Zielzustand als solcher
     ausgewiesen (Abschnitt 6a)?
  c) Tragen Invarianten und Tests die Aenderung, einschliesslich Grenz- und Gegenfall?
  d) Haelt sie Abbruch, Wiederholung, vertauschte Reihenfolge, Datenbankausfall und Neuladen des Regelwerks aus, und
     bleibt der Zustand dabei nie offener als zuvor (fail-closed)?
  e) Erzeugt sie einen stummen Dauerzustand, eine Schleife, eine unbegrenzte Wartezeit oder eine Handlung in Massen?
Sage im Bericht in EINER Zeile je Punkt a bis e, was du geprueft hast - auch wenn du nichts gefunden hast. Dazu kommen
die gezielten Prueffragen deiner Auftragsdatei UND der Freiraum-Block (Abschnitt 8). Miss das Modul an den Befunden, an
den Nachbarmodulen und an sich selbst - nicht an diesem Auftrag und nicht an der Darstellung des Autors.

7. REGELN

- Du pruefst nur. Du aenderst NICHTS am Lesestand, nichts unter /home/user/RetroTunnel und nichts unter
  /home/user/xp-vpn-stack. Schreiben darfst du allein deine Berichtsdatei (Pfad in deiner Auftragsdatei).
- Starte keine weiteren Agenten. Lies selbst.
- Belege jede Aussage mit Datei und Zeile (bzw. Abschnitt) am Lesestand. Trenne, was du am Text gelesen hast, von dem,
  was du schliesst oder annimmst. Behaupte keine Lektuere, die nicht stattfand: Der Bericht nennt, welche Dateien du
  VOLLSTAENDIG und welche du in Teilen (mit Zeilenbereichen) gelesen hast.
- Kein erfundener Test, kein erfundenes Messergebnis. Wo eine Aussage des Moduls nur eine Annahme ist, sage das.
- Ein Urteil BEHOBEN verlangt, dass du die tragenden Stellen selbst gelesen hast - nicht den Changelog.
- Sprache: Deutsch. Der Bericht nennt kein Sprachmodell und keine Modellkennung.

ARBEITSWEISE (verbindlich; sie spart Kontingent, nicht Gruendlichkeit). Jeder deiner Arbeitsschritte - jede Nachricht
mit Werkzeugaufrufen - schickt ALLES bisher Gelesene erneut. Die Kosten sind also "Zahl der Schritte mal Kontext".
Arbeite deshalb in WENIGEN, GROSSEN Schritten:
  S1  Lies diese Grundlage und deine Auftragsdatei (ist mit dem Start bereits geschehen, wenn du das hier liest).
  S2  Lies die GESAMTE Pflichtlektuere deiner Leseliste in EINER Nachricht mit parallelen Read-Aufrufen (je Datei bzw.
      je Zeilenbereich ein Aufruf, mit offset/limit, wo ein Bereich genannt ist; die Diff-Datei in Abschnitten von
      hoechstens 1.800 Zeilen). Lies keine Datei zweimal und nichts "zur Sicherheit" ueber die Liste hinaus.
  S3  Denke und pruefe am Gelesenen. Sammle, was du nachschlagen musst, und stelle es GEBUENDELT (mehrere Read-, Grep-
      oder Bash-Aufrufe in einer Nachricht) - nicht jede Frage einzeln. Gezieltes Nachschlagen ueber die Liste hinaus
      ist erlaubt und erwuenscht, wenn ein Befund, eine Prueffrage oder ein Verdacht es verlangt: mit Zeilenbereich,
      nicht ganze Dateien.
  S4  Schreibe den Bericht in hoechstens drei Teilen und HAENGE jeden Teil an die Berichtsdatei AN (Bash:
      cat >> <Berichtsdatei> <<'EOF' ... EOF). Schreibe die Datei nie ein zweites Mal ganz neu. Sichere den ersten Teil
      (Kopf, Lesebeleg, Urteile und Befundkandidaten in Stichworten), sobald deine Pruefung im Kern steht - dann kostet
      ein Abbruch nichts.
Richtwert: rund 10 Schritte insgesamt. Brauchst du fuer eine saubere Pruefung mehr, nimm sie dir - die Gruendlichkeit
geht vor; aber kein Schritt ohne Grund.
ANTWORT AM ENDE: nur vier Zeilen - Stand (ABGESCHLOSSEN oder TEILWEISE mit Grund); Urteile als Zahlen (behoben /
teilweise / nicht behoben), getrennt fuer die neuen Funde F-G84 und die Reste (F-G83, F-G82, F-G81, F-G80, E); Zahl der
NEUEN Befunde je Schweregrad; Pfad der Berichtsdatei. Gib den Bericht NICHT noch einmal als Antwort aus.

8. FREIRAUM-BLOCK

Ueber die Pflichtpunkte und die gezielten Fragen hinaus bist du frei: Setze eigene Schwerpunkte, verfolge, was dir
auffaellt, und stelle Annahmen dieses Auftrags und Entscheidungen der Einarbeitung selbst in Frage - auch die unter
Abschnitt 3 genannten Entscheidungen des Autors und die Einordnung der Eintraege im Abschnitt 6a. Nenne, was dich an
Aufbau, Verstaendlichkeit oder Tragfaehigkeit stoert, und was fehlt, obwohl niemand danach gefragt hat. Das Modul ist
ueber sechs Fassungen gewachsen, und drei Mechanismen sind in v1.7 neu gebaut: Wenn eine Regel so viele Sonderfaelle
traegt, dass ein einfacherer Aufbau dasselbe leistete, oder wenn ein neuer Mechanismus mehr kostet (Lesungen, Sperren,
Last bei 5.000 Connections), als er nuetzt, sage das. Nicht entweder-oder, sondern beides: die Pflichtpunkte UND dein
eigener Blick.

9. FORM DES BERICHTS (REVIEW_STANDARD Abschnitt 6)

Knapp und belegt: keine Nacherzaehlung des Moduls, je Urteil und je Befund das Noetige.
Kopf: Titel, Pruefer (A oder B), Datum, Pruefgegenstand mit Commit ad992f6, Lesebeleg (Diff; am Endstand gelesene
Stellen).
1. GESAMTURTEIL (zwei bis drei Saetze)
2. FAKTEN
3. ANNAHMEN
4. SCHLUSSFOLGERUNGEN
5. URTEILE ZU DEN BEFUNDEN - eine Tabelle oder Liste mit JEDER Kennung deines Teils, in dieser Reihenfolge: die neuen
   Funde F-G84-..., dann die Reste (F-G83-..., F-G82-..., F-G81-..., F-G80-..., E-...). Je Kennung: Urteil BEHOBEN /
   TEILWEISE / NICHT BEHOBEN, tragende Stellen der Fassung v1.7 (Datei, Abschnitt bzw. Regel, Zeile), bei TEILWEISE und
   NICHT BEHOBEN: was fehlt oder falsch ist. Hat der Autor einen Befund anders geloest als vom Pruefer vorgeschlagen,
   beurteile die Loesung, nicht die Abweichung.
6. NEUE BEFUNDE nach Schweregrad BLOCKER / MAJOR / MINOR / NICE - auch leere Kategorien ausdruecklich nennen. Je Befund:
   Fund-ID (Pruefer A: F-G85-A-01 ..., Pruefer B: F-G85-B-01 ...), Stelle (Datei, Abschnitt, Zeile), Problem, Warum
   relevant, Fix-Intention (Ziel, Delta, Grenzen - KEIN fertiger Ersatztext), Validierung, Patch-Reife des Befunds
   (patch-reif / patch-reif mit Notes / nicht patch-reif). Sage dazu, ob der Fehler durch die Einarbeitung v1.7
   entstanden ist (aus welcher Behebung) oder schon in v1.6 bestand.
7. ABDECKUNG: je Punkt a bis e aus Abschnitt 6 eine Zeile (geprueft an ..., Ergebnis); Antworten auf die gezielten
   Prueffragen (je Frage: Befund oder begruendet kein Befund); Freiraum.
8. URTEIL ZUM SAMMELBEFUND DES REGISTERS, den deine Auftragsdatei nennt, unter der dort genannten URTEILSKENNUNG
   (schreibe sie genau so): BESTAETIGT / TEILWEISE / NICHT BESTAETIGT, mit Begruendung.
9. PATCH-REIFE-STATUS deines Teils des Moduls in der Fassung v1.7 (patch-reif / patch-reif mit Notes / nicht patch-reif;
   was blockiert)
10. KURZFASSUNG (drei bis vier Saetze)
Findest du nichts Neues, sage das ausdruecklich und nenne die Pruefungen, die du durchgefuehrt hast.
~~~~

---

## 2. Schmale Bestätigung BASE-080 v1.7: Auftrag A (Herstellung, Abgleich und Siegel, Auftragsbuch, Nebenläufigkeit, Betrieb)

- Zeitpunkt: 2026-12-01, 16:28 bis 16:47 UTC
- Art: unabhängiger Prüfer in getrenntem Kontext, nur lesend
- Modell: eine Stufe unter dem Modell der Hauptsitzung. Grund: ein anderes Modell als das des Verfassers ist die
  unabhängigere Sicht; die Aufgabe (Lesen, Vergleichen, Abläufe an Abbruchstellen durchdenken) verlangt nicht das
  Modell der Hauptsitzung. Seit dem Wechsel des Modells der Hauptsitzung am 2026-12-01 liegt diese Stufe eine Stufe
  tiefer als in den Vorrunden.
- Denkaufwand: xhigh. Grund: Bestätigung an einem sicherheitsrelevanten Kern-Modul; mit derselben Einstellung fand
  jede Vorrunde Fehler, die die Eigenprüfung übersehen hatte. Gespart wurde am Lesestoff (Diff mit Umgebung), nicht
  an der Prüftiefe.
- Laufdaten kontrolliert: Modellstufe und Denkaufwand wie gewählt; 13 Arbeitsschritte, 38 Werkzeugaufrufe.
- Bericht: BASE-080_BESTAETIGUNG_V17_A_HERSTELLUNG_UND_ABGLEICH_2026-12-01.md

~~~~
BESTAETIGUNGSAUFTRAG A - BASE-080 v1.7: HERSTELLUNG, ABGLEICH UND SIEGEL, AUFTRAGSBUCH, NEBENLAEUFIGKEIT, BETRIEB (2026-12-01)

Lies ZUERST vollstaendig die gemeinsame Grundlage:
/tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/BEST5_GRUNDLAGE.md
(Kontext, was vorausging, Regeln, ARBEITSWEISE, Form des Berichts). Sie gilt fuer dich unveraendert.

DEINE BERICHTSDATEI: /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/BEST5_BERICHT_A.md
ZU BEURTEILEN (Teil I) - 17 Kennungen:
  neue Funde der Runde vom 2026-11-25 (Fassung v1.6):  F-G84-A-01 bis F-G84-A-07 (7; -01 bis -05 MINOR, -06 und -07
                                                        NICE)
  Reste (Urteil TEILWEISE in dieser Runde): F-G83-A-01, -03, -04; F-G82-A-01, -02, -04; F-G81-A-02, -11;
                                            F-G80-A-04, -05 (10; F-G82-A-01, F-G81-A-02, F-G80-A-04 und -05 sind
                                            Kennungen der Klasse MAJOR, die nach dem Urteil der letzten Runde nur
                                            noch Reste der Klasse MINOR tragen)
KENNUNGEN NEUER BEFUNDE (Teil II): F-G85-A-01, F-G85-A-02, ...

1. DEIN TEIL DES MODULS UND DEINE LESELISTE (geschlossen; in Klammern Zeilenzahl)

W = /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/wt21 ; X = /home/user/xp-vpn-stack

Du verantwortest: BASE-080_030 (Herstellung fuer ein Einzelziel), _040 (Abgleich, Siegel, Mengenbremse), _050
(Auftragsbuch, Ausloeser, Nebenlaeufigkeit), _070 (Helfer, Units, Settings, Rechte, Marken, Ereignisse, Eingriffspfade)
- mit den zugehoerigen Entscheidungen in _010, den Invarianten PA-18 bis PA-53, PA-59 bis PA-66, PA-69, PA-70 und
PA-71 in _090, den Anforderungen ANF-PA-03 e, ANF-PA-04, -05, -07, -08, -14 samt ihren Eintraegen im Abschnitt 6a und
den Annahmen E-PA-01 bis E-PA-11 in _080.

PFLICHTLEKTUERE (alles in EINER Nachricht, parallele Read-Aufrufe):
 a) Massstab: W/REVIEW_STANDARD.txt Zeilen 283-347 und 650-757.
 b) Bericht der Runde vom 2026-11-25 zur Fassung v1.6, vollstaendig:
      W/governance/pruefungen/BASE-080_BESTAETIGUNG_V16_A_HERSTELLUNG_UND_ABGLEICH_2026-11-25.md (478)
 c) Darstellung des Autors: W/03_CHANGELOG.txt Zeilen 17-173 (Eintrag v2.9.42).
 d) DIFF deines Teils mit zwoelf Zeilen Umgebung (2989 Zeilen; in Abschnitten von hoechstens 1.800 Zeilen):
      /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/BEST5_DIFF_A.txt
    Er enthaelt BASE-080_010, _030, _040, _050, _070, _080, _090 und _095 (Stand 422199b gegen ad992f6).
 e) Nachbarmodule - W/base/:
      BASE-040_TUNNEL_WIREGUARD/BASE-040_050_SESSION_CONTROLLER_UND_ACCOUNTING.txt nur Zeilen 30-112 (Zyklus mit Z2 und
        Schritt B2);
      BASE-040_TUNNEL_WIREGUARD/BASE-040_040_SCHLUESSEL_UND_CLIENT_PROFILE.txt nur Zeilen 155-190 (Rotation, K5);
      BASE-040_TUNNEL_WIREGUARD/BASE-040_060_DB_DOWN_GRACE_UND_FAIL_CLOSED.txt nur Zeilen 195-230 (Start-Aktion, T3);
      BASE-050_FIREWALL/BASE-050_070_RENDERN_LADEN_UND_VERLUSTSCHUTZ.txt nur Zeilen 170-200 (Anforderung nach recover);
      BASE-070_SESSION_CORE/BASE-070_040_BEREINIGUNG_UND_HARD_CUT.txt nur Zeilen 400-470 (Schritte K4 bis K7, Aufrufer);
      BASE-070_SESSION_CORE/BASE-070_020_RUNTIME_ACTIVITY_UND_SIGNALVERTRAG.txt nur Zeilen 157-205 (SV-1, Fail-Closed-Weg).
 f) Register: W/governance/register/BEFUNDE.yaml Zeilen 3645-3669 (BF-0134: der Sammelbefund zu Bericht A).

NICHT Pflicht, nur gezielt (Kennung suchen, Zeilenbereich lesen):
 - die Dateien deines Teils am ENDSTAND, wo der Diff fuer ein Urteil nicht reicht (W/base/BASE-080_POLICY_APPLY_CORE/:
   _030 (1090), _040 (987), _050 (766), _070 (818); aus _080 (1401) die Abschnitte 6 und 6a und die
   Annahmen);
 - BASE-080_095_TESTS.txt (1477): Fuer JEDES Urteil BEHOBEN, das sich auf einen Test stuetzt, liest du den Test
   (nach "T-PA-nn" suchen). Geaendert sind in deinem Teil vor allem T-PA-53, -54, -55, -57, -73;
 - BASE-080_020, _060, BASE-080_INDEX (verantwortet Pruefer B);
 - BASE-030_040 (Hooks), BASE-040_020 und _030, BASE-050_030, BASE-005_090 (PF-18), die Rueckverfolgung.

2. GEZIELTE PRUEFFRAGEN (zusaetzlich zu den 17 Urteilen, Pflichtumfang und Freiraum)

A-1  STARTREGEL DES ABGLEICHS (F-G84-A-01 bis -03, -07; _040 Abschnitt 2, Schritt V0, Abschnitte 8 und 9, MB-5, MB-7;
     _050 AL5, AL7, AL8; _070 UP-1, UP-3, Units, Statusdatei; DEC-PA-19, DEC-PA-24; PA-36, PA-44, PA-61; T-PA-54,
     T-PA-55). Die Regel ist neu gebaut. Spiele sie durch - je STARTER (Zeitgeber des Abgleichs mit --if-due im Raster
     10 s; Auftragslauf, der selbst anfordert; vpn-fw-load mit recover; Controller und Start-Aktion mit wg-restart;
     Aufruf von Hand ohne --if-due; Startabgleich; privilegierter Auftragsweg; eine Datei mit fremdem Namen) und je
     LAGE: fehlerfrei; ein Ziel scheitert dauerhaft; die Bremse haelt; VERSIEGELT, das Siegel laesst sich nicht
     loesen; eine Voraussetzung fehlt (Datenbank, RIEGEL, ausstehender Bewerterlauf); der Beginn laesst sich nicht
     festhalten (Code 7); harter Abbruch, auch am Zeitlimit; Statusdatei fehlt oder ist nicht lesbar; zwei Starts
     zugleich (Lauf-Lock belegt, Code 9). Laeuft irgendwo Lauf an Lauf oder in jedem Durchgang? VERHUNGERT ein
     Anlass? Geht eine Anforderung VERLOREN, oder bleibt eine ohne Ende liegen? Ist n wohlbestimmt (wer erhoeht, wer
     setzt zurueck)? Schreibt wirklich nur der Abgleich die Statusdatei, und stimmt die Wahl der Uhr? Wer meldet,
     wenn Abgleich UND Auftragslauf stehen? Stimmen _040 Abschnitt 2 und alle Verweise darauf in Wortlaut und
     Grenzen ueberein? Was kostet das Raster von 10 s (Starts des Zeitgebers, Last), und ist der neue Grenzfall
     (Takt unter 70 s) ueberall gleich genannt?
A-2  VORMERKEN BEIM HARD-CUT-KERN (F-G84-A-04; _040 MB-2, V1 d; _050 NB-1, NB-8; ANF-PA-14 f, g und Eintrag in 6a;
     _070 Ereignisse; PA-35, PA-43; T-PA-53 q): Ist die Ausnahme von NB-8 eng genug - keine Verklemmung zwischen
     Kernel-Lock, Lock des Kerns und Zeilensperren, auch mit vpn-session-kill, L7a und dem Hard-Cut der Verwaltung
     zugleich? Was gilt, solange BASE-070 die Forderung "Lock nie ueber ein kill() oder ein Warten" noch nicht
     erfuellt (heutiger Text K4 bis K7; Art in 6a)? Ist der Ausfallpfad (Kern antwortet nicht) wahr, nie offener,
     nicht stumm, ohne Schleife? Was folgt daraus, dass der Rueckfall F4 in keinem Fenster zaehlt?
A-3  ART L UND AEUSSERE ZEITGRENZE (F-G84-A-05; Reste F-G83-A-03, F-G82-A-04, F-G81-A-11, F-G80-A-05; _080 ANF-PA-03 e,
     ANF-PA-07 d, j, k, ANF-PA-08 b, ANF-PA-14 j, Abschnitt 6a mit der Tabelle "WAS DIE ART L SPERRT"; _070 UP-5;
     INDEX Abschnitt 9; T-PA-53 s, T-PA-73): Ist "gesperrt ist eine FUNKTION" als Abnahme ausfuehrbar, und stimmt das
     HEUTE jedes Eintrags am Text der Nachbarn (Leseliste e)? Ist die Last am Kernel-Lock an der Schwelle und im
     Massenfall richtig beziffert, und misst die Abnahme den Massenfall? Sind ANF-PA-07 k und ANF-PA-08 b als Art R
     richtig eingeordnet - ist das Genannte bis zum Nachzug nie offener als der Zielzustand?
A-4  REST (F-G84-A-06; _050 Spalte attempts und AL5; _040 Abschnitt 1; PA-43; MB-7 DER PREIS): Sind die Wortreste
     behoben, ohne neue zu erzeugen? Stimmt der Preis der Regel MB-7 ("hoechstens zwei Raster") mit der neuen
     Startregel und mit BASE-005 PF-18?

3. URTEIL ZUM SAMMELBEFUND DES REGISTERS - mit dieser URTEILSKENNUNG

BF-0134-V17 (Sammelbefund zu Bericht A vom 2026-11-25; Eintrag: Leseliste f): ergibt sich aus deinen 17 Einzelurteilen.
Nenne ihn BESTAETIGT nur, wenn kein Befund der Klasse MAJOR offen bleibt (weder ein alter noch ein neuer), und zaehle
auf, was offen bleibt.
~~~~

---

## 3. Schmale Bestätigung BASE-080 v1.7: Auftrag B (Bewertung, Umbauten, Grenzen und Übergang, Invarianten, Tests)

- Zeitpunkt: 2026-12-01, 16:47 bis 17:09 UTC
- Art, Modell und Denkaufwand wie Auftrag A.
- Laufdaten kontrolliert: Modellstufe und Denkaufwand wie gewählt; 12 Arbeitsschritte, 39 Werkzeugaufrufe.
- Bericht: BASE-080_BESTAETIGUNG_V17_B_BEWERTUNG_UND_GRENZEN_2026-12-01.md

~~~~
BESTAETIGUNGSAUFTRAG B - BASE-080 v1.7: BEWERTUNG, UMBAUTEN, GRENZEN UND UEBERGANG, INVARIANTEN, TESTS (2026-12-01)

Lies ZUERST vollstaendig die gemeinsame Grundlage:
/tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/BEST5_GRUNDLAGE.md
(Kontext, was vorausging, Regeln, ARBEITSWEISE, Form des Berichts). Sie gilt fuer dich unveraendert.

DEINE BERICHTSDATEI: /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/BEST5_BERICHT_B.md
ZU BEURTEILEN (Teil I) - 11 Kennungen:
  neue Funde der Runde vom 2026-11-25 (Fassung v1.6):  F-G84-B-01 bis F-G84-B-05 (5; -01 bis -04 MINOR, -05 NICE)
  Reste (Urteil TEILWEISE in dieser Runde): F-G83-B-02, -04, -07; F-G82-B-04; F-G81-B-04 (5)
  eigener Fund des Autors (TEILWEISE):      E-2 (Restore-Fenster bei fehlendem Wissen)
KENNUNGEN NEUER BEFUNDE (Teil II): F-G85-B-01, F-G85-B-02, ...

1. DEIN TEIL DES MODULS UND DEINE LESELISTE (geschlossen; in Klammern Zeilenzahl)

W = /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/wt21 ; X = /home/user/xp-vpn-stack

Du verantwortest: BASE-080_010 (Schutzziele, Begriffe, Entscheidungen), _020 (Bewerter: Bedingungsquellen,
Zielzustand, Ablauf je Connection, Bewertungskern, Aufrufarten A1 bis A6, Lauf, Schutz vor unumkehrbaren Massenfolgen,
Quota, Halt, Pruefvermerke), _060 (Umbauten: Rollenwechsel, Kaskaden, Wiederherstellung, Rotation, Kennwortwechsel),
_080 (Besitz, Grenzen, Anforderungen ANF-PA-01 bis ANF-PA-17, Abschnitt 6a "Uebergang", Annahmen, offene Punkte), _090
(alle Invarianten), _095 (alle Tests) und BASE-080_INDEX.

PFLICHTLEKTUERE (alles in EINER Nachricht, parallele Read-Aufrufe):
 a) Massstab: W/REVIEW_STANDARD.txt Zeilen 283-347 und 650-757.
 b) Bericht der Runde vom 2026-11-25 zur Fassung v1.6, vollstaendig:
      W/governance/pruefungen/BASE-080_BESTAETIGUNG_V16_B_BEWERTUNG_UND_GRENZEN_2026-11-25.md (201)
 c) Darstellung des Autors: W/03_CHANGELOG.txt Zeilen 17-173 (Eintrag v2.9.42).
 d) DIFF deines Teils mit zwoelf Zeilen Umgebung (1910 Zeilen; in Abschnitten von hoechstens 1.800 Zeilen):
      /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/BEST5_DIFF_B.txt
    Er enthaelt BASE-080_INDEX, _010, _020, _060, _080, _090 und _095 (Stand 422199b gegen ad992f6).
 e) Am ENDSTAND, vollstaendig - W/base/BASE-080_POLICY_APPLY_CORE/BASE-080_020_BEWERTUNG_UND_LIFECYCLE_LAUF.txt nur
    Zeilen 126-403 (Ablauf E1 bis E8 mit dem Restore-Fenster) und 468-764 (Aufrufarten, Lauf BL1 bis
    BL7, Schutz bis U-3) und 929-967 (Abschnitt 12, Pruefvermerke): An diesen Schritten haengen die beiden neu
    gebauten Mechanismen deines Teils (Zaehlung in zwei Durchgaengen, Pruefvermerk je Fenster); sie sollen im
    Zusammenhang gelesen sein, nicht nur im Diff.
 f) Nachbarmodule und Quellen - W/:
      base/BASE-010_IDENTITY_CORE/BASE-010_070_CONNECTION_LIFECYCLE.txt (219), vollstaendig;
      base/BASE-010_IDENTITY_CORE/BASE-010_020_VPN_CONNECTIONS.txt nur Zeilen 80-110 (Fristfelder, restore_until).
 g) Register: W/governance/register/BEFUNDE.yaml Zeilen 3670-3694 (BF-0135: der Sammelbefund zu Bericht B).
 h) Rueckverfolgung, gezielt (EIN Bash-Aufruf mit grep -n -A14 je Kennung, nicht die ganzen Dateien): der Record
    TR-RSMC-19 (W/governance/register/trace/RT_SM_CONNECTION.yaml).

NICHT Pflicht, nur gezielt (Kennung suchen, Zeilenbereich lesen):
 - die uebrigen Stellen deines Teils am ENDSTAND, wo der Diff fuer ein Urteil nicht reicht (_010 (749), _020
   (972), _060 (539), _080 (1401), _090 (811), _095 (1477), INDEX (429));
 - BASE-080_030, _040, _050, _070 (verantwortet Pruefer A; schlage dort nach, wo eine Invariante, ein Test, eine
   Anforderung oder ein Eintrag des Abschnitts 6a deines Teils auf eine Regel dieser Dateien verweist - fuer die
   Statusdatei des Bewerters, seine Marken, Ereignisse, Rechte und Eingriffspfade ist das _070);
 - BASE-010_050 (Reason Registry), BASE-010_080 (Schreibrechte), BASE-010_090 (Invarianten), D002 Abschnitt 7,
   model/state_machines/SM_CONNECTION.txt, BASE-030_040, BASE-040_050, BASE-070_020 und _040, BASE-090_060, die
   Quellen des Vorgaengers, die uebrige Rueckverfolgung.

2. GEZIELTE PRUEFFRAGEN (zusaetzlich zu den 11 Urteilen, Pflichtumfang und Freiraum)

B-1  ZAEHLUNG IN ZWEI DURCHGAENGEN (F-G84-B-01, Rest F-G81-B-04; _020 BL4, BL5, BL6, Schritte E2 bis E4 und E7,
     Aufrufarten A1 bis A6, Abschnitt 7 mit U-3; _070 Statusdatei, Ereignisse, Abschnitt 9; PA-11; T-PA-11 f,
     T-PA-94): Lege fuer JEDEN unumkehrbaren Uebergang (Tombstone in E2, Sperrung nach claim_deadline in E3, Widerruf
     in E4 b, Finalisierung in E7) und JEDE Aufrufart fest, wann und ueber welche Menge gezaehlt wird und was mit
     einem Ungezaehlten geschieht - eine Tabelle ohne Luecke. Ist "dieselbe Lesung" fuer jede Bedingungsquelle
     erreichbar (auch fuer Auskuenfte, die bisher mengenweise gelesen wurden), und was gilt, wenn sie es nicht ist?
     Gibt es noch einen Weg, auf dem ein Uebergang vollzogen wird, den die Mengengrenze nicht gesehen hat - oder
     einen faelligen Uebergang, der OHNE ENDE liegen bleibt? Traegt der Eingriff bei POLICY_EVAL_COUNT_MISMATCH? Was
     kostet der erste Durchgang bei 5.000 Connections (Lesungen, Dauer des Laufs gegen den Bewertungstakt)?
B-2  PRUEFVERMERK JE RESTORE-FENSTER (F-G84-B-02, Reste F-G83-B-02, F-G82-B-04, E-2; _020 Schritt E4 a, a2 und b,
     BL3a, BL7, Abschnitt 12 mit RV-1 bis RV-5; _070 Rechte, Statusdatei, Ereignisse; _080 OWNT, Abschnitt 4,
     ANF-PA-01 r, Eintrag r in 6a; KP-i; PA-15; T-PA-07 e, T-PA-12 a): Erreicht der Mechanismus sein Ziel in JEDER
     Zeitfolge - Stillstand ueber das Fensterende; zwei Stillstaende mit regelmaessigen Laeufen dazwischen und einem
     von der Mengengrenze gehaltenen, in seiner Nachfrist geprueften Fenster; erster Lauf ueberhaupt (keine
     Vermerke); Wiederherstellung einer Datensicherung; Uhrensprung vorwaerts und rueckwaerts; Halt waehrend der
     Nachfrist; Ruhezeit (U-2); Nachfrist kuerzer als zwei Bewertungstakte; Fensterlaenge 0; Uebergang OHNE DIE
     ROUTINE? Ist die Rueckgabe begrenzt (keine Verlaengerung ohne Ende), und kann sie ein Fenster verlaengern, das zu
     Recht abgelaufen ist? Raeumt RV-3 genau das Richtige? Stimmt der Vermerk mit seinem Typ, seinen Rechten und mit
     Regel Z-4 zusammen? Kann die Rueckgabe in Masse eintreten, und ist das ausgewiesen?
B-3  ABSCHNITT 6a UND INDEX (F-G84-B-03, Rest F-G83-B-04; dazu F-G84-A-05): Pruefe JEDEN Eintrag der Art L und die
     Tabelle "WAS DIE ART L SPERRT" gegeneinander und gegen INDEX Abschnitt 9: gleiche Eintraege, gleiche Funktion,
     der L2TP-Abgleich genannt? Gibt es noch einen Eintrag der Art V oder R, bei dem bis zum Nachzug etwas OFFENER ist
     als im Zielzustand (auch die neuen Eintraege zu ANF-PA-07 k und ANF-PA-08 b)? Steht das Verhalten ohne die Routine
     aus ANF-PA-01 r gleichlautend in _020, _070 und _080? Sind die Zusagen in INDEX Abschnitt 6 und der neue
     Fassungseintrag wahr?
B-4  INVARIANTEN, TESTS, FORM (F-G84-B-04, -05, Rest F-G83-B-07): Hat jeder NEUE Normsatz der Fassung v1.7 - auch im
     Teil von Pruefer A (Startregel mit Ergebniscode 9, Vormerken als Ausnahme von NB-8 mit Ausfallpfad, Art L mit
     Last) - eine Invariante oder einen Test, einschliesslich Grenz- und Gegenfall? Widersprechen sich zwei Tests oder
     ein Test und der Normtext? Traegt jeder geaenderte Test weiter seine Invarianten in eckigen Klammern? Sind die
     Wort- und Belegreste aus F-G84-B-05 (a bis f) behoben, ohne neue zu erzeugen?

3. URTEIL ZUM SAMMELBEFUND DES REGISTERS - mit dieser URTEILSKENNUNG

BF-0135-V17 (Sammelbefund zu Bericht B vom 2026-11-25; Eintrag: Leseliste g): ergibt sich aus deinen 11 Einzelurteilen.
Nenne ihn BESTAETIGT nur, wenn kein Befund der Klasse MAJOR offen bleibt (weder ein alter noch ein neuer), und zaehle
auf, was offen bleibt.
~~~~

---

## 4. Schmale Bestätigung BASE-080 v1.7: Ablaufskript (ein Prüfer zur Zeit)

~~~~
export const meta = {
  name: 'base080-v17-bestaetigung',
  description: 'Schmale Bestaetigung BASE-080 v1.7: zwei unabhaengige Pruefer nacheinander (Teil A, dann Teil B), nur lesend',
  phases: [
    { title: 'Pruefer A', detail: 'Herstellung, Abgleich, Auftragsbuch, Betrieb: 17 Urteile und neue Befunde aus der Einarbeitung', model: '<eine Stufe unter dem Modell der Hauptsitzung>' },
    { title: 'Pruefer B', detail: 'Bewertung, Umbauten, Grenzen und Uebergang, Invarianten, Tests: 11 Urteile und neue Befunde aus der Einarbeitung', model: '<eine Stufe unter dem Modell der Hauptsitzung>' },
  ],
}

const G = '/tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate'

function auftrag(teil) {
  return `Du bist unabhaengiger Pruefer ${teil} in der schmalen Bestaetigung des Moduls BASE-080 (Policy-Apply-Kern, Fassung v1.7) des Konzept-Repositorys RetroTunnel.

Dein vollstaendiger Auftrag steht in zwei Dateien. Lies zuerst BEIDE vollstaendig (ein Schritt, zwei parallele Read-Aufrufe) und fuehre den Auftrag dann genau so aus, wie er dort steht:
  1. ${G}/BEST5_GRUNDLAGE.md
  2. ${G}/BEST5_AUFTRAG_${teil}.md

Du pruefst nur: Du aenderst nichts ausser deiner Berichtsdatei (Pfad in der Auftragsdatei) und startest keine weiteren Agenten. Halte die ARBEITSWEISE der Grundlage ein (wenige grosse Schritte; Pflichtlektuere in EINER Nachricht mit parallelen Read-Aufrufen; Bericht per "cat >>" anhaengen). Antworte am Ende nur mit den vier Zeilen, die die Grundlage verlangt.`
}

phase('Pruefer A')
log('Pruefer A startet (eine Stufe unter dem Modell der Hauptsitzung, Denkaufwand xhigh)')
const a = await agent(auftrag('A'), { label: 'bestaetigung-v17:A', phase: 'Pruefer A', model: '<eine Stufe unter dem Modell der Hauptsitzung>', effort: 'xhigh' })
log('Pruefer A fertig: ' + String(a || '(kein Ergebnis)').slice(0, 300))

phase('Pruefer B')
log('Pruefer B startet (eine Stufe unter dem Modell der Hauptsitzung, Denkaufwand xhigh)')
const b = await agent(auftrag('B'), { label: 'bestaetigung-v17:B', phase: 'Pruefer B', model: '<eine Stufe unter dem Modell der Hauptsitzung>', effort: 'xhigh' })
log('Pruefer B fertig: ' + String(b || '(kein Ergebnis)').slice(0, 300))

return { a, b }
~~~~
