# GLYKO-LAB – Der Zucker-Code der Proteine

**Interaktive Web-App zur Biochemie und medizinischen Bedeutung von Glykoproteinen für die Sekundarstufe 2 (AHS Österreich, 7./8. Klasse sowie Wahlpflichtfach Chemie/Biologie).**

- **Startdatei:** `glyko-lab.html` (eigenständige Single-File-HTML-Anwendung)
- **Einbettung:** Entwickelt für das Repository [CHEMIE mit KI (`ekerzendorfer.github.io/CHEMIE_KI_LINKS`)](https://ekerzendorfer.github.io/CHEMIE_KI_LINKS/)
- **Voraussetzungen:** Moderner Browser (Desktop, Tablet, Smartphone); kein Login, keine Installation, datenschutzfreundlich ohne Tracking.

---

## 1. Leitidee & didaktischer Hintergrund

Im Chemieunterricht der AHS-Oberstufe werden **Kohlenhydrate** (häufig fokussiert auf Energielieferanten wie Glucose/Stärke oder Gerüststoffe wie Cellulose) und **Proteine** traditionell getrennt voneinander unterrichtet. In lebenden Organismen arbeiten beide Stoffklassen jedoch eng zusammen: Über die Hälfte aller menschlichen Proteine sind **Glykoproteine**, also Proteine mit kovalent gebundenen Zuckerketten (**Glykanen**).

**GLYKO-LAB** schlägt diese fächerübergreifende Brücke über ein einprägsames Leitmotiv:

> **Das Protein liefert das gen-codierte Grundgerüst – die Glykane liefern das biochemische Betriebssystem.** Sie steuern Proteinfaltung, Löslichkeit, Lebensdauer im Blut, Zellerkennung und Immunabwehr.

### Passung zum AHS-Lehrplan & Binnendifferenzierung

Da das Stundenausmaß im Pflichtfach Chemie an österreichischen AHS knapp bemessen ist, arbeitet die App mit dem **entdeckenden „Schalter-Prinzip“** statt mit unübersichtlichen Formelwänden und bietet eine integrierte **Zwei-Stufen-Differenzierung**:

- **Modus „Basis (Pflichtfach)“:** Fokus auf verständliche Kernkonzepte (funktionelle Gruppen, elektrische Ladung bei physiologischem pH, Wasserstoffbrücken, sterische Hinderung, Schlüssel-Schloss-Prinzip) unterstützt durch Alltagsanalogien und einklappbare Modul-Hilfen.
- **Modus „Vertiefung (WPG / Matura)“:** Ein zentraler Umschalter in der Kopfzeile blendet in allen fünf Modulen violett markierte Zusatzboxen ein (u. a. $\alpha$/$\beta$-Verknüpfungen, $\text{p}K_\text{a}$-Werte, Enzymatik wie OST und FUT8, isoelektrische Fokussierung in der Dopinganalytik sowie B-Faktoren in der Strukturbiologie).

### Empfohlenes Zeitbudget im Unterricht

| Phase | Modul(e) | Dauer | Sozialform / Einsatz |
| --- | --- | --- | --- |
| Einstieg & Grundlagen | Modul 1 (Zucker-Baukasten & Sequon-Scanner) | ca. 20 Min. | Partnerarbeit oder geleitetes Entdecken |
| Vorwissen verknüpfen | Modul 2 (AB0-Blutgruppen chemisch) | ca. 15 Min. | Selbstständiges Ausprobieren + Plenumsvergleich |
| Erarbeitung (Herzstück) | Modul 3 (Medizinisches Glyko-Schalter-Labor) | ca. 35 Min. | Arbeitsauftrag zu EPO, IgG1 und SARS-CoV-2 |
| Sicherung & Transfer | Modul 4 (Biotech-Diagnose) | ca. 20 Min. | Selbsttest mit gestuften Tipps oder Hausübung |
| Vertiefung / WPG / Beamer | Modul 5 (3D-Strukturlabor, RCSB PDB) | ca. 20–30 Min. | Wahlpflichtfach, Projektarbeit oder Beamer-Demo |

---

## 2. Anleitung: Aufbau und Bedienung der 5 Module

In der Kopfzeile stehen jederzeit das **Didaktik-&-Anleitung-Modal** sowie ein durchsuchbares **A–Z-Glossar (19 Fachbegriffe)** inklusive verifizierter Quellen bereit. Eine Fortschrittsleiste zeigt den Lernenden an, welche Module bereits aktiv erkundet wurden.

### Modul 1: Zucker-Baukasten & Sequon-Scanner

- **Teil A (SNFG-Galerie):** Klick auf eines der sechs wichtigsten menschlichen Monosaccharide öffnet die vereinfachte Haworth-Strukturformel mit rot markierter chemischer Schlüsselgruppe und erklärt die biologische Funktion.
- **Teil B (Sequon-Scanner):** Drei Peptidsequenzen (Übungspeptid, echte IgG1-Fc-Sequenz, EPO-Abschnitt) müssen auf gültige N-Glykosylierungsstellen untersucht werden. Jeder Klick auf eine Aminosäure liefert gezieltes chemisches Feedback (inklusive Erklärung der „Prolin-Falle“ und Abgrenzung zur O-Glykosylierung).

### Modul 2: AB0-Blutgruppen chemisch entschlüsselt

- Über die Blutgruppen-Buttons (`0`, `A`, `B`, `AB`) oder synchronisierte Enzym-Schalter (A- und B-Transferase) lässt sich direkt beobachten, wie das gemeinsame H-Antigen modifiziert wird.
- Ein Direktvergleich am C2-Atom zeigt den minimalen chemischen Unterschied zwischen Blutgruppe A und B.
- Im **Transfusions-Prüffeld** testen SchülerInnen beliebige Spender-Empfänger-Kombinationen für Erythrozyten-Konzentrate.

### Modul 3: Das medizinische Glyko-Schalter-Labor

- Drei klinische Fallbeispiele (**EPO**, **IgG1-Antikörper**, **SARS-CoV-2 Spike**) werden über einen prominenten Modifikations-Schalter zwischen nativem und verändertem Zustand umgeschaltet.
- Animierte 2D-SVG-Grafiken zeigen das molekulare Zusammenspiel mit Rezeptoren oder Antikörpern; einzelne SNFG-Bausteine sind anklickbar.
- Bei **IgG1** und **SARS-CoV-2 Spike** führt ein direkter Sprungbutton mit einem Klick zur passenden realen 3D-Struktur in Modul 5.

### Modul 4: Biotech-Diagnose (Transfer & Kompetenzcheck)

- Drei praxisnahe Laborrätsel sichern den Lernertrag: (1) EPO-Produktion in *E. coli* vs. CHO-Zellen, (2) Auswertung eines schematischen IEF-Doping-Gels und (3) Antikörper-Design für die Krebstherapie.
- Zu jedem Fall gibt es zwei gestufte Tipps sowie eine ausführliche chemische Begründung zu richtigen und falschen Antwortoptionen.

### Modul 5: 3D-Strukturlabor (3Dmol.js & RCSB PDB)

- Visualisiert vier reale Experimentalstrukturen direkt aus der Proteindatenbank: `3AVE`, `3AY4`, `6M0J` und `6VXX`.
- **Bedienung:** Ziehen = Drehen, Mausrad/Pinch = Zoomen, Rechtsklick = Verschieben, Klick auf ein Atom = Anzeige im **Atom-Inspektor** (mit deutscher Übersetzung der PDB-Zuckerkürzel wie `NAG`, `FUC`, `BMA`, `MAN`, `GAL`).
- **Didaktische Werkzeuge:** Umschaltung zwischen **SNFG-Farben** (Brücke zu Modul 1–3) und **CPK-Elementfarben**, Wechsel zwischen Kalotten (räumliches Volumen) und Stäbchen, Option **„Protein ausblenden (Nur Glykane!)“**, vordefinierte Kamera-Fokusse, 3-stufige Fenstergröße inklusive **Beamer-Modus (720 px)** sowie ein konkreter Beobachtungsauftrag mit aufklappbarer Lösung je Struktur.

---

## 3. Fachlicher Hintergrund (Kompaktwissen für Unterricht & WPG)

### 3.1 Warum der „Zucker-Code“ so informationsreich ist

DNA (4 Nukleinbasen) und Proteine (20 Aminosäuren) sind streng lineare Ketten. Monosaccharide hingegen besitzen mehrere reaktive Hydroxylgruppen (typischerweise an C2, C3, C4 und C6) und können sowohl in $\alpha$- als auch in $\beta$-Konfiguration glykosidisch verknüpft werden. Dadurch entstehen stark **verzweigte Oligosaccharide** mit enormer struktureller Vielfalt. Da Glykane nicht direkt von einer DNA-Matrize abgelesen, sondern schrittweise durch Enzyme (**Glykosyltransferasen**) im Endoplasmatischen Retikulum (ER) und im Golgi-Apparat aufgebaut werden, spricht man von einer **posttranslationalen Modifikation (PTM)**.

Um komplexe Strukturen international eindeutig darzustellen, nutzt die Glykobiologie die **SNFG-Notation** (*Symbol Nomenclature for Glycans*):

- **Blaues Quadrat (`GlcNAc`):** *N*-Acetyl-D-glucosamin (Anker-Zucker am Protein, trägt $-\text{NHCOCH}_3$ an C2).
- **Gelbes Quadrat (`GalNAc`):** *N*-Acetyl-D-galactosamin (C4-Epimer zu GlcNAc; Endzucker der Blutgruppe A und Startbaustein vieler O-Glykane).
- **Grüner Kreis (`Man`):** D-Mannose (bildet den zentralen Y-Verzweigungsknoten im Kern jedes N-Glykans).
- **Gelber Kreis (`Gal`):** D-Galactose (Endzucker der Blutgruppe B; ungeschützt an Blutproteinen ein Abbau-Signal für die Leber).
- **Rotes Dreieck (`Fuc`):** L-Fucose (6-Desoxy-L-galactose; trägt eine unpolare $-\text{CH}_3$-Gruppe statt $-\text{OH}$ an C6).
- **Violette Raute (`Neu5Ac`):** Sialinsäure / *N*-Acetylneuraminsäure (9-C-Zuckersäure mit $\text{p}K_\text{a} \approx 2{,}6$).

### 3.2 N-Glykosylierung vs. O-Glykosylierung

- **N-Glykosylierung:** Erfolgt co- bzw. posttranslational im Lumen des rauen ER durch die Oligosaccharyltransferase (OST). Das Glykan wird kovalent an den Amid-Stickstoff von **Asparagin (`Asn` / `N`)** geknüpft – allerdings nur im Erkennungsmotiv (**Sequon**) `Asn–X–Ser` oder `Asn–X–Thr`, wobei `X` jede Aminosäure außer **Prolin (`Pro` / `P`)** sein darf. Der starre Fünfring von Prolin schränkt die Konformation der Peptidkette so stark ein, dass die enzymatische Übertragung sterisch blockiert wird.
- **O-Glykosylierung:** Erfolgt überwiegend im Golgi-Apparat schrittweise an die Hydroxylgruppe ($-\text{OH}$) von **Serin (`Ser` / `S`)** oder **Threonin (`Thr` / `T`)**, ohne starre Dreier-Sequenz. Sie ist besonders typisch für Schleimstoffe (Mucine).

### 3.3 AB0-Blutgruppen als chemisches Musterbeispiel

Karl Landsteiner entdeckte das AB0-System 1901 an der Universität Wien. Biochemisch gesehen tragen alle Menschen zunächst dasselbe Grundgerüst auf ihren Erythrozyten (das **H-Antigen**, bestehend aus einer Zuckerkette mit terminaler Galactose und L-Fucose). Zwei eng verwandte Glykosyltransferasen entscheiden über den letzten, $\alpha$-1,3-verknüpften Baustein:

- **Blutgruppe A:** Die A-Transferase hängt `GalNAc` an (sperrige Acetamidogruppe $-\text{NHCOCH}_3$ am C2-Atom).
- **Blutgruppe B:** Die B-Transferase hängt `Gal` an (kleine Hydroxylgruppe $-\text{OH}$ am C2-Atom).
- **Blutgruppe 0:** Das Enzym ist inaktiv; das H-Antigen bleibt unverändert.
- **Blutgruppe AB:** Beide Enzyme sind kodominant aktiv; auf der Zelle liegen beide Zuckerenden nebeneinander vor.

Eine einzige funktionelle Gruppe am C2-Atom entscheidet somit über die Erkennung durch Plasma-Antikörper (Anti-A bzw. Anti-B) und damit über Verträglichkeit oder lebensbedrohliche Agglutination bei Bluttransfusionen.

### 3.4 Drei klinische Schlüsselmechanismen

1. **Erythropoetin (EPO) & das molekulare Ablaufdatum:**
  Menschliches EPO trägt drei N-Glykane (`Asn24`, `Asn38`, `Asn83`) und ein O-Glykan (`Ser126`) mit bis zu 14 terminalen Sialinsäuren (rund $40\,\%$ der Molekülmasse sind Zucker). Aufgrund von $\text{p}K_\text{a} \approx 2{,}6$ liegt die Carboxylgruppe der Sialinsäure bei physiologischem $\text{pH } 7{,}4$ vollständig deprotoniert als Carboxylat ($-\text{COO}^-$) vor. Diese negativen Kappen verdecken die darunterliegende Galactose. Werden sie abgespalten (Asialo-EPO), bindet die freiliegende Galactose sofort an den hepatischen **Asialoglykoprotein-Rezeptor (ASGPR)**, und die Plasmahalbwertszeit fällt von ca. 6 Stunden auf rund 10 Minuten. Genau dieser Zusammenhang erklärt, (a) warum EPO nicht in *E.-coli*-Bakterien, sondern in Säugerzelllinien (**CHO-Zellen**) hergestellt wird, und (b) wie die **Dopinganalytik** körpereigenes von rekombinantem EPO mittels **isoelektrischer Fokussierung (IEF)** über unterschiedliche Ladungsmuster trennt.
  
2. **Therapeutische IgG1-Antikörper & Glyko-Engineering:**
  Im Fc-Stamm von IgG1-Antikörpern sitzt an `Asn297` in der $\text{C}_\text{H}2$-Domäne ein konserviertes N-Glykan (sichtbar in PDB `3AVE`). Rund $90\text{–}95\,\%$ der natürlichen Antikörper im Serum tragen am ersten `GlcNAc` eine $\alpha$-1,6-gebundene **Kern-Fucose** (eingefügt durch das Enzym FUT8). Diese einzelne Fucose erzeugt eine **sterische Hinderung** gegenüber dem `Asn162`-Glykan des $\text{Fc}\gamma\text{RIIIa}$-Rezeptors auf Natürlichen Killerzellen (NK-Zellen). Entfernt man die Kern-Fucose durch einen gezielten `FUT8`-Knockout in CHO-Zellen (**Afucosylierung**, wie beim Leukämie-Antikörper *Obinutuzumab*), bilden die Glykane von Antikörper und NK-Rezeptor direkte Wasserstoffbrücken aus (sichtbar in PDB `3AY4`). Die Bindungsaffinität steigt rund 50-fach, was die antikörperabhängige Tumorzellzerstörung (**ADCC**) drastisch verstärkt.
  
3. **Virale Tarnkappen & Glykan-Flexibilität in 3D-Strukturen:**
  Behüllte Viren wie SARS-CoV-2 oder HIV lassen ihre Hüllproteine von der Wirtszelle mit körpereigenen Glykanen überziehen. Das trimere SARS-CoV-2 Spike-Protein besitzt 22 N-Glykosylierungsstellen pro Monomer (66 pro Trimer, sichtbar in PDB `6VXX`) und schirmt rund $40\,\%$ seiner Proteinoberfläche sterisch vor Antikörpern ab. Gleichzeitig muss die Rezeptorbindedomäne (RBD) an der direkten Kontaktfläche zum menschlichen ACE2-Rezeptor glykanfrei bleiben (sichtbar in PDB `6M0J`), da ein sperriges Glykan dort das Andocken an die Wirtszelle selbst blockieren würde.
  *Wichtiger Hinweis für das 3D-Labor:* In vielen Röntgen- und Cryo-EM-Strukturen (wie `6M0J` oder `6VXX`) sind nur die innersten blauen `NAG`-Ringe (GlcNAc) sichtbar. Die äußeren Zuckeräste fehlen in der Natur nicht, sondern schwingen in Lösung so schnell wie „molekulare Scheibenwischer“ (hoher **B-Faktor**), dass ihre Elektronendichte bei der Strukturaufklärung verschwimmt.
  

---

## 4. Technische Hinweise für Hosting & Wartung

- **Offline-Fähigkeit:** Die Module 1 bis 4 nutzen keinerlei externe Frameworks oder Schriftarten und funktionieren auch komplett ohne Internetverbindung (z. B. direkt vom USB-Stick oder Schulserver).
- **Lazy Loading für 3D:** Erst beim Öffnen von **Modul 5** lädt die App `3Dmol.js` (mit automatischem CDN-Fallback) sowie die gewählte `.pdb`-Datei von `files.rcsb.org` und speichert sie für die Sitzung im Arbeitsspeicher. Besteht keine Internetverbindung, erscheint ein klarer Offline-Hinweis, während die Module 1–4 uneingeschränkt weiterlaufen.
- **Wartbare Datenstruktur:** Sämtliche Texte, Zuckerdaten, Sequon-Aufgaben, Diagnose-Fälle, Glossareinträge und PDB-Konfigurationen liegen gebündelt im zentralen Objekt `GLYKO_DATA` im `<script>`-Bereich von `glyko-lab.html` und können bei Bedarf einfach ergänzt oder in eine separate JSON-Datei ausgelagert werden.

---

## 5. Weiterführende Quellen & Datenbanken

- **Standardlehrbuch (Open Access):** [NCBI Bookshelf – Essentials of Glycobiology (4. Aufl.)](https://www.ncbi.nlm.nih.gov/books/NBK579918/)
- **Offizielle Symbolik:** [NCBI – Symbol Nomenclature for Glycans (SNFG)](https://www.ncbi.nlm.nih.gov/glycans/snfg.html)
- **Anschauliche Strukturbiologie:** [PDB-101 – Molecule of the Month: SARS-CoV-2 Spike](https://pdb101.rcsb.org/motm/246) & [Antibodies](https://pdb101.rcsb.org/motm/21)
- **Verwendete 3D-Strukturen (RCSB PDB):** [3AVE (IgG1-Fc fucosyliert)](https://www.rcsb.org/structure/3AVE) · [3AY4 (Afucosyliertes IgG1-Fc + FcγRIIIa)](https://www.rcsb.org/structure/3AY4) · [6M0J (Spike-RBD + ACE2)](https://www.rcsb.org/structure/6M0J) · [6VXX (Spike-Trimer)](https://www.rcsb.org/structure/6VXX)
- **Datenbanken:** [UniProtKB](https://www.uniprot.org/) · [KEGG GLYCAN](https://www.genome.jp/kegg/glycan/)
- **Deutschsprachige Überblicksartikel:** [Wikipedia – Glykosylierung](https://de.wikipedia.org/wiki/Glykosylierung) · [AB0-System](https://de.wikipedia.org/wiki/AB0-System) · [Erythropoetin](https://de.wikipedia.org/wiki/Erythropoetin)
