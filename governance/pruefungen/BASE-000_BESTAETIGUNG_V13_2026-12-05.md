================================================================================
BERICHT P002 - SCHMALE BESTAETIGUNG BASE-000 (SQL-FIRST-GRUNDLAGE), FASSUNG v1.3
================================================================================
Datum: 2026-12-05
Pruefgegenstand: base/BASE-000_SQL_FIRST/ am Commit 0ccad71 (Lesestand W =
  .../scratchpad/gate/wt26); Vorgaenger bf0373c (v1.2). Unabhaengige
  Bestaetigung der Einarbeitung (BF-0140-P002, BF-0141-P002). Neue Befunde:
  F-G002-nn. Schweregrade nach REVIEW_STANDARD 10.2. "Z." = Zeile am Lesestand;
  _010 = BASE-000_010, _000 = BASE-000_000_INDEX, _050 = Invarianten, _060 =
  Tests, Registry = 040_TABELLEN_REGISTRY.

LESEBELEG
 VOLLSTAENDIG gelesen (Endstand v1.3): M1 _010 (836 Z.), M2 _000 (535), M3 _050
  (151), M4 _060 (318), M5 _030 (95), M6 Registry-INDEX (104), M7 _020_VPN
  (122), M8 _030_WG (34), M9 _040_RAD (76), M10 _070_LOG (68).
 IN TEILEN: B1 Bericht v1.2 Z.35-234 (zwei Lesungen: die erste lag ueber dem
  Token-Limit des Werkzeugs und lieferte nichts); C1 Changelog Z.17-100; R1
  REVIEW_STANDARD Z.283-347 und 650-757.
 NACHGESCHLAGEN (gezielt): B052 vollstaendig; BASE-020_030 Z.52-217;
  BASE-020_070 Z.70-153; BASE-005_070 vollstaendig; BASE-005_060 Z.12-115;
  BASE-010_020 Z.66-123; BASE-010_030 Z.28-95; BASE-070_030 Z.42-303;
  BASE-030_050 Z.140-175; BASE-040_010 Z.196-215; BASE-080_070 Z.396-429;
  BASE-070_080 Z.193-238; 04_PHASE_PLAN Z.690-715. Suchen (Grep): DRIFT_SCHEMA/
  Soll-Schema/SCHEMA_MISMATCH (nur Zaehlung), PF-14/T-PF-18 (BASE-005),
  NO_AUTO_CREATE_USER/debian.cnf/unix_socket/sql_mode (base/), radpostauth,
  vpn-l2tp-sync, ANF-WT-11 (BASE-040_070).
 NICHT GELESEN: G/P002_DIFF.txt (beurteilt wird am Endstand); die acht
  unveraenderten Moduldateien (_020, _090, _091, Registry 010/050/060/080/090);
  B345, BASE-010_080, BASE-070_020/_050 (die Aussagen von v1.3 ueber sie stuetzen
  sich auf den Bericht B1 und wurden nicht erneut belegt); BASE-040_070 nur per
  Grep. Die Formpruefungen (Nummerierung, Verweise, Zaehlbereiche, Zitate)
  wurden nicht wiederholt; nur die Registry-Summen habe ich fuer die vier
  gelesenen Zonen nachgerechnet (vpn_ 11 = 2+8+1, wg_ 1, rad* 9, log_ 8; stimmt
  mit dem Registry-INDEX).

MASSSTAB DER URTEILE (damit der Leser sie nachrechnen kann): BEHOBEN, wenn die
Fix-Intention des Pruefers am Text erreicht ist und die Behebung in sich und mit
den Nachbarstellen stimmt; Raender, die erst die neue Fassung erzeugt hat, stehen
als neue Befunde (wie in der Vorrunde bei F-G000-01 mit F-G001-03 bis -05).
TEILWEISE, wenn ein Teil des urspruenglichen Befunds im neuen Text offen bleibt.

1. GESAMTURTEIL
v1.3 schliesst beide Reste der Vorrunde und 17 von 18 Befunden F-G001 sowie
drei der vier Zusatzbefunde (E4, E5, E7) tragfaehig am Text; teilweise behoben
sind F-G001-17 (MA-11 ist durch ihren Test nicht gedeckt, eine Voraussetzung
von MA-5 fehlt) und E6 (der Abbruch beim Laden einer Wiederherstellung wird nur
im lebenden Ablauf erkannt). Die Einarbeitung hat 14 neue Befunde erzeugt: einen
MAJOR (F-G002-01: Prozessabbruch beim Laden bleibt unerkannt und kann ueber die
Mindestregel die brauchbare Sicherung verdraengen), zehn MINOR und drei NICE;
die meisten liegen am neuen Weg der Wiederherstellung und Neuanlage (SS-3 f,
SS-4, §2.6) und an der Rolle von root. Das Modul ist wegen des MAJOR nicht
patch-reif; seine Fix-Intention ist klein, alle uebrigen Befunde sind patch-reif
oder patch-reif mit Notes.

2. FAKTEN (am Text gelesen; Zeilen am Lesestand)
 F1 Stand und Sicherung: Regel STAND dreiteilig (_010 Z.662-667); Sicherung nur
    Daten mit Zeilenzahl je Tabelle, Struktur aus den Migrationen (Z.459-465);
    Sicherung mit Stand UNBESTIMMT wird nie wiederhergestellt (Z.473-474);
    Mindestregel (Z.479-483); SS-3 nennt die Folge "Anhalten, Sichern, Sperren/
    Entsperren, Pruefen, Einspielen, Pruefen, Starten" (Z.676-678) und "bei
    Stand 0 entfaellt die Sicherung" (Z.673-674).
 F2 PRUEFEN (SS-3 f, Z.702-720): (1) checksum jeder SUCCESS-Zeile, (2) Schema
    gleich Soll-Schema, wenn der Stand bestimmt ist, (3) Definierer nach ZG-3,
    nach einer Wiederherstellung (4) Laden ohne Fehler und Zeilenzahlen; Drift
    haelt den Ablauf an; "Dieselbe Pruefung macht die Plattform bei ihrem Start";
    "SS-5 liest nur das Buch" (Z.716-717); Grenze bei reinen Datenmigrationen
    benannt (Z.717-720).
 F3 SS-4: drei Wege (WIEDERHOLEN, ZURUECKSETZEN, NEUANLAGE), NEUANLAGE "loescht
    die Plattform die Datenbank als root und legt sie leer neu an" bei fehlender
    Sicherung mit bestimmtem Stand (Z.740-743).
 F4 SS-5: Bezugsmenge aus der Kontoliste, Ausnahmen "allein" Einspielablauf,
    Wiederherstellung (system_schema) und Sicherungslauf (system_backup)
    (Z.746-753); FreeRADIUS prueft in jeder Abfrageart, Fehlschlag ist ein
    Backend-Fehler ohne Ban, nie "kein Treffer" (Z.757-759, 769-775); Preis in
    FOLGEN DER STRENGE (Z.780-790).
 F5 Konten: Kontoliste mit root als "Ablaeufe der Plattform: Einrichtung, Anlegen
    der Konten, Ent- und Sperren von system_schema; von keinem Betriebsdienst
    benutzt" (Z.519-523), UEBERGANG und vorgesehene Zugaenge (Z.529-550), ENTSTEHUNG
    DER KONTEN (Z.552-559); system_schema mit SET USER, ohne CREATE USER (Z.192-
    201), Verwahrung (Z.338-349).
 F6 Nachbarn stimmen, wo v1.3 sich auf sie stuetzt: B052 Z.94-95 (UNKNOWN ->
    R_AUTH_BACKEND_SQL_FAIL), Z.100-102 (Detail-Token), Z.49-51 (TEMPFAIL, FREEZE);
    BASE-020_070 Z.140-151 (SQL_FAIL mit Pflicht-Schutz kein Ban), Z.73-79
    (UNKNOWN_IDENTITY ohne Schutz); BASE-020_030 Z.74 (heute: "kein Treffer" ->
    UNKNOWN_IDENTITY, als ANF-SQL-03 d gestellt); BASE-070_030 Z.74-75 (K-5),
    Z.247-258 (radius nur EXECUTE), Z.291-294 (Halter mindestens 96 Bit, Attribut
    Class); BASE-010_030 Z.76 (wg_preshared_key VARCHAR(64) NULL, Klartext) und
    kein subaccount_password_enc Z.34-53; BASE-010_020 Z.75/116 (claim_token_hash
    UNIQUE, keine Entropie genannt); BASE-030_050 Z.155-165 (vpn_system) mit
    ANF-SQL-10 a; BASE-005_070 Z.89 (vpn-peak-monitor).
 F7 Abweichungen der Nachbarn, die v1.3 NICHT als Anforderung stellt: BASE-005_060
    Z.45 (MariaDB root PW /etc/mysql/debian.cnf, Owner BASE-020) gegen §2.7/MA-11
    (root nur Socket); BASE-005_070 Z.30 (mariadb.service, Owner BASE-020) gegen
    _000 Z.55-57 (Server-Betrieb bei BASE-005); BASE-080_070 Z.406-409
    (Uebergangsroutinen, Auskuenfte) ohne Eintrag in §2.7 (siehe F-G002-10, -11).

3. ANNAHMEN (meine; nicht am Text belegt, nach meinem Wissen ueber MariaDB 11.8)
 A1 MariaDB entzieht beim DROP einer Datenbank, Tabelle oder Routine die dafuer
    erteilten Rechte nicht (Eintraege in mysql.db, tables_priv, columns_priv,
    procs_priv bleiben).
 A2 Ein GRANT an ein nicht vorhandenes Konto legt es an, wenn der sql_mode
    NO_AUTO_CREATE_USER nicht enthaelt (der Standard enthaelt ihn).
 A3 information_schema zeigt Trigger, Ereignisse, Sichten und Routinentexte nur
    dem Konto, das dafuer TRIGGER, EVENT, SHOW VIEW bzw. Ersteller-/EXECUTE-Rechte
    hat.
 A4 Ein Datendump mit konsistenter Lesung, der waehrend einer DDL-Anweisung auf
    derselben Tabelle laeuft, bricht ab oder liefert einen gemischten Stand.
 A5 Ein Schluesselkonflikt (Fehler 1062) beim Schreiben eines Kandidatenwerts
    verraet einem Schreibenden, dass der Wert in einer anderen Zeile steht.
 A6 Die "Uebergangsroutinen" (BASE-080_070 Z.406) sind gespeicherte Routinen; die
    "Auskuenfte AK-1, AK-2" (Z.408) sind Routinen oder Sichten (Art nicht gelesen).
 A7 Ob Fail2ban (MOD-005) radpostauth per SQL liest, steht an den gelesenen
    Stellen nicht (BASE-020_030 Z.168-171 nennt nur die Quelle).
 A8 Ob mysql.user in 11.8 die Pseudo-Rolle PUBLIC als Zeile fuehrt, weiss ich
    nicht sicher.

4. SCHLUSSFOLGERUNGEN
 S1 Die fuenf Entscheidungen des Autors tragen und sind ausgewiesen (a streng:
    SS-5 mit FOLGEN; b Konten durch die Plattform: §2.7, ZG-5; c PRUEFEN mit
    benannter Grenze; d drei Wege; e BEDINGT; f ZIEL). Entscheidung d ist in der
    Fassung der Wiederherstellung nicht fertig (F-G002-01 bis -03, -06).
 S2 Der Schwerpunkt der neuen Fehler liegt dort, wo v1.3 am meisten neu gebaut
    hat: an der Wiederherstellung als Ablauf. Sie ist ueber §2.6, §2.7, SS-3 f,
    SS-4, T-SQL-17, T-SQL-20 und ANF-SQL-02 g verteilt; kein Abschnitt beschreibt
    sie als Folge von Schritten mit Anfangs- und Endzustand. Das erklaert, warum
    die Luecken (Ausgangszustand, Laden, Abbruch, Konto der Pruefung, root) an
    den Rand fallen.
 S3 Rechte und Geheimnisse sind nach v1.3 am Text dicht: Ich finde keinen Weg,
    auf dem ein Betriebszugang einen Geheimniswert ueber Spaltenrecht, Sicht,
    Routine, Trigger, Ereignis, Kopie, Binaerprotokoll, performance_schema oder
    Sicherung liest; offen bleiben nur ein Gleichheitstest ueber UNIQUE (F-G002-13,
    NICE) und die Absicherung der Rechte im Betrieb (F-G002-08).
 S4 Die Annahmen MA-1 bis MA-11 sind eine Verbesserung; zwei Voraussetzungen
    fehlen (NO_AUTO_CREATE_USER, Sichtbarkeit in information_schema), eine Annahme
    hat keinen deckenden Test (MA-11).

5. URTEILE ZU DEN BEFUNDEN (24 Kennungen)
F-G000-02 (Rest)  BEHOBEN. (a) Bezugsmenge: SS-5 _010 Z.746-753 (jedes Konto der
  Kontoliste, Ausnahmen allein Einspielung, Wiederherstellung, Sicherung);
  ANF-SQL-09 _000 Z.427-448 (BASE-010 mit Provisionierer und Claim-Pruefung
  Z.429-430, MOD-009 mit vpn-peak-monitor Z.432-433, UEBERGANG Z.447-448);
  SQL-17 _050 Z.130-139; T-SQL-14 _060 Z.197-216. (b) FreeRADIUS: SS-5 Z.757-759,
  769-775, 787-790; ANF-SQL-03 d Z.351-359; stimmt mit B052 Z.94-95, 100-102 und
  BASE-020_070 Z.140-151 (SQL_FAIL ohne Ban). Raender: F-G002-04, -10, -14.
E2 (Rest)  BEHOBEN. §2.2 Z.213-218 (INSERT als Spaltenrecht ohne pass); SQL-07
  _050 Z.39-41; T-SQL-02 _060 Z.37-55 (Gegenprobe INSERT mit pass scheitert,
  Probe ohne pass: pass leer); Registry _040_RAD Z.50-59; ANF-SQL-03 e _000
  Z.360-364; Annahme MA-3 _010 Z.811-814. Die Abfrage-Anpassung bleibt BASE-020
  (heute "Standard-Mechanismus", BASE-020_030 Z.162-166), ist gestellt.
F-G001-01  BEHOBEN. SS-5 Z.769-775; ANF-SQL-03 d Z.351-359 (Pruefung vor der
  Identitaetsabfrage, Fehlschlag = Backend-Fehler, nie UNKNOWN_IDENTITY; Nachsatz
  "wo der Grund gefuehrt wird" entfallen); SQL-17 Z.135-136; T-SQL-14 Z.208-212
  (Reason, Detail, kein Ban). Stimmt mit B052 und BASE-020_070; BASE-020_030 Z.74
  weicht heute ab, ist als Anforderung gestellt (kein Befund).
F-G001-02  BEHOBEN. Entscheidung streng: SS-5 Z.757-759, 773-775, FOLGEN Z.780-790
  (Preis: letzter Verbrauch fehlt in radacct und Buchung; vereinbar mit BASE-
  070_030 Z.208-210, Sperre laeuft nach TTL ab); ANF-SQL-03 d; T-SQL-14 Z.212-214
  je Abfrageart. Offen bleibt bewusst die Antwort an den NAS (BASE-020).
F-G001-03  BEHOBEN, mit Raendern. Mindestregel §2.6 Z.476-483; keine Sicherung bei
  Stand 0 SS-3 Z.673-674; NEUANLAGE SS-4 Z.740-743; SQL-16 Z.128-129; T-SQL-17 (a)
  Z.240-243, (g) Z.254-259; ANF-SQL-02 b, g. Raender: F-G002-03 (NEUANLAGE),
  F-G002-06 (Sichern vor Pruefen; die Regel schuetzt genau eine Sicherung).
F-G001-04  BEHOBEN, mit Raendern. SS-3 f Z.702-720 (checksum, Soll-Schema,
  Definierer; Halt bei Drift; Grenze Z.717-720 ehrlich benannt); SQL-16 Z.125-128;
  T-SQL-13 Z.193-195; T-SQL-17 (h) Z.259-265. Raender: F-G002-02, -05, -08.
F-G001-05  BEHOBEN. §2.4 Z.338-349 (sperren als erster Schritt, sofort nach dem
  Verbinden wieder sperren, Rest-Fenster zwischen Entsperren und Verbinden mit
  Ausweg Z.345-347); ANF-SQL-02 a Z.284-296; T-SQL-17 (c) Z.247-250, (i) Z.265-267
  und Schlusssatz Z.269-271; T-SQL-18 Z.279-281; Annahme MA-6 Z.821-822. Die
  Obergrenze des Fensters ist beschrieben, nicht zeitlich (bis naechster Ablauf
  oder Start).
F-G001-06  BEHOBEN. ZG-4 Z.163-167 (Routine, Trigger, Ereignis als Lesepfad;
  Definierer und EXECUTE-Inhaber sind Leser nach §2.6); SQL-12 _050 Z.75-78;
  T-SQL-09 _060 Z.116-120 und Abnahme Z.128-130; Kopien Z.137-138.
F-G001-07  BEHOBEN. ZG-4 Z.152-153; §2.6 Z.417-424; §2.7 Z.538-539; ANF-SQL-01 e
  Z.265-273; Registry vpn_connections _020_VPN Z.14-24; BASE-000_030 Z.47-54;
  T-SQL-09 Z.127, 134-136. Stimmt mit BASE-010_020 Z.75/116 (keine Entropie
  genannt, daher BEDINGT).
F-G001-08  BEHOBEN. §2.6 Z.397-399 (ZIEL, BEDINGT), Z.404, 407-415 (Ist-Spalte
  wg_preshared_key); ZG-4 Z.179-184; §2.3 Z.306-316; ANF-SQL-01 g Z.277-281;
  Registry _030_WG Z.13-29, _020_VPN Z.33-35; BASE-000_030 Z.20-37. Nachbarn
  stimmen: BASE-010_030 Z.76 und Z.34-53, BASE-040_010 Z.196-212 (DEC-WT-11).
F-G001-09  BEHOBEN. §2.6 Z.440-451 (kein Anmelde-, Schluessel-, Zahlungsmerkmal;
  96 Bit; Class); stimmt mit BASE-070_030 Z.74-75 (K-5) und Z.291-294.
F-G001-10  BEHOBEN, mit Raendern. SS-5 Z.746-753; ANF-SQL-09 Z.427-448; SQL-17;
  T-SQL-14 Z.199-201 (je Konto der Kontoliste). Raender: F-G002-04 (root und die
  Ausnahmen), F-G002-14 (MOD-005).
F-G001-11  BEHOBEN. Wie E2 (Rest); T-SQL-09 [D] ueber "niemand" bleibt, dazu die
  Gegenprobe in T-SQL-02 Z.51-55.
F-G001-12  BEHOBEN. Registry _040_RAD Z.55-59 (DELETE nur Aufbewahrungslauf,
  system SELECT ohne pass); ANF-SQL-03 f _000 Z.365-367 (besteht jetzt);
  §2.4 Z.328-335; Kontoliste Z.548. Rand: F-G002-14 (Adressat).
F-G001-13  BEHOBEN. §2.3 ABGLEICH Z.291-304 (Abweichung benannt, Beleg auf B345
  beschraenkt); ANF-SQL-01 a Z.248-253 (HINWEIS Abschnitt 5 aufgenommen); Registry
  vpn_session_locks _020_VPN Z.67-72.
F-G001-14  BEHOBEN, mit Rand. Kontoliste §2.7 Z.505-559 (UEBERGANG Z.529-532,
  vorgesehene Zugaenge Z.533-550); T-SQL-08 Z.109-111; ANF-SQL-04 c, -08 c, -10 c.
  Rand: F-G002-11 (die Liste ist nicht, wie der Changelog sagt, vollstaendig).
F-G001-15  BEHOBEN, mit Raendern. ZG-5 Z.188-206 (SET USER, kein CREATE USER,
  Reichweite Server); §2.7 ENTSTEHUNG Z.552-559; SQL-13 Z.88-97; T-SQL-10 Z.140-153;
  T-SQL-20 Z.300-305 (Konten zuerst, danach T-SQL-08/-10/-19); ANF-SQL-02 a, g.
  Raender: F-G002-04, -08, -09.
F-G001-16  BEHOBEN. T-SQL-09 Z.123-127: fuenf Gegenproben (SET c = c; WHERE;
  INSERT RETURNING; DELETE RETURNING; ON DUPLICATE KEY UPDATE c = c); MA-2 Z.807-810.
F-G001-17  TEILWEISE. Behoben: §6 Z.797-835 mit MA-1 bis MA-11, je Test; Verweise an
  den Stellen (MA-1 Z.44-45; MA-2 Z.173; MA-3 Z.217; MA-4 Z.138, 200; MA-5 Z.557;
  MA-6 Z.343; MA-7 Z.686; MA-8 Z.468; MA-9 Z.492; MA-10 Z.501; MA-11 Z.524).
  Fehlt: (1) MA-11 nennt T-SQL-08 (Z.835), der aber weder die Anmeldeart von root
  und mysql noch die Sperre von mariadb.sys prueft (T-SQL-08 Z.95-111) - weder
  geprueft noch in der Folge begrenzt (F-G002-12); (2) MA-5 verschweigt ihre
  Voraussetzung (sql_mode, F-G002-09); (3) die Sichtbarkeit in information_schema
  (F-G002-05) und die Rechte nach DROP (F-G002-08) sind ungekennzeichnet.
F-G001-18  BEHOBEN. §2.6 AUFBEWAHRUNG Z.476-478 (Werte bei der Plattform, BASE-005,
  spaeter MOD-008); T-SQL-20 Z.307-310 prueft gegen sie; ANF-SQL-02 f, g.
E4  BEHOBEN, mit Rand. §2.7 Z.519-523 (root nur Ablaeufe der Plattform, von keinem
  Betriebsdienst); ANF-SQL-02 a Z.286-288; Sicherungslauf liest als OS-root die
  Datei, benutzt aber system_backup (§2.4 Z.359-363). Rand: Die Aufzaehlung der
  Zwecke von root ist durch die neue NEUANLAGE (SS-4) und die Start-Pruefung
  (SS-3 f) bereits wieder unvollstaendig (F-G002-04).
E5  BEHOBEN, mit Rand. SS-3 Z.675 (kein anderer Sicherungslauf); Mindestregel
  Z.479-483; UNBESTIMMT wird nie wiederhergestellt Z.473-474, SS-4 Z.731-732;
  T-SQL-17 (g) Z.254-259; ANF-SQL-02 b Z.299-300. Die Folge (Verdraengung) ist
  durch die Mindestregel ausgeschlossen; der Ausschluss selbst hat weder
  Mechanismus noch Test (F-G002-07).
E6  TEILWEISE. Behoben: PRUEFEN (4) Z.707-712 (Zeilenzahlen, Laden ohne Fehler);
  T-SQL-17 (j) Z.268-269; ANF-SQL-02 g. Fehlt: Der Abbruch des Ablaufs selbst
  (Prozess, Verbindung, Rechner) waehrend des Ladens bleibt unerkannt, weil (4)
  nur im lebenden Ablauf laeuft und kein Zustand am Server den Halbzustand zeigt
  (F-G002-01, MAJOR).
E7  BEHOBEN. Registry-INDEX Z.55-59 (Bedingung braucht SELECT an ihren Spalten,
  ein vorbehaltenes DELETE schliesst es ein, nie an einer Geheimnisspalte);
  MA-2 _010 Z.807-810; ZG-4 Z.163-174; Eintraege radpostauth (_040_RAD Z.55-59) und
  log_*_audit (_070_LOG Z.38-58) stimmen.

6. NEUE BEFUNDE (Kennzeichnung: FAKT = am Lesestand gelesen; SCHLUSS = meine
   Folgerung; ANNAHME = nicht am Text belegt, A1 bis A8 aus Abschnitt 3)
BLOCKER: keine.
MAJOR: 1 (F-G002-01).
MINOR: 10 (F-G002-02 bis -11).
NICE: 3 (F-G002-12 bis -14).
(Berichtigung zu Teil 1: BASE-040_070 enthaelt "ANF-WT-11 (BASE-010) Schema-
Nachzug" (Z.132); ich habe nur diese Kopfzeile gesehen, nicht den Rest des
Absatzes. Dass er wg_preshared_key_enc nennt, ist am Text nicht von mir belegt;
der Verweis in _010 Z.410-411 und Registry _030_WG Z.13-16 ist unverifiziert.)

F-G002-01  MAJOR  Herkunft: v1.3, Behebung E6 (SS-3 f (4))
 Stelle: _010 SS-3 f (4) Z.707-712 und Z.713-717; SS-2 Z.668-670; §2.6 Z.462-463,
  470-472; Mindestregel Z.478-483; _060 T-SQL-17 (j) Z.268-269.
 Problem: FAKT: Eine Wiederherstellung baut das Buch mit den Migrationen neu auf
  (Z.669-670) und laedt danach die Daten (Z.462-463); PRUEFEN (4) prueft "nach
  einer Wiederherstellung" das Laden und die Zeilenzahlen und haelt bei
  Abweichung an (Z.707-712). "Dieselbe Pruefung macht die Plattform bei ihrem
  Start" (Z.713); sie liest "nur das Buch" (Z.716-717). T-SQL-17 (j) prueft den
  Fall, dass das Laden abbricht und PRUEFEN es meldet. SCHLUSS: Nach dem
  Neuaufbau und vor dem Laden zeigt das Buch bereits einen bestimmten Stand
  (alle Zeilen SUCCESS, lueckenlos, Z.662-667). Stirbt der Ablauf waehrend des
  Ladens (Prozess, Verbindung, Rechner, Plattenvoll mit Abbruch des Werkzeugs),
  laeuft kein PRUEFEN (4) mehr; es gibt keine RUNNING-Zeile (SS-3 c faengt nur
  Migrationen); der naechste Ablauf und der Start der Plattform pruefen (1) bis
  (3) mit Erfolg und kennen die Wiederherstellung und die Zeilenzahlen der
  Sicherung nicht (die Zahl steht in der Sicherung, nicht am Server). Dienste
  duerfen starten (SS-5 liest nur das Buch). Das ist der Fall E6 mit einem
  Abbruch statt eines gemeldeten Fehlers. Folgekette: Der naechste planmaessige
  Sicherungslauf sichert den unvollstaendigen Bestand mit "bestimmtem Stand";
  nach der Mindestregel ist das die "neuere Sicherung mit bestimmtem Stand", die
  vorige, brauchbare darf verdraengt werden (Z.478-481).
 Relevanz: P-1 (kein Dienst laeuft unbemerkt gegen einen falschen Stand;
  Wiederherstellung); Pflichtpunkt e (Abbruch, Wiederherstellung); die
  Mindestregel verliert ihren Zweck, wenn eine unvollstaendige Datenbank als
  bestimmt gilt. Einstufung MAJOR nach 10.2 ("fehlender Failure-Pfad"): Der
  Pfad ist selten, sein Schaden - stiller, nach der Rotation endgueltiger
  Datenverlust - gross, und der Fall ist von der Behebung E6 gerade als
  schliessungspflichtig erkannt worden.
 Fix-Intention: Ziel: "Wiederherstellung nicht abgeschlossen" ist ein am Server
  sichtbarer Zustand, den jeder Dienst, jeder Start und jede Sicherung wie
  UNBESTIMMT behandelt. Delta: Vor dem Laden wird im Buch eine Marke gesetzt
  (z. B. bleibt die hoechste Version RUNNING, oder eine eigene Zeile), die Regel
  STAND auf UNBESTIMMT bringt; sie wird erst nach bestandenem PRUEFEN (4)
  aufgehoben; der naechste Ablauf behandelt sie wie eine RUNNING-Zeile (SS-3 c);
  eine Sicherung mit dieser Marke zaehlt nicht fuer die Mindestregel (ist
  UNBESTIMMT). Grenzen: Regel STAND bleibt dreiteilig; das Verfahren der
  Plattform bleibt BASE-005; keine Aenderung an SS-5.
 Validierung: T-SQL-17 (j) um "Prozess stirbt beim Laden; Plattform-Neustart:
  Stand UNBESTIMMT, kein Dienst nimmt den Betrieb auf, die naechste Sicherung
  gilt nicht als bestimmt; ein erneuter Ablauf stellt wieder her" erweitern;
  T-SQL-14 (UNBESTIMMT) bleibt.
 Patch-Reife: patch-reif mit Notes (Form der Marke ist Entscheidung des Autors).

F-G002-02  MINOR  Herkunft: v1.3, Behebungen F-G001-03, -04, -15 (SS-4, §2.6)
 Stelle: _010 SS-4 ZURUECKSETZEN Z.731-739, WIEDERHOLEN Z.728-730; §2.6 Z.455-472;
  SS-3 f Z.708-712, Z.721-722; SS-1 Z.643-648; _060 T-SQL-20 Z.300-305,
  T-SQL-17 (g) Z.254-259.
 Problem: FAKT: Die Wiederherstellung ist fuer einen leeren Server beschrieben
  (T-SQL-20 Z.300-305: "auf einem leeren Server"; ANF-SQL-02 g "Konten, dann die
  Migrationen, dann die Daten"). ZURUECKSETZEN ist aber der Weg aus Drift und
  gescheiterter Migration (Z.726-727), also auf dem Server mit der abweichenden
  Datenbank. Nur NEUANLAGE nennt das Leeren (Z.741-743) und gilt nur ohne
  Sicherung. Migrationen sind "wiederholbar gebaut (bedingte Anweisungen)"
  (Z.724-725): Sie raeumen Fremdes nicht ab. SCHLUSS: (a) Ohne einen Schritt, der
  die Datenbank vorher leert, bleiben eine von Hand angelegte Spalte, eine halb
  ausgefuehrte Migration oder Tabellen ohne Migration stehen; PRUEFEN (2) nach
  der Wiederherstellung meldet erneut Drift (Z.710-712) und verweist wieder auf
  das Zuruecksetzen: eine Schleife, obwohl die Sicherung ladbar ist. (b) Der
  Ladeschritt ist nicht bestimmt: Struktur samt Triggern und Ereignissen steht vor
  den Daten (Z.460-462), ein Trigger oder ein Ereignis wirkt beim Laden und
  verfaelscht die Zeilenzahlen (4) oder erzeugt Kopien; Zeilen, die Migrationen
  selbst einfuegen (Datenmigrationen, Z.717-720), kollidieren mit den geladenen
  oder verfaelschen die Zahl; die Reihenfolge nach Fremdschluesseln fehlt;
  "uebrige Tabellen" (Z.463) schliesst das Buch aus, sagt es aber nicht.
 Relevanz: P-1 (Weg aus Drift und gescheiterter Migration), Pflichtpunkt e.
 Fix-Intention: Ziel: Die Wiederherstellung hat einen bestimmten Ausgangs- und
  Endzustand und laeuft auf einem nicht leeren Server wie auf einem leeren.
  Delta: Ausgangszustand "Datenbank leer" festlegen (die Plattform legt sie
  vorher neu an, wie in NEUANLAGE, mit der Folge fuer die Rechte: F-G002-08);
  Ladeschritt benennen (Quelle: alle Tabellen ausser dem Buch; Zieltabellen leer
  bzw. Laden ersetzt; Migrationen fuegen ausser dem Buch keine Zeilen ein, oder
  die Ausnahme ist benannt; Fremdschluessel- und Trigger-Behandlung beim Laden
  als Entscheidung). Grenzen: Verfahren bleibt BASE-005 (ANF-SQL-02 g).
 Validierung: T-SQL-17 (g) auf einem nicht leeren Server mit Drift (von Hand
  angelegte Spalte): Ergebnis Soll-Schema, SUCCESS, Zeilenzahlen gleich; T-SQL-20
  mit einer Tabelle, in die eine Migration eine Zeile einfuegt.
 Patch-Reife: patch-reif mit Notes (Entscheidungen zu Triggern und Laden).

F-G002-03  MINOR  Herkunft: v1.3, Behebung F-G001-03 (NEUANLAGE)
 Stelle: _010 SS-4 NEUANLAGE Z.740-743; SS-2 STAND Z.662-664; SS-3 Z.673-674;
  §1 Z.15-17 (Migration von retrowork_vpn); _060 T-SQL-17 (a) Z.240-243.
 Problem: FAKT: NEUANLAGE gilt, wenn es "keine Sicherung mit bestimmtem Stand"
  gibt; die Klammer "(die erste Einspielung ist gescheitert)" erklaert, ist aber
  keine Bedingung (Z.740-741). Wer sie ausloest, steht nicht da ("loescht die
  Plattform"). Stand 0 heisst "Buch fehlt oder leer" (Z.662-664) und verlangt
  keine Sicherung (Z.673-674). SCHLUSS: Eine Datenbank mit Tabellen und Daten, aber
  ohne Buch (Altbestand der Vorgaenger-Datenbank, Buch von Hand geloescht, Drift)
  hat Stand 0, keine Sicherung, und PRUEFEN (2) meldet Drift gegen das leere
  Soll-Schema 0 (Z.704-706); als einziger beschriebener Weg bleibt NEUANLAGE: Die
  Plattform loescht dann als root eine Datenbank mit Daten, ohne dass das Modul
  eine Bedingung "vor dem ersten Betrieb", eine Bestaetigung des Betreibers oder
  einen Gegentest nennt. T-SQL-17 (a) prueft nur den guten Fall.
 Relevanz: P-1 (Stand 0 ohne Sicherung); zerstoerender Schritt als root ohne
  Schutz; ANNAHME: der Altbestand ist real, weil §1 Z.15-17 eine Datenbank des
  Vorgaengers nennt.
 Fix-Intention: Ziel: NEUANLAGE kann nur eine Datenbank treffen, die nie im
  Betrieb war. Delta: Vorbedingung benennen und pruefbar machen (die Datenbank
  enthaelt ausser dem Buch und den von der gescheiterten ersten Einspielung
  angelegten Objekten nichts; oder der Betreiber bestaetigt ausdruecklich);
  Entscheider benennen (Betreiber, nicht Automatik); Verhalten bei Stand 0 mit
  vorhandenen Tabellen: Halt mit Meldung. Grenzen: Aufbau des Verfahrens bei
  BASE-005; Uebernahme von Altdaten ist nicht Gegenstand von BASE-000.
 Validierung: T-SQL-17 um den Gegenfall "Stand 0, Tabellen mit Zeilen vorhanden:
  NEUANLAGE wird abgewiesen".
 Patch-Reife: patch-reif.

F-G002-04  MINOR  Herkunft: v1.3, Behebungen E4, F-G001-03 (SS-4), F-G001-10 (SS-5)
 Stelle: _010 §2.7 root Z.519-523; SS-4 Z.741-743; SS-3 f Z.713; ZG-5 Z.188-191;
  SS-5 Z.746-753; _050 SQL-13 Z.88-92; _060 T-SQL-14 Z.199-201; _000 ANF-SQL-02 a
  Z.286-288.
 Problem: FAKT: root hat als Zweck "Einrichtung, Anlegen der Konten, Ent- und
  Sperren von system_schema" (Z.519-523, ANF-SQL-02 a). NEUANLAGE loescht und legt
  die Datenbank "als root" neu an (Z.741-743); die Plattform prueft "bei ihrem
  Start" (Z.713), mit welchem Konto, steht nicht da. ZG-5 und SQL-13 sagen: Struktur-
  und Rechteaenderungen fuehrt "allein" system_schema aus, nur im Einspielablauf
  (Z.188-191; _050 Z.88-92). SS-5 verlangt von jedem Lauf mit einem Konto der
  Kontoliste den gleichen Stand wie das Soll, Ausnahmen "allein" die drei Ablaeufe
  (Z.750-753); root steht in der Kontoliste. SCHLUSS: (i) Die Zweckangabe von root
  ist nach der Einfuehrung der NEUANLAGE wieder unvollstaendig (der Fehler, den E4
  behob). (ii) CREATE und DROP DATABASE als root widersprechen "allein
  system_schema" und "nur im Einspielablauf"; ANNAHME: system_schema koennte das mit
  seinen Rechten an der Datenbank (ZG-5 Z.192-193) selbst, root ist dafuer nicht
  noetig. (iii) Wortlich arbeiten die Laeufe der Plattform als root auf einem
  leeren Server (Konten anlegen bei Stand 0, Neuanlage) nur bei Stand gleich Soll -
  das widerspricht ihrem Zweck; T-SQL-14 ("jeder Lauf mit einem Konto der
  Kontoliste") wuerde sie einschliessen.
 Relevanz: Pflichtpunkt a (gleiche Regel an mehreren Stellen), P-3 (Kontoliste
  geschlossen und pruefbar).
 Fix-Intention: Ziel: Jede Verwendung von root ist genannt und widerspruchsfrei
  zu ZG-5, SQL-13 und SS-5. Delta: Zweck von root um Neuanlage und die
  Start-Pruefung ergaenzen (oder beide ueber system_schema fuehren); in ZG-5/SQL-13
  die Ausnahme "Einrichtung und Neuanlage durch die Plattform" nennen; in SS-5 die
  Ablaeufe der Plattform als root (Einrichtung, Konten, Ent-/Sperren, Neuanlage) als
  Teil des Einspielablaufs bzw. als nicht standgebunden ausweisen. Grenzen:
  root bleibt von keinem Betriebsdienst benutzt.
 Validierung: T-SQL-10 und T-SQL-14 gegen die geaenderten Saetze lesen; T-SQL-17 (a).
 Patch-Reife: patch-reif.

F-G002-05  MINOR  Herkunft: v1.3, Behebung F-G001-04 (PRUEFEN)
 Stelle: _010 SS-3 f Z.702-720; §2.6 Z.463-465; ZG-5 Z.203-206; _060 T-SQL-13
  Z.184-195, T-SQL-18 Z.274-278, T-SQL-17 (h) Z.259-265, T-SQL-20 Z.300-305.
 Problem: FAKT/SCHLUSS in drei Punkten. (i) Konto: PRUEFEN laeuft auch beim Start
  der Plattform (Z.713), wenn system_schema gesperrt ist (Z.338-349); es braucht
  Sicht auf Sichten, Routinen, Trigger und Ereignisse (T-SQL-13 Z.186-189 nennt sie,
  T-SQL-18 fragt information_schema.views, .routines, .triggers, .events ab). Ein
  Konto dafuer ist nicht benannt; kein Betriebszugang darf TRIGGER oder EVENT haben
  (ZG-5 Z.188-189, 203-206). ANNAHME A3: information_schema zeigt das nur dem
  Konto mit diesen Rechten. (ii) Beschreibung: PRUEFEN (2) vergleicht "gegen die mit
  den Migrationen ausgelieferte Beschreibung" des Soll-Schemas (Z.705-706); sie hat
  keinen Owner, kein Format, keine Erzeugung und keinen Test, dass sie dem Ergebnis
  der Migrationen auf einer leeren Datenbank gleicht (so definiert T-SQL-13 das
  Soll-Schema, Z.184-186). Eine falsche Beschreibung stoppt jeden Ablauf (Drift) oder
  laesst Drift passieren; ANF-SQL-02 b nennt sie nicht. (iii) checksum bei
  Wiederherstellung: §2.6 sagt, der Ablauf pruefe an der checksum, dass die Skripte
  aller Versionen bis zum Stand der Sicherung unveraendert sind (Z.463-465). Nach dem
  Neuaufbau traegt das Buch aber die checksum der Skripte, die der Ablauf gerade
  selbst ausgefuehrt hat; PRUEFEN (1) vergleicht sie mit denselben Skripten und kann
  nie abweichen, und die checksum im Buch der Sicherung wird nirgends verglichen.
  Ein spaeter geaendertes Skript einer alten Version erzeugt ein anderes Schema als
  das der Sicherung; (2) laeuft gegen die Beschreibung der geaenderten Skripte.
  T-SQL-17 (h) deckt nur den Fall am lebenden Buch.
 Relevanz: P-1 (erkennt PRUEFEN, was es verspricht), Pflichtpunkt d.
 Fix-Intention: Ziel: PRUEFEN hat einen Akteur mit passenden Rechten, ein
  gepruefes Soll und erkennt veraenderte Skripte auch bei der Wiederherstellung.
  Delta: (i) Konto und Recht der Plattform-Pruefung benennen (kein Betriebszugang,
  nur lesend); (ii) Beschreibung als Artefakt der Migrationen mit Owner (BASE-005,
  ANF-SQL-02 b) und Test "Beschreibung = Ergebnis auf leerer Datenbank"; (iii) bei der
  Wiederherstellung (1) zusaetzlich gegen das Buch der Sicherung (checksum jeder
  Zeile der Sicherung = ausgeliefertes Skript). Grenzen: kein Vergleich in der
  Anmeldung.
 Validierung: T-SQL-17 (h)/(g): Wiederherstellung mit nachtraeglich geaendertem
  Skript einer alten Version meldet Drift; T-SQL-13: Beschreibung gegen leere
  Datenbank.
 Patch-Reife: patch-reif mit Notes (Wahl des Kontos).

F-G002-06  MINOR  Herkunft: v1.3, Behebung F-G001-03 (Mindestregel, Reihenfolge)
 Stelle: _010 SS-3 Z.676-678; SS-2 STAND Z.662-667; §2.6 Z.476-483; SS-4 Z.731-739;
  _060 T-SQL-17 (g) Z.254-259.
 Problem: FAKT: Die Reihenfolge ist "Anhalten, Sichern, ..., Pruefen" (Z.676-678);
  "bestimmter Stand" haengt allein am Buch (Regel STAND). Die Mindestregel schuetzt
  die letzte Sicherung mit bestimmtem Stand und gibt sie frei, sobald eine neuere
  besteht (Z.479-481). Bei Drift fuehrt der Weg heraus ueber das Zuruecksetzen auf
  die letzte Sicherung mit bestimmtem Stand; "laesst sich die Sicherung deshalb
  nicht laden, entscheidet der Betreiber ueber eine aeltere" (Z.737-739).
  SCHLUSS: Die Sicherung dieses Ablaufs entsteht vor PRUEFEN, aus einer Datenbank
  mit Drift (von Hand geaenderte Spalte, geaendertes Skript, von Hand eingetragene
  SUCCESS-Zeile), zeigt aber einen bestimmten Stand; sie ist die "neuere Sicherung
  mit bestimmtem Stand", die vorige darf rotieren. Das Zuruecksetzen fuehrt auf
  genau diese Sicherung. Die Mindestregel garantiert eine Sicherung; "eine aeltere"
  existiert nur, wenn die Aufbewahrung mehr als eine haelt (Werte bei der Plattform).
  Ist die Sicherung nicht ladbar und gibt es keine aeltere, endet der beschriebene
  Weg ohne Ausweg (NEUANLAGE gilt nur ohne Sicherung).
 Relevanz: P-1 ("Mindestregel: immer eine wiederherstellbare Sicherung"),
  Pflichtpunkt e (Dauerzustand ohne Ausweg).
 Fix-Intention: Ziel: Die Sicherung, auf die das Zuruecksetzen fuehrt, ist nicht
  schlechter als die letzte gepruefte. Delta: Eine Sicherung zaehlt fuer die
  Mindestregel nur, wenn PRUEFEN (1) bis (3) beim Sichern bestanden hat (Marke an
  der Sicherung), oder PRUEFEN laeuft vor dem Sichern; und die Regel verlangt zwei
  Sicherungen mit bestimmtem Stand, oder der Text benennt den Weg, wenn die einzige
  nicht ladbar ist. Grenzen: Dauer und Zahl bleiben Werte der Plattform.
 Validierung: T-SQL-17 (g) um "Drift: die letzte Sicherung aus der Datenbank mit
  Drift verdraengt die vorige nicht" und "einzige Sicherung nicht ladbar".
 Patch-Reife: patch-reif mit Notes.

F-G002-07  MINOR  Herkunft: v1.3, Behebung E5
 Stelle: _010 SS-3 Z.675, a) Z.683-687; _000 ANF-SQL-02 b Z.298-300; _060 T-SQL-17
  Z.239-271, T-SQL-20 Z.295-317; _050 SQL-16 Z.118-129.
 Problem: FAKT: "Waehrend des Ablaufs laeuft kein anderer Sicherungslauf" (Z.675;
  ANF-SQL-02 b). Die Sperre GET_LOCK('retrotunnel_schema') gehoert dem Ablauf (Z.683-
  687); dass der Sicherungslauf (system_backup, nur SELECT, Z.359-363) sie prueft,
  steht nirgends. Kein Test (T-SQL-17 (a) bis (j), T-SQL-20, SQL-16) nennt die
  Regel. SCHLUSS: Die Regel hat weder Mechanismus noch Pruefung; ein Sicherungslauf,
  der beim Beginn des Ablaufs schon laeuft, ist nicht erwaehnt (ANNAHME A4: er liest
  waehrend ALTER/DROP: Abbruch oder gemischter Stand). Die Folge ist durch die
  Mindestregel und "UNBESTIMMT wird nie wiederhergestellt" begrenzt; daher MINOR.
 Relevanz: E5 (Bestaetigung verlangt Test), Pflichtpunkt c.
 Fix-Intention: Ziel: Der Ausschluss ist pruefbar. Delta: Mechanismus nennen
  (z. B. gemeinsame Sperre fuer Ablauf und Sicherungslauf oder Serialisierung durch
  die Plattform) und Verhalten bei laufender Sicherung beim Start des Ablaufs
  (warten oder abbrechen); Anforderung in ANF-SQL-02 b/g. Grenzen: Verfahren bei
  BASE-005/MOD-008.
 Validierung: T-SQL-17 (k): Sicherungslauf waehrend eines Ablaufs wird zurueckgestellt
  bzw. der Ablauf wartet; keine Sicherung mit gemischtem Stand.
 Patch-Reife: patch-reif.

F-G002-08  MINOR  Herkunft: v1.3 (Teilung der Konten, Wiederherstellung); Luecke
  seit v1.2
 Stelle: _010 SS-3 f Z.702-712; §2.7 ENTSTEHUNG Z.555-557; SS-4 Z.731-743; _050
  SQL-11 Z.66-72; _060 T-SQL-08 Z.95-111, T-SQL-13 Z.186-189, T-SQL-17 (h) Z.259-265.
 Problem: FAKT: Die Migrationen setzen die Rechte "nur GRANT und REVOKE" (Z.555-556);
  PRUEFEN vergleicht checksum, Schema und Definierer, nicht die Rechte der Konten;
  T-SQL-13 listet keine Rechte; T-SQL-08 prueft Rechte gegen die Registry als
  [D]-Abnahme am Testsystem. SQL-11 fordert "genau die Rechte" (Z.66-72).
  SCHLUSS: Im Betrieb bemerkt keine Stelle ein zu weites Recht - weder von Hand
  erteilt (Drift zwischen zwei Ablaeufen, "verlangt root", Z.713-715) noch als Rest
  einer gescheiterten Migration, die einen GRANT schon gesetzt hat. ANNAHME A1:
  Beim Zuruecksetzen und bei der Neuanlage (DROP) bleiben die erteilten Rechte
  stehen, auch fuer spaeter gleichnamig neu angelegte Tabellen und Spalten. Damit
  ist die Zusage "Rechte genau wie Registry" (Entscheidung b, P-3) ausserhalb des
  Testsystems nicht abgesichert.
 Relevanz: P-3 (Teilung gilt bei Einrichtung UND Wiederherstellung); Sicherheit.
 Fix-Intention: Ziel: Rechte sind im Betrieb wie das Schema Teil von PRUEFEN oder
  ausdruecklich davon ausgenommen. Delta: PRUEFEN um den Vergleich der Rechte der
  Konten der Kontoliste mit den Soll-Rechten (aus den Migrationen) erweitern, oder
  die Wiederherstellung/Neuanlage um "Rechte zuerst entziehen" ergaenzen und die
  Grenze benennen (T-SQL-08 nur am Testsystem). Grenzen: Registry bleibt Quelle.
 Validierung: T-SQL-17 (h) um "von Hand erteiltes Recht" und "Rest nach
  gescheiterter Migration"; T-SQL-08 nach ZURUECKSETZEN.
 Patch-Reife: patch-reif mit Notes (Entscheidung Vergleich oder Grenze).

F-G002-09  MINOR  Herkunft: v1.3, Behebung F-G001-15 (Annahme MA-5)
 Stelle: _010 MA-5 Z.818-820; §2.7 Z.555-558; ZG-5 Z.194-195; VR-3 Z.73-76; _000
  ANF-SQL-02 c Z.308-312; _060 T-SQL-10 Z.149-152.
 Problem: FAKT: Die Teilung "Plattform legt Konten an, Migrationen setzen nur GRANT"
  stuetzt sich darauf, dass ein GRANT an ein nicht vorhandenes Konto scheitert
  (Z.557-558, MA-5). VR-3 verlangt "mindestens" STRICT_TRANS_TABLES,
  ERROR_FOR_DIVISION_BY_ZERO, NO_ENGINE_SUBSTITUTION; ANF-SQL-02 c nennt den sql_mode
  ohne Liste; NO_AUTO_CREATE_USER steht in base/ nirgends (Grep). ANNAHME A2: Ohne
  diesen Modus legt MariaDB das Konto beim GRANT an, ohne dass CREATE USER noetig
  ist. SCHLUSS: Setzt die Plattform den sql_mode auf die drei genannten Werte, kann
  ein Tippfehler im Kontonamen in einer Migration ein Konto ohne Passwort erzeugen
  (Host localhost); MA-5 nennt die Voraussetzung nicht, die Probe T-SQL-10 faengt es
  erst am Testsystem.
 Relevanz: P-3 (Teilung der Konten), Pflichtpunkt d (Umsetzbarkeit in 11.8).
 Fix-Intention: Ziel: Die Voraussetzung von MA-5 ist gesetzt und genannt. Delta:
  NO_AUTO_CREATE_USER in VR-3 bzw. ANF-SQL-02 c aufnehmen (auch fuer die Sitzung von
  system_schema) und in MA-5 nennen; T-SQL-10/-11 lesen den Modus. Grenzen: Liste
  der uebrigen Modi bleibt "mindestens".
 Validierung: T-SQL-10 Gegenprobe (GRANT an nicht vorhandenes Konto scheitert) mit
  gelesenem @@global.sql_mode.
 Patch-Reife: patch-reif.

F-G002-10  MINOR  Herkunft: v1.3 (E4, Konten); Abweichung der Nachbarn nicht
  ausgewiesen
 Stelle: _010 §2.7 Z.524-528, MA-11 Z.833-835, _000 ANF-SQL-02 a Z.284-288 und
  INDEX Z.55-57; BASE-005_060 Z.45, BASE-005_050 Z.72 (Grep), BASE-005_070 Z.30.
 Problem: FAKT: §2.7/MA-11: root meldet sich nur ueber den Socket an. Das
  Secret-Inventar fuehrt "MariaDB root PW" in /etc/mysql/debian.cnf, Owner BASE-020
  (BASE-005_060 Z.45). Das Dienstinventar fuehrt mariadb.service mit Owner BASE-020
  (BASE-005_070 Z.30); BASE-000 verweist den Server-Betrieb der Datenbank an
  BASE-005 (_000 Z.55-57; ANF-SQL-02 c bis g). SCHLUSS: Beide Stellen weichen von
  BASE-000 ab (root mit Passwort ueber TCP/localhost waere anmeldbar; "von
  keinem Betriebsdienst benutzt" laesst sich dann nicht pruefen), und ANF-SQL-02 a
  fordert nur die Ergaenzung der Zugaenge, nicht die Angleichung dieser Eintraege:
  eine nicht erkannte Abweichung im Sinn von Auftrag Abschnitt 2.
 Relevanz: Pflichtpunkt b; P-3 (root).
 Fix-Intention: Ziel: Beide Abweichungen sind als Anforderung gestellt. Delta:
  ANF-SQL-02 a: Eintrag root angleichen (ohne Passwort, Socket - oder MA-11 und §2.7
  anpassen, falls ein Passwort bleibt) und Owner des Datenbankdienstes klaeren
  (BASE-005_070). Grenzen: keine Aenderung der Nachbarn durch BASE-000.
 Validierung: T-SQL-08 (Anmeldeart von root, siehe F-G002-12).
 Patch-Reife: patch-reif.

F-G002-11  MINOR  Herkunft: v1.3, Behebung F-G001-14 (vorgesehene Zugaenge)
 Stelle: _010 §2.7 Z.533-551; ZG-3 Z.131-141; Changelog C1 Z.65-67 ("vorgesehene
  Zugaenge vollstaendig"); BASE-080_070 Z.406-409.
 Problem: FAKT: Die Liste nennt Definierer der Sperr-Routinen, zweier Sichten,
  vpn-l2tp-sync usw. BASE-080_070 Z.399-409 fuehrt "Uebergangsroutinen (BASE-010):
  system Ausfuehren" und "Auskuenfte AK-1, AK-2 (BASE-100, MOD-010): system Lesen".
  ANNAHME A6: Es sind Routinen bzw. Sichten. SCHLUSS: Auch sie brauchen einen
  Definierer system_<komp> (ZG-3); weder die Liste noch ANF-SQL-01/-06 fordern ihre
  Benennung. T-SQL-18 meldet sie bis dahin als Befund; der Text behauptet
  Vollstaendigkeit (Changelog), die nicht belegt ist.
 Relevanz: P-3 (Kontoliste geschlossen und pruefbar).
 Fix-Intention: Ziel: Jeder bekannte Gegenstand mit Definierer hat einen Eintrag
  oder eine Anforderung. Delta: Definierer der Uebergangsroutinen (BASE-010) und der
  Auskuenfte (BASE-100, MOD-010) in die Liste und in ANF-SQL-01/-06 aufnehmen;
  Formel "vollstaendig" im Text vermeiden (UEBERGANG gilt). Grenzen: Namen legen die
  Owner fest.
 Validierung: T-SQL-18 gegen die Liste nach dem Nachzug.
 Patch-Reife: patch-reif.

F-G002-12  NICE  Herkunft: v1.3 (Behebung F-G001-17)
 Stelle: _010 MA-11 Z.833-835, §2.7 Z.524-528; _060 T-SQL-08 Z.95-111.
 Problem: FAKT: MA-11 nennt "Test: T-SQL-08". T-SQL-08 vergleicht Konten und Rechte
  (SELECT user, host FROM mysql.user; SHOW GRANTS), nicht die Anmeldeart von root und
  mysql (unix_socket) und nicht die Sperre von mariadb.sys. ANNAHME A8: Ob mysql.user
  in 11.8 eine Zeile fuer die Rolle PUBLIC fuehrt, ist mir unsicher; falls ja,
  widerspricht "keine Rolle" in T-SQL-08 dem Standard.
 Fix-Intention: T-SQL-08 um SHOW CREATE USER fuer root, mysql, mariadb.sys erweitern
  (Anmeldeart, Sperre) und die Formulierung zu PUBLIC an 11.8 pruefen.
  Validierung: T-SQL-08. Patch-Reife: patch-reif.

F-G002-13  NICE  Herkunft: seit v1.2 (ZG-4), durch BEDINGT-Festlegung sichtbar
 Stelle: _010 ZG-4 Z.168-174, §2.5 Z.383-385; _050 SQL-12 Z.79-82; BASE-010_020
  Z.75, 116 (UNIQUE(claim_token_hash)).
 Problem: SCHLUSS (ANNAHME A5): Ein Zugang mit INSERT oder UPDATE an einer
  Geheimnisspalte mit UNIQUE-Index (heute claim_token_hash; moeglich web_plan_
  payment_codes.code, dessen Indizes ich nicht gelesen habe) kann einen Kandidaten-
  wert schreiben und am Schluesselkonflikt erkennen, ob er in einer anderen Zeile
  steht. Bei mindestens 128 Bit Zufall folgenlos - das ist der Sinn der Bedingung
  BEDINGT; bei geringer Entropie ein Lesepfad. "Liest er keine Geheimnisspalte"
  (Z.384) ist dann zu stark, und T-SQL-09 prueft diese Form nicht.
 Fix-Intention: In ZG-4 die Grenze nennen (Gleichheitstest ueber Schluesselkonflikt,
  folgenlos erst ab 128 Bit) und in T-SQL-09 [K] fuer jede UNIQUE-Geheimnisspalte die
  Entropie des Owners verlangen. Validierung: T-SQL-09 [K]. Patch-Reife: patch-reif.

F-G002-14  NICE  Herkunft: v1.3 (Behebungen F-G001-10, -12)
 Stelle: _000 ANF-SQL-06 Z.391-398 (Adressaten BASE-100 und MOD-010), ANF-SQL-09
  Z.427-435; _010 §2.7 Z.548, Registry _040_RAD Z.55-59, _070_LOG Z.38-58;
  04_PHASE_PLAN Z.709-710; BASE-020_030 Z.168-171.
 Problem: FAKT: ANF-SQL-06 c fordert von BASE-100 und MOD-010, den Zugang des
  Aufbewahrungslaufs zu benennen, den §2.7 MOD-007 zuweist; ANF-SQL-09 nimmt MOD-007
  "sobald es das Modul gibt" auf, ANF-SQL-06 nicht; fuer log_settings_audit
  (BASE-090) und radpostauth (BASE-020) steht keine Anforderung an MOD-007. Der
  Phasenplan nennt Retention bei MOD-007 und BASE-090 (K-PH6-02). BASE-020_030
  nennt radpostauth als Quelle der Fail2ban-Klassifikation (MOD-005); ob per SQL
  (A7), steht nicht da; MOD-005 fehlt in Kontoliste und ANF-SQL-09.
 Fix-Intention: Eine Anforderung an MOD-007 ("sobald es es gibt": Zugang des
  Aufbewahrungslaufs, DELETE je Tabelle der Registry) neben ANF-SQL-06 c stellen und
  fuer MOD-005 klaeren, ob es eine Datenbankverbindung braucht. Validierung: [K]
  Review der Anforderungen. Patch-Reife: patch-reif.

NACHTRAG ZU ABSCHNITT 6 (nachgelesen: BASE-040_070 Z.128-138)
 Die Berichtigung am Kopf von Abschnitt 6 ist erledigt: BASE-040_070 Z.132-135
 fuehrt ANF-WT-11 (BASE-010) mit "wg_preshared_key_enc statt wg_preshared_key"
 und "Feld profile_due_since (TIMESTAMP NULL) in wg_connection_auth". Die Verweise
 _010 Z.314 und Z.410-411, _000 Z.280 und Registry _030_WG Z.14 stimmen damit.
 Kein Befund. Die Zahl der neuen Befunde bleibt 14 (0 / 1 / 10 / 3).

7. ABDECKUNG
Geaenderte Stellen (nach Changelog und Lesung): _010 ZG-3 bis ZG-5, §2.2, §2.3
ABGLEICH, §2.4, §2.6, §2.7, SS-2 bis SS-5, §6; _000 ANF-SQL-01 bis -10; _050 SQL-07,
-11, -12, -13, -16, -17; _060 T-SQL-02, -08 bis -10, -13, -14, -17, -18, -20; _030;
Registry (INDEX, _020_VPN, _030_WG, _040_RAD, _070_LOG). Je Punkt eine Zeile:
 a) In sich und mit den Dateien des Moduls: geprueft, ob dieselbe Regel an allen
    Stellen gleichen Inhalt, gleiche Grenzen und gleiche Ausnahmen hat - Regel
    STAND (SS-2, SS-5, SQL-17, T-SQL-14), Mindestregel (§2.6, SS-3, SS-4, SQL-16,
    T-SQL-17), Konten und root (§2.7, ZG-5, SQL-13, SS-5, ANF-SQL-02 a, T-SQL-08),
    ZIEL/BEDINGT (§2.6, ZG-4, Registry, _030, ANF-SQL-01 e, g); Registry-Summen fuer
    vier Zonen nachgerechnet. Ergebnis: stimmig bis auf root gegen "allein
    system_schema" (F-G002-04), die Formel "vollstaendig" gegen die Liste
    (F-G002-11), die checksum-Aussage in §2.6 gegen PRUEFEN (F-G002-05) und den
    Adressaten der Aufbewahrung (F-G002-14).
 b) Nachbarn und Quellen: geprueft gegen B052, BASE-020_030/_070, BASE-005_060/_070,
    BASE-010_020/_030, BASE-070_030/_080, BASE-030_050, BASE-040_010/_070,
    BASE-080_070, Phasenplan. Ergebnis: Zielzustaende sind als ANF-SQL ausgewiesen;
    nicht ausgewiesen sind die Abweichung von root/debian.cnf und der Eigner des
    Datenbankdienstes (F-G002-10), die Definierer der Uebergangsroutinen und
    Auskuenfte (F-G002-11) und der Adressat MOD-007/MOD-005 (F-G002-14); ANF-WT-11,
    DEC-WT-11, B052 und BASE-020_070 stimmen; BASE-020_030 Z.74 weicht ab und ist
    gestellt (kein Befund).
 c) Invarianten und Tests mit Grenz- und Gegenfall: gelesen SQL-07, -11 bis -13,
    -16, -17 und die zehn genannten T-SQL. Ergebnis: tragen, ausser dem Abbruch beim
    Laden (F-G002-01), dem nicht leeren Server (-02), der NEUANLAGE bei Stand 0 mit
    Daten (-03), der Wiederherstellung mit nachtraeglich geaendertem Skript (-05),
    dem Ausschluss des Sicherungslaufs (-07), dem von Hand erteilten Recht (-08),
    der Anmeldeart von root (-12) und dem UNIQUE-Gleichheitstest (-13).
 d) Umsetzbarkeit in MariaDB 11.8: Spaltenrechte, SET USER, ACCOUNT LOCK, GET_LOCK,
    PAD-SPACE-Kollation, Datendump, Binaerprotokoll, performance_schema,
    information_schema gegen mein Wissen geprueft; MA-1 bis MA-11 sind
    gekennzeichnet. Ergebnis: nicht ausgewiesen sind die Voraussetzung sql_mode
    (F-G002-09) und die Sichtbarkeit in information_schema (A3, F-G002-05); die
    Rechte nach DROP (A1, F-G002-08), die Sicherung gegen DDL (A4, F-G002-07) und der
    Schluesselkonflikt (A5, F-G002-13) sind ungekennzeichnet. Meine Aussagen
    dazu stehen als A1 bis A8 in Abschnitt 3.
 e) Abbruch, Wiederholung, Reihenfolge, Ausfall, Wiederherstellung: SS-3 a bis f,
    SS-4 (drei Wege), §2.4 (sperren vor entsperren, Rest-Fenster), §2.6 SICHERUNG
    und AUFBEWAHRUNG, SS-5 gegen B052 durchgespielt. Ergebnis: Wiederholung und
    vertauschte Reihenfolge tragen; Ausfall der Datenbank stimmt mit B052; offen
    sind der Abbruch beim Laden ohne sichtbaren Halbzustand (F-G002-01, MAJOR), die
    Schleife bei Drift auf dem nicht leeren Server (-02), NEUANLAGE ohne Schutz
    (-03) und die Sicherung vor dem Pruefen (-06).

ANTWORTEN AUF DIE PRUEFFRAGEN
 P-1 Fehlerweg und Wiederherstellung - Befunde F-G002-01, -02, -03, -05, -06 (-08).
   Je Zustand: leere Datenbank (Stand 0): Einspielung, beschrieben (SS-3). Stand 0 ohne
   Sicherung: NEUANLAGE ohne Bedingung "nie in Betrieb" (-03). Abgebrochener Ablauf:
   RUNNING-Zeile, WIEDERHOLEN (SS-3 c, SS-4), beschrieben. Gescheiterte Migration:
   FAILED, ZURUECKSETZEN, auf dem nicht leeren Server nicht bestimmt (-02). Drift:
   Halt, ZURUECKSETZEN, dieselbe Luecke (-02), PRUEFEN prueft Rechte nicht (-08). Abgebrochenes
   Laden: kein Zustand, kein Weg (-01). Verdraengte Sicherungen: Mindestregel haelt
   eine, die vor PRUEFEN entsteht (-06). Kein Dienst laeuft unbemerkt gegen ein
   falsches Schema, soweit das Buch den Stand zeigt (SS-5); die Grenze von PRUEFEN ist
   fuer reine Datenmigrationen ehrlich benannt (Z.717-720), fuer Rechte und fuer
   Skripte bei der Wiederherstellung nicht (-05, -08).
 P-2 FreeRADIUS und Bezugsmenge - kein Befund am Weg, ein Rand an der Bezugsmenge.
   SS-5 Z.757-775 stimmt mit B052 (Z.37-43 neue Verbindungen, Z.47-52 bestehende,
   Z.90-95 Reason R_AUTH_BACKEND_SQL_FAIL, Z.100-102 Detail-Token) und mit
   BASE-020_070 Z.140-151 (kein Ban). Randnotiz, ANNAHME: SCHEMA_MISMATCH erfuellt
   die Token-Regel von B052, steht aber nicht unter den empfohlenen Tokens (Z.106),
   und B052 Z.68-72 nennt den Schema-Stand nicht unter den Erkennungsfaellen; ich
   lese Z.68 ("mindestens eines gilt") als hinreichende Bedingung, SS-5 fuehrt den
   Fall mit NORM-03 ein - das ist kein Widerspruch. Die Bezugsmenge deckt das
   Dienstinventar (BASE-005_070) bis auf MOD-005 (F-G002-14) und die Verwendung
   von root (F-G002-04); die Ausnahmen sind auf Einspielablauf, Wiederherstellung und
   Sicherungslauf begrenzt (SS-5 Z.749-753).
 P-3 Konten und Rechte - Befunde F-G002-04, -08 bis -13. Die Kontoliste ist nicht
   vollstaendig (-11) und fuer root nicht widerspruchsfrei (-04, -10); die Teilung
   "Plattform legt Konten an, Migrationen setzen nur GRANT/REVOKE" traegt bei der
   Einrichtung (§2.7, ZG-5, T-SQL-10), bei Wiederherstellung und Neuanlage nur mit
   -04, -08 und -09. Einen Weg, auf dem ein BETRIEBSzugang einen Geheimniswert liest
   oder in eine Geheimnisspalte schreibt, finde ich nicht (geprueft: Spaltenrecht
   mit fuenf Gegenproben T-SQL-09, Sicht, Routine, Trigger, Ereignis ZG-4 Z.163-167,
   Kopie, Binaerprotokoll MA-9, performance_schema MA-10, Sicherung §2.6); offen
   ist der Gleichheitstest ueber UNIQUE (-13, NICE, ANNAHME A5).

ANNAHMEN MA-1 BIS MA-11 (Verweis an den Stellen; Test; mein Urteil als ANNAHME)
 MA-1  _010 Z.44-45; T-SQL-12. Trifft nach meinem Wissen zu (_bin PAD SPACE, _nopad_bin
       nicht); Test deckt.
 MA-2  Z.173; T-SQL-09 Gegenproben. Trifft zu (Leserecht fuer jede gelesene Spalte);
       Test deckt (fuenf Formen).
 MA-3  Z.217; T-SQL-02 Gegenprobe und Probe. Trifft zu; die Folge haengt am Standardwert
       von radpostauth.pass, den der Test prueft.
 MA-4  Z.138, 200; T-SQL-18 begrenzt die Folge. Trifft zu (SET USER setzt jeden Definierer).
 MA-5  Z.557; T-SQL-10 Gegenproben. Voraussetzung (sql_mode ohne Auto-Anlage) fehlt:
       F-G002-09.
 MA-6  Z.343; T-SQL-17, -18. Trifft zu; Test deckt.
 MA-7  Z.686; T-SQL-17 (c), (e). Trifft zu; Test deckt.
 MA-8  Z.468; T-SQL-20. Trifft fuer einen reinen Datendump mit einer Transaktion zu;
       Test deckt.
 MA-9  Z.492; T-SQL-20 begrenzt die Folge. Trifft zu (FULL ist Standard).
 MA-10 Z.501; T-SQL-20 begrenzt die Folge. Trifft fuer Anweisungen mit Werten im Text zu,
       nicht fuer vorbereitete mit Platzhaltern; die Aussage ist vorsichtig genug.
 MA-11 Z.524; T-SQL-08 deckt sie nicht (Anmeldeart, Sperre): F-G002-12; die Haltung
       "root nur ueber den Socket" widerspricht dem Secret-Inventar (F-G002-10).
 Weitere ungekennzeichnete Annahmen: NO_AUTO_CREATE_USER (A2), Sichtbarkeit in
 information_schema (A3), Rechte nach DROP (A1), Dump gegen DDL (A4), Schluessel-
 konflikt als Lesepfad (A5): je an den Befunden genannt.

FREIRAUM
 1. Aufbau: _010 hat 836 Zeilen und bleibt je Abschnitt gut lesbar; die
    Wiederherstellung ist jedoch auf §2.6, §2.7, SS-3 f, SS-4, T-SQL-17, T-SQL-20 und
    ANF-SQL-02 g verteilt (S2). Ein spaeteres Modul (BASE-005) muss sie aus sieben
    Stellen zusammensetzen, und die Luecken F-G002-01 bis -03 und -06 liegen in den
    Fugen. Anregung ohne eigenen Befund: eine Schrittfolge mit Anfangs- und Endzustand
    an einer Stelle, auf die die anderen verweisen.
 2. Umfang: Die Strenge in SS-5 (kein rollender Betrieb, kein Notausweg) ist
    ausgewiesen und traegt; sie macht aber die Wiederherstellung zum einzigen Weg
    zurueck, daher das Gewicht von F-G002-01, -02 und -06. Mit SS-3 f legt eine
    Grundlage Verfahrensschritte fest (PRUEFEN (1) bis (4)), die BASE-005 baut: zwei
    Orte zu pflegen; ANF-SQL-02 g bindet sie, der Text nennt aber nicht, welcher
    Ort bei Abweichung gilt (ANNAHME: BASE-000).
 3. Widersprueche zweier Regeln: root gegen "allein system_schema" (F-G002-04),
    "vollstaendig" gegen die Liste (F-G002-11), checksum in §2.6 gegen PRUEFEN
    (F-G002-05); sonst keiner gefunden.
 4. Entscheidungen des Autors: a, b, c, e, f tragen. d ist ausgewiesen ("NEUANLAGE gilt
    nur vor dem ersten Betrieb"), im Text aber nicht als Bedingung umgesetzt
    (F-G002-03). Der Auftrag gibt "Aussagen ueber MariaDB stehen als Annahmen" als
    erledigt an; zwei Voraussetzungen fehlen (F-G002-09, A3).
 5. Lesbarkeit fuer spaetere Module: ANF-SQL-01 bis -10 nennen je Owner Ziel und
    Zugang und lassen sich ohne Rueckfrage ablesen; ANF-SQL-02 (BASE-005) ist der
    dichteste Auftrag und verlangt das Lesen von §2.4, §2.6, §2.7 und SS-3 bis SS-5.

8. URTEILE ZU DEN BEFUNDEN DES REGISTERS
 BF-0140-P002  BESTAETIGT. Beide Reste sind behoben: F-G000-02 (Rest) mit SS-5
   Z.746-775, ANF-SQL-09 Z.427-448, SQL-17 Z.130-139, T-SQL-14 Z.197-216; E2 (Rest)
   mit §2.2 Z.213-218, T-SQL-02 Z.37-55, Registry _040_RAD Z.50-59, MA-3. Raender
   stehen als F-G002-04, -10, -14 und beruehren das Urteil nicht.
 BF-0141-P002  TEILWEISE. 17 von 18 Befunden F-G001 sowie E4 und E5 sind behoben
   (mit den Raendern F-G002-02 bis -09); F-G001-17 ist teilweise behoben (MA-11 ohne
   deckenden Test, F-G002-12; MA-5 ohne ihre Voraussetzung, F-G002-09; Sichtbarkeit
   und Rechte nach DROP ungekennzeichnet). E6 und E7 liegen ausserhalb dieser
   Kennung; E6 ist teilweise (F-G002-01).

9. PATCH-REIFE-STATUS DES MODULS IN DER FASSUNG v1.3
 NICHT PATCH-REIF. Blockiert: allein F-G002-01 (MAJOR, patch-blockierend nach 10.2):
 Der Abbruch beim Laden einer Wiederherstellung hinterlaesst keinen sichtbaren
 Halbzustand. Die Fix-Intention ist klein (eine Marke im Buch, die der Regel STAND
 UNBESTIMMT gibt; Aufhebung nach bestandenem PRUEFEN (4); Sicherungen mit Marke zaehlen
 nicht fuer die Mindestregel) und beruehrt SS-2, SS-3 f, §2.6 und T-SQL-17 (j).
 Befunde nach Patch-Reife: patch-reif F-G002-03, -04, -07, -09, -10, -11, -12, -13,
 -14 (neun); patch-reif mit Notes F-G002-01, -02, -05, -06, -08 (fuenf; Notes: Form
 der Marke, Entscheidungen zu Trigger und Laden, Wahl des Kontos der Pruefung,
 Zahl der Sicherungen, Vergleich oder Grenze bei den Rechten); nicht patch-reif:
 keiner. Nach Behebung von F-G002-01 ist das Modul patch-reif mit Notes (die zehn
 MINOR sind fix-pflichtig, nicht blockierend).

10. KURZFASSUNG UND ARBEITSSCHRITTE
 v1.3 schliesst beide Reste der Vorrunde, 17 von 18 Befunden F-G001 sowie E4, E5
 und E7 am Text; F-G001-17 und E6 sind teilweise behoben. Die Einarbeitung hat 14
 neue Befunde erzeugt (BLOCKER 0, MAJOR 1, MINOR 10, NICE 3), fast alle am neuen Weg
 der Wiederherstellung, der Neuanlage und der Rolle von root; der MAJOR (Abbruch beim
 Laden bleibt unerkannt und kann die brauchbare Sicherung verdraengen) macht das
 Modul nicht patch-reif, seine Behebung ist klein. Register: BF-0140-P002
 BESTAETIGT, BF-0141-P002 TEILWEISE.
 Arbeitsschritte: 14 (Nachrichten mit Werkzeugaufrufen, zusammen 48 Aufrufe; gezaehlt
 am Verlauf der Sitzung, die Rueckgabe an den Auftraggeber nicht mitgerechnet), davon
 einer ohne Ertrag: die erste Lesung von B1 lag ueber dem Token-Limit und wurde in
 zwei Teilen wiederholt. Der Richtwert (8 bis 12) ist ueberschritten: die
 Pflichtlektuere war gebuendelt, das Nachschlagen (BASE-020, BASE-005, BASE-070,
 BASE-080, BASE-040) brauchte mehrere Schritte, und nach einem Kontextwechsel
 waren der Auftrag, SS-5 und ANF-WT-11 erneut zu lesen. Nicht gelesen sind die im
 Lesebeleg genannten Dateien.
================================================================================
ENDE DES BERICHTS
================================================================================
