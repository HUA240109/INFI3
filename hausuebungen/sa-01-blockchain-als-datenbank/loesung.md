# SA-01: Blockchain als Datenbank — Lösung

**Name:** ____________________ **Klasse:** __________

---

## Beispiel 1: Eine Kette Block für Block prüfen

### a) Defekter Block und Prüfregel

Defekt ist **Block 3**. Sein `prev_hash` lautet `0001b6…` und verweist damit auf
Block 1. Der unmittelbare Vorgänger von Block 3 ist aber Block 2 mit dem Hash
`0006a0…`. Block 3 überspringt also Block 2 und hängt fälschlich an Block 1.

**Prüfregel:** Der `prev_hash` jedes Blocks muss exakt mit dem `hash` des
unmittelbar davorliegenden Blocks übereinstimmen; für den Genesis-Block 0 gilt
der Genesis-Hash `000…000`.

Das erkennt man ohne Kryptografie-Kenntnisse, weil man die Hex-Strings einfach
Zeichen für Zeichen vergleichen kann: `0001b6…` (Block 3) ist nicht gleich
`0006a0…` (Hash von Block 2). Die Kette ist an dieser Stelle unterbrochen.

### b) Korrektur von Block 3 und Abhängigkeitskette

Der `prev_hash` von Block 3 muss auf den Hash von Block 2, also auf `0006a0…`,
geändert werden. Danach müssen **zwei weitere Felder** neu berechnet werden:

1. **`nonce`** — der `prev_hash` ist Teil des Block-Headers. Mit dem neuen Header
   ist der alte Hash `000d45…` ungültig; die Nonce muss so lange verändert
   werden, bis der neue Hash wieder die geforderte Anzahl führender Hex-Nullen
   hat (Proof of Work).
2. **`hash`** — der Block-Hash wird aus `idx`, `zeit`, `prev_hash`,
   `merkle_root` und `nonce` gebildet und ändert sich daher mit der neuen Nonce.

Die **Merkle-Wurzel** bleibt unverändert, weil sie nur aus den
Transaktions-Hashes des Blocks gebildet wird und nicht aus dem `prev_hash`.

**Abhängigkeitskette als Pfeile:**

```text
Transaktionen (tx)
        │  Hash je Transaktion
        ▼
   Tx-Hashes ──► Merkle-Wurzel
                        │
                        ▼
Block-Header: idx, zeit, prev_hash, merkle_root, nonce
                        │
                        ▼
                    Block-Hash
                        │
                        ▼
              prev_hash des Folgeblocks
                        │
                        ▼
                  Block-Hash des Folgeblocks …
```

Auf die Tabelle bezogen:

```text
Block 0 (hash 000945…)
        │  prev_hash
        ▼
Block 1 (hash 0001b6…)
        │  prev_hash
        ▼
Block 2 (hash 0006a0…)
        │  prev_hash
        ▼
Block 3 (hash 000d45…)

Falsch: Block 3.prev_hash = 0001b6…  ✗   (zeigt auf Block 1)
Richtig: Block 3.prev_hash = 0006a0… ✓  (zeigt auf Block 2)
```

**Warum daraus ein Folgefehler entsteht:** Wird Block 3 neu gemint, ändert sich
sein Hash. Dieser neue Hash ist der `prev_hash` des **nächsten** Blocks. Dessen
gespeicherter `prev_hash` zeigt aber noch auf den alten Hash von Block 3 und
passt deshalb nicht mehr. Dasselbe gilt für alle weiteren Blöcke: Die Änderung
setzt sich wie eine Lawine durch die ganze Kette fort.

> **Hinweis zur Formulierung:** Streng genommen bleibt Block 2 gültig, denn er
> liegt **vor** Block 3 und hängt nicht von dessen Hash ab. Die Aussage „auch
> Block 2 passt nicht mehr“ ist für den **Folgeblock** von Block 3 richtig (in
> der Tabelle wäre das ein Block 4, der nicht vorkommt). Im Demo-Beispiel ist
> der Folgeblock von Block 1 der Block 2 — dort sieht man genau diesen Effekt.
> Gemeint ist die Abhängigkeit „geänderter Block ⇒ alle nachfolgenden Blöcke
> werden ungültig“.

### c) Warum ein `UPDATE` auf `betrag` nie lokal bleibt

Ein `UPDATE` auf `betrag` in `tx` ändert eine Zeile. Diese Zeile geht über ihren
Transaktions-Hash in die **Merkle-Wurzel** des Blocks ein. Ändert sich der
Betrag, ändert sich der Transaktions-Hash und damit die Merkle-Wurzel. Die
Merkle-Wurzel steht im Block-Header und bestimmt den **Block-Hash** mit, sodass
der gespeicherte Hash nicht mehr zur gespeicherten Nonce und zum Header passt.
Um den Block wieder gültig zu machen, muss die **Nonce neu gemint** und der
**Hash neu berechnet** werden. Dieser neue Hash wird als `prev_hash` von allen
Folgeblöcken referenziert, also werden auch diese ungültig und müssen neu
berechnet werden. Deshalb bleibt das `UPDATE` nie eine lokale Angelegenheit,
sondern erfasst den gesamten Rest der Kette.

In einer relationalen Tabelle betrifft ein `UPDATE` dagegen genau die eine Zeile;
in der Blockchain ist die Zeile kryptografisch in den Block und der Block in die
gesamte Kette eingebunden.

**Beleg aus dem Beispielprojekt** (`deno task demo`):

```text
1) Drei Blöcke anlegen (Schwierigkeit 3 → 3 Hex-Nullen)

  Block 0: nonce=10432 hash=000932c37d53…  (1 Tx)
  Block 1: nonce=  259 hash=000c1457742e…  (2 Tx)
  Block 2: nonce=  385 hash=0006112eb60a…  (3 Tx)

2) Prüfung der unveränderten Kette
   ok=true · Blöcke=3 · Fehler=0

3) Angriff: Betrag in Block 1 von 30 auf 9999 ändern
   ok=false
   · Block 1: merkle_root passt nicht zu den Transaktionen

4) Reparaturversuch: Block 1 neu minen (Angreifer mit Rechenleistung)
   Block 1 neu: nonce=5295 hash=000655c42d51…
   ok=false
   · Block 2: prev_hash verweist nicht auf Block 1

5) Fazit: Reparatur kostet Block 1 UND alle Folgeblöcke.
   Genau das ist der Preis, den ein Angreifer zahlen muss.
```

Die Ausgabe bestätigt 1c: Der geänderte Betrag bricht zuerst die Merkle-Wurzel
des Blocks; selbst nach dem Neu-Minen des Blocks scheitert die Prüfung am
Folgeblock, weil dessen `prev_hash` noch auf den alten Hash zeigt.

---

## Beispiel 2: Selbsttest im WÜ-Format

**Angekreuzt sind A und C.**

| # | Aussage | Urteil | Begründung |
| - | ------- | ------ | ---------- |
| A | Eine Blockchain ist eine append-only Datenbank: Zeilen werden angehängt, nicht geändert. | **richtig** | Die Kette wächst durch neue Blöcke; ein legitimes `UPDATE` oder `DELETE` gibt es nicht, nur das Anhängen neuer Transaktionen. Korrekturen erfolgen als Gegenbuchung. |
| B | Ein Block-Hash sichert die Transaktionsdaten, weil im Hash die Beträge im Klartext stehen. | **falsch** | Im Hash stehen keine Beträge im Klartext, sondern eine Prüfsumme über den Block-Header. Der Hash ist eine Prüfsumme, kein Datenspeicher. |
| C | Die Merkle-Wurzel eines Blocks ändert sich, sobald ein einziger Betrag im Block geändert wird. | **richtig** | Die Wurzel wird aus allen Transaktions-Hashes gebildet. Ein geänderter Betrag ändert sein Blatt und damit die Wurzel. |
| D | Ein 51-%-Angreifer muss nur einen Block neu minen, danach ist die Kette wieder gültig. | **falsch** | Der Folgeblock verweist auf den alten Hash. Wer einen Block ändert, muss ihn **und alle folgenden** neu minen — und dabei gegen die längste Kette der ehrlichen Mehrheit antreten. |

---

## Beispiel 3: Transfer — Blockchain oder relationale Datenbank?

### a) Entscheidung für beide Fälle

**Sportverein: relationale Datenbank.**

Kriterien:

- **Schreibrechte:** Ein Büro und eine Steuerberaterin verwalten die Daten
  zentral. Es gibt eine klar vertrauenswürdige Instanz; ein verteilter Konsens
  zwischen misstrauischen Parteien ist nicht nötig.
- **Löschpflicht und Korrekturen:** Mitgliedsdaten, Bankverbindungen und
  Anwesenheiten müssen geändert, korrigiert und gelöscht werden können (z. B.
  bei Austritt oder DSGVO-Löschanspruch). Eine unveränderliche Kette wäre hier
  ein Konstruktionsproblem.
- **Datenmenge und Auswertungen:** 4.000 Mitglieder mit überschaubarem
  Schreibvolumen und vielen Abfragen (Beiträge, offene Zahlungen, Berichte) sind
  ein klassischer Fall für eine relationale Datenbank mit Transaktionen,
  Constraints und Reporting.

Eine Blockchain würde hier langsam, teuer und unpraktisch, ohne ein echtes
Vertrauensproblem zu lösen.

**Logistikverband: Blockchain, sinnvollerweise als permissioned Consortium-
Blockchain.**

Kriterien:

- **Konfliktparteien:** 40 Speditionen, die einander nicht trauen. Es gibt keine
  neutrale zentrale Instanz, der alle vertrauen; genau dafür ist eine Blockchain
  mit gemeinsamem Konsens gedacht.
- **Schreibrechte:** Jede Spedition schreibt ihre eigenen Übergabe- und
  Temperaturdaten. Die Schreibberechtigung ist auf bekannte Teilnehmer
  beschränkt (permissioned), nicht öffentlich.
- **Nachweis und Unveränderlichkeit:** Die lückenlose Kühlkette soll später
  nachprüfbar sein; ein append-only Audit-Trail mit Hash-Verkettung macht
  nachträgliche Manipulationen erkennbar.
- **Datenmenge:** Rohmesswerte können groß sein. Deshalb speichert man die
  Messreihen off-chain und verankert nur Hashes bzw. Merkle-Wurzeln on-chain.

### b) „Temperaturmessungen direkt on-chain“ — Kernproblem und Alternative

**Kernproblem: das Oracle-Problem bzw. die Herkunft der Daten.** Eine
Blockchain kann garantieren, dass ein einmal geschriebener Wert nachträglich
nicht mehr verändert wird. Sie kann aber nicht garantieren, dass der Wert an der
Quelle korrekt war. Ein manipulierter, falsch kalibrierter oder falsch
angeschlossener Sensor — oder ein Mensch, der einen Wert eingibt — schreibt eine
falsche Temperatur unveränderlich in die Kette. Es gilt „garbage in, garbage
out“: Die Unveränderlichkeit macht eine falsche Messung nicht wahr, sondern nur
unveränderlich falsch.

**Alternative:** Die Temperaturmessungen off-chain in einer Datenbank speichern
und regelmäßig ihren **Hash bzw. eine Merkle-Wurzel** on-chain verankern
(Anchoring/Notarisierung). Zusätzlich sollten die Messgeräte ihre Werte
digital signieren (Geräte- oder Gateway-Signatur), kalibriert und möglichst
manipulationsgeschützt sein. So nutzt man die Unveränderlichkeit der Kette für
den Nachweis, ohne die Rohdaten on-chain zu legen, und kann die off-chain
gespeicherten Messreihen jederzeit gegen den on-chain verankerten Hash prüfen.

### c) 30 % Rechenleistung und sechs Bestätigungen

Bei **30 %** der Rechenleistung ist der Angreifer deutlich schwächer als die
ehrliche Mehrheit mit 70 %. Um eine bereits bestätigte Transaktion rückgängig
zu machen, müsste er ab dem Block vor dieser Transaktion eine konkurrierende
Kette aufbauen, die länger wird als die ehrliche Kette. Mit 30 % wächst seine
Kette im Erwartungswert langsamer als die ehrliche Kette. Die Wahrscheinlichkeit,
nach sechs Bestätigungen noch aufzuholen, sinkt mit jeder Bestätigung
exponentiell und ist praktisch vernachlässigbar. Sechs Bestätigungen sind damit
ein Sicherheitspuffer: Die Transaktion gilt als praktisch unumkehrbar.

Bei **51 %** kontrolliert der Angreifer die Mehrheit der Rechenleistung. Dann
kann er im Erwartungswert schneller minen als der ehrliche Rest und eine längere
konkurrierende Kette erzeugen. Damit kann er Transaktionen zensieren oder
rückgängig machen (Double-Spend). Die Bedingung ändert sich also von „nach sechs
Bestätigungen praktisch unmöglich“ zu „mit Mehrheitsrechenleistung technisch
möglich“. Auch ein 51-%-Angreifer kann keine Signaturen fälschen oder fremde
Guthaben aus dem Nichts erzeugen; er muss die betroffenen Blöcke selbst neu
minen und die längste Kette stellen.

---

## Verwendete Fachbegriffe

Append-only, Hash, Nonce, Merkle-Wurzel, Proof of Work, Genesis-Block,
Block-Header, `prev_hash`, Konsens, Replikation, Oracle-Problem, Anchoring,
Permissioned Blockchain, Double-Spend.
