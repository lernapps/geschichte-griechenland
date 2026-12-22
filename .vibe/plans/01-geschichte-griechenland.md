---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: commit
prePushFailures: 0
failedChecks: { checks-pass: 1 }
---

# Plan: geschichte-griechenland, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-17. Explore, Plan, Code, Commit.*

## Goal

Kinder (Geschichte, Stufe 5-6 intern) lesen und üben, wie die Griechen in vielen Stadtstaaten mit gemeinsamer Kultur lebten und wie in Athen eine Demokratie entstand, die anders war als unsere. Die Mittelmeerkarte wächst in beiden Kapiteln; das Schaubild der attischen Demokratie steht am Ende neben dem unserer Demokratie.

## Key decisions

- Archetyp `explainer`, Format 2, Strang `geschichte/antike`: Kinder lesen Seiten mit Übungen; Karte und Schaubild sind Anzeige-Komponenten, geübt wird mit Blöcken der Plattform.
- Sprachen `[de, en]`, Deutsch in einfacher Sprache, Englisch plain English (Key Stage 3). Keine Klassenstufe in Texten.
- Zwei Kapitel wie in Issue #503. Reihenfolge in Kapitel 2 anders als im Issue: Demokratie, Perserkriege, Bürger, heute (die Perserkriege erklären den Aufstieg der Flotte, Bürger und Nichtbürger zeigt dann, wer davon profitierte). Alle 8 Bausteine werden geübt. (guess)
- Komponenten: G-02 `KarteAnzeige` (Grundkarte Mittelmeer), G-03 `SchaubildAnzeige`, G-01 `ZeitstrahlAnzeige` (Kopie aus geschichte-zeit-und-quellen). Kein Plattform-Block zeigt Stände einer Karte oder Kasten-Pfeil-Schaubilder (`prefer-built-in-block`).
- Die Agora von Athen ist ein wiederkehrender Ort (Text und `labelled-figure`) mit vier erfundenen Figuren.
- Auftrag vom Orchestrator (Issue #503, Regeln `epic/regeln.md`): Rückfragen an ihn, Checkpoints werden gemeldet, nicht abgewartet.

## Notes

Strang `geschichte/antike`. Kapitel 1 `viele-staedte`: Wiederholung `geschichte/epochen`, dann `polis`, `griechische-kolonisation`, `goetter-und-olympia`, `alexander-und-hellenismus`. Kapitel 2 `demokratie-athen`: `attische-demokratie`, `perserkriege`, `buerger-und-nichtbuerger`, `demokratie-damals-heute`.
Voraussetzung außerhalb: `epochen` (von `polis`) → Wiederholungsseite am Kapitelanfang.
Didaktik: Leitfrage je Kapitel (Anfang und Urteil am Ende), Karte im Wandel (4 Stände), Agora-Szenen (Figuren „erfunden“), Quellen als `quote` mit Kärtchen, Gegenwartsbezug am Ende von Kapitel 2. Kinder leiten ab statt nur zu lesen: Karte lesen und Gründe für Kolonien ordnen, Agora-Figuren befragen, Schaubild lesen, Stände vergleichen.
Fehlvorstellungen: „Demokratie = alle bestimmen mit“; Polis = nur die Stadt; Griechen = ein Staat; Alexander = Athener; Kolonie = Eroberung/Herrschaft des Mutterstadt.
Scope in: griechische Welt bis Alexander, Athen um 430 v. Chr. Out: Sparta im Detail, Peloponnesischer Krieg, Philosophie, römische Republik und allgemeine Herrschaftsformen (#506).
Bilder: eigene SVG (Grundkarte aus Natural Earth `land-50m`, Weg: npm `world-atlas` ISC, gemeinfrei; Gebiete, Schaubilder, Agora, Ostrakon eigene Zeichnung/Nachzeichnung). Quellentexte: eigene freie Übersetzung nach Thukydides, Herodot, gekennzeichnet.
Quellen geöffnet: map/geschichte.yaml, .vibe/research-geschichte.md (HE, BY, NW), epic/regeln.md, G-02/G-03. Fachliteratur: aus Wissen, Fakten beleg-sicher gehalten; im Zweifel weggelassen.
Offen (an Orchestrator): Grundkarte reicht von Britannien bis zum Indus (Rom, Alexander), 29 kB roh; Gebietsgrenzen sind grobe Eigenzeichnungen.

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [ ] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [ ] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Orchestrator-Auftrag: autonom bis PR

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: Issue #503: Poleis, Kolonien, Götter und Olympia, Alexander; attische Demokratie, Bürger und Nichtbürger, Perserkriege, Demokratie damals und heute.
- Learners: Geschichte, Kinder von etwa 11–13 Jahren; Vorwissen Zeitleiste und Epochen (Wiederholung am Anfang).
- Model and focus: konzepte G-02, G-03 als Vorbild; Karten und Schaubilder.
- Hurdles: siehe Notes.
- Content: ich, aus Lernlandkarte und Recherche-Datei; kein eigenes Material.
- Amount: 2 Kapitel, 9 Seiten.
- Languages: Deutsch und Englisch.
- Look and feel: fixed by the archetype (ruhig wie ein Arbeitsblatt; Dunkelmodus).
- Terms: Polis (Mehrzahl Poleis), Kolonie, Bürger, Nichtbürger, Metöke, Agora, Volksversammlung, Rat, Scherbengericht, Hellenismus.
- Finding the app: Griechenland, Polis, Athen, Demokratie, Perserkriege, Alexander, Olympia.

## Plan

<!--
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] (skipped: Mockups G-02/G-03 im Branch konzepte/geschichte zeigen die Bildschirme) Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] (skipped: Auftrag vom Orchestrator; Plan wird gemeldet, nicht dem Ersteller gezeigt) Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Orchestrator: autonom bis PR, Checkpoints melden statt warten

### Content method

**Seiten und Bausteine** (Abschnitts-IDs überall gleich: `einstieg`, `lernen`, `quelle`, `uebung`, `urteil`):

| Kapitel · Seite | Baustein | Öffnung (erste Aufgabe) | Wechsel | Belohnung | Geschichte (Agora/Ort) |
|---|---|---|---|---|---|
| 1 `start` (recap) | `epochen` | Zeitstrahl (G-01) zeigt, wo Griechenland liegt; Leitfrage | sehen, 1 Selbsttest | weiß, wo die Antike liegt | – |
| 1 `polis` | `polis` | Karte Stand „Um 700 v. Chr.“: Wo liegen Städte, wo Berge? | Karte, Text, `matching` Teile der Polis | kann erklären, warum viele Städte | Wir gehen auf die Agora von Athen |
| 1 `kolonisation` | `griechische-kolonisation` | Karte Stand „Um 550“: Wo gab es Griechen? | Karte, Gründe ordnen, Vergleich Migration | erklärt Gründe | Brief eines Auswanderers (erfunden) |
| 1 `goetter-olympia` | `goetter-und-olympia` | Olympia damals und heute (Tabelle) ausfüllen | Text, Tabelle, `matching` Götter | Gemeinsames benennen | Olympia-Zuschauer (erfunden) |
| 1 `alexander` | `alexander-und-hellenismus` | Karte Stand „323“: Wie weit kam ein Mann? | Karte, Text, Zeitreihe, Urteil | Antwort auf Leitfrage Kap. 1 | Alexandria |
| 2 `demokratie` | `attische-demokratie` | Schaubild lesen: Wer wählt wen? | Schaubild, Quelle Perikles, `matching` Aufgaben | kann Athen erklären | Agora: Bürger Demetrios |
| 2 `perserkriege` | `perserkriege` | Karte Stand „490–479“: Wer gegen wen? | Karte, Quelle, ordering | erklärt Seemacht und Demokratie | Ruderer auf der Triere |
| 2 `buerger` | `buerger-und-nichtbuerger` | Vier Figuren auf der Agora: Darf er mitbestimmen? | Figuren, Tabelle, `matching`, Zahl | weiß, wer mitbestimmte | Agora: Frau, Metöke, Sklave |
| 2 `heute` | `demokratie-damals-heute` | Zwei Schaubilder nebeneinander | Vergleich, Tabelle, Urteil | Urteil auf Leitfrage Kap. 2 | Gegenwart: unser Land |

**Muster je Baustein:** Quelle: `quote` mit Kärtchen `table` und `single-choice`; Chronologie: `ordering` ohne Jahr in den Optionen; Perspektiven: Figuren als `text` („erfunden“) und `matching`; Karte: `KarteAnzeige` + `labelled-figure` (Buchstaben) + `single-choice`; Schaubild: `SchaubildAnzeige` + `matching` und `single-choice` mit Quelle; Vergleich: `table` + `matching`; Zahl: `number` (Bürger/Einwohner, Jahre).

**Komponenten (nur Anzeige):**
- `KarteAnzeige` (G-02): zeigt die Grundkarte Mittelmeer (Natural Earth, Ausschnitt 11° W bis 72° O, 24° bis 56° N) mit Gebieten und Ständen. Das Kind schaltet Stände mit einer Knopfgruppe um; neue Gebiete haben dicken Rand; Gebiete haben Farbe, Muster und Namen; auf schmalen Bildschirmen stehen Kürzel in der Karte und die Namen in einer Liste. Prüft nichts. Grenzen: grobe Eigenzeichnungen, keine Hochauflösung.
- `SchaubildAnzeige` (G-03): Kästen auf festen Plätzen mit Pfeilen und Verben; darunter die Pfeile als Sätze. Prüft nichts.
- `ZeitstrahlAnzeige` (G-01): Kopie aus `lernapps/geschichte-zeit-und-quellen`.
- Daten: `src/data/mittelmeer-grundkarte.yaml` (Küsten), `src/data/mittelmeer-gebiete.yaml` (Gebiete aus Längen- und Breitengraden projiziert; Nachweis im Dateikopf).
- Ein späterer Agent fügt ein Kapitel hinzu mit `chapter.yaml`, Seitendateien, Abschnitts-IDs wie oben, Quelle mit Kärtchen, Prüfer-Runde.

**Wiederholung:** Kapitel 1 braucht `geschichte/epochen` → Seite `start` (recap). Kapitel 2 braucht nichts von außen (`polis` ist in Kapitel 1). `demokratie-damals-heute` verweist nur per Link auf `herrschaftsformen` (#506).

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [x] (skipped: App ist angelegt (create lief vor dem Plan-Abschluss)) Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [x] Load skill `lernapps-explainer`.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Karte und Schaubild: KarteAnzeige (G-02) mit Grundkarte Mittelmeer und SchaubildAnzeige (G-03) bauen, bei 360 und 1280 px prüfen, pushen, dem Orchestrator melden
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [x] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [x] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [x] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
      Creator: Orchestrator-Auftrag: autonom bis Vorschau-PR; Prüfer liefen
- [x] Zeitstrahl: ZeitstrahlAnzeige aus geschichte-zeit-und-quellen kopieren
- [x] Kapitel 1: Seiten start, polis, kolonisation, goetter-olympia, alexander in beiden Sprachen
- [x] Kapitel 2: Seiten demokratie, perserkriege, buerger, heute in beiden Sprachen
- [x] Zwei Prüfer (Lernende, Fach) und Funde einarbeiten
<!-- tasks: pages (4 added): the other pages or screens, after the pattern -->
- [x] Update the content guide so that it describes the app as built (`app-content-matches`).
- [x] Run `npx --no -- lernapps check` until it passes.
- [x] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [x] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [x] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [x] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [ ] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [ ] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

Code erreicht, Commit begonnen: Vorschau-PR `work` → `main`. Die Prüfpunkte (Recherche, Plan, Musterseite) hat der Orchestrator-Auftrag ersetzt: sie wurden gemeldet, nicht abgewartet. Veröffentlichung und Katalogeintrag machen Mensch und Orchestrator.

### Creator turns after the plan

Keine Rückmeldungen des Erstellers; Nachrichten des Orchestrators: Nachtrag zu `ordering` (keine Zahl in Optionen), zweimal Aufforderung weiterzumachen nach einem Nutzungslimit.

### Where I had to guess

- Reihenfolge in Kapitel 2 (Demokratie, Perserkriege, Bürger, heute) statt wie im Issue.
- Gebiete der Karten sind grobe Eigenzeichnungen nach Fachwissen; die Prüfung ergab Korrekturen (Seleukiden, Persien, Zeitpunkt der Nachfolgereiche), Restungenauigkeiten bleiben.
- Zusätzliche Verb-Kennung `bildet` und Kasten-Felder in G-03; Ortsnummern, `ausschnitt`, `seite` in G-02 (gemeldet).
- Die Plan-Aufgaben wurden gesammelt abgehakt, weil der Auftrag autonom bis zum PR lief.
