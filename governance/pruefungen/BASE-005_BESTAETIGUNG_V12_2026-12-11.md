================================================================================
PRUEFBERICHT - SCHMALE BESTAETIGUNG BASE-005 (PLATTFORM), FASSUNG v1.2
RUNDE 2 DES BLOCKS M2-005 (REVIEW_STANDARD 10.6)
================================================================================
Datum:            2026-12-11
Pruefgegenstand:  base/BASE-005_PLATFORM_CORE/, 11 Dateien, 3.526 Zeilen, Commit e5040af
Lesestand W:      /tmp/claude-0/-home-user/02737377-a7f1-5508-9243-cd15bfb63961/scratchpad/gate/wt34
Urteilskennung:   BF-0148-P011 (Pruefung von v1.1, F-G009-01 bis -29)
Neue Kennungen:   F-G011-01 ff.
Rolle:            unabhaengiger Pruefer; nur lesend; geschrieben wurde allein diese Datei.

LESEBELEG
  VOLLSTAENDIG gelesen (je ein Aufruf):
    M1  BASE-005_000_INDEX (310), _010 (337), _020 (245), _030 (230), _040 (402),
        _050 (226), _060 (503), _070 (220), _080 (452), _090 (207), _095 (394)
    C1  03_CHANGELOG.txt Zeilen 17-67
    D1  BASE-000_010 Zeilen 428-732 und 854-1044
    R1  REVIEW_STANDARD.txt Zeilen 289-353 und 656-764
    B1  BASE-005_PRUEFUNG_V11 Zeilen 47-260; der erste Aufruf scheiterte an der
        Tokengrenze des Lesewerkzeugs, die Zeilen wurden deshalb in zwei Teilen
        (47-151, 152-260) gelesen; keine Zeile doppelt.
  IN TEILEN / NACHGESCHLAGEN (Zeilenbereiche am Lesestand):
    BASE-000_000 Zeilen 455-562 (ANF-SQL-02 a bis h)
    BASE-000_010 Zeilen 1086-1300 (SS-4 Ruecknahme, SS-5, SS-6, SS-7 W1-W7, Lesehilfe)
    BASE-000_060 Zeilen 476-511 (T-SQL-20) und Trefferzeilen T-SQL-17/-20
    BASE-070_050 Zeilen 585-600 (Puffer P-a bis P-f, ueber Suche)
    Suche "mariadb-dump / no-create-info / reiner Datendump" unter base/
  NICHT gelesen: G/P011_DIFF.txt, G/P009_LESEMAPPE.txt, BASE-040_060, BASE-050_070,
    BASE-020/-030/-040 INDEX, 02_ASSUMPTIONS, 04_PHASE_PLAN, 00_MANIFEST. Aussagen
    ueber diese Nachbarn stuetzen sich allein auf das, was BASE-005 und BASE-000
    ueber sie sagen; wo sie darueber hinausgehen, steht "Annahme".
  Der Changelog (C1) wurde als Darstellung des Autors gelesen, nicht als Beleg;
  jedes Urteil BEHOBEN stuetzt sich auf die Stellen der elf Dateien.
  Nicht wiederholt: die maschinellen Formpruefungen (Verweise, Zeilenbreite,
  Kennungen), wie im Auftrag verlangt.

1. GESAMTURTEIL
  Von den 29 Kennungen sind 23 behoben und 6 teilweise behoben (F-G009-01, -06,
  -18, -20, -21, -22); keine ist unbehoben. Registries, Aufzeichnung der
  root-Schritte, Positivliste des Archivs, Inventar je Geheimnis, Kapazitaet,
  Obergrenzen, PATTERN-01 und die Anforderungen ANF-PF-01 bis -12 tragen jetzt.
  Die Einarbeitung hat aber wieder neue Fehler erzeugt, vier davon in der
  Mechanik, die sie selbst neu eingefuehrt hat (Start, Sicherung, Haertung):
  5 MAJOR, 13 MINOR, 2 NICE. Das Modul ist in v1.2 nicht patch-reif; BF-0148
  ist TEILWEISE bestaetigt.

2. FAKTEN (am Text gelesen; Belege in Abschnitt 5 und 6)
  F1  Der Vertrag des Starts steht: Unit Type=simple mit RemainAfterExit=yes,
      Restart=on-failure, RestartSec=30, StartLimitIntervalSec=0,
      RestartPreventExitStatus=1 78, nur After= auf nftables und mariadb
      (_080:136-145); Modi --boot, --unter-sperre, --zeit-bestaetigt, start.lock,
      Ergebnisse und Exit-Codes 0/75/78/1 (_080:204-232).
  F2  Units mit Datenbank sind deaktiviert und tragen kein Requires=, BindsTo=
      oder PartOf= auf mariadb.service (_080:37-42; _090 PF-21; _070:42-49);
      S-4 deaktiviert eine von einem Paket aktivierte Unit (_080:180-184).
  F3  Die Aufzeichnung der root-Schritte ist als JSON Lines mit BEGONNEN vor der
      Anweisung (fsync) und Nachtragen beschrieben (_010:263-279; PF-25).
  F4  Die Sicherung hat Befehlszeile, Formate, Abstand 6 h, Aufbewahrung
      48 h/7 Tage/4 Wochen, BACKUP_MAX_BYTES 6 GiB, Abholung bis MOD-008,
      Positivliste und Reihenfolge des Neuaufbaus (_060:232-337).
  F5  Die CEK hat Format (32 Byte, key_id 4 Byte), CEK-Sicherung aller key_id,
      Rotation mit dem Konto system_cek (ANF-PF-08, noch nicht in BASE-000)
      (_060:431-497).
  F6  Budget der Verbindungen zur Datenbank summiert auf 400 (64+48+16+4+64+32+8+164);
      Platzbudget summiert auf 40 GiB (8+8+6+4+2+1+11); Journal 2 GiB plus
      Dateien 2 GiB ergibt LOG_HARD_MAX_BYTES 4 GiB (_020:224-228; _040:326-356).
  F7  PF-24 bis PF-30 und T-PF-26 bis T-PF-32 sind paarweise vorhanden; T-PF-01
      bis T-PF-32 und PF-01 bis PF-30 stimmen mit dem INDEX (_000:99-103) ueberein.
  F8  BASE-000 (SS-3 f, SS-4 (6), ROOT h, §2.6) wurde nicht veraendert und
      verlangt einen "reinen Datendump" (BASE-000_000:545; BASE-000_010:1361)
      mit system_backup ohne TRIGGER, EVENT, SHOW VIEW, PROCESS (BASE-000_010:489-506).

3. ANNAHMEN (nicht am Text belegt; gelten nur, wo sie unten genannt sind)
  A1  systemd (Debian 13): Type=simple mit RemainAfterExit=yes bleibt nach Exit 0
      "active (exited)", nach Exit 1/78 "failed"; Restart=on-failure wiederholt
      nach Exit 75; ein "systemctl restart" auf die aktive Unit fuehrt Stop und
      Start aus; ProtectSystem=strict macht /var und /etc ausser ReadWritePaths
      schreibgeschuetzt; RestrictAddressFamilies=AF_UNIX sperrt AF_INET und
      AF_NETLINK.
  A2  Werkzeuge: "ip" benutzt rtnetlink, "ss" benutzt sock_diag (Netlink),
      "nft list" und "vpn-fw-load has-ruleset" brauchen AF_NETLINK und
      CAP_NET_ADMIN, gpg legt im Home-Ordner Sperrdateien und Agent-Sockets an.
  A3  mariadb-dump (MariaDB 11.8): ohne --no-create-info schreibt er CREATE/DROP
      TABLE; Sichten brauchen SHOW VIEW; Trigger und Ereignisse brauchen TRIGGER
      bzw. EVENT; mariadb-upgrade prueft alle Datenbanken (auch die des Betriebs).
  A4  Debian-Paketskripte: Neuinstallation aktiviert und startet die Unit
      (dh_installsystemd); ob ein Upgrade eine deaktivierte Unit startet, haengt
      vom Paket ab. logrotate laeuft auf Debian taeglich (logrotate.timer).
  A5  Ein von accel-ppp gestarteter Prozess liegt im Cgroup von accel-ppp.service.
  A6  BASE-050: "VERSIEGELT" gibt keinen Client-Verkehr frei; nur boot-reconcile
      fuehrt in BETRIEB (so sagt es _080:185-187).

4. SCHLUSSFOLGERUNGEN
  S1  Die Behebungen der Entscheidungen a, b, c, d, g, i tragen im Kern; die
      Entscheidungen e (Sicherung), f (CEK) und h (Kapazitaet) tragen mit den
      unten genannten Notes; Entscheidung b (Pflege) ist ausgewiesen, laesst aber
      bis MOD-008 gehaltene, WAN-nahe Pakete ohne Rhythmus und ohne Meldung
      (F-G011-08).
  S2  Die neuen MAJOR entstehen aus der Kombination von Behebungen:
      start.lock (-01) mit --zeit-bestaetigt; Haertung (-20) mit Aufzeichnung (-05)
      und Healthchecks; Fehlschlag-Regel in S-4 (-22) mit dem Degraded-Modus;
      Dump-Befehlszeile (-06) mit den Rechten von system_backup (BASE-000).
  S3  Bis system_cek in BASE-000 steht, wird kein CEK-Schluessel entfernt (die
      Rotation ist nicht ausfuehrbar); daher entsteht im Interim kein fehlender
      Schluessel, solange der Neuaufbau alle Schluessel der CEK-Sicherung
      zurueckholt (F-G011-11 nennt die Luecken).

5. URTEILE ZU DEN BEFUNDEN F-G009-01 BIS -29
   (Zeilen beziehen sich auf v1.2 am Lesestand; _000 = INDEX, _010 ... _095 = Dateien.)
   Zaehlung: BEHOBEN 23, TEILWEISE 6 (-01, -06, -18, -20, -21, -22), NICHT BEHOBEN 0.

F-G009-01  TEILWEISE
  Tragend: _080:136-145 (Unit, kein Requires=), 146-168 (S-0), 169-177 (S-0b, S-1
  mit Verlust der Sperrverbindung = WARTET_DATENBANK), 204-220 (Modi, start.lock,
  Wiederaufruf), 221-232 (Ergebnisse, Exit-Codes); _040:191-195, 237; _010:248-251;
  _095 T-PF-23 (b), (d) bis (h). Behoben sind (a) Wiederaufruf, (b) Zustand und
  Ergebnis, (c) Ende oder Wiederholung je Grund, (e) Verlust der Sperrverbindung,
  (f) Requires= auf nftables, (g) Restart und Zeitlimit.
  Fehlt: (d) Uebergabe der Zeitbestaetigung. Die Datei zeit-bestaetigt ist
  beschrieben, aber "Jeder Modus nimmt start.lock" (_080:214-216) macht den Modus
  --zeit-bestaetigt unwirksam, solange der wartende Start die Sperre haelt
  (F-G011-01). Die Aufrufsemantik von --unter-sperre ist an Randstellen offen
  (F-G011-06).

F-G009-02  BEHOBEN
  Tragend: _000 ANF-PF-01 b (:220-222), ANF-PF-05 (:257-263); _070:42-49; _080:37-42
  (REGEL), 180-184 (S-4 deaktiviert, PLATFORM_UNIT_ENABLED), 245-246; _090 PF-21
  (:159-167); _095 T-PF-23 (c), (g), (i). Requires=mariadb entfaellt, nur After=;
  zulaessig ist der Neustart nach Fehler, nicht der Start aus dem Stillstand.
  Rest als MINOR: F-G011-07 (Deaktivieren nur nach bestandenem PRUEFEN).

F-G009-03  BEHOBEN (Teil BASE-005; der BASE-000-Teil ist nach Auftrag verschoben)
  Tragend: _020:180-210 (gehaltene Pakete, Wartung (1) bis (5), DKMS, mariadb-upgrade,
  PRUEFEN danach), _010:80-83, 252-254, _090 PF-28, _095 T-PF-30. Die Entscheidung
  traegt und ist ausgewiesen ("Plan und Rhythmus spaeter MOD-008, ANF-PF-07",
  _020:189-190). Rest als MINOR: F-G011-08.

F-G009-04  BEHOBEN
  Tragend: _040:149-171 (Ort, root:root 0644, manifest.json, beschreibung.json,
  .sha256, Entstehung beim Referenzlauf der Auslieferung, "format": 1, Fehlerpfad
  "UNBESTIMMT"), _040:269-275 (Kopie der gesetzten ZG-5-Fassung), _080:192-196
  (S-5: kein Start bei fehlender oder falscher Beschreibung), _010:288-290 (ANF-SQL-02 a),
  _095 T-PF-30 (c).

F-G009-05  BEHOBEN
  Tragend: _010:196-279 (je Ablauf Werkzeug, Aufruf, Ausloeser, Sperre, Entscheidung
  --bestaetigt-von/--grund; Wartezeiten 120 s und 600 s; Aufzeichnung mit fsync vor
  der Anweisung, nur anhaengen, Nachtragen), _080:214-216 (Abweisung des zweiten
  Starts), _060:367-375 mit ANF-PF-01 c und ANF-PF-06 b (Zugangsdaten radius und
  webpanel), _095 T-PF-27, T-PF-23 (f), (h). Reste als MINOR: F-G011-06 (Erneuern
  ohne Sperre), F-G011-15 (verdrehter Satz bei ROOT a), F-G011-16 (Tests).

F-G009-06  TEILWEISE
  Tragend: _060:232-337 (Werkzeug und Format, Abstand 6 h mit Begruendung RPO,
  Aufbewahrung 48 h/7 Tage/4 Wochen, Mindestregel, BACKUP_MAX_BYTES, Abholung bis
  MOD-008 als Zwischenloesung), _070:163-165, _090 PF-26, _095 T-PF-18, -28.
  Fehlt: (1) Die Befehlszeile (_060:234-243) ist mit BASE-000 und den Rechten von
  system_backup nicht vereinbar (F-G011-02). (2) Ausfall, fehlende Marke,
  Unvollstaendigkeit und Alter der Sicherung werden nicht gemeldet (F-G011-03).
  (3) Die Abholung ist am Vermerk beim Ausgeben festgemacht (F-G011-12).

F-G009-07  BEHOBEN
  Tragend: _060:280-311 (Positivliste, Ausnahmen mit Grund, Reihenfolge), _040:284-287,
  _090 PF-09, _095 T-PF-17. /var/lib/mysql, root-journal, Sicherungen, Spool sind
  ausgeschlossen. Reste als MINOR: F-G011-09 (Luecken der Liste), F-G011-10
  (Reihenfolge).

F-G009-08  BEHOBEN
  Tragend: _060:431-497 (Lagerung, Format 32 Byte/key_id 4 Byte, Mindestvertrag K-1
  bis K-4, CEK-Sicherung aller key_id, holen, Rotation (1) bis (5) mit Abholung vor
  Entfernen, Leck-Reaktion), _090 PF-23, PF-27, _095 T-PF-25, T-PF-29, _000 ANF-PF-08.
  Reste als MINOR: F-G011-11.

F-G009-09  BEHOBEN
  Tragend: _060:12-183 (je Geheimnis Ablage, Owner, Leser, Rotation, Sicherung,
  Verlust; A-4 mit Klartext "allein offline beim Betreiber" (:38-44), G-1 bis G-3,
  G-3 mit Leser allein Kern (:177-183), ANF-PF-09). Rest als MINOR: E-1, E-2 und
  D-2 ohne Leser/Rotation/Verlust (F-G011-09).

F-G009-10  BEHOBEN
  Tragend: _030:88-91 und 121 (Port 2001, SERVER_INTERN, localhost), _060:86-91
  (C-1, zwei Orte), _060 B-5 (:70-76), _050:113-115, _095 T-PF-01 (Port 2001 nur an
  127.0.0.1), T-PF-19 (c), ANF-PF-02 b und c.

F-G009-11  BEHOBEN
  Tragend: _030:23-26, 58-62, 64-72 (SERVICE_GW_WG auf awg0; NON-BIND-ANCHOR),
  _095 T-PF-02 (:30-37; .11 auf awg0, nicht auf lo; Gegenfall awg0 gestoppt).

F-G009-12  BEHOBEN
  Tragend: _040:191-222 (eval/ rt-policy-eval 0755, plan/ rt-plan-run 0755, Rechte je
  Ordner), 224-238 (Liste der Lock-Dateien mit Eigentuemer, Modus 0600),
  247-258 (/var/lib/vpn-accounting root 0755, l2tp-acct-buffer freerad:freerad 0700),
  _050:126, _095 T-PF-04 (b), T-PF-05, ANF-PF-01 d, -09, -12 a. Die Ordner sind
  untereinander begehbar (0755).

F-G009-13  BEHOBEN
  Tragend: _020:213-240 (Auslegung 1.200, LimitNOFILE, TasksMax, max_connections 400
  mit Budget, 80 %-Meldung, fail-closed), _090 PF-24, _095 T-PF-26; die Werte sind als
  Annahmen der Auslegung ausgewiesen (:216-218, :231). Rest als MINOR: F-G011-13
  (Hooks "in keiner Unit" als Tatsache uebernommen).

F-G009-14  BEHOBEN
  Tragend: _040:326-368 (Obergrenzen, journald/logrotate/vpn-platform-check, Spool nach
  Owner, Platzbudget, volle Platte), _090 PF-29, _095 T-PF-31. Der Spool-Vertrag
  von BASE-070 bleibt gewahrt: BASE-070_050:585-598 (P-a verweist auf
  SPOOL_HARD_MAX_BYTES, P-b Antwort erst nach dauerhafter Ablage, P-d zuerst
  Interim-Meldungen, jeder Verwurf gezaehlt und gemeldet) gegen _040:349-353
  (die Plattform verwirft nichts, misst und meldet). BASE-040_060 nicht gelesen.
  Reste als MINOR: F-G011-13, F-G011-14.

F-G009-15  BEHOBEN
  Tragend: _030:50-52, 72, 153-161 (phpMyAdmin nicht installiert, .6 reserviert,
  Entscheidung ausgewiesen), _020:174, ANF-PF-11 b, _095 T-PF-01 (nichts lauscht
  an .6). Die Entscheidung traegt (kein Konto ohne BASE-000, keine Anmeldung allein
  ueber die Quelladresse).

F-G009-16  BEHOBEN
  Tragend: _000:214-304 (ANF-PF-01 bis -12; ANF-PF-05 an alle Owner; ANF-PF-10 an
  MOD-007; ANF-PF-07 mit CEK, Aufbewahrung, Kopie, Betriebsanleitung), _080:107-113
  (Abweichung der Boot-Folge ausgewiesen, ANF-PF-11), _010:306-308. Rest als MINOR:
  ANF-PF-10 nennt nicht alle Meldungen (F-G011-14).

F-G009-17  BEHOBEN
  Tragend: _010:148-193 (OWNT, OWNT NICHT, GRENZREGELN, LESE- UND SCHREIBGRENZEN),
  _010:282-335 (jede in F-G009-17 genannte Kennung beantwortet: ANF-SQL-02 a bis h,
  ANF-WT-05, -18, ANF-FW-01 a bis h, ANF-SC-14 a bis d, -15, ANF-PA-03 b, -13,
  ANF-ST-06, ANF-PO-10, ANF-PL-12). Reste als MINOR: ANF-SQL-02 b (Startbedingung
  FreeRADIUS) ohne Antwort (F-G011-17); ANF-SQL-02 g steht auf ERFUELLT, obwohl
  F-G011-02 und -03 offen sind.

F-G009-18  TEILWEISE
  Tragend: _090 PF-12 (:63-69, neu gefasst), _040:120-124 und _070:166-171
  (vpn-platform-check als Traeger), _080:347-356, _095 T-PF-10 (b) (StartLimit).
  Fehlt: Die Healthchecks in _080:349-356 nennen nur MariaDB, FreeRADIUS, OpenResty,
  Tunnel und SSH; PF-12 und T-PF-10 (a) gelten fuer jeden dauerhaften Dienst mit
  Kritisch=Ja (_070:59-91: auch unbound, AdGuardHome, Zeitdienst, php-fpm). Fuer
  diese gibt es keine Pruefung, der Test (a) ist nicht ausfuehrbar. Die Bedingung
  "solange sein Healthcheck scheitert" kann nicht scheitern, wenn der Neustart
  binnen RestartSec vor dem naechsten Raster (5 min) gelingt. Ziel der Fix-Intention
  (Traeger und beobachtbares Ziel je Klasse) nur zum Teil erreicht.

F-G009-19  BEHOBEN
  Tragend: _095:9-13 (Beobachtung, Scheitern, Grenzwerte mit ">="), T-PF-16 (Kanarie),
  T-PF-12 (Kanarienwerte), T-PF-08/-09 (After=-Paare, Check je Eintrag), T-PF-11,
  T-PF-18 (c), T-PF-19 (a) bis (d), T-PF-22 (b) bis (e), T-PF-23 (a) bis (j) und neue
  Tests zu PF-22 bis PF-30. Offene Testluecken zu den neuen Regeln: F-G011-16.

F-G009-20  TEILWEISE
  Tragend: _050:155-201 (H-1 bis H-5, Plattform-Units je mit Schreibpfaden und
  Zeitlimit, vpn-platform-start ohne Zeitlimit), _050:171-173 (Datenbank ueber den
  Socket), _000 ANF-PF-05 an alle Owner, _095 T-PF-04 (c).
  Fehlt: Die Angaben der Plattform-Units tragen ihre Pflichten nicht (Schreibpfade fuer
  die Aufzeichnung, Netz, Faehigkeiten); als Wortlaut ausgefuehrt kann der Start nicht
  beginnen (F-G011-04).

F-G009-21  TEILWEISE
  Behoben: GELTUNGSBEREICH (_070:33-40) und PF-16 (_090:93-97), Readiness L und M
  (_080:96-101), Rolle des Controllers (_070:73-76), Unit des Zeitdienstes als
  OFFEN BEI NACHBARN (ANF-PF-04).
  Fehlt: _070:28-31 verlangt "Jede Tabelle der Abschnitte 2 bis 4 hat die Spalten Unit,
  Owner, User, Kritisch und Start"; die Tabelle in Abschnitt 4 (:139-171) hat Unit,
  Owner, User, Raster, Takt (Kritisch und Start stehen nur im Text, :135-137, :174-177).
  Die Werte VON HAND und ONFAILURE (:107, :113) stehen nicht in der Definition der
  Spalte Start (:24-26). T-PF-15 ("einheitliche Spalten, Abschnitt 1 FORM") parst
  damit nicht einheitlich. "kurz" bleibt als Raster (:146-149, :172).

F-G009-22  TEILWEISE
  Behoben: (a) Anbieter vor Verbraucher (_080:180-191), (c) allgemeine After=-Regel
  (:37-42, :369-370), (d) Restart je Unit-Art (:329-337), (e) Wiederanlauf nach
  StartLimit nur ueber vpn-platform-start (:342-345; T-PF-10 (b)).
  Fehlt: (b) "scheitert einer, startet der Start keine weitere Unit ... STARTFEHLER
  (Exit 1)" (:188-191), Exit 1 ohne Wiederholung (:142-143): ein Fehlschlag auch
  eines Nebendienstes haelt boot-reconcile, den Unseal und alle Zeitgeber an
  (F-G011-05).

F-G009-23  BEHOBEN (Teil (c) wie im Auftrag: Pfad trifft zu, Eigentuemer offen)
  Tragend: _040:302-305 (Log-Pfade), 33-37 (strongswan, openssl), 30-32
  (/etc/freeradius/3.0/, Rechte nennt BASE-020), 57-63 (sshd-Drop-in mit DenyUsers,
  sudoers.d), 60-61 (sysusers.d), 85-86 (Drop-ins), 224-238 (Locks), _020:39-44,
  83-88 (Offload-Tunings in ifupdown). Rest als MINOR: PHP-FPM-Socket und
  /run/mysqld/ stehen in keiner Registry (F-G011-09 (d)).

F-G009-24  BEHOBEN
  Tragend: _030:196-224 (Schema mit "format": 1, Felder, Adressregel je Bind-Art,
  Bedingung IPSEC fuer 1701, Pruefsumme registry.sha256, Verhalten des Lesers, wer
  die Abweichung meldet), ANF-PF-11 c, _095 T-PF-01 (Gegenprobe Pruefsumme).

F-G009-25  BEHOBEN
  Tragend: _060:205-217 (PRINZIP 5: nie Kommandozeile, nie Umgebung, Statusdateien,
  Speicherabbilder aus, ALTER/CREATE USER nur ueber die Verbindung), _090 PF-30,
  _095 T-PF-32, _040:195, _080:231-232.

F-G009-26  BEHOBEN
  Tragend: _020:152-177 (Pflichtpakete je Owner, MariaDB 11.8 aus Debian 13 :118-122,
  ifupdown, Verbote), _020:83-88. Rest als MINOR: unattended-upgrades fehlt in der
  Liste (F-G011-08 (d)).

F-G009-27  BEHOBEN
  Tragend: _000:127-161 (Punkte a bis o, Registry je Punkt :155-156, n und o fuer
  Zeit, Schema-Stand, Anhalten und Wiederanlauf). Ein Fachmodul kann die Vorlage
  ausfuellen; sie fragt Lock-Dateien, Zeitlimits, Statusdatei, DB-Konto ab.

F-G009-28  BEHOBEN
  Tragend: (a) _060:334-335 (T-PF-18), (b) _090 PF-05 (:32-34, 0640 mit Gruppe der
  berechtigten Leser), (c) _090 PF-11 (:61-62), (d) _030:74-79, (e) _070:219
  (OFFEN BEI NACHBARN), (f) _060:398-403 (PSK global, nicht je Nutzer).

F-G009-29  BEHOBEN
  Tragend: _080:146-168 (300 s fest "ab 300 s, nicht davor", KOSTEN, zwei getrennte
  Bestaetigungen: Start und Laeufe nach BASE-070_070 U-5, ANF-PF-10), _095 T-PF-23 (d).
  Die Entscheidung traegt und ist ausgewiesen.

6. NEUE BEFUNDE (aus der Einarbeitung v1.2)

6.1 BLOCKER: keine. (Geprueft: kein fundamentaler Widerspruch zu BASE-000, kein
    Gate-Bruch, kein Security-Loch mit sofortiger Wirkung, kein Deadlock der
    Zustandsmaschine.)

6.2 MAJOR (5)

F-G011-01 [MAJOR] --zeit-bestaetigt scheitert an start.lock
  Stelle: _080:157-162 (S-0), 204-216 (Modi, start.lock), 223 (WARTET_ZEIT);
          _095 T-PF-23 (d) :280-286 gegen (h) :297-298.
  Problem: "Jeder Modus nimmt start.lock (flock, ohne zu warten); ist sie belegt,
    endet er mit WARTET_SPERRE (Exit 75)" (:214-216). --zeit-bestaetigt steht in der
    Liste der Modi (:213). Der wartende --boot-Start (S-0 bis S-6, :205) ist "ein
    laufender Start" (Ergebnis WARTET_ZEIT, :223). Haelt er die Sperre ab Beginn, endet
    --zeit-bestaetigt mit 75, bevor es die Datei schreibt. Haelt er sie erst ab S-1,
    wird ein zweiter Start in S-0 nicht abgewiesen, und zwei Starts koennen zugleich
    warten (T-PF-23 (h)). Der Text legt weder den Beginn der Sperre noch eine
    Ausnahme fuer --zeit-bestaetigt fest.
  Warum relevant: --zeit-bestaetigt ist der einzige beschriebene Ausweg aus dem
    Dauerzustand "Zeit unbestaetigt" (KOSTEN, :165-168). Nach dem Wortlaut schliessen
    sich T-PF-23 (d) und (h) aus; ohne Ausnahme bleibt nur Anhalten der Unit.
  Fix-Intention: Ziel: Zweitstart-Abweisung und Zeitbestaetigung widerspruchsfrei.
    Delta: Beginn der Sperre festlegen (ab Beginn des Laufs), --zeit-bestaetigt
    ausnehmen oder eine eigene kurze Sperre fuer das Schreiben der Datei geben; klaeren,
    ob der Modus status-start.json anfasst (er darf WARTET_ZEIT nicht ueberschreiben)
    und welchen Exit-Code er hat. Grenzen: Modi, Dateiname, Exit-Codes bleiben.
  Validierung: T-PF-23 (d) und (h) im selben Lauf: Start wartet in S-0; ein zweites
    --boot wird abgewiesen (75); --zeit-bestaetigt gelingt (Exit 0, Datei da, der
    Wartende setzt binnen 5 s fort).
  Patch-Reife: patch-reif.
  Herkunft: Einarbeitung v1.2 (Behebung F-G009-01 (d)).

F-G011-02 [MAJOR] Die Befehlszeile des Dumps passt nicht zu BASE-000 und zu den Rechten von system_backup
  Stelle: _060:234-243 (DUMP), _020:118-120; BASE-000_000:543-547 (ANF-SQL-02 g:
    "reiner Datendump im Schnappschuss"); BASE-000_010:489-506 (INHALT: Daten, Buch,
    Zeilenzahl; "Struktur, Sichten, Routinen, Trigger, Ereignisse stellt die
    Wiederherstellung aus den Migrationen her"; system_backup: "kein TRIGGER, EVENT,
    SHOW VIEW, PROCESS"), :1361 (MA-8), :1226-1247 (W5 laedt nur Daten in das Schema der
    Migrationen); BASE-000_060:476-486 (T-SQL-20).
  Problem: Die Befehlszeile nennt --routines --triggers --events und weder
    --no-create-info noch --no-create-db. (1) Am Text: Sie verlangt Gegenstaende
    (Routinen, Trigger, Ereignisse), die BASE-000 nicht in der Sicherung fuehrt und die
    system_backup nicht lesen darf. (2) Annahme A3: Ohne --no-create-info schreibt
    mariadb-dump CREATE/DROP TABLE; eine vorhandene Sicht braucht SHOW VIEW, die
    Optionen fuer Trigger, Routinen und Ereignisse brauchen die fehlenden Rechte - der
    Lauf endet dann mit Zugriffsfehler oder liefert still weniger, und "scheitert das
    Werkzeug nicht" gilt fuer die Vollstaendigkeitspruefung nur fuer Tabellen. (3) Ein
    Dump mit DDL steht neben der BESCHREIBUNG des Soll; W5 laedt Daten in das von den
    Migrationen gebaute Schema.
  Warum relevant: Die Sicherung ist die einzige Quelle des Zuruecksetzens (SS-4) und des
    Neuaufbaus; ist sie nicht herstellbar oder nicht ladbar, brechen PF-14, PF-26 und
    T-PF-18. _010:297-298 antwortet ANF-SQL-02 g mit ERFUELLT.
  Fix-Intention: Ziel: Befehlszeile = reiner Datendump unter den Rechten von system_backup
    im Format, das W5 laedt. Delta: Optionen so festlegen, dass weder DDL noch Gegenstaende
    entstehen (MA-8), Zeilenzahlen und SHA-256 unveraendert; die Annahmen zu mariadb-dump
    kennzeichnen. Grenzen: Format der .meta.json bleibt.
  Validierung: Testsystem mit Sicht, Trigger und Ereignis: Lauf als system_backup endet 0;
    der entschluesselte Dump enthaelt kein CREATE/DROP und keinen Gegenstand; W5 laedt ihn
    (T-SQL-20, T-PF-18 (a), (b)).
  Patch-Reife: patch-reif mit Notes (die Optionen entscheidet der Autor; Verhalten von
    mariadb-dump ist zu pruefen).
  Herkunft: Einarbeitung v1.2 (Behebung F-G009-06 (b)).

F-G011-03 [MAJOR] Der Ausfall der Sicherung wird nicht gemeldet; PF-26 ist nicht pruefbar
  Stelle: _060:249-278; _090 PF-26 :187-190; _000 ANF-PF-10 :284-290; _040:120-124;
    _070:178-184; _095 T-PF-28 :341-352; BASE-000_010:526-531 und 1001-1005 ("meldet die
    Plattform"); _010:297-298 (ERFUELLT).
  Problem: Als Meldungen der Sicherung gibt es nur PLATFORM_BACKUP_SPACE und
    BACKUP_NOT_COLLECTED. Es fehlt eine Meldung (Kennung, Ausloeser, Traeger) fuer: Lauf
    gescheitert (anders als Exit 75), Sicherung ohne Marke, nicht vollstaendig (die
    fehlenden Tabellen stehen nur in der .meta.json), planmaessiges PRUEFEN weicht ab
    (SCHEMA_MISMATCH ist nur an S-5 gebunden, _080:192-196), und es gibt keine Pruefung
    "juengste Sicherung mit Marke ist aelter als der Abstand". vpn-platform-check prueft
    von der Sicherung nur die Abholung (_040:120-124). Schluss: Wegen
    Restart=on-failure, RestartSec=5min (_070:181-184) wiederholt die Dienstverwaltung
    jeden Fehler (nicht nur 75) alle 5 min ohne Meldung. BACKUP_NOT_COLLECTED bleibt aus,
    wenn der Betreiber taeglich eine alte Sicherung abholt (F-G011-12).
  Warum relevant: Der RPO von 6 h ist die tragende Entscheidung des Abschnitts; BASE-000
    verlangt die Meldung durch die Plattform; _010:291-298 antwortet ERFUELLT.
  Fix-Intention: Ziel: Jede Abweichung der Sicherung ist ein gemeldetes Ereignis. Delta:
    Kennungen und Ausloeser (gescheitert, ohne Marke oder unvollstaendig, juengste
    Sicherung mit Marke zu alt, planmaessiges PRUEFEN weicht ab), Traeger
    (vpn-platform-check oder der Lauf), Aufnahme in ANF-PF-10; T-PF-28 mit Beobachtung.
    Grenzen: Alarmierung bleibt bei MOD-007.
  Validierung: T-PF-28 (e): system_backup gesperrt, Tabelle nicht lesbar, Platte voll -> Meldung
    binnen eines Rasters; Zeitgeber angehalten -> Meldung "veraltet" nach der Schwelle.
  Patch-Reife: patch-reif mit Notes.
  Herkunft: Einarbeitung v1.2 (_060 Abschnitt 3 neu; der Meldeweg fehlte auch in v1.1).

F-G011-04 [MAJOR] Die Haertung der Plattform-Units (_050 Abschnitt 5) widerspricht ihren Pflichten
  Stelle: _050:155-170 (H-1 bis H-5; "ohne Nennung gilt H-1 bis H-5"), 177-201;
    _010:200-203, 211-215, 263-273; _080:204-206, 349-356; _070:116-118; _060:158-176.
  Problem (am Wortlaut; Annahmen A1, A2 wo genannt):
    (1) Jeder Schritt von root an der Datenbank, auch Sperren (b) und PRUEFEN (c), steht
        vor der Anweisung als BEGONNEN in /var/lib/retrotunnel/platform/root-journal;
        scheitert das Schreiben, unterbleibt die Anweisung (_010:271-273; PF-25). Schreibbar
        sind aber fuer vpn-platform-start (S-2, S-3) und vpn-schema-check nur
        /run/retrotunnel/platform/, fuer vpn-db-backup (PRUEFEN vor dem Sichern) nur
        /var/lib/retrotunnel/backup/ (_050:180-183, 190-193). Mit ProtectSystem=strict kann
        der Start nie beginnen.
    (2) vpn-schema-apply (schreibbar ohne /run/retrotunnel/platform/, :186-189) ruft
        vpn-platform-stop und vpn-platform-start --unter-sperre (status-start.json,
        start.lock).
    (3) H-4 setzt ohne Nennung AF_UNIX. vpn-platform-check soll SERVICE_WEB (.3), DNS und
        SSH ansprechen (_080:349-356) und die offenen Ports lesen (ss, A2); vpn-platform-start
        ruft "vpn-fw-load has-ruleset" (S-0b; A2: AF_NETLINK, CAP_NET_ADMIN); lo-service-ips
        nennt CAP_NET_ADMIN, aber nicht AF_NETLINK (A2: ip braucht es).
    (4) H-3 ohne Nennung: keine Faehigkeit. vpn-db-backup liest fuer das Archiv Dateien
        anderer Eigentuemer (A2/Annahme: braucht CAP_DAC_READ_SEARCH); gpg legt im
        Schluesselordner /etc/retrotunnel/backup/gpg/ (nicht schreibbar) Sperrdateien an
        (A2). Das Erneuern ersetzt Dateien in Ordnern von BASE-020/-110 (Rechte fremd).
    (5) vpn-db-setup hat nach _070:116-118 keine eigene Unit, nach _050:186-189 ein
        Haertungsprofil mit Zeitlimit.
  Warum relevant: Wie geschrieben kann der Start nicht beginnen und die Healthchecks nicht
    laufen; die Haertung (F-G009-20) und die Aufzeichnung (F-G009-05) sind einzeln gut,
    zusammen unvertraeglich.
  Fix-Intention: Ziel: Je Plattform-Unit passen Schreibpfade, Adressfamilien, Faehigkeiten
    und Zeitlimit zu den Pflichten. Delta: Pflichten je Unit auflisten (Aufzeichnung,
    Statusdatei, Netz, fremde Dateien, Schluesselordner) und H-2/H-3/H-4 daraus ableiten;
    die Einordnung von vpn-db-setup klaeren; Annahmen kennzeichnen. Grenzen: H-1 bis H-5
    als Regel bleiben.
  Validierung: T-PF-04 (c) um einen Probelauf je Plattform-Unit unter ihrem Profil erweitern
    (Start schreibt BEGONNEN, Check erreicht .3 und liest ss, lo-service-ips setzt die
    Adressen, Archiv liest fremde Dateien, gpg signiert).
  Patch-Reife: patch-reif mit Notes.
  Herkunft: Einarbeitung v1.2 (Behebungen F-G009-20 und F-G009-05).

F-G011-05 [MAJOR] S-4: der Fehlschlag einer Unit haelt Abgleich, Unseal und alle Zeitgeber an
  Stelle: _080:180-191 (S-4), 142-143 (RestartPreventExitStatus=1), 217-228;
    _070:77-79, 90-91 (vpn-sessiond Kritisch Nein, php-fpm Panel); _080:432-439 (Degraded
    Mode: "Panel down, VPN laeuft weiter: OK fuer User").
  Problem: S-4 startet vpn-sessiond, freeradius, vpn-wg-controller, php-fpm, boot-reconcile
    (danach Unseal, "Zustand BETRIEB"), dann alle Zeitgeber. "scheitert einer, startet der
    Start keine weitere Unit ... STARTFEHLER (Exit 1)"; Exit 1 ist von der Wiederholung
    ausgenommen. Scheitert php-fpm (Panel) oder vpn-sessiond (Kritisch=Nein), laufen
    boot-reconcile und die Zeitgeber (Bereinigung, Abgleich, Abrechnung, Sicherung,
    PRUEFEN) nicht, der Unseal unterbleibt (Annahme A6: VERSIEGELT gibt keinen Verkehr
    frei), und nichts wiederholt, bis der Betreiber eingreift.
  Warum relevant: Aus einem Nebendienst wird ein Ausfall des Dienstes ohne Selbstheilung;
    das widerspricht Abschnitt 8 und der Einstufung im Inventar. Die Alarmierung hat bis
    MOD-007 keinen Weg (F-G011-14).
  Fix-Intention: Ziel: Der Fehlschlag einer Unit blockiert nur, was von ihr abhaengt.
    Delta: je Unit in S-4 festlegen, ob sie Voraussetzung ist (Abbruch) oder ob der Start
    mit Meldung fortfaehrt; vorubergehende Gruende wiederholen; boot-reconcile und
    Zeitgeber nicht an das Panel binden; Abschnitt 8 und das Inventar angleichen.
    Entscheidung des Hauptarchitekten. Grenzen: Anbieter vor Verbraucher bleibt.
  Validierung: T-PF-23 (k): php-fpm startet nicht -> freeradius und Controller laufen,
    Abgleich und Zeitgeber starten, Meldung PLATFORM_HEALTH_FAILED; Fehlschlag einer
    Voraussetzung -> beschriebener Endzustand und Weg heraus.
  Patch-Reife: patch-reif mit Notes (Entscheidung des Hauptarchitekten).
  Herkunft: Einarbeitung v1.2 (Behebung F-G009-22 (b)).

6.3 MINOR (13)

F-G011-06 [MINOR] Aufrufsemantik von --unter-sperre an den Randstellen
  Stelle: _080:169-170, 204-216; _010:228-232; _060:367-375; BASE-000_010:649-659
    (ROOT h), :1100-1103 (SS-4 (6)).
  Problem: (a) ROOT h: Haelt eine Verbindung des Kontos selbst die Sperre, startet die
    Plattform die Dienste "wie bei ihrem Start, mit der Sperre" (BASE-000_010:657-659);
    _010:231-232 und _060:370-371 rufen fuer jedes Erneuern --unter-sperre, das S-1
    ueberspringt. (b) S-0 entfaellt, "fehlt das Signal, gilt die Bestaetigung des Starts"
    (_080:209-210): offen bleibt, was gilt, wenn weder Signal noch Bestaetigung besteht
    (etwa ein Hand-Ablauf, waehrend der Boot-Start noch in S-0 wartet): Dienste koennten
    ohne Zeit starten (PF-21). (c) S-0b ist weder "entfallen" noch "laeuft". (d) Die
    Reaktion der Aufrufer auf Exit 75/78/1 (etwa start.lock belegt) steht nirgends;
    ebenso, ob S-5 bereits laufende Units nach einem spaeteren Mismatch anhaelt (:176-177
    "laeuft weiter"). (e) "bei angehaltenen Diensten des Kontos" (_060:368-369): welche
    Units zu einem Konto gehoeren und womit sie angehalten werden, ist nicht
    zugeordnet (fuer system fast alle).
  Fix-Intention: Ziel: --unter-sperre deckt jeden Aufrufer ohne Luecke zu BASE-000.
    Delta: Modus fuer das Erneuern ohne Sperre (mit S-1) benennen; Verhalten ohne Zeitsignal
    und Bestaetigung festlegen; S-0b einordnen; Reaktion der Aufrufer und Haltung laufender
    Units festlegen; Zuordnung Konto zu Units. Validierung: T-PF-23 (e) um diese Faelle.
  Patch-Reife: patch-reif mit Notes. Herkunft: v1.2 (Behebung -01, -05).

F-G011-07 [MINOR] PF-21: Deaktivieren nur nach bestandenem PRUEFEN; Annahme zu Paketskripten
  Stelle: _080:180-184, 192-196; _020:195-198; _060:306; _095 T-PF-23 (i), T-PF-30 (b).
  Problem: Eine von einem Paket aktivierte Unit (WantedBy=) startet beim naechsten Boot die
    Dienstverwaltung vor dem Start der Plattform (After=mariadb genuegt ihr); S-4 deaktiviert
    sie erst danach und nur bei bestandenem PRUEFEN. Bei SCHEMA_MISMATCH (S-5) laeuft sie
    weiter, obwohl PF-21 und Abschnitt 8 (:446-447) das ausschliessen. "Paketskripte starten
    keine Unit mit Start PLATTFORM, denn diese sind deaktiviert" (_020:195-196) ist eine
    Annahme ueber Debian-Paketskripte (A4), nicht gekennzeichnet; T-PF-30 (b) prueft sie nur
    fuer mariadb. Die Einrichtung installiert Pakete (Neuaufbau (1)) vor dem ersten
    Deaktivieren.
  Fix-Intention: Deaktivieren und Melden unabhaengig vom Ausgang von PRUEFEN und vor S-1;
    die Annahme kennzeichnen oder durch einen Mechanismus der Pakete (z. B. Voreinstellung
    der Dienstverwaltung) sichern; T-PF-23 (i) mit SCHEMA_MISMATCH.
  Patch-Reife: patch-reif. Herkunft: v1.2 (Behebung -02).

F-G011-08 [MINOR] Pflege der Installation: Reste
  Stelle: _020:184-210, 152-177.
  Problem: (a) Die Wartung (1) bis (5) sichert nicht vor der Aktualisierung von
    mariadb-server (anders als der Einspielablauf, BASE-000 SS-3 Schritt 5). (b) "mariadb-upgrade
    ... aendert nur die Systemtabellen, nicht das Soll" (:199-200) ist eine Annahme zum
    Verhalten von mariadb-upgrade (A3: prueft alle Datenbanken), nicht gekennzeichnet; PRUEFEN
    faengt eine Abweichung, aber erst danach. (c) Gehaltene Pakete (strongswan, accel-ppp,
    Kernel, php-fpm, nftables, mariadb) erhalten Sicherheits-Updates nur in der Wartung,
    deren Plan und Rhythmus "spaeter MOD-008" sind (:189-190): bis dahin gibt es weder einen
    Rhythmus noch eine Meldung ausstehender Updates, kein Hoechstalter. (d)
    unattended-upgrades (:187-188) steht nicht in der Positivliste der Pakete (:155-166).
  Fix-Intention: Sicherung als Schritt vor (2); Annahme kennzeichnen; Meldung "Updates der
    gehaltenen Pakete ausstehend ueber N Tage" (vpn-platform-check, ANF-PF-10) oder ein
    vorlaeufiger Rhythmus; Paket in die Liste. Validierung: T-PF-30 (d).
  Patch-Reife: patch-reif mit Notes. Herkunft: v1.2 (Behebung -03, -26).

F-G011-09 [MINOR] Archiv, Inventar und Registry: Reste
  Stelle: _060:280-303, 123-130, 133-136, 34-37; _040:57-69, 269-273; _050:124-125; _080:80-82.
  Problem: (a) Die Positivliste nennt /etc/sysusers.d/, /etc/sudoers.d/ und /etc/logrotate.d/
    nicht (BASE-005-Dateien, _040:57-69) und nicht die authorized_keys der Verwaltung, obwohl
    A-3 "Sicherung Datei-Archiv" sagt; T-PF-17 prueft "genau die Positivliste". Beim Neuaufbau
    fehlen dann die Systembenutzer rt-* und die Gruppe rt-db-system, bis ein nicht
    beschriebener Weg sie liefert (F-G011-10). (b) "Sicherung KEINE" fuer D-3 bis D-8
    (:123-126) steht gegen die Positivliste: D-3 (/etc/freeradius/3.0/) und D-4 (Panel,
    /etc/php/, /etc/openresty/) liegen im Archiv. (c) E-1, E-2 haben weder Leser noch
    Rotation noch Verlust, D-2 keine Rotation, obwohl der Kopf (:20-24) "je Geheimnis"
    verlangt. (d) Der PHP-FPM-Socket (Readiness H) und /run/mysqld/ stehen in keiner Registry
    (PF-07; F-G009-23 (d) nannte den Socket). (e) soll/<fassung>/ steht als Ordner mit 0600
    (_040:269-273; _050:124-125); ein Ordner braucht x (gemeint sind wohl die Dateien).
  Fix-Intention: Liste und Inventar angleichen; Zeilen fuellen oder an den Owner geben;
    Rechte der Ordner nennen. Validierung: T-PF-17 mit den ergaenzten Pfaden; T-PF-05.
  Patch-Reife: patch-reif. Herkunft: v1.2 (Behebung -07, -09, -23) bzw. Rest aus v1.1.

F-G011-10 [MINOR] Schluessel der Sicherung und Reihenfolge des Neuaufbaus
  Stelle: _060:158-176, 305-311, 319-332, 443-444; _040:73-76, 95-171; _050:186-199.
  Problem: (a) Erzeugung und Rotation von G-1 und G-2 haben weder Werkzeug noch Ablauf
    (vpn-cek legt nur die CEK an); kein Plattform-Unit hat /etc/retrotunnel/backup/ in den
    Schreibpfaden (_050:186-199); schon der erste Sicherungslauf braucht beide Schluessel.
    (b) Der Neuaufbau nennt vor (2) nicht: G-1 aus der Offline-Kopie einspielen (zum
    Entschluesseln des Archivs und der CEK-Sicherung), ein neues G-2-Paar erzeugen und die
    alten oeffentlichen Teile nach sign-alt/ legen (zum Pruefen der Signatur in (2)); nicht:
    mariadb nach dem Zurueckspielen der Konfiguration neu starten (Annahme: MariaDB liest
    die Konfiguration beim Start; sonst laeuft die Wiederherstellung unter anderem sql_mode
    und Zeichensatz, _020:122-144); nicht: Werkzeuge und ausgelieferte Daten unter /usr/local
    (_040:95-171; nicht im Archiv) bereitstellen, die (4) und (5) brauchen.
  Fix-Intention: Schluesselerzeugung einem Werkzeug und Ablauf zuordnen (Einrichtung); Schritte
    ergaenzen. Validierung: T-PF-18 (b) mit leerem Server prueft diese Reihenfolge.
  Patch-Reife: patch-reif mit Notes. Herkunft: v1.2 (Behebung -06, -07).

F-G011-11 [MINOR] CEK: Ausloeser, Interim, Zuschnitt von ANF-PF-08
  Stelle: _060:463-468, 477-492; _070:116-118; _010:196-279; _000:276-279; BASE-000_010:441-449,
    918-929.
  Problem: (a) "vpn-cek holen" und die Pruefung nach jeder Wiederherstellung haben keinen
    Ausloeser: _070:116-118 sagt "aus einem Ablauf", die Tabelle _010 Abschnitt 7, SS-7 und
    der Start rufen vpn-cek nicht; T-PF-29 (c) ruft von Hand. (b) Ohne system_cek ist nicht nur
    die Rotation, sondern auch die Pruefung der key_id nicht ausfuehrbar (ANF-PF-08 nennt
    beides, _060:487-489 nur die Rotation). Die LECK-REAKTION ueber den "VERLUST-Weg" sagt
    nicht, dass zuerst ein neuer Schluessel erzeugt, active-key-id gesetzt und der alte
    entfernt wird (Rotation (5) fehlt im Interim). (c) ANF-PF-08 verlangt SELECT und UPDATE
    "allein an den Geheimnisspalten (ZG-4)"; gebraucht werden nur die unter der CEK
    verschluesselten Spalten (subaccount_password_enc, wg_preshared_key_enc, bis zur Umstellung
    wg_preshared_key), nicht nt_hash, Tokens, Codes. (d) Die Rotation laeuft "unter der Sperre
    (SS-3 a)"; BASE-000 zaehlt die Nehmer der Sperre auf (:918-929) ohne system_cek; ANF-PF-08
    nennt das nicht.
  Fix-Intention: Ausloeser festlegen (Schritt nach W7 bzw. Neuaufbau (3)); Interim ausweisen;
    ANF-PF-08 auf die verschluesselten Spalten und die Sperre zuschneiden.
    Validierung: T-PF-29 (c) mit Ausloeser, (b) als bedingt kennzeichnen.
  Patch-Reife: patch-reif mit Notes. Herkunft: v1.2 (Behebung -08).

F-G011-12 [MINOR] Abholung: Vermerk ohne Empfangspruefung, Pruefung nicht je Art
  Stelle: _060:268-278; _090 PF-26 (:187-190), PF-27 (:191-195); _095 T-PF-28 (c).
  Problem: "vpn-db-backup --abholen" vermerkt die Abholung beim Ausgeben auf stdout; ein
    abgebrochener Transfer zaehlt als abgeholt. PF-27 (alten Schluessel erst nach Abholung
    der CEK-Sicherung entfernen) und BACKUP_NOT_COLLECTED haengen am Vermerk.
    BACKUP_NOT_COLLECTED prueft "die juengste Abholung", gleich welche Datei: Eine alte Datei
    oder eine CEK-Sicherung genuegt.
  Fix-Intention: Vermerk erst nach Bestaetigung (Pruefsumme) und je Art (Sicherung mit Marke,
    Archiv, CEK-Sicherung). Validierung: T-PF-28 (c) mit Abbruch des Transfers und mit
    Abholung einer alten Datei. Patch-Reife: patch-reif. Herkunft: v1.2 (Behebung -06).

F-G011-13 [MINOR] Obergrenzen: Durchsetzung und Annahmen
  Stelle: _040:340-367; _020:229-231; _050:194-196.
  Problem: (a) "Je Datei hoechstens 100 MiB" (:344-346) haelt logrotate nur, wenn es haeufiger
    als taeglich laeuft oder maxsize nutzt (A4); dazwischen waechst eine aktive Datei ohne
    Grenze, und vpn-platform-check loescht aktive Dateien nie (:347-348): LOG_HARD_MAX_BYTES
    ist so nicht erzwungen; die Lauffrequenz von logrotate steht nirgends. (b) Die "Summe unter
    /var/log" grenzt /var/log/journal nicht ab (das Journal haelt journald, :343-344); der
    Schreibpfad /var/log/ (_050:194-196) reicht dorthin. (c) BACKUP_MAX_BYTES 6 GiB gegen die
    Aufbewahrung (_060:255-257: etwa 8 Dumps in 48 h, 7, 4, dazu Archive): die Stufen
    bestehen nur bis zu einer Dumpgroesse von rund 300 MiB (Schluss); eine Annahme zur
    Dumpgroesse bei Datenbank-Budget 8 GiB (:355) fehlt. (d) "Die Hooks laufen in keiner Unit"
    (_020:229) ist die Aussage von BASE-080, als Tatsache uebernommen; nach A5 liegen sie im
    Cgroup von accel-ppp.service, TasksMax=4096 und die Haertung H-2 gelten dann auch fuer sie
    (ANF-PF-02, -12 klaeren).
  Fix-Intention: Lauffrequenz oder maxsize nennen; Loeschbereich eingrenzen; Annahme zur
    Dumpgroesse; Hooks als Annahme kennzeichnen. Validierung: T-PF-31 (a) mit wachsender
    aktiver Datei. Patch-Reife: patch-reif mit Notes. Herkunft: v1.2 (Behebung -13, -14).

F-G011-14 [MINOR] Meldungen ohne Kennung oder ohne Eintrag in ANF-PF-10
  Stelle: _000:284-290; _080:171-177, 188-191, 221-232; _060:263-264; _040:355.
  Problem: Im Text gemeldet, in ANF-PF-10 nicht: STARTFEHLER, KEIN_REGELWERK, WARTET_SPERRE,
    WARTET_DATENBANK (Ergebnisse des Starts; "jedesmal mit Meldung", :173), die "Meldung
    KRITISCH" der Mindestregel (_060:263-264), die Meldung der Datenbank ab 6 GiB (_040:355;
    ohne Kennung). vpn-platform-check liest status-start.json nicht (Healthchecks in
    _080:347-356); der Ausfall des Starts faellt nur ueber den Health-Check eines Dienstes auf.
  Fix-Intention: Kennungen vergeben und in ANF-PF-10 aufnehmen; ein Check "Start bereit"
    (Bereitschaft C). Validierung: T-PF-23 mit Beobachtung der Meldung.
  Patch-Reife: patch-reif. Herkunft: v1.2 (Behebung -01, -14).

F-G011-15 [MINOR] _010: verdrehter Satz bei ROOT a; ANTI-4 gegen die Zustaendigkeit der Plattform
  Stelle: _010:204-207; _010:128-131 gegen 73-83, 151-164; _040:120-124.
  Problem: (a) "das Angleichen ruft vpn-schema-apply vor jedem Ablauf" (:206-207) kehrt die
    Richtung um (BASE-000_010:609-612: die Plattform gleicht vor jedem Ablauf an; SS-3 (1)
    :863-868: das Angleichen fuehrt aus dem Ende von Schritt 1 heraus). (b) ANTI-4 (:128-131)
    sagt unveraendert "Operationen wie Backup, Monitoring, Health-Checks sind Module (MOD-007,
    MOD-008)"; Abschnitt 2 H und I, 6.1 und _040:120-124 fuehren Sicherung und Pruefungen bis
    MOD-008 bei der Plattform. ANTI-4 braucht den Vorbehalt.
  Fix-Intention: Satz berichtigen; ANTI-4 mit "bis MOD-008" fassen. Patch-Reife: patch-reif.
  Herkunft: v1.2 (Behebung -05, -17).

F-G011-16 [MINOR] Testluecken zu den neuen Regeln
  Stelle: _095:123-131, 268-302, 331-362; _010:255-261; _070:178-184; _080:171-177, 188-191.
  Problem: Es fehlen (Beobachtung und Scheitern): (a) Hand-Ablauf bei belegter Sperre endet
    nach 120 s ohne Aenderung (F-G009-05, Validierung; T-PF-23 (f) deckt nur den Start);
    (b) ohne --bestaetigt-von und --grund beginnt der Ablauf nicht (T-PF-27 (d) nur positiv);
    (c) planmaessig: Exit 75 und Wiederholung alle 5 min; (d) Verlust der Sperrverbindung im
    Start (WARTET_DATENBANK) und KEIN_REGELWERK; (e) STARTFEHLER (Exit 1, keine Wiederholung,
    Wiederaufruf); (f) --unter-sperre bei belegter start.lock; (g) Sicherung unvollstaendig
    (Marke fehlt, fehlende Tabelle genannt) in T-PF-18/-28; (h) T-PF-10 (a): Bedingung
    "solange sein Healthcheck scheitert" nicht falsifizierbar (siehe F-G009-18); (i) T-PF-29 (c)
    ist ohne system_cek nicht ausfuehrbar und nicht als bedingt gekennzeichnet.
  Fix-Intention: je Punkt Test mit Beobachtung und Grenzfall. Patch-Reife: patch-reif.
  Herkunft: v1.2.

F-G011-17 [MINOR] ANF-SQL-02 b: Startbedingung von FreeRADIUS ohne Antwort
  Stelle: BASE-000_000:521-522; BASE-000_010:1133-1135 (SS-5); _010:291-292.
  Problem: BASE-000 verlangt "Startbedingung von FreeRADIUS mit Pruefung des Schema-Stands als
    Zugang radius" beim Start. Die Antwort zu ANF-SQL-02 b nennt sie weder ERFUELLT noch
    WEITERGEGEBEN; ANF-PF-01 b regelt nur, wer FreeRADIUS startet.
  Fix-Intention: WEITERGEGEBEN an BASE-020 (ANF-PF-01) oder Mechanismus nennen.
  Patch-Reife: patch-reif. Herkunft: v1.2 (Antworten je Anforderung, -17).

F-G011-18 [MINOR] Zugang des Betreibers per SSH ist nicht bestimmt
  Stelle: _060:34-37 (A-3), 42-44 (A-4: "root ueber SSH"), 268-272 ("per SSH ... als root");
    _040:57-59 (sshd-Drop-in), 62-63 (sudoers allein rt-console); _050:17-35.
  Problem: Weder PermitRootLogin noch ein Verwaltungskonto mit sudo stehen in _040/_050; wie der
    Betreiber per SSH root wird (Voraussetzung aller Hand-Ablaeufe und der Abholung), ist nicht
    bestimmt; "Konten der Verwaltung" (A-3) sind kein Benutzer in _050 Abschnitt 1.
  Fix-Intention: Zugangsmodell festlegen (Konto, Schluessel, Weg zu root) und in sshd-Drop-in
    und Benutzerliste nennen. Validierung: T-PF-06 (Anmeldung des Betreibers, Abweisung anderer).
  Patch-Reife: patch-reif mit Notes. Herkunft: Luecke schon vorher (A-3, sshd), durch die
    Abholung und die Hand-Ablaeufe in v1.2 tragend.

6.4 NICE (2)

F-G011-19 [NICE] Signaturverfahren: Verfahren und Format von sign.key (G-2, _060:166-176) und
  Name und Ort der Signatur zur .meta.json (:239-243 "ebenfalls signiert") sind nicht genannt
  (gpg-Schluesselbund oder Datei?). Fix: Verfahren nennen. Patch-reif. Herkunft: v1.2.

F-G011-20 [NICE] _070:42-46 definiert START PLATTFORM als "jede Unit, die eine Verbindung zur
  Datenbank haelt"; vpn-platform-start (Start SYSTEMD, :104) haelt selbst eine (Sperre, PRUEFEN).
  Fix: Ausnahme nennen. Patch-reif. Herkunft: v1.2.

7. ABDECKUNG
  Punkt a (in sich und mit den Dateien): Die gleichen Regeln wurden quer gelesen: Start
    (_080/_070/_050/_040/_090/_095/_000/_010), Werte (Budget 400, Platz 40 GiB, Fristen 120 s,
    300 s, 600 s, 30 s, 5 min, 3 Tage; 6 h, 48 h/7 Tage/4 Wochen), Pfade und Rechte
    (_040/_050/_060/_095), INDEX Abschnitte 5 bis 7 gegen _010 Abschnitt 8. Befunde: F-G011-01,
    -06, -09, -14, -15, -17.
  Punkt b (BASE-000 und Nachbarn): gegen BASE-000_010 2.6, 2.7, SS-3, SS-4, SS-5, SS-7,
    BASE-000_000 ANF-SQL-02, BASE-000_060 T-SQL-20 und BASE-070_050 P-a bis P-f; die uebrigen
    Nachbarn nur ueber die Verweise von BASE-005 (nicht gelesen). Abweichungen sind als
    ANF-PF-01 bis -12 gestellt; nicht erkannt: F-G011-02, -11, -17.
  Punkt c (Invarianten, Tests): PF-20 bis PF-30 gegen T-PF-22 bis T-PF-32 paarweise; Grenz-
    und Gegenfaelle; Befunde: F-G011-01 (T-PF-23 (d) gegen (h)), -03, -16.
  Punkt d (Umsetzbarkeit): systemd (Type=simple mit RemainAfterExit, Restart,
    RestartPreventExitStatus, ProtectSystem, RestrictAddressFamilies), MariaDB 11.8
    (mariadb-dump, GET_LOCK-Wartezeiten, max_connections), Debian (Paketskripte, logrotate,
    unattended-upgrades), nftables; Annahmen A1 bis A6 gekennzeichnet; Befunde: F-G011-02,
    -04, -07, -08, -13.
  Punkt e (Abbruch, Wiederholung, Reihenfolge, Ausfall, Wiederherstellung): Start (S-0 bis
    S-6, Exit 75/78/1, start.lock), Rotation der CEK (Abbruch, Wiederholung ab (3)),
    Aufzeichnung (BEGONNEN ohne Ergebnis, Nachtragen), volle Platte, Verlust der
    Sperrverbindung, Neuaufbau; Befunde: F-G011-01, -05, -06, -07, -10, -12.

  P-1 START: Zeit fehlt -> WARTET_ZEIT, Ausweg gestoert (F-G011-01). Kein Regelwerk ->
    KEIN_REGELWERK, 75, Wiederholung nach 30 s (_080:169-170). Sperre belegt -> 600 s, 75,
    Wiederholung (T-PF-23 (f)). Datenbank weg oder Verbindung verloren -> WARTET_DATENBANK,
    75 (:174-177, 198-202). Mismatch -> 78 ohne Wiederholung, Wiederaufruf beschrieben
    (:192-196, 217-220). Startfehler -> 1 ohne Wiederholung, aber zu grosse Wirkung
    (F-G011-05). Zwei Starts -> start.lock (F-G011-01). Wegfall von Requires=: traegt beim
    Herunterfahren (_080:369-370, After=) und bei Stop/Restart von nftables und mariadb
    (T-PF-23 (g)); Rest F-G011-07. --unter-sperre ist mit BASE-000 Schritt 8 und SS-4 (6)
    vereinbar (BASE-000_010:1100-1103), mit ROOT h nur im Normalfall (F-G011-06).
  P-2 SICHERUNG, ARCHIV, CEK: herstellbar - wie geschrieben nein (F-G011-02); pruefbar - ja
    (.sig, .meta.json, W1; Verfahren offen, F-G011-19); nach Totalverlust - Reihenfolge
    unvollstaendig (F-G011-10); alte key_id - ja (CEK-Sicherung traegt alle, _060:454-461);
    Mindestregel und "nie als Quelle" bleiben gewahrt (Mindestregel geht dem Budget vor,
    _060:263-264; Sicherung ohne Marke zaehlt nicht, _060:258-260). Solange es system_cek
    nicht gibt: Rotation und Pruefung der key_id sind nicht ausfuehrbar (Schluss: kein
    Schluessel wird entfernt); Leck-Reaktion unvollstaendig (F-G011-11).
  P-3 GRENZEN: Werte stimmig (400, 40 GiB, 2+2 GiB); Durchsetzung beschrieben, mit Luecken
    (F-G011-13); kein Widerspruch zum Puffer-Vertrag von BASE-070 (P-a, P-b, P-d, siehe
    F-G009-14); BASE-040_060 (WG-Snapshot-Spool) nicht gelesen.
  P-4 REGISTRIES UND GRENZEN: Antworten je Anforderung stimmen mit den Fundstellen, ausser
    ANF-SQL-02 b (F-G011-17) und g (F-G011-02, -03). ANF-PF-08 noetig, an BASE-000
    richtig adressiert, Zuschnitt zu weit (F-G011-11); ANF-PF-09 bis -12 noetig, adressiert,
    erfuellbar; ANF-PF-10 unvollstaendig (F-G011-14). Pfade, Benutzer und Rechte stimmen
    untereinander und mit den Tests ueberein, ausser den Ordnerrechten und der Liste der
    Archivpfade (F-G011-09).

  FREIRAUM
  - Umfang: 3.526 Zeilen. Die Registries (_030 bis _070) sind der Kern und tragen. Sicherung
    (_060 Abschnitt 3), CEK-Rotation, Wartung und Neuaufbau sind Betriebsablaeufe; gegen die
    Aufnahme-Regel (_010:17-37) und ANTI-4 halten sie nur mit dem Vorbehalt "bis MOD-008"
    (F-G011-15). Ich empfehle, sie beim Entstehen von MOD-008 als geschlossenes Paket zu
    verschieben; bis dahin ist die Menge zu pruefen, nicht zu kuerzen.
  - Vorlage (_000 Abschnitt 5): Ein Fachmodul kann sie ausfuellen (15 Punkte mit Registry je
    Punkt); sie verlangt aber Lesen von sieben Dateien. Eine knappe Tabelle je Dienst
    (Unit, User, Port, Pfade, Secrets, Abhaengigkeit, Bereitschaft, Grenzen) wuerde die
    Pruefung der Fachmodule erleichtern. Kein Befund.
  - Entscheidungen des Autors: Start (a) traegt bis auf F-G011-01 und -05. Pflege (b) ist
    ausgewiesen, aber ohne Rhythmus und Meldung ein Risiko fuer WAN-nahe Pakete (F-G011-08).
    Sicherung (e): Die einzige Kopie ausserhalb des Servers ist bis MOD-008 die Handarbeit des
    Betreibers (Abholung, zwei Orte); es gibt keine Pruefung, dass der zweite Ort existiert
    (F-G011-12). CEK (f): Die CEK-Sicherung liegt unter demselben Schluessel G-1 wie der Dump;
    die Trennung wirkt nur gegen den Abfluss einer einzelnen Datei, nicht gegen den Verlust
    von G-1 samt Ablage (Hinweis, kein Befund). Kapazitaet (h): Reserve 164 von 400 ist
    grosszuegig; die Werte sind als Annahmen ausgewiesen. S-0: Ein Ausfall der Zeitquelle legt
    Anmeldung und Panel still, bis root bestaetigt (ausgewiesen, KOSTEN); der Alarm hat bis
    MOD-007 keinen Weg.
  - Widerspruchspaare: start.lock gegen --zeit-bestaetigt (F-G011-01); S-4 gegen Abschnitt 8
    (F-G011-05); Haertung gegen Aufzeichnung (F-G011-04); "Sicherung KEINE" gegen Positivliste
    (F-G011-09); ANTI-4 gegen Abschnitt 2 H (F-G011-15); FORM gegen Tabelle Abschnitt 4
    (F-G009-21).

8. URTEIL ZUM BEFUND DES REGISTERS
  BF-0148-P011  Pruefung von v1.1 (F-G009-01 bis -29). Beurteile, ob alle in v1.2 behoben sind.
  Urteil: TEILWEISE.
  Tragend: 23 der 29 Kennungen sind an den Stellen der Fassung v1.2 behoben (Abschnitt 5).
  Nicht bestaetigt: F-G009-01 (start.lock gegen --zeit-bestaetigt, F-G011-01), -06 (Befehlszeile
  des Dumps und fehlende Meldung der Sicherung, F-G011-02, -03), -18 (Healthchecks decken PF-12
  nicht), -20 (Haertung tragt die Pflichten nicht, F-G011-04), -21 (Spalten der Tabelle in
  Abschnitt 4 gegen FORM), -22 (Fehlschlag-Regel in S-4, F-G011-05). Zur Schliessung fehlt: Behebung
  der sechs und neue Pruefung; die MINOR und NICE sind fix-pflichtig, sperren aber nicht
  (REVIEW_STANDARD 6, 10.2).

9. PATCH-REIFE-STATUS DER FASSUNG v1.2
  NICHT PATCH-REIF (Paket und Modul).
  Blockierend: F-G011-01 bis -05 (MAJOR) und die sechs teilweisen Kennungen (F-G009-01, -06,
  -18, -20, -21, -22), soweit nicht durch diese gedeckt (-18, -21 eigene kleine Aenderungen).
  Nachrangig: F-G011-06 bis -18 (MINOR), F-G011-19, -20 (NICE).
  Einzelfile-Reife: _030, _040 (ausser F-G011-09, -13), _095 (ausser F-G011-16) und _000 sind in
  sich nahe an patch-reif; _060, _080, _050 tragen die blockierenden Funde. Paket-/Cross-File-Reife:
  nicht gegeben, weil die Funde die Verbindung Start, Aufzeichnung, Haertung, Sicherung betreffen.
  Entscheidungen des Hauptarchitekten noetig: F-G011-05 (welche Units den Start blockieren),
  F-G011-02 (Optionen des Dumps nach Pruefung von mariadb-dump), F-G011-18 (Zugangsmodell).

10. KURZFASSUNG UND ARBEITSSCHRITTE
  Die Einarbeitung hat 23 von 29 Befunden behoben; sechs sind teilweise behoben (Start, Sicherung,
  Healthchecks, Haertung, Inventarform, Start-Reihenfolge), keiner ist unbehoben. Sie hat 5 neue
  MAJOR erzeugt, alle in der neuen Mechanik: Zeitbestaetigung gegen start.lock, Dump-Befehlszeile
  gegen BASE-000, nicht gemeldeter Ausfall der Sicherung, Haertung gegen Aufzeichnung und
  Healthchecks, Fehlschlag-Regel in S-4. Dazu 13 MINOR und 2 NICE; BASE-000 blieb unberuehrt und
  die Abweichungen der Nachbarn sind als ANF-PF gestellt. BF-0148-P011: TEILWEISE; Modul nicht
  patch-reif.
  Arbeitsschritte: 10 (Auftrag lesen 1; Verzeichnis und Zeilenzahlen 1; Pflichtlektuere in einer
  Nachricht mit 17 parallelen Aufrufen 1, dabei scheiterte B1 an der Tokengrenze; Nachlesen 3
  (B1 in zwei Teilen mit BASE-000_000 und Suche; BASE-000 SS-4 bis SS-7, T-SQL, BASE-070_050;
  T-SQL-20 und Suche); Berichtsteile 3; Abgabe 1). Ueber dem Richtwert 8 bis 12 nicht.
================================================================================
