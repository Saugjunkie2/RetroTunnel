# GEGENPRUEFUNG BASE-100 v1.6 - BERICHT PRUEFER A (Vertrag der Werte)

Pruefer: A
Datum: 2026-11-25
Pruefgegenstand: base/BASE-100_POLICY_CORE/ Fassung v1.6, Lesestand wt19 am Commit 0a11081;
Teil A: BASE-100_010 (ganz), _020, _030, _060, _070 mit PO-01 bis PO-19, PO-35 bis PO-47 und ihren Tests.

## LESEBELEG

VOLLSTAENDIG gelesen:
- G100_GRUNDLAGE.md, G100_AUFTRAG_A.md
- BASE-100_010_ARCHITEKTUR_UND_ENTSCHEIDUNGEN.txt, _020_KATALOG_UND_WERTE.txt, _030_AUFLOESUNG.txt,
  _060_SCHREIBKERN_UND_EINSPIELUNG.txt, _070_KEY_VERZEICHNIS_UND_BETRIEB.txt
- decisions/D003_POLICY_SYSTEM_UND_ROLLE_AM_CUSTOMER.txt
- modules/MOD-010_PLANS/MOD-010_020_PLAENE_STUFEN_UND_ANGEBOT.txt

IN TEILEN gelesen (Zeilen):
- REVIEW_STANDARD.txt 86-171, 283-347, 403-432, 650-757
- BASE-100_090_INVARIANTEN.txt 1-115, 195-259
- BASE-100_095_TESTS.txt 1-195 (Zuordnung D003, T-PO-01 bis T-PO-20 Anfang), 296-395 (T-PO-35 bis T-PO-47)
- BASE-100_080_OWNER_GRENZEN.txt 70-123, 244-255; dazu gezielt 145-171 (ANF-PO-01, -02), 296-298 (ANF-PO-08),
  328-344 (E-PO-01 bis -05), 350-381 (OPEN-PO-01 bis -07), Ueberschriften der Abschnitte 1-9
- BASE-100_040_VERBINDUNGSBUDGET.txt 140-199; gezielt 58-60, 103-107, 119-121, 233-237
- BASE-100_050_KONTINGENT_UND_PLAN_NAHTSTELLE.txt gezielt 33-44, 125-168, 206-207, 222-273, 336-346, 373-401, 454-458
- BASE-100_INDEX.txt Zeilen 130, 270 (Suche)
- model/DOMAIN_MODEL.txt 577-740
- base/BASE-000_SQL_FIRST/BASE-000_010_DATENBANK_UND_SICHERHEITSZONEN.txt 26-136
- base/BASE-090_SETTINGS_CORE/BASE-090_010 168-322 (DEC-ST-02 bis DEC-ST-06); BASE-090_060 273-303, 368-377, 607-680;
  BASE-090_070 Zeile 84 (Suche)
- modules/MOD-010_PLANS/MOD-010_060_PLAN_AUSKUNFT.txt 15-92, 186-196, Zeilen 142/163 (Suche);
  MOD-010_070_BETRIEB.txt 150-158, 235-262; MOD-010_080_OWNER_GRENZEN.txt 150-165, 263-264;
  MOD-010_010 Zeilen 147-150, 233-234 (Suche)
- base/BASE-080_POLICY_APPLY_CORE/BASE-080_020 96-106, 410-420
- base/BASE-010_IDENTITY_CORE/BASE-010_010 Zeilen 28, 84-86 (Suche); BASE-010_090 190-194 (Suche)
- governance/register/BETREIBERMITTEILUNGEN.yaml 1106-1162 (BM-0027, BM-0028); BEFUNDE.yaml 1703-1716 (BF-0065)
- 03_CHANGELOG.txt nur Zeilen 4, 17, 479, 499 und die Suche nach "Test" in 17-60
NICHT gelesen: die uebrigen Teile von _040, _050, _080, _090, _095 (Pruefer B), BASE-090_020/_030/_050,
BASE-010_080, die Rueckverfolgung unter governance/register/trace/.

## SICHERUNG: BEFUNDLISTE IN STICHWORTEN (Einzelheiten in Abschnitt 5)

- A-01 MAJOR  Auslieferung: neue Katalog-Definition wirkt vor/ohne erfolgreiche Einspielung; ES-2 schuetzt nicht; Masse.
- A-02 MAJOR  "MOD-010 in Betrieb" / "Ebene PLAN eingerichtet" ohne Kriterium; EB-2 von MOD-010 kollidiert mit
              PLAN_LEVEL_ABSENT; Risiko "nicht lesbar" = "kein Plan" (SZ-3, Masse).
- A-03 MINOR  Erkennung am Schreibkern vorbei (UW-2/PC-6/PO-42) haelt weder gegen die Aufbewahrung noch gegen
              ein mitgeschriebenes Protokoll; "hoechstens ein Prueftakt" nicht belegbar.
- A-04 MINOR  Zustand PLAN_UNKNOWN in vier Fassungen; Plan-Auskunft "nicht lesbar" -> PLAN_UNKNOWN (BASE-100) oder
              DB_UNKNOWN (MOD-010 AU-4); v1.5/v1.6 nicht durchgezogen (DR-4 "Plan" an web_customers; QA-2a fehlt
              in Begriff, Gruenden, Ereignissen, Stoerungstabelle).
- A-05 MINOR  Schnappschuss AZ-3/AZ-1: Zeit ist nicht Teil der Zusage; eigenes "jetzt" der Plan-Auskunft; nicht
              sperrendes Lesen in fremder Transaktion (E-PO-01 nur fuer sperrendes Lesen).
- A-06 MINOR  Gleichzeitigkeit im Schreibkern: Pruefung "zuletzt gesehen" freiwillig und fuer neue Zeilen leer;
              Aenderung von Standard/Plan-Wert nicht gegen Zulassungen geordnet.
- A-07 MINOR  Vorschau FV-1: "Kunden des Plans" offen (kuenftige Buchung), Connections ohne Kunden fehlen,
              Aenderung aus "kein Wert" nicht eingeordnet; Massenaenderungen ausserhalb der Vorschau.
- A-08 MINOR  Rechte an der Nahtstelle: Schreibkern als webpanel (BASE-100) oder als system (MOD-010);
              log_policy_audit heute ohne Recht fuer das Panel; Loeschverhalten von plan_id offen.
- A-09 MINOR  ANF-PL-05 b (Vorschau der Werte eines Plans) ohne Gegenstueck; AW kennt keinen Bezug PLAN.
- A-10 MINOR  Lese-/Schreibgrenzen unvollstaendig (ES-5, Kaskade TB-5, Aufbewahrung) und ohne Owner/Runner
              (PATTERN-01); Widerspruch zu SR-Tabelle, PO-35, T-PO-35 c; NF-2 gegen GP-9.
- A-11 MINOR  Ereignisse: DB_UNKNOWN und RIGHTS_UNKNOWN_KEY ohne Ereignis (gegen AF-9, PO-42); Zustand fuer
              ER-1 bis ER-3 ohne Ort; Faecherung je Bezug.
- A-12 MINOR  DEC-PO-05 fuer das Kontingent: "kein Wert" heisst Verbrauch ohne Grenze - nicht ausgewiesen; Puffer
              mit Notwert 2 im Besitz dieses Moduls.
- A-13 MINOR  Was bis zum Nachzug nicht gilt, ist ausser fuer die Plan-Pflicht nicht ausgewiesen (Durchsetzung
              der drei Keys, policy_check_interval_seconds, Eigentuemer des Puffers).
- A-14 MINOR  Panel liest policy_catalog selbst (gegen VB-2/GP-2/DEC-PO-12); Kennzeichen fuer Herkunft PLAN fehlt.
- A-15 MINOR  Testluecken in T-PO-12 bis -15, -38, -40, -42.
- A-16 NICE   _010 Abschnitt 6 fuehrt das Datenvolumen als "vom Betreiber entschieden".
- A-17 NICE   KW-7/LP-3 nicht maschinengenau; LP-10 ohne customer_visible.
- A-18 NICE   Implementierungsnaehe: Vorschau mit hypothetischen Werten, Sperrfolge bei mehreren Kunden,
              REJECTED-Zeilen nach Ruecksetzen.

## 1. GESAMTURTEIL

Der Vertrag der Werte traegt im Kern: DEC-PO-03, -04 und -05 sind im Normtext, in den Invarianten und Tests
durchgehalten, "unbegrenzt" ist in Tabellen, Aufloesung und Schreibkern gleich gefasst, und fuer jede Kombination
der Ebenen und Zustaende liefert AW ein eindeutiges Ergebnis, das nie ein Recht aus Unwissen ist. Patch-blockierend
sind zwei Luecken in Zustandsuebergaengen: der undefinierte Zwischenzustand beim Einspielen einer Auslieferung
(die neue Definition wirkt sofort, ES-2 schuetzt deshalb nicht) und das fehlende Kriterium fuer "MOD-010 in
Betrieb"/"Ebene PLAN eingerichtet", an dem haengt, ob "nicht lesbar" als "kein Plan" gelesen wird. Dazu 13 kleinere
Befunde, vor allem an der Nahtstelle zu MOD-010, an Meldungen, Vorschau und Tests.

## 2. FAKTEN (am Text gelesen)

- Zustaende und Herkunft sind abschliessend: OK, MISSING, INVALID, PLAN_UNKNOWN, DB_UNKNOWN; OVERRIDE, PLAN,
  ROLE_DEFAULT, NONE (_010 Z. 90-97; _030 Z. 27-44). Wert und "unbegrenzt" nur bei OK (_030 Z. 30-34; PO-08).
- "Unbegrenzt": gespeichert als NULL in einer VORHANDENEN Zeile, geliefert als eigenes Feld, geschrieben nur ueber
  das Kennzeichen (DEC-PO-04 a-d; KW-1 bis KW-6; SK-4; EV-3; log_policy_audit mit old_kind/new_kind NONE|VALUE|
  UNLIMITED, _020 Z. 199-202). Keine Stelle meines Teils liest NULL ohne Zeile als Recht.
- Ablauf AF-1 bis AF-9 mit erster vorhandener Ebene und ohne Ausweichen (AF-5, AF-6; AB-1 bis AB-5); Verbraucher-
  regeln und Verbote VB-1 bis VB-5 (_030 Abschnitt 3).
- Katalog als Datei mit Pruefsumme, Kopie in SQL, DRIFT/UNREADABLE (_020 Abschnitte 1, 6); LP-1 bis LP-10; LP-9:
  1.000 x 10^15 = 10^18 < 2^63 (~9,22 x 10^18).
- Schreibkern SK-1 bis SK-10, ZS-1 bis ZS-4, 13 Ablehnungsgruende, Vorschau FV-1 bis FV-7, Einspielung ES-1 bis
  ES-6/EV-1 bis EV-4, Folgen NF-1 bis NF-6, Erkennung UW-1 bis UW-4 (_060).
- Verzeichnis (_070 Abschnitt 1): max_active_connections USER 2 | VIP 3 | MODERATOR 3 | ADMIN unbegrenzt
  (= D003-E03 b); max_connection_creates_per_hour 3 | 3 | 3 | unbegrenzt (ohne Quelle, *2 ausgewiesen);
  max_quota_bytes_per_period USER 10^11 Bytes je Connection und Periode, sonst unbegrenzt (Wahl nach BM-0027 Teil
  2, *4 ausgewiesen, Kunde hoechstens 200 GB). Grenzen, "unbegrenzt zulaessig", Sichtbarkeit und impact_check
  passen zu den Vorschlaegen.
- Rechte: BASE-000_010 gibt dem Webprozess heute SELECT, INSERT, UPDATE, DELETE auf policy_* und nichts auf log_*
  (Z. 49-58); _070 DR-2 weist die Einengung fuer policy_* als beantragt aus (ANF-PO-01).
- Ausgewiesene Abweichungen: von D003-E04 ("immer vorhanden"), -E05, -E07 (_030 Abschnitt 6; DEC-PO-17), von
  T-D003-07 (DEC-PO-09), von BASE-090 (Fehlerklassen, Notwert, Halten: _030 Abschnitt 6, _060 Abschnitt 9,
  begruendet in DEC-PO-05 und _030 Abschnitt 4).
- web_customers.access_role ist ENUM NOT NULL USER|VIP|MODERATOR|ADMIN (BASE-010_010 Z. 28): eine ungueltige Rolle
  als Datenzustand ist ausgeschlossen.
- 52 Tests T-PO-01 bis T-PO-52 (gezaehlt), wie im Index (Z. 130); jeder Test meines Teils nennt seine Invariante.
- MOD-010_060 Abschnitt 4/5 liefert die Liste der Widersprueche (Z. 142, 163) - PC-7 hat damit eine Quelle.

## 3. ANNAHMEN (offen benannt)

- AN-1 MariaDB/InnoDB mit voreingestellter Isolation (REPEATABLE READ): nicht sperrendes Lesen sieht den
  Schnappschuss des ersten solchen Lesens der Transaktion; NOW() gilt je Anweisung. (Fuer A-03, A-05.)
- AN-2 Eine Auslieferung ersetzt catalog.json und catalog.sha256 als zwei Dateien, nicht in einem Schritt. (A-01)
- AN-3 MOD-007 (nicht geschrieben) wird log_policy_audit nach Alter loeschen, wie es eine Aufbewahrung gewoehnlich
  tut. (A-03)
- AN-4 Der Schreibkern laeuft im Prozess des Panels mit dem Datenbank-Benutzer webpanel, wie _070 DR-3 sagt. (A-08)

## 4. SCHLUSSFOLGERUNGEN

- Die Regel "kein Wert" (DEC-PO-05) ist fuer Zulassungen sicher und an jeder Stelle meines Teils durchgehalten.
  Ihre Schwaechen liegen nicht in der Aufloesung, sondern in ZUSTANDSUEBERGAENGEN, die der Text nicht als Zustand
  fuehrt: Auslieferung vor Einspielung (A-01) und Inbetriebnahme von MOD-010 (A-02). Beide koennen alle Kunden
  einer Rolle zugleich treffen.
- Die Nahtstelle zu MOD-010 ist inhaltlich verabredet, aber in vier Punkten nicht deckungsgleich (A-02, A-04,
  A-08, A-09).
- Die Erkennung am Schreibkern vorbei ist schwaecher, als der Text verspricht (A-03).

## 5. BEFUNDE

### BLOCKER
keine.

### MAJOR

F-G100-A-01  (MAJOR)  Pruefebene C, D (dazu F)
- Stelle: BASE-100_020 Abschnitt 6 (Z. 249-251, 275-279); BASE-100_060 Abschnitt 6 (Einleitung Z. 194-197, ES-2
  Z. 201-205, ES-4 Z. 208-211, ES-5 Z. 212-214, EV-4 Z. 225-230); BASE-100_070 Abschnitt 2 (Z. 153-154), Abschnitt
  3 (Z. 174-177), EB-1 (Z. 390-394), Abschnitt 8 (Z. 415-454); BASE-100_020 VS-4 (Z. 152-154).
- Problem: Aufloeser, Schreibkern und Prueflauf laden die Katalog-Definition am festen Pfad bei jedem Aufruf; die
  Einspielung laeuft "nach jeder neuen Auslieferung". Die neue Definition wirkt also, BEVOR ES-2 geprueft hat - und
  auf Dauer, wenn ES-2 abbricht. In dieser Zeit (a) ist ein Bestandswert ausserhalb einer engeren Grenze INVALID,
  bei einem Standard fuer alle Kunden der Rolle ohne Ausnahme; (b) ist ein neuer Key MISSING, bei default_mode
  OPERATOR auch nach der Einspielung bis zur Eingabe - VS-4 und EB-1 regeln nur die Zeit VOR dem Betrieb;
  (c) verliert ein umbenannter Key (EV-4) mit ES-5 alle Ausnahmen und Plan-Werte ohne Vorschau und Bestaetigung;
  die Uebertragung ist Handarbeit nach den Hinweisen. vpn-rights-seed --check kann nur die Datei am festen Pfad
  pruefen, also die schon wirkende. Dazu (Annahme AN-2): Definition und Pruefsumme sind zwei Dateien; zwischen
  ihrem Ersetzen ist der Katalog UNREADABLE (LP-1) und nichts wird zugelassen. Die Stoerungstabelle kennt keinen
  Zustand "Auslieferung eingespielt, Einspielung ausstehend oder abgebrochen".
- Warum relevant: Eine einzelne Handlung trifft unter Umstaenden alle Kunden einer Rolle zugleich (Zulassungen
  unterbleiben; das Kontingent ist "unbekannt" und wird nicht durchgesetzt), ohne dass es vorher sichtbar ist
  (BESONDERER BLICK 3). ES-2 verspricht "Der Betreiber berichtigt zuerst", schuetzt aber nicht, weil die neue
  Definition bereits gilt. Fehlender Failure-Pfad mit definiertem Endzustand (Ebene C/D).
- Fix-Intention: Ziel: Eine neue Definition wird erst wirksam, wenn ihre Vorpruefung gegen den Bestand bestanden
  ist; der Zustand dazwischen ist definiert, gemeldet und im Status sichtbar. Delta: (1) Vorpruefung gegen eine
  noch NICHT aktive Definition (Pfad-Angabe fuer --check oder Bereitstellung neben der aktiven Datei) und eine
  festgelegte Umstellung, die Definition und Pruefsumme gemeinsam aktiviert und die Einspielung unmittelbar folgen
  laesst; (2) --check nennt fuer entfallene Keys die Zahl der Ausnahmen und Plan-Werte, die ES-5 loescht;
  (3) eine Regel fuer neue OPERATOR-Keys im laufenden Betrieb; (4) eine Zeile in der Stoerungstabelle und im Status
  (aktive Version gegen eingespielte Version). Grenzen: DEC-PO-02 bleibt (die Definition ist massgeblich, nicht die
  Kopie); kein Notwert, kein Ausweichen.
- Validierung: T-PO-40 erweitert: Eine Definition mit engerer Grenze wird bereitgestellt; vor der Freigabe liefert
  AW unveraendert OK, --check nennt Key, Ebene, Bezug, Wert; nach der Freigabe stimmen aktive Version,
  catalog_version und Status ueberein. Die Stoerungstabelle hat die neue Zeile.
- Patch-Reife: patch-reif mit Notes (Mechanismus der Umstellung ist eine Entscheidung des Autors; ob BASE-090 in
  derselben Lage ist, habe ich nicht gelesen).

F-G100-A-02  (MAJOR)  Pruefebene C, E, H
- Stelle: BASE-100_030 AB-5 (Z. 123-127); BASE-100_060 Abschnitt 1 Fussnote (Z. 30-31) und Abschnitt 3
  PLAN_LEVEL_ABSENT (Z. 111); BASE-100_010 DEC-PO-16 Folgen (Z. 589-591); BASE-100_070 EB-4 (Z. 401-403);
  BASE-100_050 NP-9 (Z. 373-376), PF-5 (Z. 242-244). Gegenseite: MOD-010_060 Abschnitt 6 (Z. 191-196) und AU-4
  (Z. 32-40); MOD-010_070 EB-2 Schritte 1, 3, 4 (Z. 241-251); MOD-010_080 ANF-PL-05 c, d (Z. 159-164).
- Problem: BASE-100 trifft an mehreren Stellen eine Unterscheidung, deren Kriterium es nicht festlegt: "solange
  MOD-010 nicht in Betrieb ist" (Ebene PLAN leer, Zustand OK; AK-6 "ja" mit NONE fuer jeden USER - "bekannt, nicht
  unbekannt") und "Ebene PLAN nicht eingerichtet" (PLAN_LEVEL_ABSENT). MOD-010 ueberlaesst die Feststellung
  ausdruecklich BASE-100 (ANF-PL-05 d), nennt selbst zwei verschiedene Kriterien ("Solange es die Tabellen dieses
  Moduls nicht gibt" gegen "mit dem Abschluss seiner Einrichtung") und laesst in EB-2 Schritt 3 die Werte der
  ersten Plaene ueber den Schreibkern von BASE-100 schreiben - VOR Schritt 4 "IN BETRIEB". Ist "eingerichtet"
  dasselbe wie "in Betrieb", lehnt der Schreibkern Schritt 3 mit PLAN_LEVEL_ABSENT ab; die Reihenfolge traegt
  dann nicht. BASE-100 nennt ANF-PL-05 nirgends (Suche ohne Treffer).
- Warum relevant: Am Kriterium haengt, ob ein Datenzustand "kein Plan" (bekannt) oder "unbekannt" ist. Wird "nicht
  in Betrieb" am Fehlen der Tabellen festgestellt, ist eine fehlende oder nicht erreichbare Tabelle davon nicht zu
  unterscheiden (MOD-010 AU-4 rechnet "Tabelle nicht erreichbar" zu UNREADABLE). Dann liefert AW einem USER mit
  laufendem Plan den Standard der Rolle statt des Plan-Werts (mehr oder weniger als gebucht), und AK-6 meldet fuer
  jeden USER "Plan fehlt": Einschraenkung aus Unwissen fuer alle USER zugleich (SZ-2, SZ-3; BESONDERER BLICK 1
  und 3), ausser die Aussetzung nach BASE-080 AK-5 gilt gerade. Ein Zustandswechsel ohne Ausloeser (Ebene C).
- Fix-Intention: Ziel: ein ausdruecklicher, gespeicherter und protokollierter Zustand fuer "Ebene PLAN
  eingerichtet" und "MOD-010 in Betrieb", den BASE-100 liest; danach ist jede nicht lesbare Antwort der
  Plan-Auskunft PLAN_UNKNOWN bzw. DB_UNKNOWN, nie "kein Plan". Delta: Kriterium und Ort festlegen (etwa ein
  Merkmal, das der Abschluss von MOD-010_070 EB-2 Schritt 4 setzt; Schreiben auf Ebene PLAN ab Anlage der Tabelle);
  AB-5, NP-9, PF-5, EB-4, DEC-PO-16 Folgen, die Fussnote in _060 Abschnitt 1 und PLAN_LEVEL_ABSENT darauf
  beziehen; Zeile in der Stoerungstabelle; ANF-PL-05 a bis d in BASE-100_080 Abschnitt 5 beantworten. Grenzen:
  kein Schalter fuer die Plan-Pflicht (DEC-PO-18 c) - das Merkmal darf die Pflicht nicht abstellen koennen.
- Validierung: Test: nach "in Betrieb" ist die Tabelle der Buchungen nicht erreichbar -> AW PLAN_UNKNOWN bzw.
  DB_UNKNOWN fuer USER ohne Ausnahme, AK-6 nicht "ja"; vor "in Betrieb" -> OK und NONE; EB-2 Schritt 3 gelingt.
  MOD-010_060 Abschnitt 6 nennt nur noch ein Kriterium.
- Patch-Reife: patch-reif mit Notes (beide Seiten der Nahtstelle muessen nachziehen).

### MINOR

F-G100-A-03  (MINOR)  Pruefebene E, F, D
- Stelle: BASE-100_060 UW-2 (Z. 275-279), "WAS BLEIBT" (Z. 286-290); BASE-100_070 PC-6 (Z. 250-251), Rechte-Tabelle
  log_policy_audit (Z. 212-218); BASE-100_020 TB-7 (Z. 228-229); BASE-100_080 ANF-PO-08 (Z. 296-298); PO-42.
- Problem: UW-2/PC-6 vergleichen jede Zeile mit dem JUENGSTEN Protokolleintrag. (a) Die Aufbewahrung (MOD-007)
  darf loeschen; ANF-PO-08 verlangt nicht, den juengsten Eintrag je bestehender Zeile zu behalten. Nach Ablauf der
  Frist meldet der Prueflauf jede aeltere Zeile als RIGHTS_UNAUDITED_CHANGE (ALERT) - oder er muss fehlende
  Eintraege dulden und erkennt dann nichts (Annahme AN-3). (b) Der Benutzer webpanel hat INSERT auf
  log_policy_audit: Wer am Schreibkern vorbei schreibt, kann den passenden Eintrag mitschreiben; die Zusage "wirkt,
  bis der Prueflauf ihn meldet (hoechstens ein Prueftakt)" gilt dann nicht. (c) "Wert und Zeitpunkt" sollen
  uebereinstimmen; woher Zeile und Eintrag denselben Zeitpunkt erhalten, steht nicht da (AN-1: NOW() je Anweisung).
- Warum relevant: Die Erkennung ist der einzige Schutz gegen Schreiben am Schreibkern vorbei (DR-3); PO-42 ist
  mit einer gewoehnlichen Aufbewahrung nicht erfuellbar, und die Restgefahr ist kleiner beschrieben, als sie ist.
  Wird zu MAJOR, sobald MOD-007 nach Alter loescht.
- Fix-Intention: Ziel: Die Erkennung haelt ueber die Aufbewahrung, und ihre Grenze ist ehrlich benannt. Delta:
  ANF-PO-08 um "der juengste Eintrag je bestehender Zeile wird nie geloescht" ergaenzen (oder PC-6 vergleicht mit
  einem eigenen, nie geloeschten Stand); den Zeitpunkt aus EINER Quelle je Vorgang festlegen; "WAS BLEIBT" um den
  mitgeschriebenen Eintrag ergaenzen (Abhilfe nur ueber die Rechte, ANF-PO-01). Grenzen: kein Schreiben der
  Aufloesung (AZ-4).
- Validierung: Test: Eintraege aelter als die Frist entfernt -> kein RIGHTS_UNAUDITED_CHANGE fuer unveraenderte
  Zeilen; Wert von Hand geaendert -> gemeldet. Text von "WAS BLEIBT" nennt den Fall (b).
- Patch-Reife: patch-reif.

F-G100-A-04  (MINOR)  Pruefebene A, B, H (Checkliste d)
- Stelle: BASE-100_010 Begriff ZUSTAND (Z. 94-96); BASE-100_030 AF-3 (Z. 81-83), AF-5 b (Z. 89-92); BASE-100_070
  Gruende (Z. 286-287), Ereignisse (Z. 298-300), Stoerungstabelle (Z. 429-433), DR-4 (Z. 230-233); BASE-100_050 PF-5
  (Z. 237-240), QA-2a (Z. 125); MOD-010_060 AU-4 (Z. 32-40); T-PO-14 a.
- Problem: Derselbe Datenzustand "Plan-Auskunft nicht lesbar" hat drei Ergebnisse: PLAN_UNKNOWN je Kunde (AF-5 b,
  Stoerungstabelle, PF-5), DB_UNKNOWN fuer den ganzen Aufruf (AF-3: "Scheitert das Lesen") und DB_UNKNOWN laut
  MOD-010 AU-4 - mit Verweis auf PF-5, das das Gegenteil sagt. Begriff, Grund und Ereignis fassen PLAN_UNKNOWN
  ohne "laufender Plan nicht lesbar" und ohne "Zusatzvolumen nicht lesbar" (QA-2a, v1.6). DR-4 nennt noch
  "web_customers (Rolle, Plan)", obwohl seit v1.5 der Plan aus der Plan-Auskunft kommt (DEC-PO-16 STAND); die
  Stoerungstabelle hat keine Zeile fuer das Zusatzvolumen.
- Warum relevant: Ob eine gueltige Ausnahme entscheidet (AB-1), haengt davon ab; AW und AK-6 koennen fuer denselben
  Kunden verschiedene Zustaende liefern (gegen SZ-4). Beide Ergebnisse sind "kein Wert", daher kein Recht und keine
  Einschraenkung aus Unwissen - aber Vertrag, Ablauf und Gruende stimmen nicht woertlich ueberein (Frage A-1).
- Fix-Intention: Ziel: eine Fassung von PLAN_UNKNOWN an allen Stellen beider Seiten. Delta: festlegen, ob eine
  nicht lesbare Plan-Auskunft je Kunde PLAN_UNKNOWN oder fuer den Aufruf DB_UNKNOWN ist; _010, _030 AF-3/AF-5 b,
  _070 (Gruende, Ereignisse, Stoerungstabelle, DR-4), PF-5 und MOD-010 AU-4 gleichziehen; QA-2a aufnehmen.
  Grenzen: keine neuen Zustaende noetig.
- Validierung: Suche nach PLAN_UNKNOWN in BASE-100 und MOD-010 ergibt eine Bedeutung; T-PO-14 a deckt "Plan-
  Auskunft nicht lesbar" ab.
- Patch-Reife: patch-reif.

F-G100-A-05  (MINOR)  Pruefebene C, D, F (Checkliste a)
- Stelle: BASE-100_030 AZ-1 (Z. 50-52), AZ-3 (Z. 58-61), Abschnitt 5; PO-12, PO-18; T-PO-12; BASE-100_060 ZS-4
  (Z. 98-100); BASE-100_080 E-PO-01 (Z. 328-333); MOD-010_060 AU-1, AU-2 (Z. 24-28); BASE-100_050 NP-10 (Z. 382-383).
- Problem: (a) AZ-1/PO-12 sagen "derselbe Inhalt ergibt dasselbe Ergebnis"; das Ergebnis haengt aber auch von der
  Datenbankzeit ab (laufender Plan, NP-10), und die Plan-Auskunft liest ihr "jetzt" je Aufruf selbst (AU-2). Ob AW
  sein "jetzt" weitergibt oder ob AW und AK-6 eines Laufs dasselbe "jetzt" haben, ist nicht gesagt. (b) AZ-3 liest
  in der Transaktion des Aufrufers; AU-1 sagt "nur festgeschriebene Daten". E-PO-01 sichert nur das SPERRENDE
  Lesen; die Werte in BP-2 werden nicht sperrend gelesen (AN-1). Hat die Zulassung vor der Sperre schon gelesen,
  sieht sie nach dem Warten den ALTEN Wert einer inzwischen festgeschriebenen Ausnahme - ZS-4 ("nacheinander")
  haelt fuer die Sperre, nicht fuer den gelesenen Wert; die Ausweichwege von E-PO-01 sind keine Pflicht.
- Warum relevant: Gleichzeitigkeit (BESONDERER BLICK 2): Eine Verschaerfung, deren Vorschau 0 Betroffene zeigte,
  kann durch eine danach entschiedene Zulassung ueberholt werden. Am Ende einer Buchung koennen AW (Plan-Werte) und
  AK-6 (abgelaufen) im selben Lauf verschiedene Plan-Lagen sehen; folgenlos, aber nicht deterministisch.
- Fix-Intention: Ziel: Die Zusage "ein Schnappschuss" umfasst den Zeitbezug und gilt auch in fremder Transaktion.
  Delta: AZ-1/PO-12 um "zum selben Zeitpunkt" ergaenzen; festlegen, dass ein Aufruf (bzw. ein Lauf) EIN "jetzt" an
  die Plan-Auskunft gibt; die Ausweichwege von E-PO-01 (Sperre als erste Anweisung oder READ COMMITTED) zur Pflicht
  jeder zulassenden Transaktion machen und ZS-4 darauf stuetzen. Grenzen: keine Sperre in Auskuenften ohne Vorhaben.
- Validierung: T-PO-12 fixiert die Zeit; T-PO-39 prueft "Zulassung wartet auf die Sperre, Ausnahme wird
  festgeschrieben -> Zulassung rechnet mit dem neuen Wert".
- Patch-Reife: patch-reif mit Notes (beruehrt BA, Teil B).

F-G100-A-06  (MINOR)  Pruefebene D, F
- Stelle: BASE-100_060 SK-6 (Z. 66-71), ZS-1 (Z. 90-92), SK-8 (Z. 75-84); PO-38, PO-39.
- Problem: (a) Die Pruefung auf den zuletzt gesehenen Stand ist freiwillig ("Nennt der Vorgang ..."); das Panel ist
  nicht verpflichtet, ihn zu senden - zwei Verwalter ueberschreiben sich still (ZS-1 "der letzte gilt"). (b) Fuer
  eine noch NICHT vorhandene Zeile eines Plan-Werts gibt es nichts zu sperren (die Sperre der Kundenzeile gilt nur
  fuer Ausnahmen): Zwei Vorgaenge sehen beide "keine Zeile" und bestehen beide. (c) Die Aenderung eines Standards
  oder Plan-Werts ist mit Zulassungen nicht geordnet; die in der Transaktion gezaehlte Zahl (SK-8) kann durch eine
  gleichzeitige Zulassung ueberholt werden, ohne dass PREVIEW_CHANGED greift.
- Warum relevant: Gleichzeitigkeit am selben Wert (Frage A-3); die Zahl "affected" im Protokoll kann zu klein sein.
  Folgen begrenzt, weil eine Ueberbelegung nichts wegnimmt (DEC-PO-10).
- Fix-Intention: Ziel: Kein stilles Ueberschreiben, und die Grenze der Vorschau ist benannt. Delta: zuletzt
  gesehenen Stand fuer Panel-Vorgaenge zur Pflicht machen (einschliesslich "keine Zeile"); fuer Plan-Werte die Zeile
  des Plans sperren; in FV-7 benennen, dass gleichzeitige Zulassungen nach der Zaehlung nicht erfasst sind.
  Grenzen: keine Sperre aller Kunden einer Rolle.
- Validierung: Test zweier gleichzeitiger Vorgaenge am selben neuen Plan-Wert -> einer STALE.
- Patch-Reife: patch-reif.

F-G100-A-07  (MINOR)  Pruefebene C, D
- Stelle: BASE-100_060 FV-1 (Z. 138-142), FV-2 (Z. 143-151), Abschnitt 5 (Z. 187-188); DEC-PO-07 (Z. 338-341);
  BASE-100_030 Bezug ROLE (Z. 20-23); BASE-100_050 QA-4 (Z. 128-129); BASE-100_040 UE-2 (Z. 235-237); MOD-010_020
  PT-6 (Z. 97-99) und Abschnitt 6 (Z. 193-194).
- Problem: (a) "die Kunden des Plans" ist offen: Kunden mit kuenftiger Buchung (Anschluss) trifft eine
  Verschaerfung spaeter, die Vorschau zaehlt sie nicht und nennt sie nicht (MOD-010 zeigt sie gesondert). (b) Eine
  Connection ohne Kunden haengt am Standard ihrer Rolle (Bezug ROLE; QA-4 rechnet ihr Kontingent), FV-1 nennt beim
  Standard nur "Kunden der Rolle". (c) Eine Aenderung aus "kein Wert" (MISSING/INVALID) in einen Wert ist nach
  DEC-PO-07 weder Lockerung noch Verschaerfung; beim Ersetzen einer ungueltigen Ausnahme (Abschnitt 5) greift SK-8 c
  dann nicht, obwohl das Kontingent danach erstmals einschraenken kann. (d) Massenwirkung ausserhalb dieser
  Vorschau: quota_scope eines Plans (MOD-010 PT-6 zeigt nur die Zahl der Kunden) und der Puffer (UE-2 nennt ihn als
  Ursache einer Ueberbelegung; geschrieben ueber BASE-090, Eigentuemer dieses Modul).
- Warum relevant: Frage A-3 und BESONDERER BLICK 3: Einzelne Aenderungen koennen viele treffen, ohne dass die
  Vorschau es zeigt.
- Fix-Intention: Ziel: FV-1 nennt fuer jede Ebene vollstaendig, wen eine Aenderung trifft. Delta: kuenftige
  Buchungen als Hinweis mit Zahl; Connections ohne Kunden beim Standard; Regel "aus kein Wert in Wert gilt als
  Verschaerfung" (bzw. Bestaetigung immer); fuer quota_scope und Puffer eine Anforderung an MOD-010 bzw. BASE-090,
  dieselbe Zaehlung (BA/AK-2) zu zeigen. Grenzen: Vorschau bleibt ohne Versprechen ueber den Bewerter (FV-7).
- Validierung: T-PO-38 um Plan-Wert mit Anschlussbuchung, Standard mit Connection ohne Kunden und Ersatz einer
  ungueltigen Ausnahme ergaenzt.
- Patch-Reife: patch-reif.

F-G100-A-08  (MINOR)  Pruefebene B, H, F
- Stelle: BASE-100_070 Rechte-Tabelle (Z. 203-218), DR-2, DR-3 (Z. 223-229); BASE-100_060 Abschnitt 1 (Z. 19-31);
  BASE-100_080 ANF-PO-01 b (Z. 150-152); BASE-100_020 policy_plan_values (Z. 181-187). Gegenseite: MOD-010_020 ZO-2
  (Z. 46-52), PT-2 (Z. 78-84); MOD-010_070 DR-3 (Z. 153-155); BASE-000_010 Z. 49-62.
- Problem: (a) BASE-100: der Schreibkern laeuft im Prozess des Panels, das Panel haelt die Rechte (DR-3); ADMIN
  schreibt Plan-Werte ueber das Panel. MOD-010: "ES SCHREIBT NUR DER DB-USER system ... Der Webprozess liest" und
  "der Schreibkern von BASE-100 schreibt als system". (b) BASE-000_010 gibt webpanel heute kein Recht auf log_*;
  der Schreibkern im Panel koennte sein Protokoll in derselben Transaktion nicht schreiben. ANF-PO-01 b stellt die
  Aenderung nur als Einengung dar; fuer log_policy_audit ist sie eine neue Erteilung. (c) "DELETE nur der
  Aufbewahrungslauf" ist fuer system nicht durch Rechte erzwingbar (system hat alles). (d) Das Loeschverhalten des
  Fremdschluessels plan_id steht nicht in _020; MOD-010 PT-2 setzt "Loeschen abgelehnt, solange Werte bestehen"
  voraus (ohne Loeschweitergabe), _020 sagt das nur fuer customer_id (TB-5, mit Weitergabe).
- Warum relevant: Beide Seiten der Nahtstelle sagen Verschiedenes darueber, wer Plan-Werte schreibt; die Rechte
  bestimmen, was "am Schreibkern vorbei" heisst (UW, DR-3). Frage A-2 und A-4.
- Fix-Intention: Ziel: ein Datenbank-Benutzer je Schreibweg, auf beiden Seiten gleich beschrieben. Delta:
  entscheiden, ob der Schreibkern als webpanel oder ueber den privilegierten Weg als system schreibt; DR-3, die
  Tabelle und _060 Abschnitt 1 bzw. MOD-010 ZO-2/DR-3 angleichen; ANF-PO-01 b um die Erteilung auf
  log_policy_audit ergaenzen; _020 um "plan_id ohne Loeschweitergabe"; (c) als Grenze ausweisen. Grenzen: radius
  bleibt ohne Zugriff (DR-1).
- Validierung: Beide Texte nennen denselben Benutzer; Suche "log_policy_audit" in ANF-PO-01 nennt die Erteilung.
- Patch-Reife: patch-reif mit Notes (Entscheidung des Schreibwegs).

F-G100-A-09  (MINOR)  Pruefebene B, H
- Stelle: MOD-010_080 ANF-PL-05 b (Z. 154-158); MOD-010_020 Abschnitt 6 (Z. 187-192); BASE-100_030 Abschnitt 1
  (Bezuege CUSTOMER, ROLE); BASE-100_010 DEC-PO-12 (fuenf Auskuenfte), VB-2.
- Problem: MOD-010 braucht fuer das Angebot je Plan und Key den Wert, der fuer einen USER mit diesem Plan ohne
  Ausnahme gaelte, und verbietet dem Panel, ihn selbst zu rechnen. AW kennt keinen Bezug PLAN; DEC-PO-12 legt fuenf
  Auskuenfte fest; BASE-100 antwortet auf ANF-PL-05 nicht. Bis dahin zeigt das Angebot nur, was der Plan selbst
  festlegt (MOD-010_080 Z. 263-264) - oder das Panel rechnet nach (gegen VB-2).
- Warum relevant: Nahtstelle nicht deckungsgleich; ein Kunde saehe im Angebot nicht, was er mit dem Plan bekaeme.
- Fix-Intention: Ziel: eine Auskunft fuer "Werte eines Plans". Delta: Bezug PLAN in AW (nur Ebenen PLAN und ROLLE
  USER) oder eine sechste Auskunft mit Anpassung von DEC-PO-12; Antwort in _080 Abschnitt 5. Grenzen: kein
  Nachrechnen im Panel.
- Validierung: ANF-PL-05 b ist in BASE-100_080 beantwortet; ein Test liefert fuer einen Plan, der einen Key
  auslaesst, den Standard der Rolle USER mit Herkunft ROLE_DEFAULT.
- Patch-Reife: patch-reif.

F-G100-A-10  (MINOR)  Pruefebene B, E (Pattern-Check)
- Stelle: BASE-100_080 Abschnitt 4 (Z. 100-121); BASE-100_060 SR-Tabelle (Z. 19-28), ES-5 (Z. 212-214), NF-2
  (Z. 247-249); BASE-100_020 TB-5 (Z. 221-224); BASE-100_010 Komponente EINSPIELUNG (Z. 170-172); PO-35, PO-36,
  PO-45; T-PO-35 c; GP-9 (_080 Z. 92-94).
- Problem: (a) Die Einspielung loescht nach ES-5 auf ALLEN drei Ebenen, die SR-Tabelle sagt fuer SYSTEM "PLAN nein,
  AUSNAHME nein", PO-35, T-PO-35 c und _010 Abschnitt 4 sagen "nur fehlende Standards", _080 Abschnitt 4 nennt die
  Einspielung nicht als Schreiber von Ausnahmen und Plan-Werten. (b) Die Loeschweitergabe nach TB-5 schreibt
  policy_customer_overrides ohne Schreibkern und ohne Protokoll - gegen den Wortlaut von PO-35/PO-36; BASE-010 als
  ausloesender Schreiber steht nicht in der Tabelle. (c) Das Loeschen des Aufbewahrungslaufs (MOD-007) fehlt.
  (d) Die Tabelle hat nur "liest/schreibt"; PATTERN-01 verlangt SCHREIBT (Owner) / SCHREIBT (Runner) / TRIGGERT /
  NICHT SCHREIBT (Anti-Pattern "fehlende Runner-vs-Owner-Markierung", R-15). (e) NF-2: "Am Server fordert
  vpn-rights-set ihn selbst an" gegen GP-9 ("Die Bewertung ruft der Auftragsweg bzw. der Lauf").
- Warum relevant: Interner Widerspruch zwischen Normtext, Invarianten und Test; Scope der Schreiber unvollstaendig.
- Fix-Intention: Ziel: jede schreibende Stelle in Tabelle, SR-1 bis SR-4 und PO-35 genannt. Delta: ES-5 und TB-5 in
  SR-Tabelle, PO-35/PO-36 (Ausnahmen fuer Kaskade und Einspielung, mit Protokollregel), T-PO-35 c und _080
  Abschnitt 4 aufnehmen; Tabelle nach PATTERN-01 mit Owner/Runner; NF-2 und GP-9 in eine Lesart bringen.
- Validierung: Jeder schreibende Vorgang aus _060 und _020 findet sich in _080 Abschnitt 4 mit Rolle.
- Patch-Reife: patch-reif.

F-G100-A-11  (MINOR)  Pruefebene B, F
- Stelle: BASE-100_030 AF-9 (Z. 106-107); BASE-100_070 Abschnitt 5 (Z. 280-324); PO-42; T-PO-42.
- Problem: (a) DB_UNKNOWN hat einen Grund (RIGHTS_DB_UNREADABLE), aber kein Ereignis; ebenso RIGHTS_UNKNOWN_KEY.
  AF-9 und PO-42 sagen "jeder Zustand ausser OK wird gemeldet". (b) ER-1 bis ER-3 (Eintritt einmal, danach
  begrenzt, Ende gemeldet) brauchen einen gemeinsamen Zustand ueber Prozesse (Panel-Prozesse, Bewerter,
  Zulassungen); die Aufloesung schreibt nichts (AZ-4), ein Ort ist nicht genannt. (c) "je Key, Bezug und Ereignis":
  ein fehlender Standard ergibt je Kunde der Rolle ein ALERT - bei 5.000 Kunden 5.000 Alarme fuer eine Ursache.
- Warum relevant: Frage A-4 ("jeder Zustand ... genau ein Ereignis"); Alarmflut verdeckt den Befund.
- Fix-Intention: Ziel: jeder Zustand mit genau einem Ereignis, eine Ursache mit einem Alarm. Delta: Ereignis fuer
  DB_UNKNOWN (je Aufruf, nicht je Bezug) und fuer den gescheiterten Aufruf; Bezug eines Mangels am Standard = die
  Rolle; Ort des Meldezustands (z. B. allein der Prueflauf meldet Zustaende, Verbraucher melden nach ER-4).
- Validierung: Abschnitt 5 hat je Zustand ein Ereignis; T-PO-42 mit fehlendem Standard bei vielen Kunden: ein ALERT.
- Patch-Reife: patch-reif.

F-G100-A-12  (MINOR)  Pruefebene D, E
- Stelle: BASE-100_010 DEC-PO-05 (Z. 284-297), SZ-3; BASE-100_070 Verzeichnis max_quota_bytes_per_period (Z. 51-65),
  Settings dieses Moduls (Z. 193-196), Stoerungstabelle "Puffer nicht aufloesbar" (Z. 439-441); BASE-090_060 Z. 279-280;
  BASE-090_010 DEC-ST-04, DEC-ST-05 c.
- Problem: (a) DEC-PO-05 sagt, aus "kein Wert" folge weder Recht noch Einschraenkung. Fuer das laufend
  durchgesetzte Kontingent heisst "kein Wert" jedoch: keine Grenze, solange der Mangel besteht - bei einem
  ungueltigen Standard USER fuer alle USER ohne Ausnahme und Plan-Wert. Das ist die bewusste Rangfolge SZ-3 vor
  SZ-2, aber nicht ausgewiesen; die Begruendung behauptet das Gegenteil ("ein grosszuegiger gaebe Rechte").
  (b) Der Puffer, dessen Eigentuemer dieses Modul ist, hat Klasse HARDCAP mit Notwert 2 = Vorschlag. Hat der
  Betreiber 0 gesetzt und wird die Zeile ungueltig, rechnet BA mit 2 - ein Gesamt-Budget aus einem Ersatzwert,
  das diesem Modul sonst fremd ist. Die Stoerungstabelle ("Puffer nicht aufloesbar -> kein Wert") beschreibt nur
  den Fall des unbrauchbaren Settings-Katalogs, nicht den des ungueltigen Werts.
- Warum relevant: Frage A-5 ("traegt ein Fehlerverhalten fuer JEDEN Key?"); BESONDERER BLICK 1.
- Fix-Intention: Ziel: die Folge je Key ehrlich benannt; der Puffer folgt einer bewussten Wahl. Delta: in DEC-PO-05
  (Folgen) und in der Stoerungstabelle "Kontingent ohne Wert wird nicht durchgesetzt, Dauer bis zur Behebung,
  gemeldet" ausweisen; fuer den Puffer entscheiden (FAIL_CLOSED oder Notwert 0) oder die Abweichung begruenden;
  Stoerungstabelle angleichen. Grenzen: DEC-ST-04/-05 bleiben bei BASE-090.
- Validierung: DEC-PO-05 und Stoerungstabelle nennen den Fall; BASE-090_060 und _070 nennen dieselbe Klasse.
- Patch-Reife: patch-reif mit Notes (Wahl der Klasse des Puffers).

F-G100-A-13  (MINOR)  Pruefebene H, B
- Stelle: BASE-100_080 OPEN-PO-02 (Z. 355-357), OPEN-PO-07 (Z. 376-381); BASE-100_070 AM-2 (Z. 128-129), Abschnitt 3
  (Z. 182-200); PO-05, T-PO-05; BASE-090_060 Abschnitt 5.1 (Z. 276-284, *13); BASE-100_080 GP-5 (Z. 83-85).
- Problem: Fuer die Plan-Pflicht sagt OPEN-PO-07 ehrlich "Bis dahin setzt kein Programm die Pflicht durch". Fuer
  die drei Keys fehlt die entsprechende Aussage: BA wird in BASE-010 noch nicht gerufen (ANF-PO-02 a offen), AK-2
  steht in BASE-080 im Stand davor (ANF-PO-04); AM-2/PO-05/T-PO-05 gelten mit "benannt in einem geschriebenen
  Modul" als erfuellt. OPEN-PO-02 sagt nur "bei einem Unterschied gilt dieses Modul". Weiter: BASE-090_060 fuehrt
  heute vpn_vip_/vpn_moderator_max_connections mit Ebene CUSTOMER und Notwert 3 und den Puffer mit Eigentuemer
  BASE-010; _070 nennt "Eigentuemer jetzt BASE-100" - zwei Eigentuemer in zwei Texten. policy_check_interval_seconds
  gibt es bei BASE-090 noch nicht (ANF-PO-05 c); wovon vpn-rights-check.service und PZ-3 (zweimal der Takt) bis
  dahin ausgehen, steht nicht da. GP-5 ("Ein Wert je Kunde gehoert hierher") ist als Grenzregel schaerfer als
  BASE-090, das eine Ebene CUSTOMER fuer Betriebsparameter weiter kennt (DEC-ST-03).
- Warum relevant: Die Grundlage fragt ausdruecklich, ob ehrlich ausgewiesen ist, was bis zum Nachzug nicht gilt.
- Fix-Intention: Ziel: je Anforderung ANF-PO-01 bis -05 eine Zeile "bis zum Nachzug gilt ...". Delta: OPEN-PO-02
  ausfuehren (welcher Key heute von wem nicht durchgesetzt wird; Uebergangs-Settings bleiben bis ANF-PO-05 a im
  Settings-Katalog; Eigentuemer des Puffers); Verhalten des Prueflaufs ohne policy_check_interval_seconds; GP-5 an
  DEC-PO-01 binden. Grenzen: keine Aenderung an Nachbarn in diesem Schritt.
- Validierung: OPEN-PO-02 nennt je Key und je Setting den heutigen Stand beider Seiten.
- Patch-Reife: patch-reif.

F-G100-A-14  (MINOR)  Pruefebene A, B (Checkliste d)
- Stelle: BASE-100_010 Komponente policy_catalog (Z. 155-157, "Anzeige"); BASE-100_080 Abschnitt 4 (Z. 104,
  "Panel" liest policy_catalog); BASE-100_030 VB-2 (Z. 149-150); GP-2; DEC-PO-12 (Z. 482-484); BASE-100_070
  Abschnitt 6 (Z. 343-344); T-PO-16; D003-E07.
- Problem: (a) Das Panel liest policy_catalog (die Kopie) selbst - gegen VB-2, GP-2 und DEC-PO-12. Bei DRIFT zeigt
  es Grenzen und das Kennzeichen "unbegrenzt" aus der Kopie, waehrend der Schreibkern gegen die Definition prueft.
  (b) Das Kennzeichen der Herkunft kennt nur "(Standard)" und "(individuell)"; fuer die Herkunft PLAN ist keines
  festgelegt; T-PO-16 prueft nur die zwei.
- Warum relevant: Widerspruch zwischen Verbot und Lesegrenze; Anzeige bei DRIFT nicht massgeblich (sicher, weil
  der Schreibkern prueft, aber irrefuehrend).
- Fix-Intention: Ziel: Das Panel erhaelt auch Katalogangaben aus der Bibliothek. Delta: Komponente und _080
  Abschnitt 4 berichtigen (oder VB-2 ausdruecklich auf die Tabellen der Werte beschraenken); Kennzeichen fuer PLAN
  festlegen und in T-PO-16 aufnehmen.
- Validierung: Keine Stelle erlaubt dem Panel das Lesen einer Tabelle policy_...; T-PO-16 mit Herkunft PLAN.
- Patch-Reife: patch-reif.

F-G100-A-15  (MINOR)  Pruefebene G
- Stelle: BASE-100_095 T-PO-12, -13, -14, -15, -38, -40, -42 (Z. 132-163, 319-341, 355-360).
- Problem: Es fehlen: ungueltiger Plan-Wert bei gueltigem Standard -> INVALID ohne Ausweichen (PO-13 fuer die Ebene
  PLAN); DB_UNKNOWN der Auskunft AW (AF-3; PO-15 ist nur am ungueltigen Standard geprueft); "unbegrenzt ohne
  Bestaetigung abgelehnt" (SK-8 b, PO-38); Vorschau eines Plan-Werts (FV-1); EV-3 (kein "unbegrenzt" ohne
  Vorschlag); Wirkung von ES-5 auf Ausnahmen; PLAN_UNKNOWN und DB_UNKNOWN in T-PO-42 ("jeder Zustand ausser OK");
  feste Zeit in T-PO-12. T-PO-02 b, T-PO-36 c und T-PO-46 haengen an ANF-PO-01 und scheitern gegen den heutigen
  Text von BASE-000_010 - als Abhaengigkeit nicht vermerkt.
- Warum relevant: Tests sollen die Invarianten vollstaendig pruefen (Ebene G, Frage A-6).
- Fix-Intention: Ziel: jede Invariante meines Teils mit Gegenfall je Zustand. Delta: die genannten Faelle als
  Unterpunkte; Abhaengigkeit von ANF-PO-01 vermerken.
- Validierung: Jeder Zustand aus _030 Abschnitt 1 und jede Bestaetigungsbedingung aus SK-8 kommt in einem Test vor.
- Patch-Reife: patch-reif.

### NICE

F-G100-A-16  (NICE)  Pruefebene A
- Stelle: BASE-100_010 Abschnitt 6 (Z. 707-710); BM-0027 Auslegung (2).
- Problem: "Vom Betreiber am 2026-11-24 entschieden (BM-0027): ... Datenvolumen der Rollen" - entschieden hat der
  Betreiber, die Wahl zu ueberlassen; die Werte sind eine Festlegung des Moduls (richtig in DEC-PO-06 b und _070 *4).
- Fix-Intention: Zeile unter "Dem Hauptarchitekten uebertragen" fuehren. Validierung: Wortlaut entspricht *4.
- Patch-Reife: patch-reif.

F-G100-A-17  (NICE)  Pruefebene F
- Stelle: BASE-100_020 KW-7 (Z. 110-112), LP-3, LP-8, LP-10.
- Problem: "Einheit im Namen" ist nicht maschinengenau: max_quota_bytes_per_period enthaelt _bytes, endet aber auf
  _per_period (aehnlich der Rate _per_hour); LP-10 prueft customer_visible nicht.
- Fix-Intention: Regel als Namensglied festlegen (_bytes irgendwo, _per_hour am Ende; count ohne Glied);
  customer_visible in LP-8/LP-10. Validierung: T-PO-04 mit Gegenbeispielen. Patch-Reife: patch-reif.

F-G100-A-18  (NICE)  Pruefebene F
- Stelle: BASE-100_060 FV-2 (Z. 149-151), SK-6, ZS-2 (Z. 93-95).
- Problem: Die Vorschau braucht BA und AK-2 mit Werten "wie sie nach der Aenderung waeren" - die Schnittstelle dafuer
  ist nicht beschrieben; die Sperrfolge bei einem Vorgang mit Ausnahmen mehrerer Kunden fehlt (Verklemmung ->
  DATABASE_ERROR); REJECTED-Zeilen nach dem Ruecksetzen brauchen eine eigene Transaktion.
- Fix-Intention: je ein Satz (Eingabe hypothetischer Werte; Sperren nach aufsteigender Kennung; Protokoll der
  Ablehnung nach dem Ruecksetzen). Validierung: Text nennt es. Patch-Reife: patch-reif.

Zaehlung: BLOCKER 0 | MAJOR 2 (A-01, A-02) | MINOR 13 (A-03 bis A-15) | NICE 3 (A-16 bis A-18).

## 6. ABDECKUNG

PRUEFEBENEN
- A Form/Terminologie: Begriffe _010 Abschnitt 3 gegen ihre Verwendung in _020/_030/_060/_070 - Befunde A-04,
  A-14 b, A-16; Vorschlag/Standard/Ausnahme, Herkunftsnamen und Wortwahl rights/policy (_010 Z. 143-146) einheitlich.
- B Interne Konsistenz: Normtext gegen PO-01 bis -19, PO-35 bis -47 und ihre Tests - A-04, A-10, A-11, A-14.
- C Logik/Zustaende: AF-1 bis AF-9 fuer jede Kombination (siehe A-1), Einspielung ES-1 bis ES-6, Inbetriebnahme der
  Ebene PLAN - A-01, A-02, A-05, A-07.
- D Randfaelle: Gleichzeitigkeit, Abbruch, veraltete Anzeige - A-01, A-05, A-06, A-12. Ohne Befund: Abbruch nach
  dem Abschluss vor NF-2 (NF-4 holt nach); Einspielung in einer Transaktion.
- E Sicherheit: fail-closed/fail-open je Zweig, Datenbank nicht lesbar (alle DB_UNKNOWN, keine Zulassung, kein
  Halten - traegt) - A-02, A-03, A-12.
- F Implementierungsnaehe: Isolation, Zeit, Rechte, Schnittstellen - A-03 c, A-05, A-08, A-17, A-18.
- G Tests/DoD: T-PO-01 bis -19, -35 bis -47 einzeln gegen ihre Invariante - A-15.
- H Propagation: Aenderungen v1.5/v1.6 durch meine Dateien verfolgt (Tabelle unten) - A-04 (DR-4, QA-2a), A-02,
  A-08, A-09, A-13.

  Konzept-Tracing (Ebene H)
  Konzept                         nachgezogen                                  nicht nachgezogen
  ------------------------------- -------------------------------------------- ------------------------------
  laufende Buchung statt plan_id  DEC-PO-03, -16 STAND, -18; AF-3, AF-5 b,     _070 DR-4 ("web_customers
                                  AB-5; PC-7; Status; _070 Abschn. 6; EB-4     (Rolle, Plan)")
  Plan-Stand, zwei Gruende        DEC-PO-18 a, d; _070 Status, Abschnitt 6     -
  PLAN_UNKNOWN                    AF-5 b, Stoerungstabelle                     _010 Begriff, _070 Gruende,
                                                                               Ereignisse; MOD-010 AU-4
  Zusatzvolumen (v1.6)            DEC-PO-11 e; FV-2 ueber AK-2                 QA-2a fehlt in _010/_070
  Zuruecksetzen (v1.6)            DEC-PO-11 f, DEC-PO-16 f                     -
  Ebene PLAN eingerichtet         -                                            Kriterium fehlt (A-02)

CHECKLISTE
- a) Grenzen: KW-4 (beide einschliesslich), LP-4, LP-9 (strikt <), SK-5 (1..255), SK-8 (>0; "GROESSER"), PZ-3
  (strikt aelter als zweimal), UE-1 (>) eindeutig; offen nur der Zeitbezug der Aufloesung (A-05).
- b) Dualstack: keine IP-Bezuege in _010 bis _070 (Suche fixed_ip/ipv6 ohne Treffer) - nicht anwendbar.
- c) Cross-File-Transition: T-01 Claim, T-08 Wiederherstellung, T-09 Rollenwechsel (ANF-PO-02 a) gegen
  SM_CONNECTION Z. 179, 188, 189 (Nummer, Akteur) - stimmen; kein Befund.
- d) Terminologie: A-04, A-14 b.
- e) Ueberblick gegen Detail: _010 Abschnitte 1, 4, 5 gegen Details - Komponente EINSPIELUNG ohne ES-5 (A-10),
  policy_catalog "Anzeige" (A-14); sonst deckungsgleich.
- f) Diagramm/Text/Invarianten/Tests: keine Diagramme in meinem Teil; Text/Invariante/Test - A-10, A-15.
- g) Tunnelneutralitaet: SZ-9, LR-1 nennen Anmeldung, Verbindungsaufbau, Hooks der Tunnel-Dienste neutral - kein Befund.
- h) Testanzahl: 52 gezaehlt = Index (T-PO-01..T-PO-52) = PO-01..PO-52; im gelesenen Ausschnitt von 03_CHANGELOG
  v2.9.37 keine Gesamtzahl.
- i) Invarianten-Referenzen: jeder Test meines Teils nennt seine PO; Regelverweise in PO-03, -14, -15, -19, -36,
  -42 stichprobenhaft vorhanden; Formpruefung nicht wiederholt.
- j) Offline/Cleanup: Kundenloeschung (TB-5, A-10 b), entfallene Keys (ES-5, A-01 c), Abbruch nach dem Schreiben
  (NF-4), Status als Ganzes ersetzt und veraltet nach PZ-3; dieses Modul fuehrt keinen Durchsetzungszustand (NF-5).

PATTERN-CHECK (PATTERN-01): BASE-100_080 hat Abschnitt 1 (besitzt), 2 (besitzt nicht), 3 (GP-1 bis GP-9), 4
(Lese-/Schreibgrenzen); 1 und 2 nur als Ueberschrift gesehen. Abschnitt 4 ohne Owner/Runner und unvollstaendig: A-10.

GEZIELTE PRUEFFRAGEN
- A-1 Aufloesung. Kombinationen (Bezug CUSTOMER; Bezug ROLE = nur Ebene ROLLE):
    Ausnahme gueltig                          -> OK/OVERRIDE, gleich was Plan und Rolle sind (AB-1)
    Ausnahme ungueltig                        -> INVALID, kein Ausweichen
    keine Ausnahme, Rolle nicht USER          -> Ebene ROLLE: gueltig OK; ungueltig INVALID; fehlt MISSING
    USER, Plan-Auskunft nicht bestimmbar      -> PLAN_UNKNOWN
    USER, Plan-Auskunft nicht lesbar          -> PLAN_UNKNOWN oder DB_UNKNOWN (uneinheitlich, A-04)
    USER, kein laufender Plan (nie/abgelaufen)-> Ebene ROLLE (AB-5)
    USER, Plan-Werte nicht lesbar             -> PLAN_UNKNOWN
    USER, Plan definiert Key                  -> gueltig OK/PLAN; ungueltig INVALID
    USER, Plan laesst Key aus                 -> Ebene ROLLE der Rolle USER
    MOD-010 nicht in Betrieb                  -> wie "kein laufender Plan" - Kriterium fehlt (A-02)
    NULL in vorhandener Zeile                 -> unbegrenzt nur mit allows_unlimited, sonst INVALID (KW-2)
    Datenbank nicht lesbar -> DB_UNKNOWN fuer alle; Katalog UNREADABLE oder unbekannter Key -> Aufruf scheitert;
    unbekannter Kunde -> unknown_subjects.
  Ergebnis je Kombination eindeutig und nie ein Recht aus Unwissen - ausser an den Uebergaengen A-02 und der
  Uneinheitlichkeit A-04. Verbraucher von "kein Wert": Zulassung LIMIT_UNKNOWN (ZL-7), AK-2 unbekannt (KQ-7),
  Bewerter unbekannt (BASE-080 AK-4), Anzeige zeigt den Zustand - "kein Ausweichen" ueberall durchgehalten (AF-5,
  AF-6, PO-13, SK-7, Stoerungstabelle). Preis: eine ungueltige Ausnahme sperrt dem Kunden jede Zulassung und setzt
  sein Kontingent aus; ausgewiesen (_070 Z. 427-428), gemeldet (ALERT), behebbar (_060 Abschnitt 5) - kein Befund;
  entstehen kann sie nur am Schreibkern vorbei oder durch eine Auslieferung (A-01). Schnappschuss mit eigenem
  "jetzt": A-05. Woertliche Uebereinstimmung: A-04.
- A-2 Katalog und Werte: LP-1 bis LP-10 noetig und pruefbar, Praezision A-17; Definition gegen Kopie im Betrieb:
  die Definition gilt, DRIFT gemeldet; Panel liest die Kopie (A-14); neuer Key vor der Einspielung wegen des
  Fremdschluessels nicht schreibbar (Teil von A-01). "Unbegrenzt" in allen Tabellen, in AF-6, SK-4, ES-4, EV-3
  gleich gefasst - kein Befund. Standard einer Rolle: entsteht mit der Einspielung (heute kein OPERATOR-Key);
  ohne Standard keine Zulassung, Bewertung unbekannt (EB-1); spaetere OPERATOR-Keys A-01 b. policy_plan_values:
  Schluessel (plan_id, policy_key) und Ziel policy_plans.id passen (MOD-010_020 Z. 37-39); Schreiber und
  Loeschverhalten A-08. "Mehr ist mehr" fuer INT, BOOL, unbegrenzt wohldefiniert; Uebergang aus "kein Wert" A-07 c.
- A-3 Schreibkern: Gleichzeitigkeit A-05, A-06; Protokoll in derselben Transaktion (SK-9) - haengt am Recht auf
  log_* (A-08 b); Loeschen (SK-7) und "Vorschlag einsetzen" (Abschnitt 5) ohne Befund ausser A-07 c; Vorschau
  A-07; Masse A-01, A-07 d; Einspielung A-01. NF-3 stimmt mit MOD-010_020 Abschnitt 5 ueberein, NF-2 mit
  BASE-080_020 Z. 416 ("Limit aendern ... --customer-id"); BASE-080 nennt den Standard nicht gesondert (noch nicht
  nachgezogen), kein Widerspruch. Am Schreibkern vorbei: A-03.
- A-4 Verzeichnis und Betrieb: Standards stimmen mit D003-E03 b und mit der Wahl nach BM-0027 ueberein und mit sich
  selbst (Fakten) - kein Befund. Webprozess heute: alle vier Rechte auf policy_* (also policy_catalog schreibbar,
  Standard loeschbar; DR-2 weist aus), nichts auf log_* (A-08 b). Prueflauf vollstaendig fuer Katalog, Standards,
  Ausnahmen, Plan-Werte, Protokoll, Widersprueche, Ueberbelegung; ohne Nebenwirkung (PZ-1); ohne Datenbank (PZ-2);
  es fehlen Merkmal "in Betrieb" (A-02), aktive gegen eingespielte Version (A-01), eigene Settings (A-13). Gruende
  und Ereignisse: A-11. Einrichtung: EB-3 und MOD-010 EB-2 tragen erst mit A-02; was vor dem Abschluss gilt, sagt
  EB-1. Stoerungstabelle Zeile fuer Zeile gegen AF-1/AF-3/AF-5/AF-6, _020 Abschnitt 6, SK-1, ZS-2, UW, PZ-3:
  stimmig ausser Puffer (A-12 b), Plan nicht lesbar (A-04); es fehlen Zeilen fuer Auslieferung (A-01),
  Zusatzvolumen (A-04), Inbetriebnahme (A-02).
- A-5 Abgrenzung zu den Settings: DEC-PO-01 und der disjunkte Namensraum (DEC-PO-08; kein Zonen-Prefix beginnt
  mit max_ oder allow_, BASE-000_010 Abschnitt 3) sind scharf; GP-5 zu scharf (A-13). Die zwei Verbindungslimits
  stehen in BASE-090_060 heute als UEBERGANG mit Ebene CUSTOMER und Notwert 3; BASE-010 nennt sie nicht (Suche ohne
  Treffer), INV-63 verweist schon auf max_active_connections. Zwei Quellen im Sinn zweier Kataloge bis ANF-PO-05 a;
  OPEN-PO-02 regelt den Vorrang, der Ausweis ist unvollstaendig (A-13). Abweichungen von BASE-090 (Klassen,
  Notwert, Halten) begruendet; "kein Halten" stuetzt sich auf dieselbe Lage wie DEC-ST-06 (keine Zulassung haengt
  an einem gehaltenen Wert). Ein Fehlerverhalten traegt fuer die zwei Zulassungs-Keys; fuer das Kontingent und den
  Puffer A-12.
- A-6 Quellen, Invarianten, Tests: D003-E01 bis -E08 und R-01 bis R-04 ohne unausgewiesenen Verlust (E04
  "immer vorhanden", E05, E07 ausgewiesen; E06 bei Pruefer B); T-D003-01 bis -10 zugeordnet (_095 Z. 28-46).
  DOMAIN_MODEL 6.1 bis 6.3 und 6.7 aufgenommen, 6.4/6.5 nicht mein Teil, 6.6 an BASE-070 verwiesen (_080 Z. 418).
  Tests: A-15. Regeln mit Gewicht ohne eigene Invariante: ES-5 (nur T-PO-40 e), SK-6, Umfang von FV-1, Merkmal "in
  Betrieb" - siehe A-01, A-02, A-06, A-07.

BESONDERER BLICK
- (1) Kein Recht/keine Einschraenkung aus Unwissen: in der Aufloesung selbst kein Fall (Tabelle A-1). An den
  Uebergaengen: A-02 (Einschraenkung aller USER), A-12 (Kontingent ohne Grenze; Puffer aus Notwert); A-01 fuehrt zu
  unterbleibenden Zulassungen - nach SZ-2 zulaessig, aber als Massenfolge nicht vorher sichtbar.
- (2) Gleichzeitigkeit: Zulassungen untereinander tragen (BZ-1, BZ-2; Teil B). Ausnahme gegen Zulassung nur mit der
  Pflicht aus E-PO-01 (A-05); Schreibvorgaenge untereinander und Standard gegen Zulassung A-06.
- (3) Masse: A-01 (Auslieferung), A-02 (Inbetriebnahme), A-07 d (quota_scope, Puffer), A-11 c (Alarmflut).

FREIRAUM
- DEC-PO-03 (kein Ausweichen) traegt; sein Preis ist tragbar, weil der Schreibkern nichts Ungueltiges schreibt.
  Ungueltig werden Werte damit fast nur durch eine Auslieferung - deshalb wiegt A-01 schwerer, als es zunaechst
  aussieht.
- DEC-PO-12 legt die Zahl der Auskuenfte fest; jede neue Frage des Nachbarn (ANF-PL-05 b) wird so zu einer
  Aenderung der Entscheidung. Eine offene Formulierung ("je Frage eine Auskunft, jede genau einmal") truege besser.
- Positiv: Die Tabellen "Verhaeltnis zu D003/zu BASE-090" in _030 und _060 machen jede Abweichung pruefbar; die
  Trennung "unbegrenzt" als eigenes Feld und old_kind/new_kind im Protokoll schliesst die NULL-Falle sauber.
- Nicht gefragt, aber fehlend: eine Aussage, was ein KUNDE sieht, wenn sein Wert nicht OK ist (SI-3 nennt nur
  Werte); die Anzeige "zeigt den Zustand" ist fuer die Verwaltung geregelt (_030 Abschnitt 3), fuer den Kunden
  nicht - Hinweis, kein eigener Befund.

## 7. URTEIL ZUM BEFUND DES REGISTERS

BF-0065-G100: TEILWEISE. Das Modul liegt vor (11 Dateien), und mein Teil traegt im Kern: Katalog, Aufloesung,
Schreibkern und Betrieb sind vollstaendig beschrieben, an den Quellen gemessen und mit Invarianten und Tests
hinterlegt. Die Massnahme "Mit M2-100 erledigen" ist aber erst erfuellt, wenn das Modul ohne patch-blockierenden
Befund ist; in meinem Teil sind es zwei (A-01, A-02), und alle Dateien tragen noch "IN ARBEIT".

## 8. PATCH-REIFE-STATUS (Teil A)

nicht patch-reif. Blockierend: A-01 (Zwischenzustand der Auslieferung) und A-02 (Inbetriebnahme der Ebene PLAN).
Jeder Befund fuer sich ist patch-reif oder patch-reif mit Notes. Einzeldateien: _020 und _030 nahezu reif (A-04,
A-05, A-17); _060 und _070 tragen A-01, A-02, A-03, A-11. Cross-File-Reife: die Nahtstelle zu MOD-010 (A-02, A-04,
A-08, A-09) verlangt den Nachzug beider Seiten; A-13 verlangt nur Ausweis, keine Aenderung der Nachbarn.

## 9. KURZFASSUNG

Die Aufloesung von BASE-100 ist eindeutig und gibt in keiner Kombination von Ebenen und Zustaenden ein Recht aus
Unwissen; "unbegrenzt" ist durchgehend nur eine vorhandene Zeile. Patch-blockierend sind zwei Zustandsuebergaenge
ohne Definition: Eine neue Katalog-Definition wirkt, bevor ihre Vorpruefung den Bestand geprueft hat, und wann
"MOD-010 in Betrieb" bzw. "Ebene PLAN eingerichtet" gilt, legt BASE-100 nicht fest, obwohl MOD-010 es ihm
ueberlaesst und davon abhaengt, ob "nicht lesbar" als "kein Plan" gilt. Die 13 kleineren Befunde betreffen vor
allem die Nahtstelle zu MOD-010, die Erkennung am Schreibkern vorbei, Meldungen, Vorschau und Tests.
