GEGENPRUEFUNG BASE-100 (POLICY-KERN), FASSUNG v1.6 - BERICHT PRUEFER B
Datum: 2026-12-01 (Systemdatum; Auftrag vom 2026-11-25)
Pruefer: B (unabhaengig; nur lesend)
Pruefgegenstand: base/BASE-100_POLICY_CORE/ Fassung v1.6, Commit 0a11081, Lesestand W = scratchpad/gate/wt19.
Mein Teil: BASE-100_040, _050, _080; Invarianten PO-20 bis PO-34 und PO-48 bis PO-52 mit Tests; DEC-PO-09 bis -12,
DEC-PO-16 bis -18. Den Bericht des Pruefers A habe ich nicht gelesen.

LESEBELEG
Vollstaendig gelesen: BASE-100_010, BASE-100_040, BASE-100_050, BASE-100_080, BASE-100_090 (alle 52 Invarianten),
  BASE-100_INDEX; BASE-010_070 (219), BASE-010_050 (143); MOD-010_060 (220).
In Teilen gelesen (Zeilen): REVIEW_STANDARD 86-171, 283-347, 403-432, 650-757; BASE-100_095 25-45, 191-300, 397-454;
  BASE-100_030 14-129, 163-197; BASE-100_060 24-34, 46-173; BASE-100_070 15-104, 386-417; BASE-100_020 269-273;
  model/DOMAIN_MODEL 637-790; D003 204-339; D004 95-155; BASE-080_020 47-190, 613-682, 736-768; BASE-080_060 84-149;
  BASE-080_080 405-420, 749-800; BASE-070_050 15-130, 386-569; BASE-070_080 371-385; BASE-010_010 17-141;
  BASE-010_090 186-209; BASE-010_060 52-101; BASE-090_060_KEY_VERZEICHNIS 258-290; MOD-010_010 480-524, 649-763;
  MOD-010_030 132-174, 251-306; MOD-010_040 249-328; MOD-010_080 80-169; BETREIBERMITTEILUNGEN.yaml 1106-1215;
  BEFUNDE.yaml 1703-1716.
Nur als Suchtreffer (einzelne Zeilen): BASE-000_010 Z.47/57/117, BASE-000_020 Z.36/60, BASE-000_090 Z.30-32,
  BASE-070_060 Z.348/375, BASE-080_070 Z.251/283, BASE-090_080 Z.263, BASE-010_090 Z.135, MOD-010_INDEX Z.118,
  BASE-100_030 Z.126, BASE-100_060 Z.111, BASE-100_070 Z.247/252.
Nicht gelesen: 03_CHANGELOG, Rueckverfolgung (trace/), 04_PHASE_PLAN, BASE-080_050 (nur Suche ohne Treffer zur
  Sperrfolge), Rest von BASE-100_020/_030/_060/_070/_095.

1. GESAMTURTEIL
Mein Teil ist dicht, quellennah und an vielen Stellen ehrlich ausgewiesen: Zaehlregel, Puffer, Deckel je Kunde,
Zusatzvolumen und die Faelle "wen es nie trifft" (LM-1, PF-4, NP-11) sind gleich gefasst und decken sich mit D003,
INV-63 und MOD-010_060. Er traegt aber noch nicht: Die Kernzusage "ein gesenktes Limit nimmt nichts weg" gilt fuer
Kunden mit laufendem Plan und ueber den Kundendeckel nicht; die Lesesicht der Pruefung BA ist nicht festgelegt
(veraltete Werte, unsichtbare Gutschrift-Buchung); und der Umschaltpunkt "MOD-010 in Betrieb", an dem die
Plan-Pflicht von "unbekannt" auf "bekannt: kein Plan" kippt, ist undefiniert. 3 MAJOR, 14 MINOR, 2 NICE; nicht
patch-reif.

2. FAKTEN (am Text gelesen)
- Zaehlung A/G am gespeicherten Zustand (_040 Z.20-46), Budgets MA/MG mit Puffer-Notwert 2 (BU-4, Z.66-70),
  Zulassungen CREATE/CLAIM/RESTORE/ROLE_CHANGE (Z.81-121), Pruefung BA unter Kundensperre mit sperrender Zaehlung
  (BP-1 bis BP-5, BZ-1 bis BZ-6, Z.152-191), Rate (Z.202-227), Ueberbelegung UE-1 bis UE-7 (Z.233-250).
- AK-2 als Regelkette QA-1 bis QA-7 mit QA-2a (_050 Z.120-137); U = Summe quota_used der Periode plus Endstaende
  aus log_quota_period (Z.56-68); Zuruecksetzen KQ-3a; AK-1 LM-1 bis LM-3; AK-6 PF-1 bis PF-8; NP-1 bis NP-11.
- Vorschlaege: max_active_connections USER 2, Rate USER 3/h, Kontingent USER 100 GB (_070 Z.29, 45, 58).
- BASE-010_050: RESTRICT_PLAN_LIMIT_EXCEEDED und RESTRICT_QUOTA_EXHAUSTED finalisieren zu nicht wiederherstellbaren
  DISABLE-Gruenden mit Widerruf IMMEDIATE (Z.59, 61, 76-78).
- MOD-010_060: Plan-Auskunft "sieht nur festgeschriebene Daten" (AU-1, Z.24-26); UNDETERMINED -> PLAN_UNKNOWN,
  UNREADABLE -> DB_UNKNOWN (AU-4, Z.32-40); Plan-Limit-Regel LI-1 bis LI-5 mit dem WIRKSAMEN MA (Z.98-118).
- MOD-010_030 GU-2: Gutschrift im Claim VOR der Budgetpruefung; "Die Budgetpruefung rechnet danach schon mit den
  Werten des Plans" (Z.268-280). MOD-010_080 ANF-PL-05 b und d an BASE-100 (Z.150-164).
- BASE-080_020: Masseneinschraenkungen werden nicht gebremst, nur ab 100 je Lauf gemeldet (Z.743-748); unumkehrbare
  Uebergaenge halten ab 25 faelligen je Lauf (U-3, Z.675-677). AK-5 kennt nur PLAN_LIMIT, QUOTA (Z.100-103);
  BASE-090_060 ebenso (Z.267).
- BASE-010_070 Abschnitt 4: Weg A legt nur PREPROVISIONED an, Weg B ist die nicht implementierte Selbstbedienung
  (Z.116-129); BASE-010_060 kennt kein Anlage-Ereignis (Z.57-82).

3. ANNAHMEN (offen benannt)
- MariaDB/InnoDB mit voreingestellter Isolation REPEATABLE READ: Die Lese-Ansicht entsteht mit der ersten NICHT
  sperrenden Lesung der Transaktion; sperrende Lesungen ueber einen Sekundaerindex setzen Next-Key-/Lueckensperren.
  Fachwissen, nicht am Repository belegt; deckt sich mit E-PO-01.
- Dass eine zulassende Transaktion vor BP-1 nicht sperrend liest, ist nirgends verboten; ich nehme es als moeglich an.
- Ob die Plan-Auskunft in der Transaktion des Aufrufers laeuft, sagt keine Seite; ich werte den Wortlaut
  "nur festgeschriebene Daten".
- Kein Test ausgefuehrt, nichts gemessen.

4. SCHLUSSFOLGERUNGEN
- Die Zaehlregel, die Faelle ohne Kunden und die festen Antworten ohne MOD-010 sind konsistent; die Fehler liegen
  an den Uebergaengen: gesenkter Wert -> Plan-Limit/Deckel, Pruefung in fremder Transaktion -> Lesesicht,
  "nicht in Betrieb" -> "bekannt kein Plan".
- Die drei MAJOR betreffen genau die drei Punkte des BESONDEREN BLICKS (Einschraenkung aus Unwissen, Gleichzeitigkeit,
  Masse) und sind ohne Entscheidung des Autors zu B-01 nicht einfach zu schliessen.

5. BEFUNDE

BLOCKER: keine.

MAJOR

F-G100-B-01  MAJOR  Ebene B (auch C, H)  "Ein gesenktes Limit nimmt nichts weg" gilt fuer Kunden mit Plan und ueber
             den Deckel nicht
  Stelle: BASE-100_010 DEC-PO-10 (Z.392-418); BASE-100_040 UE-2, UE-3 (Z.235-239); BASE-100_090 PO-27 (Z.151-153);
    BASE-100_INDEX Abschnitt 6 (Z.187-188); gegen BASE-100_050 NP-6 a (Z.356-357) und DEC-PO-11 b (_010 Z.435-440),
    MOD-010_060 LI-2/LI-3 (Z.101-111), MOD-010_010 DEC-PL-15 Abgrenzung (Z.666-669), BASE-010_050 (Z.59, 61, 76-78).
  Problem: DEC-PO-10/UE-3/PO-27 sagen: "Kein Status aendert sich"; Ausnahme nur die Herabstufung eines PLANS.
    (a) AK-1 vergleicht A mit dem WIRKSAMEN MA ("eine Ausnahme geht dem Plan vor", NP-6 a; LI-2). Senkt die
    Verwaltung bei einem USER mit laufendem Plan dessen Ausnahme - oder den Standard der Rolle USER, wenn der Plan den
    Key auslaesst (NP-3) -, wird A > MA, und AK-1 meldet die A - MA juengsten Connections: RESTRICT_PLAN_LIMIT_EXCEEDED,
    nach dem Fenster DISABLE_PLAN_LIMIT_TIMEOUT (nicht wiederherstellbar, Widerruf IMMEDIATE).
    (b) Ein gesenktes max_active_connections senkt den Deckel N*L (QA-6): Liegt U darueber, gelten ALLE Connections
    als erschoepft (RESTRICT_QUOTA_EXHAUSTED -> DISABLE_QUOTA_TIMEOUT). _070 Z.35-36 und FV-2 ("auch ueber einen
    kleineren Deckel") kennen diese Wirkung; DEC-PO-10 nicht.
    (c) UE-2 "entsteht NUR durch einen gesenkten Wert" uebersieht Planablauf und Anschlussbuchung mit kleinerem Plan
    (ZL-6 nennt sie). MOD-010 DEC-PL-15 wiederholt "ein gesenkter Standard ... nimmt nichts weg", obwohl seine Regel
    ihn bei Kunden mit Plan vollzieht.
  Warum relevant: Die tragende Entscheidung DEC-PO-10 gilt fuer die zahlenden Kunden nicht; Begruendung ("fuer B
    fehlen Grund und Auswahl") ist durch AK-1 widerlegt. Die Verwaltung erhaelt "ueberbelegt, nichts weggenommen",
    tatsaechlich folgt Einschraenkung bis zum unumkehrbaren Widerruf. MASSE: Eine Senkung des USER-Standards trifft
    alle USER, deren Plan den Key auslaesst, in einem Lauf; BASE-080 bremst Einschraenkungen nicht (Z.743-748).
  Fix-Intention: Ziel: fuer jede Ursache einer Ueberschreitung eindeutig, ob Bestand weggenommen wird. Delta: ENTWEDER
    AK-1/NP-6 a melden nur, wenn die Ueberschreitung vom PLAN herruehrt (Herkunft von MA = PLAN o. ae.), ODER
    DEC-PO-10, UE-3, PO-27, INDEX und MOD-010 DEC-PL-15 nennen die Ausnahme fuer Kunden mit laufendem Plan, und die
    Vorschau (FV-2) zaehlt sie als "wird eingeschraenkt". In beiden Faellen den Deckel-Effekt eines gesenkten MA in
    DEC-PO-10 ausweisen; UE-2 um Planablauf/-wechsel ergaenzen. Grenzen: Richtungsentscheidung des Autors; NP-6 und
    MOD-010_060 LI-2 muessen gleich lauten.
  Validierung: DEC-PO-10, UE-2/UE-3, PO-27, INDEX, NP-6, DEC-PL-15, LI-2 sagen dasselbe; Test zu T-PO-27: USER mit
    laufendem Plan ohne den Key, Ausnahme 3 -> 2 bei 3 aktiven - erwartetes AK-1-Ergebnis festgelegt und in der
    Vorschau genannt; Test: MA 2 -> 1 bei U = 150 GB, L = 100 GB - Vorschau QUOTA nennt alle Connections.
  Patch-Reife: patch-reif mit Notes (Richtungsentscheidung noetig).

F-G100-B-02  MAJOR  Ebene D (auch F, E)  Lesesicht der Pruefung BA nicht festgelegt: veraltete Werte, unsichtbare
             Gutschrift-Buchung
  Stelle: BASE-100_040 BP-2, BZ-2 (Z.156-176); BASE-100_030 AZ-3 (Z.58-61) und Abschnitt 4 (Z.168-170);
    BASE-100_080 E-PO-01 (Z.328-333); BASE-100_050 NP-10 (Z.381-383), LM-3, PF-6; gegen MOD-010_060 AU-1 (Z.24-26),
    MOD-010_030 GU-2 (Z.268-280), BASE-100_060 SK-6 und ZS-4 (Z.67-71, 98-100).
  Problem: Festgelegt ist nur, dass die ZAEHLUNG nach der Sperre sperrend liest (BZ-2). Die WERTE (MA, MR, Puffer,
    Plan) liest BP-2 ueber AW "in DIESER Transaktion" - nicht sperrend, also aus der Lese-Ansicht.
    (a) Hat die zulassende Transaktion vor BP-1 schon nicht sperrend gelesen (etwa der Claim beim Auffinden der
    Connection; ANF-PO-02 a verlangt nur "Kunde vor Connection"), sieht AW den Stand vor dem Warten: Eine Ausnahme, die
    der Schreibkern unter derselben Kundensperre (SK-6) gesenkt und festgeschrieben hat, bleibt unsichtbar; zugelassen
    wird mit dem alten Wert. ZS-4 ("alten oder neuen Wert ganz") ist erfuellt, UE-2 ("Keine Zulassung fuehrt in sie
    hinein") und SZ-7 nicht. E-PO-01 nennt den Ausweg (Sperre als erste Anweisung / READ COMMITTED) nur fuer die
    Zaehlung und nur als Ausweichweg.
    (b) GU-2 sagt zu, dass die Budgetpruefung im Claim mit dem eben - in derselben offenen Transaktion - gebuchten
    Plan rechnet. BASE-100 sagt das nirgends; NP-10, LM-3, PF-6 und MOD-010 AU-1 sagen, die Plan-Auskunft sehe nur
    FESTGESCHRIEBENE Daten. Mit dem Standard USER 2: Kunde mit zwei aktiven Connections loest an einer dritten eine
    Gutschrift fuer einen groesseren Plan ein -> BA rechnet mit 2 -> BUDGET_ACTIVE -> Claim scheitert als Ganzes, die
    Gutschrift ist nie einloesbar; bei kleinerem Plan umgekehrt: zugelassen, danach sofort AK-1.
  Warum relevant: SZ-7 ist die zentrale Gleichzeitigkeitszusage (DEC-PO-09); an ihr haengen PO-23, PO-39, UE-2. Die
    Nahtstelle zu MOD-010 sagt an dieser Stelle auf beiden Seiten Verschiedenes (Prueffrage B-1).
  Fix-Intention: Ziel: eine festgelegte Lesesicht der PRUEFUNG BA. Delta: in _040 Abschnitt 4 als MUSS: Alle
    Lesungen der Pruefung (AW samt Plan-Auskunft, Puffer, Zaehlung, Rate) geschehen in der Transaktion des Aufrufers
    nach BP-1 und sehen den zuletzt festgeschriebenen Stand PLUS die eigenen Schreibvorgaenge (READ COMMITTED fuer
    zulassende Transaktionen oder Sperre als erste Anweisung - als Regel, nicht als Ausweichweg); AZ-3/PO-18 fuer BA
    anpassen; NP-10 und MOD-010 AU-1 um "oder in der Transaktion des Aufrufers geschrieben"; E-PO-01 auf Werte
    erweitern. Grenzen: MOD-010 wird gesondert geprueft, muss aber mitziehen.
  Validierung: T-PO-23 erweitert: Ausnahme gesenkt, Zulassung hat vorher gelesen und wartet an der Sperre ->
    rechnet mit dem neuen Wert; neuer Test: Claim mit Gutschrift fuer einen Plan mit max_active_connections 4 bei
    zwei aktiven -> ALLOWED, Herkunft PLAN.
  Patch-Reife: patch-reif mit Notes (MOD-010_060 AU-1 und MOD-010_030 GU-2 mitziehen).

F-G100-B-03  MAJOR  Ebene C (auch E)  "MOD-010 in Betrieb" ist undefiniert - die Weiche zwischen "unbekannt" und
             "bekannt: kein Plan"
  Stelle: BASE-100_050 NP-9 (Z.373-376), PF-5 (Z.242-244), "BIS ES PLAENE GIBT" (Z.269-275); BASE-100_030 AB-5
    (Z.123-127); BASE-100_070 EB-4 (Z.401-403); BASE-100_090 PO-47, PO-50; BASE-100_060 Z.30-31 (PLAN_LEVEL_ABSENT);
    BASE-100_080 Abschnitt 5 (keine Antwort); gegen MOD-010_080 ANF-PL-05 d (Z.162-164), MOD-010_060 Abschnitt 6.
  Problem: Daran haengt, ob BASE-100 FESTE Antworten gibt (Ebene PLAN leer, AK-1 "nein", AK-6 "ja/NONE" fuer jeden
    USER, Zusatzvolumen 0 - alles OK) oder die Plan-Auskunft fragt (Stoerung -> PLAN_UNKNOWN, nichts wird neu
    eingeschraenkt). WIE BASE-100 den Uebergang feststellt, steht nirgends (Suche "in Betrieb" ueber das Modul).
    MOD-010 verlangt genau das ("wie BASE-100 ihn feststellt, legt es fest"); _080 Abschnitt 5 beantwortet ANF-PL-05
    nicht.
  Warum relevant: SZ-3 und MASSE. Leitet eine Umsetzung den Zustand aus etwas Stoerbarem ab (Tabelle vorhanden, Marke
    lesbar), wird aus "nicht lesbar" das bekannte "kein Plan": AK-6 "ja" fuer jede Connection jedes USER, zugleich
    faellt die Ebene PLAN weg (MA auf Standard 2, AK-1 "nein") - Einschraenkung vieler Kunden aus Unwissen, die
    BASE-080 nicht bremst. Fehlender Failure-Pfad an der folgenreichsten Weiche des Moduls.
  Fix-Intention: Ziel: Der Uebergang ist eine ausdrueckliche, protokollierte, nie zuruecklaufende Tatsache; ihr
    Nichtlesen ist UNBEKANNT, nie "nicht in Betrieb". Delta: NP-9 legt fest, woran BASE-100 den Betrieb erkennt (etwa
    eine Marke, die der Abschluss der Einrichtung von MOD-010 schreibt) und dass eine nicht lesbare Marke DB_UNKNOWN
    bzw. PLAN_UNKNOWN ergibt; Antwort auf ANF-PL-05 in _080 Abschnitt 5; PO-47/PO-50 und ein Test. Grenzen: Die
    Marke kann MOD-010 fuehren.
  Validierung: Test: Marke nicht lesbar -> AK-6 und AK-1 fuer USER PLAN_UNKNOWN (nicht "ja/NONE"); einmal gesetzt
    -> kein Weg zurueck zu den festen Antworten.
  Patch-Reife: patch-reif.

MINOR

F-G100-B-04  MINOR  Ebene E (auch A, H)  Plan-Pflicht wirkt heute nicht - nicht an jeder Stelle ausgewiesen
  Stelle: _010 DEC-PO-18 Folgen (Z.655-666), DEC-PO-11 a (Z.430-434), DEC-PO-14 Folgen (Z.537-540), Begriff
    PLAN-PFLICHT (Z.128-129); _070 HINWEIS (Z.405-409) und *4 (Z.89-91); INDEX Zusage (Z.196-198); PO-48. Richtig
    ausgewiesen nur in _050 "STAND HEUTE" (Z.277-279), OPEN-PO-07 und INDEX Z.207-209.
  Problem: DEC-PO-18 sagt "BIS DAHIN ... jeder USER ist nach dieser Regel eingeschraenkt", _070 "kommt kein Kunde
    der Rolle USER ins Internet", DEC-PO-11 a "Sonst ist er ohne Plan ohnehin eingeschraenkt". Nach heutigem Text
    beider Seiten (BASE-080_020 ohne Quelle und "KEINE WEITEREN QUELLEN" Z.121-123; BASE-010_050 ohne die Gruende;
    BASE-090_060 Z.267 ohne PLAN_REQUIRED) ist jeder USER ohne Plan im Internet, mit den Standards (2 Connections,
    100 GB je Connection, Deckel 200 GB). Die Entscheidung selbst verschweigt das.
  Warum relevant: Prueffrage B-3; Ebene E (zugesagte Wirkung ohne Durchsetzung); Betreiber: "von Anfang an".
  Fix-Intention: An jeder genannten Stelle ein STAND-Satz mit Verweis auf OPEN-PO-07 (bis ANF-PO-02 f, -04 g, -05 d
    wirkt die Regel nicht; was dann fuer USER gilt). INDEX-Zusage mit Vorbehalt.
  Validierung: Suche "Plan-Pflicht", "eingeschraenkt", "ins Internet": jede Wirkungsaussage traegt den Vorbehalt.
  Patch-Reife: patch-reif.

F-G100-B-05  MINOR  Ebene E (auch C)  Folgen der Plan-Pflicht ueber die Einschraenkung hinaus nicht ausgewiesen;
             Ende der Aussetzung ohne Vorschau
  Stelle: _010 DEC-PO-18 (Z.623-666); _050 PF-7 (Z.248-252); _080 ANF-PO-02 f (Z.176-184), ANF-PO-04 g (Z.232-242),
    ANF-PO-05 d; gegen MOD-010_010 DEC-PL-10 (ab Z.519), MOD-010_080 ANF-PL-02 b (Z.87-94), BASE-080_020 Z.675-677,
    743-748.
  Problem: (a) ANF-PO-02 f schlaegt die Finalisierung "wie bei RESTRICT_EXPIRY_PASSED" vor - DISABLED, nicht
    wiederherstellbar, sofortiger Widerruf (MOD-010: nach 30/90 Tagen). Ein USER ohne gueltigen Plan verliert danach
    seine Connections. DEC-PO-18 und PF-7 ("NUR DIESE EINE FOLGE") nennen nur die Einschraenkung; BM-0028 spricht von
    "quasi wie restricted". Die weitergehende Folge ist eine zulaessige Entscheidung des Autors (MOD-010 DEC-PL-10),
    in BASE-100 aber weder als Folge noch als Abweichung vom Wortlaut ausgewiesen. (b) Endet die Aussetzung (Eintrag
    PLAN_REQUIRED entfernt), werden alle USER ohne gueltigen Plan in einem Lauf eingeschraenkt; BASE-080 meldet nur
    (ALERT ab 100), bremst nicht. Vorher sichtbar ist die Zahl nur, wenn die Verwaltung AK-6 (ANF-PO-06 f) oder die
    Liste "ohne Plan" (MOD-010 LS-1) ansieht; keine Anforderung verlangt, dass das Entfernen des Eintrags die Zahl
    zeigt und bestaetigen laesst. U-3 greift erst bei der Finalisierung.
  Fix-Intention: (a) DEC-PO-18: Finalisierung als ausgewiesene Folge (Vorschlag; Owner BASE-010), PF-7 auf "Werte"
    begrenzen. (b) ANF-PO-04 g/-05 d: Entfernen von PLAN_REQUIRED nur mit Vorschau der Betroffenen nach AK-6 und
    Bestaetigung dieser Zahl (wie SK-8).
  Validierung: DEC-PO-18 nennt beide Folgen; Abnahmetest: Entfernen ohne bestaetigte Zahl wird abgelehnt.
  Patch-Reife: patch-reif mit Notes (Umsetzung bei BASE-080/BASE-090).

F-G100-B-06  MINOR  Ebene B (auch G)  PO-30/KQ-6/T-PO-30 widersprechen der Reihenfolge QA-1 bis QA-7
  Stelle: _050 KQ-6 (Z.144-147), QA-3/QA-6 (Z.126-132); _090 PO-30 (Z.171-173); _095 T-PO-30 (Z.265-268).
  Problem: "fuer JEDE Connection des Kunden ... dasselbe Paar". QA-3 steht vor QA-6: Eine Connection, die ihr eigenes
    L + ZC erreicht hat, erhaelt (L+ZC, V(c), CONNECTION). Im Regelfall des erreichten Deckels (N Connections je bei L)
    ist T-PO-30 nie erfuellt. Das Ergebnis "erschoepft" ist gleich; Invariante und Test beschreiben eine andere
    Wirklichkeit als die Regel.
  Fix-Intention: PO-30/KQ-6 auf "jede Connection gilt als erschoepft" fassen oder QA-3 als Ausnahme nennen; T-PO-30
    mit einer Connection nach QA-3 und einer nur ueber den Deckel.
  Validierung: T-PO-30 mit QA-1 bis QA-7 rechnerisch erfuellbar. Patch-Reife: patch-reif.

F-G100-B-07  MINOR  Ebene F (auch B)  AW kann den Wert "mit der Zielrolle" nicht liefern
  Stelle: _040 BP-2 (Z.156-159), ZL-4 (Z.103-107); _010 DEC-PO-14 (Z.525-528); gegen _030 Abschnitt 1 (Z.17-23),
    MOD-010_080 ANF-PL-05 b (Z.157-158), BASE-080_060 RC3 c vor d (Z.108-113).
  Problem: BA soll MA' mit der Zielrolle EINSCHLIESSLICH der Ausnahmen aufloesen, RC1 "vorher und nachher" zeigen.
    AW kennt nur Bezug CUSTOMER (gespeicherte Rolle) und ROLE (ohne Ausnahmen); die Rolle wird erst in RC3 d
    geschrieben. Bezug ROLE ergaebe genau, was DEC-PO-14 ausschliesst.
  Fix-Intention: AW um einen Bezug "Kunde mit angenommener Rolle" erweitern (Ausnahmen; Ebene PLAN nur bei Zielrolle
    USER mit laufendem Plan) und dabei ANF-PL-05 b (Plan ohne Kunde) beantworten.
  Validierung: _030 Abschnitt 1 nennt den Bezug; Test: Ausnahme 4, Zielrolle Standard 3, 4 aktive -> zugelassen.
  Patch-Reife: patch-reif.

F-G100-B-08  MINOR  Ebene C (Checkliste c)  Wiederherstellung einer Connection ohne Kunden ungeregelt
  Stelle: _040 Tabelle Abschnitt 3 (Z.89-90), ZL-5 (Z.108-113), BP-1 (Z.153-155), BZ-5; _080 ANF-PO-02 a (Z.158-162);
    gegen BASE-010_070 T-04/T-08 (Z.63, 99-102), BASE-010_050 DISABLE_ADMIN_MANUAL restorebar (Z.81).
  Problem: Eine vorbereitete Connection kann gesperrt (T-04) und wiederhergestellt (T-08) werden. ANF-PO-02 a
    verlangt fuer T-08 den Aufruf von BA; BA lehnt ohne Kunden ab (SUBJECT_UNKNOWN). ZL-5 nimmt nur die "Anlage OHNE
    Kunden" aus. Je nach Umsetzung scheitert die Wiederherstellung ohne Grund, oder T-08 ruft BA nicht.
  Fix-Intention: ZL-5 und ANF-PO-02 a: Wiederherstellung ohne Kunden ist keine Zulassung (ZR-5); BA nur mit Kunde.
  Validierung: Tabelle/ZL-5 decken beide Faelle; Fall in T-PO-22. Patch-Reife: patch-reif.

F-G100-B-09  MINOR  Ebene H (Checkliste c)  Anlage "fuer einen Kunden": falscher Verweis, keine Anforderung
  Stelle: _040 ZL-1 (Z.94 "BASE-010_070 Weg B"), ZR-6, RT-2; _095 T-PO-20 d, T-PO-22; gegen BASE-010_070 Abschnitt 4
    (Z.116-129), DOMAIN_MODEL 6.4 Weg "Fuer User" (Z.665-669).
  Problem: Weg B ist die Selbstbedienung des Kunden; den Weg "Fuer User" (Verwaltung legt fuer einen Kunden an,
    T-D003-06b) fuehrt BASE-010_070 nicht - Weg A erzeugt nur PREPROVISIONED. ANF-PO-02 verlangt ihn nicht
    ausdruecklich. ZR-6, RT-2, T-PO-20 d und T-PO-22 haengen an einem Weg, den kein Nachbar zusagt.
  Fix-Intention: Verweis in ZL-1 berichtigen; ANF-PO-02 um "Anlage durch die Verwaltung fuer einen Kunden, mit BA".
  Validierung: ZL-1 nennt den richtigen Weg; ANF-PO-02 enthaelt ihn. Patch-Reife: patch-reif.

F-G100-B-10  MINOR  Ebene F (auch D)  E-PO-02 und BZ-3 uebersehen Lueckensperren der sperrenden Zaehlung
  Stelle: _040 BP-3 (Z.160-162), BZ-3 (Z.177-183); _080 E-PO-02 (Z.334-335).
  Problem: BP-3 liest die Connection-Zeilen sperrend ueber customer_id. Unter REPEATABLE READ entstehen
    Lueckensperren bis zum naechsten Kunden im Index. Zwei Zulassungen fuer verschiedene Kunden in derselben Luecke
    (zwei Kunden ohne Connection; der Kunde mit der hoechsten customer_id und ein neuer) halten beide die
    Lueckensperre und blockieren sich beim Einfuegen: Verklemmung, Abbruch einer Transaktion. E-PO-02 ("nur Vorgaenge
    fuer DIESEN Kunden") und BZ-3 ("keinen Kreis") sagen mehr zu. (Annahme ueber InnoDB, Abschnitt 3.)
  Fix-Intention: READ COMMITTED fuer zulassende Transaktionen (deckt sich mit B-02) oder Wiederholung einer
    abgebrochenen Zulassung festlegen; E-PO-02 auf den Index von vpn_connections erweitern.
  Validierung: Test: CREATE fuer zwei Kunden ohne Connection gleichzeitig - beide gelingen (oder werden festgelegt
    wiederholt). Patch-Reife: patch-reif mit Notes.

F-G100-B-11  MINOR  Ebene B (auch C)  Zustaende und Fehlerfaelle der Nahtstelle zu MOD-010 nicht deckungsgleich
  Stelle: _050 PF-5 (Z.237-241), LM-1 bis LM-3 (Z.193-204); _010 ZUSTAND (Z.93-97); _095 T-PO-50 b, T-PO-33; gegen
    MOD-010_060 AU-4 (Z.32-40), LI-3, LI-5 (Z.108-118).
  Problem: (a) MOD-010: UNREADABLE -> DB_UNKNOWN; BASE-100 (PF-5, T-PO-50 b): Plan-Stand nicht lesbar ->
    PLAN_UNKNOWN. (b) MOD-010 LI-5 sagt, BASE-100 liefere fuer AK-1 keinen Wert, wenn MA oder A keinen Wert hat
    (Verweis LM-2); LM-1 bis LM-3 regeln das nicht, ebenso wenig "MA unbegrenzt -> nein"; T-PO-33 prueft es nicht.
  Warum relevant: Fuer den Bewerter beides UNBEKANNT - keine falsche Wirkung, aber ein Fehlerpfad von AK-1 steht nur
    auf der Gegenseite, und Meldung/Anzeige unterscheiden sich.
  Fix-Intention: Abbildung je Zustand der Plan-Auskunft einmal in NP-10 festlegen, AU-4 angleichen; LM um "MA nicht OK
    -> state von MA" und "MA unbegrenzt -> nein".
  Validierung: NP-10 = AU-4; T-PO-33 (e) MA MISSING bei laufendem Plan. Patch-Reife: patch-reif.

F-G100-B-12  MINOR  Ebene A (auch B)  Bedeutung von max_quota_bytes_per_period wechselt mit der Geltung des Plans
  Stelle: _050 KQ-1 (Z.35-37), NP-5 (Z.345-353); _070 "Bedeutung" (Z.62-65); gegen MOD-010_040 ZV-8 (Z.297-300).
  Problem: Ohne Plan und bei DEDICATED ist L das Volumen JE CONNECTION (Deckel N*L); bei SHARED derselbe Wert das
    Volumen ALLER Connections. Der Katalog beschreibt nur die erste Lesart. Eine Ausnahme bedeutet so je nach
    Geltung des laufenden Plans das N-fache oder das Einfache und kippt mit einer Anschlussbuchung anderer Geltung
    mitten in der Periode, ohne dass der Schreibkern es weiss. NP-5 sagt nicht, dass QA-1, QA-2, QA-2a auch bei
    SHARED vorangehen.
  Fix-Intention: Beide Lesarten in KQ-1/NP-5 und im Katalog; festlegen, ob eine Ausnahme der Geltung folgt; volle
    Reihenfolge fuer SHARED.
  Validierung: NP-5 nennt die Reihenfolge; T-PO-51 c um "L ohne Wert/unbegrenzt bei SHARED". Patch-Reife: patch-reif.

F-G100-B-13  MINOR  Ebene G  Tests decken Teile der Norm nicht oder nicht pruefbar
  Stelle: _095 T-PO-21 a (Z.199-201), T-PO-23 (Z.213-216), T-PO-33 (Z.284-290); _040 deny_reason (Z.138-139), BZ-6;
    _050 NP-6 a bis d.
  Problem: (a) T-PO-21 a: 3 aktive, 2 gesperrte, MA 3 - es scheitern Aktiv- UND Gesamt-Budget; erwartet wird
    BUDGET_TOTAL, BA legt keine Rangfolge der Gruende fest. (b) T-PO-23 ohne Claim gegen Rollenwechsel und ohne
    Zulassung gegen gleichzeitige Wertaenderung. (c) AK-1 mit laufendem Plan (NP-6 a-d: nur bei A > MA, genau A - MA,
    bestaendig) hat in BASE-100 weder Invariante noch Test, obwohl es einschraenkt. (d) BZ-6 (LIMIT_UNKNOWN gemeldet)
    ohne Test.
  Fix-Intention: Rangfolge der deny_reason festlegen oder T-PO-21 a auf 2 aktive + 3 gesperrte; Invariante und Test
    fuer NP-6 a-d; T-PO-23 und BZ-6 ergaenzen.
  Validierung: Jeder Fall hat ein eindeutiges Ergebnis. Patch-Reife: patch-reif.

F-G100-B-14  MINOR  Ebene B (auch H)  Invarianten ueberdehnt
  Stelle: _090 PO-18 (Z.105-108), PO-49 (Z.270-272); gegen _010 DEC-PO-12 (BA ist eine Auskunft), _040 BP-1, BZ-2,
    _050 PF-5, _095 T-PO-50 d.
  Problem: PO-18 "Eine Auskunft liest in EINEM Schnappschuss" trifft auch BA - deren Pruefung sperrt und darf gerade
    nicht aus einem frueheren Schnappschuss zaehlen (BZ-2). PO-49 "immer OK" widerspricht DB_UNKNOWN bei nicht
    lesbarer Datenbank.
  Fix-Intention: PO-18 auf die Auskuenfte ohne Vorhaben begrenzen, Pruefung BA eigens; PO-49 "bei lesbarer Datenbank".
  Validierung: Keine Invariante widerspricht BZ-2 oder PF-5. Patch-Reife: patch-reif.

F-G100-B-15  MINOR  Ebene B (Pattern-Check PATTERN-01)  Lese-/Schreibgrenzen unvollstaendig
  Stelle: _080 Abschnitt 4 (Z.97-121), Abschnitt 1 (Z.17-19); _050 NP-1 (Z.333-335); gegen REVIEW_STANDARD Z.419-431;
    MOD-010_INDEX Z.118.
  Problem: Paragraphen 1 bis 3 von PATTERN-01 sind da; Abschnitt 4 nennt nur eigene Objekte, in zwei Spalten. Es
    fehlen die fremden Tabellen, die BASE-100 liest und SPERRT (web_customers FOR UPDATE in BP-1, vpn_connections
    sperrend in BP-3, log_quota_period, die Tabellen von MOD-010 ueber die Plan-Auskunft), die Spalten TRIGGERT und
    NICHT SCHREIBT und die Owner/Runner-Markierung (R-15) - etwa policy_plan_values: Form hier, Tabelle "entsteht mit
    MOD-010" (NP-1), "gehoert BASE-100" (MOD-010_INDEX), geschrieben "auf Veranlassung von MOD-010".
  Fix-Intention: Abschnitt 4 nach PATTERN-01 vervollstaendigen; Schema-Owner von policy_plan_values eindeutig.
  Validierung: fuenf Spalten; jede in _040/_050 gelesene oder gesperrte fremde Tabelle steht darin.
  Patch-Reife: patch-reif.

F-G100-B-16  MINOR  Ebene H (auch B)  Uebergang bis zum Nachzug nicht je Anforderung festgelegt; Antworten und Stand
             unvollstaendig
  Stelle: _080 OPEN-PO-02 (Z.355-357), ANF-PO-07 STAND (Z.291-294), Abschnitt 5 (Z.124-139); INDEX Abschnitt 6
    (Z.202-209); gegen BASE-080_080 Abschnitt 6a (Z.749-790), MOD-010_080 ANF-PL-05 (Z.150-164), BASE-090_060 Z.267,
    279-283.
  Problem: (a) Keine Tabelle "was gilt, solange eine Anforderung offen ist" (Arten V/R/L wie BASE-080_080 6a).
    OPEN-PO-02 "Bis dahin gilt ... dieses Modul" ist keine Wirkung: Technisch gelten bis dahin vpn_vip_/
    vpn_moderator_max_connections (UEBERGANG, Ebene CUSTOMER), RC1/RC3 c "Budget der Zielrolle (BASE-010)",
    web_customers.plan_id. Reihenfolge fehlt: Fuehrt BASE-080 die Quelle aus ANF-PO-04 g ein, bevor BASE-090
    PLAN_REQUIRED aufnimmt (ANF-PO-05 d), kann der Betreiber nicht aussetzen - alle USER waeren eingeschraenkt; beide
    muessen zusammen in Betrieb gehen. (b) INDEX Abschnitt 6 nennt PO-51/PO-52 nicht (haengen an MOD-010 PA-5 und
    ANF-PO-03 e). (c) _080 Abschnitt 5 beantwortet ANF-PL-05 nicht (b Vorschau eines Plans; d siehe B-03). (d) STAND
    "die Dateien mit Tabellen und Ablaeufen stehen aus" ist veraltet: MOD-010_030, _040, _060 liegen vor und werden in
    _050 zitiert (PA-1, PA-2, PA-5).
  Fix-Intention: Uebergangstabelle je ANF-PO mit HEUTE/FOLGE/Art; gemeinsame Inbetriebnahme von ANF-PO-04 g und
    -05 d als Voraussetzung; INDEX-Liste und Abschnitt 5 ergaenzen; STAND berichtigen.
  Validierung: Jede ANF-PO hat einen Eintrag; Suche "ANF-PL-05" in _080 trifft. Patch-Reife: patch-reif.

F-G100-B-17  MINOR  Ebene C (Checkliste a)  Grenzzeitpunkte und Vollstaendigkeit des Zuruecksetzens
  Stelle: _040 RT-1/RT-3 (Z.203-215); _050 U (Z.65-68), KQ-3a (Z.74-82); _080 ANF-PO-03 e (Z.199-212); gegen
    BASE-070_050 SV-6/SV-6b (Z.414-507), log_quota_period (Z.518-534).
  Problem: (a) "in den letzten 3.600 Sekunden": ob eine Anlage genau 3.600 s zuvor zaehlt, ist offen (T-PO-26 weicht
    mit 61 Minuten aus). (b) "NACH dem letzten Zuruecksetzen abgeschlossen": > oder >= bei Sekundenaufloesung offen.
    (c) Hat der Kunde beim Zuruecksetzen keine Zeile mehr in vpn_connections, entsteht kein Eintrag und kein
    abfragbarer Zeitpunkt; die Abschlusszeilen seiner geloeschten Connections zaehlen weiter. (d) ANF-PO-03 e sagt
    nicht, wie die neue Art zur Regel "hoechste Folgenummer gilt" und zur Summe S von SV-6b steht, und verlangt keine
    Unteilbarkeit gegen Buchung (B-3) und Periodenwechsel (SV-6); Connections noch in der alten Periode bleiben
    unberuehrt.
  Fix-Intention: Grenzen festlegen; Zeitpunkt des Zuruecksetzens je Kunde unabhaengig von vorhandenen Zeilen
    speichern; Folgenummer/SV-6b/Sperrdisziplin in ANF-PO-03 e.
  Validierung: Grenzfalltests; T-PO-52 "keine Connection mehr vorhanden". Patch-Reife: patch-reif.

NICE

F-G100-B-18  NICE  Ebene D  QA-2a macht mehr unbekannt als noetig
  Stelle: _050 QA-2a, KQ-8 (Z.125, 155-160).
  Problem: Ist V(c) < L und U < N*L, steht "nicht erschoepft" fest, gleich wie gross das Zusatzvolumen ist. QA-2a
    liefert trotzdem PLAN_UNKNOWN: Faellt die Tabelle des Zusatzvolumens etwa am Monatswechsel aus, bleiben
    Kontingent-Einschraenkungen von USERN mit Plan stehen (BASE-080 Z-1 c), obwohl ihr Ende feststeht.
  Fix-Intention: QA-2a nur dort anwenden, wo das Ergebnis vom Zusatzvolumen abhaengt (V >= L bzw. U >= N*L).
  Validierung: Test: Zusatzvolumen nicht lesbar, V = 0 -> OK, nicht erschoepft. Patch-Reife: patch-reif.

F-G100-B-19  NICE  Ebene E  Notwert des Puffers ist der Vorschlag, nicht der strenge Wert
  Stelle: _040 BU-4 (Z.66-70); _010 DEC-PO-05, DEC-PO-15 (Eigentuemer jetzt BASE-100); BASE-090_060 Z.279-280 (HC 2).
  Problem: Ist die Zeile des Puffers ungueltig, gilt 2. Hat der Betreiber 0 gesetzt, erlaubt die Stoerung zwei
    gesperrte Connections mehr - ein kleines Recht aus Unwissen. Ausgewiesen, aber als Eigentuemer koennte BASE-100
    den Notwert 0 verlangen oder BU-3 anwenden.
  Fix-Intention: ANF-PO-05 b um den Notwert ergaenzen oder die Wahl von 2 begruenden.
  Validierung: ANF-PO-05 b nennt den Notwert. Patch-Reife: patch-reif.

6. ABDECKUNG

Pruefebenen (je eine Zeile):
  A Form/Terminologie: Begriffe _010 Abschnitt 3 gegen _040/_050/_080, Zustandsnamen gegen MOD-010_060 -> B-11, B-12,
    B-16 d.
  B Interne Konsistenz: DEC-PO-09..12, 16..18 gegen Detail, PO-20..34/48..52 und Tests -> B-01, B-06, B-14, B-15.
  C Logik/Flows: QA-Kette fuer alle Kombinationen, BA je Vorhaben, AK-1/AK-6 je Plan-Stand -> B-03, B-08, B-11, B-17.
  D Randfaelle/Recovery: Gleichzeitigkeit, Stoerung der Plan-Daten, Periodenwechsel, Loeschung -> B-02, B-10, B-18.
  E Security/Isolation: SZ-2/SZ-3 je Auskunft, fail-closed, Ausweis der Plan-Pflicht -> B-03, B-04, B-05, B-19.
  F Implementierungsnaehe: Sperren/Isolation in MariaDB, Abfragezahl, Zahlenbereich -> B-02, B-07, B-10; KQ-5 traegt.
  G Tests/DoD: T-PO-20..34, 48..52 einzeln gegen ihre Invariante -> B-06, B-13.
  H Propagation: Konzept-Tracing "nimmt nichts weg", "Plan-Pflicht", "in Betrieb", "festgeschriebene Daten",
    "Weg B" ueber Modul und Nachbarn -> B-01, B-04, B-09, B-16.

Checkliste:
  a Grenzen: >= bei ERSCHOEPFT/QA-3/QA-6 definiert; Ratenfenster und Zeitpunkt des Zuruecksetzens offen -> B-17.
  b Dualstack: Mein Teil nennt keine Adressfelder (nur "Adressplatz" in ZL-1, neutral) - kein Befund.
  c Cross-File-Transition: T-01, T-02..T-09 gegen BASE-010_070 Z.55-108 geprueft, stimmen; Weg-Verweis -> B-09,
    Wiederherstellung ohne Kunden -> B-08.
  d Terminologie: Zustaende PLAN_UNKNOWN/DB_UNKNOWN, Bedeutung von L -> B-11, B-12.
  e Top-Level vs Detail: INDEX-Zusagen "nimmt nichts weg" und "ohne gueltigen Plan kein Internet" -> B-01, B-04.
  f Diagramm: keines in meinem Teil - entfaellt.
  g Tunnelneutralitaet: durchgehend neutral - kein Befund.
  h Testanzahl: 52 verschiedene T-PO gezaehlt (Suche), gleich INDEX "T-PO-01..T-PO-52"; Changelog nicht gelesen.
  i Invarianten-Referenzen: T-PO-20..34 und 48..52 nennen die richtige PO-Nummer (T-PO-52 zusaetzlich PO-29) - stimmt.
  j Offline/Cleanup: BASE-100 haelt keinen Laufzeitzustand; Widerruf beendet Zaehlung und Ueberbelegung (ZR-4,
    UE-6); Luecke physischer Loeschung ausgewiesen (_050 Z.87-96) - kein Befund.
Pattern-Check PATTERN-01: _080 Abschnitte 1, 2, 3 erfuellen Paragraph 1-3; Abschnitt 4 unvollstaendig -> B-15.

GEZIELTE PRUEFFRAGEN
B-1 Verbindungsbudget:
  - Zaehlung je Zustand: ACTIVE und RESTRICTED (jeder Grund, auch Pause und Plan-Pflicht) aktiv+gesamt; DISABLED im
    Restore-Fenster bzw. bis zum Widerruf nur gesamt; widerrufen (Tombstone, Quarantaene) nichts; ohne Kunden nichts.
    Deckungsgleich mit D003-E06 (Z.209-227) und INV-63 (BASE-010_090 Z.190-195). Kein Befund.
  - Zulassungen: alle vier pruefen unter Kundensperre in ihrer Transaktion (BP-1, ANF-PO-02 a). Luecken: Anlage
    "fuer einen Kunden" (B-09), Wiederherstellung ohne Kunden (B-08), Zielrolle in AW (B-07).
  - Gleichzeitig: zwei Anlagen - Zaehlung traegt (BZ-1/BZ-2), Werte nicht (B-02), Lueckensperren (B-10). Claim und
    Rollenwechsel - RC3 a/b (BASE-080_060 Z.94-107) serialisieren an der Kundenzeile und brechen bei geaenderter
    Menge ab; traegt bis auf die Lesesicht. Budgetpruefung und Buchungskern - dieselbe Sperre, im Claim dieselbe
    Transaktion; der Kern sperrt keine Connection; kein Kreis gefunden. Gutschrift vor der Budgetpruefung: Buchen
    darf sie; dass BA mit dem neuen Plan rechnet, ist nicht gesichert -> B-02 b.
  - Ueberbelegung: Entstehung und Folgen, Widerspruch zu AK-1 und Deckel, DEC-PL-15 -> B-01.
  - Rate als einzige Bremse ohne Deckel: ehrlich ausgewiesen (_050 Z.177-184; FV-5 a); heute wirkungslos
    (Selbstbedienung fehlt, OPEN-PO-04). Kein Befund.
  - ZL-7: CREATE/CLAIM brauchen MA, MG (+MR beim Kunden), RESTORE nur MA, ROLE_CHANGE MA', MG' - durchgehalten;
    Puffer mit Notwert -> B-19.
B-2 Kontingent/AK-2: QA-Kette fuer L/N je ohne Wert, unbegrenzt, endlich gerechnet: L ohne Wert -> state L (auch ohne
  Kunden); L unbegrenzt -> OK unbegrenzt; Zusatzvolumen nicht lesbar (nur Kunde mit laufendem Plan) -> PLAN_UNKNOWN
  (B-18); V >= L+ZC -> erschoepft auch bei N ohne Wert (KQ-8); ohne Kunden oder N unbegrenzt -> je Connection ohne
  Deckel; N ohne Wert -> state N; sonst Deckel bzw. je Connection. SHARED: Reihenfolge davor ungesagt (B-12). VIP,
  MODERATOR, ADMIN: Z = 0 ohne Lesen; ADMIN nie eingeschraenkt (BASE-080_020 Z.132). Zusatzvolumen einer Connection
  zugeordnet: hebt ihr Limit und den Deckel; nicht zugeordnet: nur Deckel/geteiltes Limit. Nach Zuruecksetzen: V und U
  ab dem Zeitpunkt (Luecken B-17). Geloeschte Connection: widerrufen -> erste Summe; physisch -> nur ueber
  Abschlusszeile, Luecke bis ANF-PO-03 b ehrlich ausgewiesen. Periodenwechsel: U(k, P(c)) je Connection mit eigener
  Periode; bereits gewechselte sehen P2, noch nicht gewechselte P1 mit vollem Verbrauch (erste Summe plus
  Abschlusszeilen; "nicht mehr vorkommt" verhindert Doppelzaehlung) - eindeutig, kein Befund. "Erschoepft" haengt
  nicht von der Abfragereihenfolge ab; nur das gelieferte Paar (B-06). Umgehung des Deckels: Loeschen/Neuanlegen nein
  (ausser physischer Loeschung bis ANF-PO-03 b), Zuordnen von Zusatzvolumen nein (ZC ist Teil von ZK),
  Geltungswechsel nein (U zaehlt alles; Bedeutungswechsel von L -> B-12), Zuruecksetzen nur durch ADMIN (gewollt;
  Luecke B-17 c). U gegen BASE-070 heute: quota_used, log_quota_period mit customer_id-Snapshot, seq "hoechste gilt",
  entry_kind CLOSE/CORRECTION - deckungsgleich; Index (ANF-PO-03 c) und Zuruecksetzen fehlen dort (BASE-070_050
  Z.79-82) und sind angefordert; im INDEX Abschnitt 6 fehlt PO-52 (B-16 b). KQ-5: 1.000 x 10^15 + 10^15 < 2^63 -
  traegt. KQ-9 verweist auf Q-1 bis Q-3 - traegt. KQ-10: feste Abfragezahl auch mit Plan-Auskunft und
  Zuruecksetz-Zeitpunkt; Leistung ungemessen (E-PO-04, ausgewiesen).
B-3 Plan-Limit, Plan-Pflicht, Nahtstelle: Je Plan-Stand - NIE GEBUCHT: AW ohne Ebene PLAN, AK-1 nein, AK-2 ohne Plan
  mit Z = 0, AK-6 ja/NONE; LAUFEND (auch vorlaeufig, AU-5): Plan-Werte, AK-1 nach LI-1..LI-5, AK-2 nach PA-3/PA-5,
  AK-6 nein; ABGELAUFEN: wie nie gebucht, AK-6 ja/EXPIRED mit Ende; NICHT BESTIMMBAR: AW PLAN_UNKNOWN (ausser
  Ausnahme, AB-1), AK-1/AK-6 PLAN_UNKNOWN, AK-2 PLAN_UNKNOWN ausser L unbegrenzt; NICHT LESBAR: Abbildung uneinig
  (B-11); MOD-010 NICHT IN BETRIEB: feste Antworten, deckungsgleich mit MOD-010_060 Abschnitt 6, Erkennung undefiniert
  (B-03). Bewerter heute: AK-1/AK-2 als Quellen vorhanden, AK-6 nicht -> keine Wirkung (B-04). NP-1..NP-11 gegen
  MOD-010_060 Name fuer Name: NP-4/PA-1, NP-5/PA-3, NP-6/LI (Abweichung LI-5, B-11), NP-10/PA-2 (LAUFEND/OHNE PLAN/
  ABGELAUFEN = RUNNING/NONE/EXPIRED), NP-11/PA-5 und ZV-6, NP-7/RS-5, NP-2/BK-6 stimmen; Lesesicht nicht (B-02 b).
  "Wen es nie trifft" ist in LM-1, PF-4 und NP-11/PA-5 gleich gefasst, auch ohne Kunden (Formfehler PO-49 -> B-14).
  Plan-Pflicht ohne Schalter: Ausweis B-04; Ende der Aussetzung und Finalisierung B-05; Reihenfolge der Nachzuege
  B-16 a. Die Aussetzung beim Bewerter als einziger Eingriff ist im Register (BM-0028, Auslegung) dem Betreiber
  genannt - kein Befund. Massenschutz: Einschraenkungen nur gemeldet, Finalisierungen ab 25 je Lauf angehalten.
B-4 Owner-Grenzen: ANF-PO-01 Stand stimmt (BASE-000_010 Z.57; BASE-000_020 Z.36), Registry nur teilweise
  nachgelesen. ANF-PO-02 a, b, c (kein Anlage-Ereignis), e (INV-64 Z.201-208), f (Gruende fehlen), g (plan_id) - Stand
  stimmt; fehlt B-08, B-09. ANF-PO-03 b (Wege R2/W3 existieren), c (Indizes), e - Stand stimmt; unvollstaendig B-17.
  ANF-PO-04 a, d, g - Stand stimmt (BASE-080_020 Z.95-103, BASE-080_060 Z.86-111); fehlt Vorschau (B-05). ANF-PO-05 -
  Stand stimmt (BASE-090_060 Z.267, 279-283); policy_check_interval_seconds nicht geprueft. ANF-PO-07 STAND veraltet
  (B-16 d). ANF-PO-06, -08 bis -13: Nachbarn ungeschrieben bzw. nicht gelesen - inhaltlich umsetzbar, nicht
  verifiziert. Uebergangstabelle fehlt (B-16 a). Leistung ohne Anforderung: Weg "fuer einen Kunden" (B-09).
  Antworten AN BASE-100: ANF-PA-02, ANF-PA-01 m, ANF-SC-12, ANF-ST-11 beantwortet und deckungsgleich (BASE-080_080
  Z.405-418; BASE-070_080 Z.371-373); ANF-PL-05 unbeantwortet (B-03, B-16 c). Annahmen: E-PO-01 richtig fuer
  sperrende Lesungen, traegt die Werte nicht (B-02); E-PO-02 zu eng (B-10); E-PO-03 traegt (SUM liefert DECIMAL);
  E-PO-04 ungemessen, ausgewiesen; E-PO-05 traegt. Verbleib DOMAIN_MODEL 6.4-6.8 und D003-E01..E08, R-01..R-04,
  T-D003 (Abschnitt 9; _095 Z.29-44) vollstaendig und richtig; D003 Abschnitt 4 ist eine Arbeitsanweisung - kein Befund.
B-5 Invarianten/Tests: alle 52 Invarianten gelesen; widerspruechlich oder ungedeckt: PO-27 (B-01), PO-30 (B-06),
  PO-18, PO-49 (B-14), PO-47/PO-50 an undefiniertem Begriff (B-03). Tests: B-06, B-13. Regeln ohne Invariante/Test mit
  Wirkung auf Rechte: NP-6 a-d, BZ-6 (B-13), ZL-6 (Folge in B-01). INDEX: Belegstand ehrlich (nichts ausgefuehrt,
  Annahmen offen); Zusagen B-01, B-04; Abhaengigkeiten B-16 b.

BESONDERER BLICK
  (1) Kein Recht/keine Einschraenkung aus Unwissen: je Auskunft BA, AK-1, AK-2, AK-6 gegen fehlend, ungueltig, nicht
      lesbar, widerspruechlich, halb eingerichtet geprueft. Mehr als eingetragen: B-02 a (veralteter Wert), B-19
      (Puffer). Einschraenkung ohne Grund: B-03 (Erkennung MOD-010), B-08 (Wiederherstellung ohne Kunden), B-18
      (Einschraenkung bleibt). Halb eingerichtet (EB-1): keine Zulassung, Bewertung unbekannt - traegt.
  (2) Gleichzeitigkeit: B-02, B-10; Claim/Rollenwechsel und Buchungskern ohne Kreis.
  (3) Masse: B-01 (Senken des USER-Standards; Senken von MA ueber den Deckel - die Vorschau zaehlt es, die Entscheidung
      leugnet es), B-03 (Fehlerkennung trifft alle USER), B-05 (Ende der Aussetzung ohne Vorschau).

FREIRAUM
  - DEC-PO-11 koppelt das Kontingent an max_active_connections: Jede Aenderung des Verbindungsbudgets ist zugleich eine
    Kontingentaenderung. _070 sagt es in der Bedeutung des Keys, DEC-PO-07/-10/-11 nicht (in B-01 aufgenommen).
  - Zur Weitergabe, ausserhalb meines Teils: Ein erschoepftes Kontingent finalisiert nach dem Fenster zu
    DISABLE_QUOTA_TIMEOUT (nicht wiederherstellbar, sofortiger Widerruf; BASE-010_050). Mit dem Deckel trifft das ALLE
    Connections eines Kunden zugleich, wenn er frueh im Monat erschoepft ist und das Fenster kuerzer als der Rest des
    Monats ist. Ob ein Monatskontingent zum Verlust der Connections fuehren soll, sollte beim Owner (BASE-010/BASE-080)
    entschieden und hier als Folge genannt werden.
  - Es fehlt eine Uebersicht der drei Schalterstellungen (MOD-010 in Betrieb ja/nein, PLAN_REQUIRED ausgesetzt ja/nein,
    Nachzug BASE-080/BASE-010 ja/nein) mit der Antwort "wer kommt ins Internet, mit welchen Werten". Sie haette B-03,
    B-04 und B-16 a sichtbar gemacht.
  - Aufbau: _050 traegt drei Auskuenfte und die Nahtstelle; lesbar, aber die Regeln fuer SHARED stehen getrennt von
    QA-1..QA-7 (B-12).
  - DEC-PO-09 (Pause zaehlt aktiv) ist sauber begruendet und als Anpassung ausgewiesen.

7. URTEIL ZUM BEFUND DES REGISTERS
BF-0065-G100: TEILWEISE. Das Modul liegt vor (11 Dateien; mein Teil _040, _050, _080 vollstaendig gelesen) und
deckt Verbindungsbudget, Kontingent, Plan-Limit, Plan-Pflicht und Owner-Grenzen inhaltlich ab. Es traegt in meinem
Teil noch nicht: drei MAJOR (B-01 Widerspruch DEC-PO-10/AK-1/Deckel, B-02 Lesesicht der Pruefung BA, B-03
undefinierter Uebergang "MOD-010 in Betrieb") sind patch-blockierend.

8. PATCH-REIFE-STATUS (Teil B)
nicht patch-reif. Blockierend: B-01, B-02, B-03. Nachrangig: B-04 bis B-19. Einzeldatei: _040 und _050 nicht
patch-reif; _080 patch-reif mit Notes (B-15, B-16). Paket/Cross-File: MOD-010_060 (AU-1, AU-4, LI-5), MOD-010_030
GU-2 und MOD-010_010 DEC-PL-15 muessen mit B-01, B-02, B-11 mitgezogen werden.

9. KURZFASSUNG
Zaehlregel, Deckel, Zusatzvolumen und die "wen es nie trifft"-Regeln sind in Teil B konsistent und quellentreu. Drei
MAJOR: Ein gesenkter Wert nimmt bei Kunden mit Plan (AK-1) und ueber den Kundendeckel sehr wohl weg, bis zum
unumkehrbaren Widerruf; die Pruefung BA hat keine festgelegte Lesesicht, sodass sie veraltete Werte nutzen und die
eben eingeloeste Gutschrift nicht sehen kann; und der Uebergang "MOD-010 in Betrieb" ist undefiniert, obwohl an ihm
"unbekannt" in "kein Plan - einschraenken" fuer alle USER kippt. Dazu 14 MINOR (u. a. Ausweis der heute nicht
durchgesetzten Plan-Pflicht, Uebergangstabelle, Nahtstellenzustaende, Tests) und 2 NICE.
