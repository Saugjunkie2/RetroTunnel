# PRUEFBERICHT BASE-010 v1.2 - SCHMALE BESTAETIGUNG, RUNDE 2 (Block M2-010)

Datum: 2026-12-11
Pruefgegenstand: BASE-010 IDENTITY_CORE, Fassung v1.2, Commit 1051f7f (Lesestand W = .../scratchpad/gate/wt37).
Bezug: Befunde F-G013-01 bis -23 (Register BF-0152); Urteilskennung BF-0152-P014. Neue Kennungen: F-G014-nn.
Zeilenangaben (Z.) beziehen sich, wenn nicht anders genannt, auf die Datei der Fassung v1.2 am Lesestand W.
Abkuerzungen der Dateien: INDEX, _010 bis _095 = base/BASE-010_IDENTITY_CORE/BASE-010_nnn_*.txt.

## LESEBELEG

VOLLSTAENDIG gelesen (Pflicht M1, 4.150 Zeilen): INDEX (Z.1-282 und 283-563), _010 (1-271), _020 (1-255), _030 (1-240),
_040 (1-183), _050 (1-323), _060 (1-199), _070 (1-324 und 325-647), _080 (1-315), _090 (1-541), _095 (1-307 und 308-613).
IN TEILEN gelesen (Pflicht): B1 BASE-010_PRUEFUNG_V11 Z.75-381 (alle 23 Funde); B2 BEFUNDE.yaml Z.4267-4314 (BF-0152);
R1 REVIEW_STANDARD Z.289-353 und 656-764.
NACHGESCHLAGEN (gezielt, mit grep/sed am Lesestand W; je Bereich nur die genannten Zeilen):
BASE-070_060 (AV-3 Z.30-39; V-2/AL1-AL7 Z.169-203; AR1-AR3 Z.245-261; RW0-RW1 Z.268-275; W3/W4/R0/R2 Z.348-384);
BASE-070_030 (Z.66, 94, 280-281, 409: TTL 60/300 s, Grenzen 15..300); BASE-070_040 (J4, J8 Z.309-331); BASE-070_050 (Abschluss
Z.258, 418, 435, 465); BASE-080_050 (AB-3, AB-6 Z.89-132; prev_ipv4 Z.57-60, 166-169); BASE-080_020 (E1-E8 Z.194-410; E3
Z.254-257; E7 Z.405-409); BASE-080_060 (RC3 Z.93-125; KA1 Z.227-231; WH1-WH3 Z.290-308; SR2 Z.318-324; Z.392-398, 464-470);
BASE-080_080 (Z.512-520, 548-554, 1034-1038); BASE-100_040 (ZR-4 bis ZR-6 Z.39-46; ZL-1, ZL-5 Z.99-125; BP-3 bis BP-5,
BZ-3 Z.185-213); BASE-000_010 (KO-2/KO-3 Z.33-57; VR-2/VR-3 Z.65-80; ZG-2 bis ZG-5 Z.120-218 (Auszug); 2.6 Z.447-456;
MA-7 Z.1347-1354); BASE-000_000_INDEX (ANF-SQL-01 a-h Z.411-457; ANF-SQL-09 Z.666-674); BASE-040_040 (Abschnitt 4
Z.105-150; 5.2/5.3 Z.162-192; Zustellung Z.212-224); BASE-005_050 (Abschnitt 5 Z.174-262); BASE-005_060 (E-2 Z.148-150;
K-3 Z.546-549); BASE-005_040 (Z.194); BASE-005_020 (Abschnitt 8 Z.236-251); BASE-090_020 (Z.257-264); 01_GLOSSARY
(Z.623-626, 707-742); 03_CHANGELOG (Z.17-32); git show 00c1f98 (v1.1: _070 Z.350-392, INDEX 5 h, INV-103, T-MR-08,
T-CL, T-PC-04).
NICHT gelesen: G/P013_LESEMAPPE.txt, G/P014_DIFF.txt, 04_PHASE_PLAN, MOD-010, MOD-001, BASE-090 (ausser _020 Altnamen),
BASE-020, BASE-110. Aussagen des Moduls ueber MOD-010 (GU-2, GU-4, RW-1, RW-3, DEC-PL-12), BASE-090 *15, BASE-070_070 U-5,
BASE-100_050 (PF-8, AK-6, KQ-3) habe ich NICHT am Text der Nachbarn geprueft.

## 1. GESAMTURTEIL

v1.2 behebt den Kern der fuenf MAJOR-Funde der Runde 1 und die Mehrzahl der kleineren: 17 der 23 Kennungen sind am Text
behoben, 6 (F-G013-03, -08, -09, -13, -18, -22) nur teilweise, keine ist unbehoben. Die Einarbeitung hat aber wieder neue Fehler
erzeugt: 1 MAJOR (der Schreibweg der WireGuard-Rotation ist mit den neuen Rechten und Schichten nicht ausfuehrbar und nicht als
Anforderung an BASE-040 gestellt), 12 MINOR, 4 NICE, kein BLOCKER. Alle neuen Fehler sind lokal behebbar; das Modul ist nicht
patch-reif, solange der MAJOR und die sechs teilweise behobenen Kennungen offen sind.

## 2. FAKTEN (am Text gelesen)

- Kollation: Alle Kennungsspalten tragen ascii_nopad_bin bzw. utf8mb4_nopad_bin, Format-CHECKs stehen bei connection_ref,
  subaccount_login, wg_public_key, wg_connection_name und reason_code (_020 Z.24-27, 38-41, 88-89; _030 Z.40-42, 88-95,
  101-105; _050 Z.39-41, 72-74; _060 Z.29-40; _010 Z.27-28). ascii_bin steht nur noch in der erklaerenden Zeile _020 Z.25.
  BASE-000_010 KO-2 (Z.33-54) nennt genau diese Spalten und lehnt ascii_bin/utf8mb4_bin ab.
- Claim: system liest claim_token_hash (_080 Z.186-190, 197-217; _040 CT-2 Z.149-152), Claim-Code "<ref>-<Token>" (CT-3), Suche
  ueber connection_ref (CT-4, T-01 a-e Z.244-257), derselbe Kunde erhaelt "schon uebernommen" (T-01 b, INV-52). BASE-000_000
  ANF-SQL-01 e (Z.435-445): "Ist die Entropie festgelegt, liest system die Spalte wieder". BASE-005_060 E-2 (Z.148-150)
  nennt noch das Panel als Leser; ANF-ID-10 c stellt die Angleichung.
- Zwei Schichten: SP = Definierer system_ident, ruft nichts, liest weder Key noch Signal (_070 Z.32-46); Ablauf = Konto system
  (Z.47-60); Verzeichnis Z.102-159; Rechte _080 Z.192-217, EXECUTE Z.240-246; Owner-Grenzen _080 Z.276-310. BASE-070_060 AV-3
  (Z.30-33) sagt heute: der Allokator "schreibt" ip_slot, fixed_ip, fixed_ipv6 (AL6 Z.194-195); BASE-080_050 AB-6 (Z.126-132)
  nennt die Uebergangsroutinen von BASE-010 als Schreibweg des Auftrags. Beides ist als ANF-ID-02 d, ANF-ID-03 e gestellt.
- Anlage: AN-0 bis AN-12 (_070 Z.474-523): erst Zeile (AN-6, liefert id), dann Chiffrate/Profil mit dieser id (AN-7), dann
  Auth-Zeile (AN-8). BASE-040_040 Abschnitt 4 (Z.113-134): AAD enthaelt vpn_connection_id; Aufraeumregel loescht Dateien ohne
  wg_connection_auth-Row (Z.143-149).
- T-10 sperrt Kundenzeile und alle nicht widerrufenen Connections aufsteigend (_070 Z.362-368); BASE-100_040 BZ-3 (Z.206-213):
  der Bewerter sperrt nur EINE Connection ohne Kundensperre.
- WireGuard-Rotation: BASE-040_040 5.2 K4 (Z.168-171) aktualisiert wg_connection_auth, schreibt KEY_ROTATED und den Auftrag in
  EINER Transaktion; BASE-080_060 SR2 (Z.320-323) ebenso. _080 Z.213-217: system hat an wg_connection_auth nur SELECT ohne
  wg_preshared_key_enc; EXECUTE (Z.240-242) nur fuer "system (Ablaeufe dieses Moduls, BASE-080, BASE-070)".
- profile_due_since setzen laut BASE-040_040 (Z.217-220) Rotation, Rollenwechsel, Adress-Reparatur; BASE-080_060 WH3
  (Z.304-307) stellt zu, wenn der Vermerk steht.
- _095 enthaelt 195 Tests, Praefixe lueckenlos (INDEX Z.131-139 gegen _095 nachgezaehlt: 195); jede INV-01..INV-110 hat laut
  Etikett mindestens einen Test (von mir an den Etiketten durchgegangen).

## 3. ANNAHMEN

- A1 Urteilsregel: BEHOBEN, wenn das Ziel der Kennung erreicht ist und die Stellen, die ihre Regel tragen (Regeltext,
  zugehoerige Invariante, ihr Test, ihre Zeile im Verzeichnis), stimmen. Schiefe Verweise und Listen an ANDEREN Stellen, die die
  Einarbeitung erzeugt hat, stehen als neue Befunde (F-G014), ohne die Kennung zu oeffnen. TEILWEISE, wenn ein tragender Teil der
  Kennung selbst falsch ist, fehlt oder ihr Test nicht haelt. Im Zweifel die strengere Lesart (REVIEW_STANDARD 10.2).
- A2 (MariaDB 11.8, NICHT geprueft): ascii_nopad_bin und utf8mb4_nopad_bin existieren; SELECT .. FOR UPDATE verlangt nur SELECT
  (E-ID-01 des Moduls); AUTO_INCREMENT-Werte einer zurueckgerollten Zeile werden nicht erneut vergeben; innodb_lock_wait_timeout
  steht im Projekt nirgends (grep ueber base/ und modules/ ohne Treffer) und hat den Standard 50 s; GET_LOCK erlaubt mehrere
  Sperren je Verbindung und braucht kein Recht (BASE-000_010 MA-7).
- A3 (systemd, NICHT geprueft): systemd-run --wait --pipe reicht stdin/stdout/stderr durch und schreibt sie nicht ins Journal
  (E-ID-05 des Moduls; BASE-005_050 Z.253-259 trifft dieselbe Annahme).
- A4 Das Aufraeumen der Profildateien (BASE-040_040 Z.143-149) liest nur Festgeschriebenes (READ COMMITTED, VR-2); darauf beruht
  F-G014-12.

## 4. SCHLUSSFOLGERUNGEN

Die beiden grossen Entscheidungen (zwei Schichten mit Routinenverzeichnis; Claim-Code mit connection_ref) tragen und sind
richtig ausgewiesen. Die Schwaeche liegt in der Vollstaendigkeit der neuen Tabellen: Das Verzeichnis und die Rechte-Tabelle
decken die WireGuard-Rotation nicht, einzelne Zeilen sind unscharf (T-06), und die neu eingefuehrten Regeln (C-7, T-11, LO,
T-08-Vermerk, INV-110) sind nicht in allen Listen, Invarianten und Tests nachgezogen. Mehrere der neuen und geschaerften Tests
(T-CL-05, T-MR-08, T-ID-12) behaupten ein Ergebnis, das der Entwurf nicht liefert oder nicht eindeutig macht.

## 5. URTEILE ZU DEN BEFUNDEN F-G013-01 BIS -23

F-G013-01 BEHOBEN. Tragend: _020 Z.24-27, 38-41, 88-89; _030 Z.40-42, 88-95, 101-105; _050 Z.39-41 und C5 Z.72-74; _060
  Z.29-40; _010 Z.27-28; INV-96 (_090 Z.452-458); T-ID-09 (_095 Z.260-267, je Spalte "angehaengtes Leerzeichen"); INDEX Z.459-460
  und ANF-ID-01 a. Gegen BASE-000_010 KO-2/KO-3 vereinbar (Spaltenliste Z.39-44 gedeckt). Kein ascii_bin ausser Erklaerzeile.
F-G013-02 BEHOBEN. Tragend: _080 Z.186-190 (claim_token_hash nicht geheim, system liest, radius/webpanel nicht) und Tabelle
  Z.197-217; CT-2 bis CT-4 (_040 Z.149-164); INV-95 (_090 Z.448-451); T-WP-09 (_095 Z.340-344, Gegenprobe radius/webpanel);
  INDEX ANF-ID-01 b, c und ANF-ID-10 c (Z.341-351, 440-442; Inventar BASE-005_060 E-2). Entscheidung deckt sich mit
  ANF-SQL-01 e und ist als Anforderung gestellt.
F-G013-03 TEILWEISE. Behoben und tragend: Schichten _070 Z.32-60; Verzeichnis Z.102-159; Rechte _080 Z.192-217 (system_ident:
  INSERT alle Spalten, Gruppe D mit Anfangswerten; system UPDATE nur Gruppe D); EXECUTE Z.240-246; Owner-Grenzen Z.276-310;
  ANF-ID-01 d, ANF-ID-02 d, ANF-ID-03 e, f; Allokator-Aufteilung _020 Z.73-79. Offen: (1) die Zeile H-7 (WireGuard) des
  Verzeichnisses (Z.141-143 "WireGuard: BASE-040") hat weder SP noch Konto noch Rechte noch Anforderung an BASE-040: F-G014-01;
  (2) Zeile T-06 und Profil-Spalte unscharf: F-G014-03; (3) LL-2 nennt BASE-070 als Schreiber von CONNECTION_DELETED: F-G014-06.
F-G013-04 BEHOBEN. Tragend: AN-0 bis AN-12 (_070 Z.474-523), AS-02 (_030 Z.129-133), _040 Z.119-122, T-SE-09 (_095 Z.496-499),
  T-AS-03 (Z.288-289), ANF-ID-08 (INDEX Z.422-426). Abbruch nach AN-7: Profildatei wird von der Aufraeumregel erfasst
  (BASE-040_040 Z.143-146 "ohne Row"). Rest: Wettlauf Aufraeumregel/Profil vor Commit (F-G014-12, schon in v1.1).
F-G013-05 BEHOBEN. Tragend: CT-3 bis CT-5 (_040 Z.153-170); T-01 a-c (_070 Z.244-251); INV-52 (_090 Z.201-204), INV-70/72 (Z.294-301);
  _080 RF-1 (Z.162-165); WR-1 setzt claim_token_hash NULL (_070 Z.607-609); T-WP-03 (_095 Z.325-328), T-CT-12/13. Wiederholung
  desselben Kunden endet mit Exit 0, fremder Kunde und unbekannte Referenz geben dasselbe CLAIM_CODE_INVALID.
F-G013-06 BEHOBEN. Tragend: AM-2 (_070 Z.66-77: Rolle vorab lesen, Pool, Kunde, Rolle erneut vergleichen, sonst Wiederholung),
  AN-0 bis AN-2, Verzeichnis Anlage U (P, K, C), T-WP-13 (_095 Z.353-356). Sperrreihenfolge gegen BASE-070_060 V-2 und
  BASE-080_060 RC3 a (Pool vor Kunde) geprueft: kein Kreis.
F-G013-07 BEHOBEN. Tragend: FR-2 Vorrang (_050 Z.200-209), T-06 (_070 Z.297-305), INV-91 (_090 Z.429-434), T-LC-19 (_095
  Z.228-230). BASE-080_020 E3 (Z.254-257) und E7 (Z.405-409) bestaetigen "E3 vor E7".
F-G013-08 TEILWEISE. Tragend und richtig: T-10 sperrt Kunde und alle nicht widerrufenen Connections aufsteigend (_070
  Z.362-368), INV-64 (_090 Z.255-260); kein Kreis mit dem Bewerter (BASE-100_040 BZ-3). Offen: Der neue Test T-CL-05 (_095
  Z.387-391) behauptet "in keiner Reihenfolge endet der Kunde ohne nutzbare Connection"; im Zweig "B wartet" ist A entzogen und B
  danach finalisiert - der Kunde hat keine nutzbare Connection (seriell zulaessig, INV-64 bindet nur den Kunden). F-G014-07.
F-G013-09 TEILWEISE. Tragend: Vorbedingungen H-1 bis H-10 (_070 Z.393-450) mit ACTION_NOT_ALLOWED (Z.397-402). Offen: Die
  Fix-Intention "je Handlung ein Gegenfall-Test" ist nur fuer H-1/H-2 (T-SF-07) und H-7 (T-CR-06) erfuellt; fuer H-3, H-4, H-5,
  H-6, H-9, H-10 und den Kundenstatus bei H-1 fehlt er (F-G014-10).
F-G013-10 BEHOBEN. Tragend: LO-R2, LO-W3, FN (_070 Z.575-601), Verzeichnis (Z.148-154), AM-4, ANF-ID-02 b, e, T-CS-15/16
  (_095 Z.430-436), T-RV-12 (Z.112-115). Gegen BASE-070_060 R0 (Z.360-364: NOW() + Tage, nur bei IS NULL) und R2/W3 stimmig.
  Nebenfehler an anderer Stelle: LL-2 (F-G014-06), AM-4 ohne W3 (in F-G014-03).
F-G013-11 BEHOBEN. Tragend: INDEX Z.241-251 (Klartext nur ueber stdin/stdout, Fehlerausgabe ohne Werte, kein Journal), CT-6 (_040
  Z.171-177), INV-107 (_090 Z.492-497), T-CT-09 (_095 Z.458-461), ANF-ID-04 c, ANF-ID-05 e, Annahme E-ID-05 (INDEX Z.553-557).
  Passt zu BASE-005_050 Z.253-259. Kleines: Meldekanal (F-G014-17).
F-G013-12 BEHOBEN. Tragend: C-7 (_010 Z.132-133), Ereignis PROFILE_CHANGE (Z.227), KP-3, _080 Z.52; E-Mail nach C-0 unveraenderlich
  (_010 Z.138-140; OFFEN-ID-05 INDEX Z.530-533), T-ID-13. Nebenfehler: INV-103 nennt C-0 bis C-6 (F-G014-04).
F-G013-13 TEILWEISE. Die meisten Luecken sind geschlossen (T-LC-06/-07/-20/-21/-22/-23, T-WP-10 bis -13, T-RV-10 bis -12, T-ID-11,
  T-MR-05/-09/-10, T-LC-18, Weg (R+S) im Kopf _095 Z.24-29). Offen: INV-92 "nie beide" ist ueber T-MR-08 (_095 Z.137-140) nicht
  pruefbar, weil es der SP eine Auskunft zuschreibt, die sie nach _070 Z.36-46 nicht hat (F-G014-08); T-ID-12 ist mehrdeutig
  (F-G014-09).
F-G013-14 BEHOBEN. Tragend: Werkzeugtabelle (INDEX Z.194-220) stimmt mit dem Verzeichnis (_070 Z.108-156) ueberein (alle Vorgaenge
  C-0..C-7, T-01..T-11, H-1..H-10, LO, FN, Anlage zugeordnet); k) Grenzen (Z.264-277) mit KW-1 (_030 Z.214-218: 300 s + 60 s = 360 s)
  und BASE-070_030 (TTL bis 300 s); Unit-Name-Abweichung gegen BASE-005_050 Z.258-259 richtig benannt (ANF-ID-10 a). Die
  Begruendung "60 s decken die Wiederholungen" ist nicht belegt (F-G014-11).
F-G013-15 BEHOBEN. Tragend: WR-2 "WER RECHNET: der Ablauf" (_070 Z.615-624), SP-Parameter (Z.43-46), TS-3 (Z.554-556), INV-97 (_090
  Z.459-462), T-RV-08 (_095 Z.99-102), Legende Verzeichnis (_070 Z.158-159). Die Zeile T-06 fuehrt "Settings, Zeit" nicht (F-G014-03).
F-G013-16 BEHOBEN. 01_GLOSSARY Z.725-726 fuehrt die Umbenennung zu T-SE-07/-08 als erledigt; Testgruppen und lokale Kennungen
  stehen Z.712-717.
F-G013-17 BEHOBEN. _040 Z.131: vpn_a3bk7qm2wxyz2345 (4+16 Zeichen, nur [a-z2-7]); Laengen der Tabelle Z.129-134 nachgezaehlt.
F-G013-18 TEILWEISE. Entscheidung tragfaehig und ausgewiesen: INV-110 (_090 Z.505-507), _010 Z.142-148, T-ID-12. Offen: LAST_ADMIN
  ist mit einem ADMIN als Akteur nicht erreichbar (der Akteur bleibt ACTIVE-ADMIN), T-ID-12 (_095 Z.274-276) laesst offen, wer
  handelt; die Sperrregel "aufsteigend" stimmt nicht (Zielzeile zuerst) und liegt in T-09 nach den Connection-Sperren; kein Test
  fuer zwei gleichzeitige Herabstufungen: F-G014-09.
F-G013-19 BEHOBEN. Tragend: T-11 (_070 Z.378-387), WR-1 "auch aus T-11" (Z.612), INV-55 (_090 Z.207-208), T-08 ohne Frist bei
  MANUAL_ONLY (_070 Z.308-311; _050 Z.144-148), T-LC-23 (_095 Z.239-242), INDEX Z.198. Nebenfehler: T-11 fehlt in _080 Z.78/91, _060
  Z.79-81, T-PC-04 (F-G014-05).
F-G013-20 BEHOBEN. OFFEN-ID-06 (INDEX Z.534-539) und Vermerk bei Weg B (_070 Z.466-472); Werkzeug lehnt Weg B ab.
F-G013-21 BEHOBEN. ANF-ID-11 (INDEX Z.443-448) mit Aufbewahrung, eigenem Konto, Personenbezug; KP-1 (_010 Z.246-250).
F-G013-22 TEILWEISE. (2) harte Frist aus ACTIVE (_070 Z.233-236; FR-2), (3) is_restoreable der RESTRICT-Codes (_050 Z.101-104) und
  RR-03 (Z.295-298), (4) T-CS-07 mit fixed_ipv6 (_095 Z.408-410), (5) WR-1 Profil-Dateien (_070 Z.610-611), (6) FR-4 und Begruendung
  INV-84 b (_050 Z.215-224; _090 Z.392-396): behoben. Offen: (1) Die Behebung von T-08/Vermerk erzeugt einen neuen Widerspruch zu
  den Nachbarn und zu INV-100 (F-G014-02); (7) die Umbenennung laesst in BASE-000_010 Z.286 einen Verweis auf "BASE-010_080 G1"
  ins Leere laufen (F-G014-13); AN- ist auch Praefix in BASE-090_020 (F-G014-17).
F-G013-23 BEHOBEN. AS-01 (_030 Z.121-128) und Zuordnung Z.65-67: "JEDER Widerruf loescht sie"; passt zu WR-1 (_070 Z.607-611), INV-43,
  LR-01 bis LR-03, T-RV-09.

ZAHLEN Teil (I): behoben 17, teilweise 6, nicht behoben 0.

## 6. NEUE BEFUNDE

BLOCKER: keine.

### MAJOR

#### F-G014-01 | MAJOR | Ebene 2, 3, 6 | WireGuard-Rotation (H-7 WG): Schreibweg weder ausfuehrbar noch als Anforderung gestellt
Stelle: _070 Verzeichnis Z.141-143 ("H-7 ... WireGuard: BASE-040 | C | Sperre KEY_ROTATION | ja"), H-7 Z.428-431; _060 LL-2 Z.161-166
("BASE-040 KEY_ROTATED in Schritt K4"); _090 INV-46 Z.185-187, INV-94 Z.443-447; _080 Z.122-124 (wg_public_key "W ... Rotation"),
Rechte Z.213-217, EXECUTE Z.240-246, Owner-Grenzen Z.300-303; INDEX Z.207 (Werkzeug `password` nur L2TP), Z.217-220, ANF-ID-08 Z.422-426.
Nachbarn: BASE-040_040 5.2 K4 Z.168-171 und BASE-080_060 SR2 Z.320-323.
Problem: BASE-040 K4 aktualisiert wg_connection_auth (wg_public_key, wg_preshared_key_enc, rotated_at, profile_due_since), schreibt
KEY_ROTATED und den Auftrag in EINER eigenen Transaktion. Nach v1.2 schreibt die Auth-Zeilen allein eine Schreibprozedur von
system_ident (INV-94, _070 Z.34-37); das Konto system hat an wg_connection_auth nur SELECT ohne Chiffrat (_080 Z.213-217); EXECUTE
an den SP ist nur fuer BASE-010-Werkzeuge, BASE-080 und BASE-070 vorgesehen (Z.240-242), nicht fuer BASE-040. Das Verzeichnis nennt
fuer H-7 WG nur "BASE-040", keine SP, kein Konto; ANF-ID-08 betrifft nur vpn-wg-profile (Anlage, Entzug). Also kann K4 mit den
Rechten aus _080 nicht ausgefuehrt werden, oder es braucht ein Recht, das das Modul ausschliesst (system UPDATE an
wg_preshared_key_enc; AS-11, INV-95). LL-2/_080 Z.300-303 lassen BASE-040 nur das Ereignis schreiben, nicht die Auth-Zeile.
Warum relevant: Die Rotation ist der einzige Weg, einen WireGuard-Schluessel zu wechseln (AS-04, INV-46, H-7, Sicherheitsvorfall);
dieselbe Klasse wie F-G013-03 (wer schreibt, mit welchem Konto), im Verzeichnis, das F-G013-03 schliessen sollte, offen gelassen.
Fix-Intention: Entscheiden und eindeutig fassen: Eine SP "WireGuard-Zugangsdaten wechseln" von system_ident (Chiffrate und Public
Key als Parameter, schreibt Auth-Zeile und KEY_ROTATED, INV-76/46), die der Ablauf der Rotation ruft; EXECUTE fuer das Konto,
unter dem die Rotation von BASE-040 laeuft; Verzeichniszeile H-7 WG mit Aufrufer, Sperren (KEY_ROTATION, C), Bausteinen (Profil),
Auftrag; Anforderung ANF-ID-08 b an BASE-040 (K4 ruft die SP, schreibt weder Tabelle noch Ereignis selbst) und an BASE-080 (SR2),
LL-2 und Owner-Grenzen angleichen. Grenze: keine neue Fachregel.
Validierung: Je Schreibweg der Matrix _080 Abschnitt 4 genau ein Konto; T-AS-09 um die Probe "das Konto der Rotation hat kein
direktes UPDATE an wg_connection_auth" ergaenzen.
Patch-Reife: patch-reif mit Notes (Entscheidung, welche Seite sich aendert). Entstehung: bestand in v1.1 (K4 und INV-46 unveraendert);
die Behebung von F-G013-03 hat die Zeile in das neue Verzeichnis uebernommen, ohne sie zu loesen.

### MINOR

#### F-G014-02 | MINOR | Ebene 2, 8 | T-08 setzt profile_due_since - Widerspruch zu INV-100, _080 und den Nachbarn
Stelle: _070 T-08 Z.323-324; _030 AS-10 Z.158-160; _095 T-LC-06 Z.187-191 [INV-100]; _090 INV-100 Z.472-474; _080 Z.126-128.
Nachbarn: BASE-040_040 Z.217-220 (Rotation, Rollenwechsel, Adress-Reparatur setzen ihn), BASE-080_060 WH3 Z.304-307 und Z.467-470.
Problem: Zur Kennung F-G013-22 (1) wurde T-08 als Setzer in AS-10 aufgenommen, mit Verweis auf WH3. WH3 beschreibt aber das
Zustellen, WENN der Vermerk steht ("ihre Adressen haben sich waehrend der Sperrung geaendert"; gesetzt von T-09/H-10). INV-100 und
_080 Z.126-128 nennen T-08 nicht, T-LC-06 haengt an INV-100. Setzt T-08 ihn immer, wird bei jeder Wiederherstellung ein Profil
neu ausgestellt und zugestellt - die Zustellung erfolgt nach BASE-040_040 nur bei Provisioning, Rotation, Rollenwechsel, REISSUE.
Keine Anforderung an BASE-040/BASE-080.
Warum relevant: Neue, unbegruendete Fachregel mit falschem Beleg; Invariante und Matrix stimmen nicht mit AS-10.
Fix-Intention: Dem Nachbartext folgen (T-08 setzt den Vermerk nicht; WH3 stellt zu, wenn er steht; AS-10 ohne T-08; T-LC-06 prueft,
dass ein vorhandener Vermerk unveraendert bleibt) - oder die Regel mit Begruendung als Anforderung an BASE-040/-080 stellen und
INV-100 und _080 angleichen. Validierung: Konzept-Tracing "profile_due_since" ueber _030, _070, _080, _090, _095 gleich.
Patch-Reife: patch-reif. Entstehung: Behebung F-G013-22 (1).

#### F-G014-03 | MINOR | Ebene 2, 6 | Routinenverzeichnis: Zeilen unscharf (T-06, Profil, ADMIN-Sperre, W3)
Stelle: _070 Verzeichnis Z.116-121, 129-134, 145-146, Legende Z.158-159; T-06 Z.304-305; WR-1 Z.607-611; AM-4 Z.83-91; _010 Z.142-148.
Problem: (1) Die Sammelzeile T-02/T-03/T-05/T-06 fuehrt "- (Bewerter)" und "bei Wechsel"; T-06 widerruft aber immer sofort (alle Ziele
IMMEDIATE, Z.304-305) und braucht Settings und Zeit (WR-2) und, bei WireGuard, nach dem Commit das Loeschen der Profile (WR-1).
(2) "Profil" steht bei T-10, Tombstone, H-9, nicht bei T-04/T-07, T-11, T-06, obwohl sie widerrufen koennen. (3) T-09 und C-2/C-4
fuehren die zusaetzlichen Sperren der ADMIN-Zeilen (INV-110) nicht. (4) AM-4 nennt die vorzeitige Loeschung nicht, obwohl LO-W3 und
das Verzeichnis (Z.150-153) fuer nicht widerrufene Zeilen einen Auftrag verlangen.
Warum relevant: Das Verzeichnis ist die Bauvorlage; ein Entwickler uebergibt dem SP von T-06 kein quarantine_until.
Fix-Intention: T-06 eigene Zeile (Widerruf: Settings, Zeit, Profil; Auftrag immer); Profil bei allen widerrufenden Vorgaengen; ADMIN-
Sperren bei C-2/C-4/T-09; AM-4 um LO-W3 (nicht widerrufen) ergaenzen. Validierung: Je Vorgang mit Widerruf (WR-1) steht
"Settings, Zeit, Profil". Patch-reif. Entstehung: Behebung F-G013-03/-15 (Verzeichnis neu in v1.2).

#### F-G014-04 | MINOR | Ebene 2 | INV-103 nennt C-0 bis C-6, die Routine C-7 fehlt
Stelle: _090 INV-103 Z.481-483 gegen _010 CI-12 Z.109-111, Z.150, KP-3 Z.253-254, _095 T-ID-13 Z.277-278 [INV-103].
Problem: Die Einarbeitung von F-G013-12 fuehrte C-7 ein und stellte KP-3 auf C-0 bis C-7; die Invariante blieb bei C-6 (v1.1).
Fix-Intention: INV-103 auf C-0 bis C-7. Validierung: Suche "C-6" in _090/_095. Patch-reif. Entstehung: Behebung F-G013-12.

#### F-G014-05 | MINOR | Ebene 2 | T-11 und LO-W3 nicht in allen Listen nachgezogen
Stelle: _080 Z.78 ("Uebergaenge T-01 bis T-10") und Z.91 (restore_until: "T-04/T-07, H-8") gegen INV-55 (_090 Z.207-208: bis T-11);
_060 Z.79-81 (STATUS_CHANGE "T-02 bis T-08, T-10, Tombstone") gegen T-11 (_070 Z.386); _095 T-PC-04 Z.526-527 ("T-04, T-07, T-10,
H-9") gegen _070 Z.641-642 (Klasse C: T-04, T-07, T-10, T-11, H-9, LO-W3); _090 LR-01 Z.93-95 ("Eintritt in DISABLED") gegen WR-1 Z.612
("auch aus T-11"); _070 Z.382-383 ("die Fristgruende entstehen nur aus T-06") gegen Z.233-236 und FR-2 (T-04 mit
DISABLE_UNCLAIMED_TIMEOUT aus ACTIVE).
Warum relevant: Schreibwegmatrix, Ereignisliste und Test nennen gerade den neuen Uebergang nicht. Fix-Intention: Listen angleichen,
T-PC-04 um T-11 und LO-W3, LR-01 um den Grundwechsel. Validierung: Tracing "T-11" und "Klasse C". Patch-reif. Entstehung: Behebung F-G013-19 und -10.

#### F-G014-06 | MINOR | Ebene 2, 8 | Wer schreibt CONNECTION_DELETED: LL-2 sagt BASE-070, LO sagt die SP
Stelle: _060 LL-2 Z.161-166 und Ereignisliste Z.115-118; _080 Z.154-156 und Grenzregel Z.300-303 gegen _070 LO Z.575-595 ("SP:
CONNECTION_DELETED ..., dann DELETE"), _080 Z.284-286 (Routinen LO gehoeren BASE-010), ANF-ID-02 b. BASE-070_060 R2 (Z.375-384)
schreibt es heute selbst.
Problem: Nach F-G013-10 ruft BASE-070 LO; das Ereignis schreibt die SP dieses Moduls. LL-2 und die Grenzregel nennen es weiter als
Ereignis von BASE-070 "in der Transaktion seines Vorgangs".
Fix-Intention: CONNECTION_DELETED aus der BASE-070-Liste von LL-2 und der Grenzregel nehmen; Ereignisliste: "geschrieben von LO".
Validierung: Ein Schreiber je Ereignistyp (_060 Abschnitt 2). Patch-reif. Entstehung: Behebung F-G013-10.

#### F-G014-07 | MINOR | Ebene 7 | T-CL-05 behauptet ein Ergebnis, das der Entwurf nicht liefert
Stelle: _095 T-CL-05 Z.387-391; _070 T-10 Z.362-368; _090 INV-64 Z.255-260.
Problem: "In keiner Reihenfolge endet der Kunde ohne nutzbare Connection": Im Zweig "B wartet" (T-10 gewinnt die Sperre) wird A
entzogen und B danach finalisiert; der Kunde hat keine nutzbare Connection. Das ist seriell zulaessig, INV-64 bindet nur den
Kunden, und der Bewerter hat keine Sperre auf "letzte nutzbare". Der Test kann so nicht bestehen.
Fix-Intention: Erwartung auf Serialisierbarkeit fassen: Ergebnis gleich einer seriellen Reihenfolge (T-10 abgelehnt, wenn B zuerst
finalisiert; sonst T-10 erlaubt und B danach finalisiert) - oder die Regel bewusst haerter fassen (Bewerter schuetzt die letzte).
Validierung: Beide Reihenfolgen mit beobachtbarem Endzustand. Patch-reif. Entstehung: Behebung F-G013-08.

#### F-G014-08 | MINOR | Ebene 7 | T-MR-08 (zweiter Teil) schreibt der Schreibprozedur eine Auskunft zu
Stelle: _095 T-MR-08 Z.137-140 [INV-92] gegen _070 Z.36-46 (SP ruft keine fremde Routine, liest kein Signal) und _090 INV-92 Z.435-437.
Problem: "die SP lehnt RESTRICT_PLAN_EXPIRED ab, wenn die Auskunft RESTRICT_PLAN_MISSING als aktiv meldet": Die SP hat die Auskunft
(AK-6, BASE-100) nicht und darf sie nicht rufen; gespeichert wird nur EIN Grund, "beide zugleich" ist kein Zustand der SP.
Fix-Intention: Test auf das Pruefbare beschraenken (SP lehnt beide Plan-Gruende fuer Nicht-USER ab) und "nie beide" dem
Bewertungskern/BASE-100 zuordnen (Test dort oder als Anforderung). Validierung: Jede Pruefung eines Tests liegt an der Schicht, die
sie hat. Patch-reif. Entstehung: Schaerfung zu F-G013-13.

#### F-G014-09 | MINOR | Ebene 3, 4, 7 | INV-110: LAST_ADMIN, Sperrfolge und Test
Stelle: _010 Z.142-148; _090 INV-110 Z.505-507; _095 T-ID-12 Z.274-276; _070 AM-2 Z.66-77, Verzeichnis T-09 Z.126-128; BASE-080_060
RC3 Z.93-98.
Problem: (1) Der Akteur ist ein ACTIVE-ADMIN und bleibt es, wenn er einen anderen angreift; LAST_ADMIN kann also nur bei Handlung an
sich selbst (dann SELF_ACTION), bei gleichzeitigen gegenseitigen Handlungen oder von Hand ohne Akteur eintreten. T-ID-12 nennt den
Akteur nicht und die Reihenfolge der beiden Codes nicht. (2) "sperren die Zeilen aller ADMIN aufsteigend nach id": Die Zielzeile
ist zuerst gesperrt (KS-2), danach folgt "aufsteigend" ohne Rucksicht auf sie; zwei Handlungen an verschiedenen ADMIN koennen sich
verklemmen (AM-5 faengt es, der Text verspricht Vermeidung). In T-09 (C-5) liegen die ADMIN-Sperren nach den Connection-Sperren,
gegen AM-2 (Kunde vor Connections). (3) Kein Test fuer zwei gleichzeitige Herabstufungen - das ist der Fall, den die Zusatzsperre
loest.
Fix-Intention: Akteur und Fehlerreihenfolge im Test festlegen; Sperrfolge eindeutig (alle ADMIN-Zeilen einschliesslich Ziel in einem
Durchgang aufsteigend, vor den Connections) oder Verklemmung mit Wiederholung ausdruecklich hinnehmen; Test fuer Gleichzeitigkeit.
Validierung: T-ID-12 mit je einem Akteur-Fall und dem Gleichzeitigkeitsfall. Patch-reif. Entstehung: Behebung F-G013-18.

#### F-G014-10 | MINOR | Ebene 7 | Gegenfall-Tests der Vorbedingungen (H-1 bis H-10, T-11, LO) fehlen
Stelle: _070 Z.393-450, 378-387, 575-595; _095 (nur T-SF-07 Z.164-165, T-CR-06 Z.514-515, T-LC-23 Z.239-242).
Problem: Keinen Gegenfall haben: H-1 bei Kunde nicht ACTIVE; H-3 und H-6 an widerrufener Connection; H-4 mit Kunden; H-5 mit Kunden
oder an DISABLED; H-9 an nicht gesperrter oder widerrufener Connection; H-10 an widerrufener; T-11 an nicht gesperrter/widerrufener
Connection; LO-R2 vor Fristende oder bei offener Frist (T-RV-12 deckt nur den Nachtrag); LO-W3 ohne Klasse C. H-6 hat gar keinen Test.
Fix-Intention: Je Handlung ein Gegenfall nach dem Muster T-SF-07 (ACTION_NOT_ALLOWED mit Grund), ein Test fuer H-6.
Validierung: Zaehlung je Praefix bleibt lueckenlos; jede Vorbedingung aus Abschnitt 3b hat einen Gegenfall. Patch-reif.
Entstehung: Rest von F-G013-09 und -13.

#### F-G014-11 | MINOR | Ebene 6 | Zeitlimit 60 s und Gleichzeitigkeits-Tor sind nicht belegt
Stelle: INDEX Z.264-277 (k), Z.255-257 (h); BASE-000_010 MA-7 Z.1347-1354.
Problem: (1) "60 s decken eine Transaktion mit den Wiederholungen nach AM-5": Ein Wert fuer die Wartezeit auf Zeilensperren steht im
Projekt nirgends (kein lock_wait_timeout in base/ und modules/); mit dem MariaDB-Standard (50 s, Annahme A2) frisst eine Wartezeit
das Limit. Die Behauptung ist weder belegt noch als E-ID gekennzeichnet. (2) Das Tor aus acht GET_LOCK-Namen kann jedes
Datenbankkonto belegen (MA-7: "Restrisiko ist die Verfuegbarkeit"): Dann scheitern alle Werkzeuge mit 75 (Anlage, Claim, Sperren,
Entzug), der Bewerter nicht. `password` haelt einen Platz bis zu 300 s (Z.267-271). Beides ist nicht als Folge genannt.
Fix-Intention: Wartezeit auf Sperren (und Versuche) als Wert nennen oder als Annahme E-ID kennzeichnen; Restrisiko des Tors und
Haltedauer von `password` benennen, oder die Grenze ausserhalb der Datenbank setzen. Validierung: Zeitlimit = Versuche x Wartezeit +
Arbeit nachgerechnet. Patch-reif mit Notes. Entstehung: Behebung F-G013-14.

#### F-G014-12 | MINOR | Ebene 4, 8 | Aufraeumregel gegen Profildatei VOR dem Commit
Stelle: _070 AN-7 Z.505-509, Z.520-522; INDEX ANF-ID-08 Z.422-426; BASE-040_040 Abschnitt 4 Z.143-149.
Problem: AN-7 legt die Profildatei vor dem Commit ab; die Aufraeumregel loescht "Dateien ohne zugehoerige wg_connection_auth-Row" ohne
Mindestalter. Laeuft der Abgleich zwischen AN-7 und AN-11 (bis 60 s), sieht er keine festgeschriebene Row (A4) und loescht die Datei;
die Connection entsteht ohne Profil (WG_PROFILE_MISSING; Neu-Rendern entfaellt, nur Rotation, BASE-040_040 Z.147-149). ANF-ID-08 fordert
keinen Schutz.
Fix-Intention: Anforderung an BASE-040: Aufraeumen nur fuer Dateien, die aelter als das Zeitlimit der Werkzeuge sind, oder unter der
Sperre der Anlage; im Modul benennen. Validierung: Test "Abgleich laeuft zwischen AN-7 und Commit: Profil bleibt". Patch-reif mit
Notes. Entstehung: bestand in v1.1 (A5/A6 gleich geordnet, Datei vor Commit).

#### F-G014-13 | MINOR | Ebene 8 | Verweis auf umbenannte Kennung "BASE-010_080 G1" laeuft ins Leere
Stelle: BASE-000_010 Z.286 ("kein Direct-Write auf Kern-Tabellen (BASE-010_080 G1)"); governance/register/trace/RT_BASE-000_010_K000.yaml Z.29.
Problem: G1 heisst seit v1.2 SW-1 (_080 Z.28-31). BASE-000 bleibt unveraendert; keine Anforderung nennt den Nachzug (ANF-ID-01 nicht).
Fix-Intention: Anforderung an BASE-000 (Verweis auf SW-1) oder Hinweis im INDEX Abschnitt 1, dass G1 jetzt SW-1 ist und BASE-000
nachzieht; Trace-Eintrag angleichen. Validierung: grep nach "BASE-010_0.0 (A|G|R|K)[0-9]" ohne Treffer. Patch-reif.
Entstehung: Behebung F-G013-22 (7).

### NICE

#### F-G014-14 | NICE | Ebene 8 | ANF-ID-02 d zitiert AV-3 als Beleg, nennt es aber nicht als zu aenderndes Stueck
Stelle: INDEX Z.364-368; _020 Z.73-77 gegen BASE-070_060 AV-3 Z.30-33 ("EINZIGE Stelle, die ip_slot ... schreibt") und AL6 Z.194-195.
Problem: AV-3 sagt heute das Gegenteil des Zitats; die ANF verlangt AL1-AL7 und AR1-AR3, nicht AV-3. Fix: AV-3 in die ANF; _020 sagt
"nach ANF-ID-02 d". Patch-reif.

#### F-G014-15 | NICE | Ebene 6 | Wiederholung der Anlage nach verlorener Ausgabe erzeugt ein Duplikat
Stelle: INDEX Z.255-257 (h) "ein erreichter Zielzustand endet ohne Aenderung"; _070 AN-11/AN-12 Z.515-519.
Problem: Fuer `create` gibt es keinen Wiederholungsschluessel; stirbt das Werkzeug nach dem Commit, bevor die Ausgabe (Claim-Code nur
ueber stdout, CT-6) zugestellt ist, legt die Wiederholung eine zweite Connection an. Der Ausweg (H-4 neues Token, Reveal-Helfer,
T-10) ist nicht genannt. Fix: h) fuer `create` einschraenken und den Ausweg nennen. Bestand in v1.1. Patch-reif.

#### F-G014-16 | NICE | Ebene 2 | claimed_at bei Weg U/B nicht bestimmt
Stelle: _090 INV-01 Z.32-33 (Schema-CHECK), INV-71 Z.298-299; _070 AN-6 Z.500-504; _020 Z.102. Problem: customer_id ist ab der Anlage gesetzt,
INV-01 verlangt claimed_at NOT NULL, kein Text nennt den Wert. Fix: "claimed_at := Anlagezeit" in AN-6/INV-71. Bestand in v1.1.

#### F-G014-17 | NICE | Ebene 1, 8 | Kleinformulierungen
(a) INDEX Z.247-249 (Fehlerausgabe traegt Meldecodes) gegen Z.278-285 (Meldecodes "in der Ausgabe (JSON)"): Kanal nennen.
(b) _070 Z.400-401 "ausser H-9 (nicht noetig)": gemeint ist wohl "ohne Aenderung, schon erreicht"; sagen.
(c) Praefix AN- gilt jetzt in _070 (AN-0..12) und BASE-090_020 (AN-1..4, Z.259-264); 01_GLOSSARY Z.626 "Jeder Prefix gehoert zu genau
einer Datei" gegen Z.715-717 ("gelten nur in ihrer Datei"): eine der beiden Stellen angleichen.
(d) Zwei Tabellen (INDEX Z.194-220 und _070 Z.108-156) fuehren dieselbe Zuordnung Werkzeug/Vorgang: Quelle nennen, damit sie nicht
auseinanderlaufen.

#### F-G014-18 | NICE | Ebene 2 | E-Mail-Normalform nennt keine Unicode-Normalisierung (Nachtrag zu 6)
Stelle: _010 CI-01a Z.80-86 (Kleinbuchstaben, ohne Leerraum, Domain Punycode); INV-33/INV-96; BASE-000_010 KO-2 Z.47-50.
Problem: Der Vergleich ist byteweise; fuer nicht-ASCII-Lokalteile gibt es kanonisch gleiche Schreibweisen (NFC/NFD) mit verschiedenen Bytes,
also zwei Konten fuer dieselbe sichtbare Adresse. Bestand in v1.1, ausserhalb der Aenderungen von v1.2; Einzelheiten der Eingabe liegen
bei BASE-110. Fix-Intention: Normalform um die Unicode-Normalisierung (und Kleinschreibung nach festem Verfahren) ergaenzen oder als
Anforderung an BASE-110 stellen. Patch-reif.

ZAHLEN Teil (II): BLOCKER 0, MAJOR 1, MINOR 12, NICE 5 (F-G014-01 bis -18).
BERICHTIGUNG zu Teil 1: BASE-000_000_INDEX ANF-SQL-01 e steht Z.434-445 (nicht 435-445); sonst keine Berichtigung bekannt.

## 7. ABDECKUNG

Punkte a) bis e) des Pflichtumfangs (je eine Zeile):
- a) In sich und mit den Dateien des Moduls: Jede geaenderte Regel gegen Regel, Invariante, Test, Verzeichnis, Rechte-Tabelle, INDEX-
  Antworten und ANF verglichen (u.a. INV-55/-94/-100/-103/-110, LL-2, AS-10, KP-3, T-PC-04); Funde F-G014-02 bis -06, -17.
- b) Aussagen ueber BASE-000, BASE-005, Nachbarn: KO-2/-3, ZG-2 bis ZG-5, 2.6/2.7, MA-7, ANF-SQL-01 a-h, AV-3, AL6, AB-3, AB-6, E3/E7,
  RC3, WH3, SR2, BZ-3, BASE-040_040 Abschnitt 4/5.2/6, BASE-005_050/_060 am Text geprueft; Abweichungen sind als ANF-ID-nn gestellt
  ausser F-G014-01, -02, -12, -13 (nicht gestellt) und -14 (unvollstaendig).
- c) Invarianten und Tests: Alle 110 Invarianten an den Etiketten von _095 auf mindestens einen Test geprueft (keine Luecke);
  Grenz- und Gegenfaelle der neuen Regeln geprueft; Funde F-G014-07, -08, -09, -10.
- d) Umsetzbarkeit MariaDB 11.8/systemd: nopad-Kollationen, CHECK mit REGEXP (E-ID-02), FOR UPDATE (E-ID-01), COMMIT-lose Routine
  (E-ID-04), GET_LOCK (MA-7), systemd-run --pipe (E-ID-05; passt zu BASE-005_050 Z.253-259) durchgegangen; Annahmen sind im Modul
  gekennzeichnet; unbelegt und ungekennzeichnet: Wartezeit auf Sperren (F-G014-11).
- e) Abbruch, Wiederholung, Gleichzeitigkeit, Ausfall: AN-0 bis AN-12 (Rueckrollen, Profildatei nach AN-7), T-01 Wiederholung,
  T-10 gegen Bewerter, Weg U gegen T-09, LO gegen R0/FN, T-11 gegen H-9/H-8, Tombstone gegen T-10, Ausfall von Key und Uhr (WR-2)
  durchgegangen; Funde F-G014-07, -09, -12, -15. Kein Zustand wird offener als zuvor; die offene Frist hat den Ausweg FN.

Gezielte Fragen:
- P-1 Rechte und Schichten: Befund. Jeder Vorgang des Verzeichnisses ist mit den Rechten aus _080 Abschnitt 9 ausfuehrbar (SP schreibt als
  system_ident, system sperrt mit SELECT .. FOR UPDATE unter E-ID-01, ruft BA/Kern/Allokator/Periode/Settings/Profil und schreibt
  den Auftrag, EXECUTE fuer system), AUSSER der WireGuard-Rotation (F-G014-01). Gegen "Schreibprozedur schreibt, Ablauf ruft"
  stehen noch BASE-040 K4 (F-G014-01) und LL-2 (F-G014-06). Mit ZG-2 bis ZG-5 und 2.7 (system_ident als Definierer nach ZG-3,
  ANF-ID-01 c, d), AV-3/AL6 (ANF-ID-02 d) und AB-3/AB-6 (ANF-ID-03 e) stimmt es als gestellte Anforderung; AV-3 selbst fehlt
  in der Anforderung (F-G014-14).
- P-2 Anlage und Claim: Befund (klein). AN-0 bis AN-12 tragen: id vor Chiffraten, AAD mit id (T-SE-09), Rueckrollen ohne Spur
  (BA DENIED vor AN-3), Profildatei nach AN-7 faellt unter die Aufraeumregel - mit einem Wettlauf (F-G014-12). Der Claim ist
  wiederholbar, bestaetigt keine fremden Codes und gibt nur die nicht geheime connection_ref preis (T-01 a-c, CT-4, CT-5); Weg U haelt
  gegen T-09 (AM-2, T-WP-13). Offen: Anlage selbst nicht wiederholungsfest (F-G014-15), claimed_at (F-G014-16).
- P-3 Lebenszyklus: Befund. T-10 gegen Bewerter: kein Kreis, Reihenfolge seriell (aber Test falsch, F-G014-07); LO gegen R0/FN: je Zeile
  Sperre auf C, FN prueft IS NULL, LO prueft IS NOT NULL, kein Kreis; T-11 gegen H-9: beide sperren C, der zweite findet
  "widerrufen" (T-11: ACTION_NOT_ALLOWED; H-9: Wortlaut "nicht noetig", F-G014-17 b); Tombstone gegen T-10: INV-84 b. Vorbedingungen
  H-1 bis H-10 eindeutig, Gegenfaelle fehlen (F-G014-10). ADMIN-Sperren: F-G014-09.
- P-4 Kollation, Plattform, Tests: Kollation vereinbar mit KO-2/KO-3 (F-G013-01 behoben). Werkzeugtabelle stimmt mit dem Verzeichnis
  ueberein. password 360 s traegt (300 + 60); 60 s und das GET_LOCK-Tor sind nicht belegt (F-G014-11); Ausgabeweg als Annahme E-ID-05
  ausgewiesen und mit BASE-005_050 gleich. Beobachtbar pruefen: T-ID-09, T-LC-06/-20/-21/-22/-23, T-RV-10 bis -12, T-CS-15/-16,
  T-WP-11 bis -13, T-SE-09. Nicht: T-CL-05 (F-G014-07), T-MR-08 (F-G014-08), T-ID-12 (F-G014-09).

Freiraum:
- Baubarkeit: Ein Entwickler kann aus Verzeichnis und Rechte-Tabelle die Mehrzahl der Schreibprozeduren und Ablaeufe bauen. Es fehlen die
  Spalten "SP (Name, Parameter, Rueckgabe)" und "Test", die F-G013-03 als Fix-Intention nannte; die SP stehen nur verstreut in den Abschnitten 3
  bis 6. Nur Anlage (AN-n) und LO sind als Schrittfolge nummeriert; T-01, T-08, T-09, T-10 sind lange Saetze mit Gedankenstrichen
  (etwa _070 Z.241-268), in denen Sperre, Pruefung, Aufruf und Schreiben ineinanderlaufen. Empfehlung: dieselbe nummerierte Form.
- Widersprueche zweier Regeln: gefunden und als Befund gefuehrt: INV-103/KP-3, LL-2/LO, AS-10/INV-100, T-CL-05/INV-64, T-MR-08/Abschnitt 0,
  _080 Z.78/INV-55. Weitere nicht gefunden.
- Entscheidungen des Autors: (a) und (b) tragen. (c) tragen; Preis ist ein Konto system mit Sperr- und UPDATE-Recht auf Gruppe D und ein
  Definierer mit INSERT/UPDATE/DELETE ueber alle Spalten - nur durch den SP-Vertrag begrenzt; das ist ausgewiesen. (d) traegt. (e) T-10 sperrt
  alle Connections des Kunden: tragbar, solange ein Kunde nur wenige hat. (f) Das GET_LOCK-Tor ist von jedem Konto blockierbar (F-G014-11);
  eine Grenze ausserhalb der Datenbank waere robuster. (g) LAST_ADMIN ist neben SELF_ACTION nur in Sonderfaellen erreichbar (F-G014-09).
- Was fehlt, obwohl niemand fragte: Der Weg der Ausgabe des Tokens nach H-4 (CT-6 nennt Anlage und Zustellung, nicht H-4); die Folge, wenn
  die Ausgabe nach dem Commit verloren geht (F-G014-15); die Unicode-Normalform der E-Mail (F-G014-18).

## 8. URTEIL ZUM BEFUND DES REGISTERS

BF-0152-P014  Pruefung von v1.1 (F-G013-01 bis -23). Urteil: TEILWEISE.
Bestaetigt (17): F-G013-01, -02, -04, -05, -06, -07, -10, -11, -12, -14, -15, -16, -17, -19, -20, -21, -23 (tragende Stellen in Abschnitt 5).
Nicht bestaetigt (6): F-G013-03 (WireGuard-Rotation und Verzeichniszeilen: F-G014-01, -03, -06), -08 (Test T-CL-05: F-G014-07), -09
(Gegenfall-Tests: F-G014-10), -13 (T-MR-08, T-ID-12: F-G014-08, -09), -18 (INV-110: F-G014-09), -22 ((1) T-08-Vermerk F-G014-02; (7) Verweis G1
F-G014-13). Unbehoben (NICHT BEHOBEN): keine. Der Sammelbefund bleibt offen (REVIEW_STANDARD 10.2, SAMMELBEFUND); F-G014-01 (MAJOR)
betrifft BASE-040 und BASE-080 und ist als eigener Befund zu buchen.

## 9. PATCH-REIFE-STATUS DES MODULS IN DER FASSUNG v1.2

NICHT PATCH-REIF. Blockierend: F-G014-01 (MAJOR; patch-reif mit Notes) und die sechs teilweise behobenen Kennungen mit F-G014-02, -03, -06,
-07, -08, -09, -10, -13. Nachrangig: F-G014-04, -05, -11, -12, -14 bis -18. Alle Fixes sind lokal und patch-reif (F-G014-01, -11, -12 mit
Notes: Entscheidung des Autors bzw. Anforderung an BASE-040). Einzelfile-Reife: _010, _020, _030, _040, _050 im Kern tragfaehig (kleine
Nachzuege); _060, _070, _080, _090, _095 tragen die neuen Befunde. Paket-/Cross-File-Reife: offen, bis die Anforderung zu K4/SR2 an
BASE-040/BASE-080 und der Verweis in BASE-000_010 gestellt sind.

## 10. KURZFASSUNG UND ARBEITSSCHRITTE

Die Einarbeitung v1.2 hat 17 von 23 Funden behoben und 6 teilweise (keinen unbehoben); die beiden grossen Entscheidungen (zwei Schichten mit
Verzeichnis, Claim-Code mit connection_ref) tragen. Neu entstanden sind 1 MAJOR (Schreibweg der WireGuard-Rotation weder mit den neuen
Rechten ausfuehrbar noch an BASE-040 angefordert), 12 MINOR (T-08-Vermerk, Verzeichniszeilen, INV-103, T-11-Listen, CONNECTION_DELETED-Schreiber,
drei falsche oder mehrdeutige Tests, Gegenfaelle, Zeitlimit/Tor, Aufraeumregel-Wettlauf, toter Verweis in BASE-000) und 5 NICE. Urteil
BF-0152-P014: TEILWEISE; Modul nicht patch-reif.
Arbeitsschritte: 10 Nachrichten mit Werkzeugaufrufen (Auftrag lesen; Dateiliste; Pflichtlektuere in einer Nachricht mit 18 Aufrufen; vier
Nachschlag-Nachrichten; drei Berichtsteile) und die Rueckgabe.

BERICHTIGUNG (Nachtrag nach Abschnitt 10): Abschnitt 1 (Gesamturteil) nennt 4 NICE; richtig sind 5 (F-G014-14 bis -18; -18 wurde nach Abschnitt 1
ergaenzt). Massgeblich sind die Zahlen unter "ZAHLEN Teil (II)": BLOCKER 0, MAJOR 1, MINOR 12, NICE 5. Arbeitsschritte: 11 Nachrichten mit
Werkzeugaufrufen (die zehn oben genannten und dieser Nachtrag) und die Rueckgabe.
