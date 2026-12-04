# Maxim & Mira – Reel-Bibel

Verbindliche Vorlage für alle Katzen-Reels (Higgsfield). Ziel: **Views und Abonnenten**.
Jedes Reel muss realistisch wirken – wie mit dem Handy in der echten Wohnung gefilmt.

---

## 1. Die Katzen (Identität – NIE verändern)

### MAXIM – der Kater, weiß-orange (cream/red bicolor)
- **Fell:** überwiegend **weiß** (Brust, Bauch, Schnauze, Kinn, alle vier Beine und Pfoten), mit **hellem Orange/Creme**
  (getigert) auf Stirn, Ohransatz, Wangen rund um die Augen und in großen Flecken auf Rücken/Flanken.
- **Stirn:** orange-cremefarbene Tigerstreifen, weiße Blesse läuft von der Nase mittig nach oben.
- **Schwanz:** orange-creme mit leichten Ringen.
- **Augen:** bernstein / gold-grün.
- **Nase:** **rosa**. Pfotenballen: rosa. Ohren groß, innen rosa.
- **Körper:** kurzhaarig, kräftig, rundes Gesicht, gemütlich-pummelig („Chonk“).
- **Charakter / Persona:** **„Der Chef“** – grummeliger, urteilender Blick, schaut wie ein unzufriedener Boss,
  liegt gern auf dem Rücken, lässt sich halten, thront oben auf dem Kratzbaum.
- Referenzbilder: `referenzen/maxim/`

### MIRA – die Katze, grau getigert (silver tabby mit warmen Pfirsich-Tönen)
- **Fell:** **silbergrau getigert** mit dunklen Streifen; Brust/Bauch/Hals **creme-pfirsich mit leichtem Rostton**
  (keine reine Weißfläche).
- **Stirn:** klares Tabby-„M“, dunkle Streifen.
- **Beine:** deutlich dunkel quergestreift. **Schwanz:** geringelt, **dunkle/schwarze Spitze**.
- **Augen:** **hellgrün / gelbgrün**, groß.
- **Nase:** ziegelrosa mit dunklem Rand.
- **Körper:** schlanker und hochbeiniger als Maxim, kurzhaarig.
- **Charakter / Persona:** **„Die Diva“** – große, dramatische Augen, skeptischer Seitenblick, mal kuschelig-verschlafen,
  mal völlig empört. Schläft gern im Arm.
- Referenzbilder: `referenzen/mira/`

### Die beiden zusammen
- Maxim ist sichtbar **größer und massiger**, Mira **schlanker**.
- Running Gag: beide sitzen nebeneinander und starren vorwurfsvoll in die Kamera („Die Hungrigen“).
- Referenz: `referenzen/beide/`

---

## 2. Harte Regeln gegen KI-Fehler (jedes Mal prüfen)

1. **Genau so viele Katzen wie im Skript** – keine dritte Katze, keine Klone, keine Katze, die auftaucht oder verschwindet.
2. **Fellmuster bleibt in jedem Frame identisch** – Maxim wird nie grau, Mira wird nie orange/weiß. Keine Farbverschiebung.
3. **Katzen nie vertauschen** – bei Szenen mit beiden im Prompt eindeutig positionieren („Maxim links, Mira rechts“).
4. **Anatomie:** 4 Beine, 1 Schwanz, 2 Ohren, keine verschmelzenden Körper, keine zusätzlichen Pfoten,
   Schwanz bleibt am Körper.
5. **Kein Morphing / Überblenden** zwischen den Katzen; keine Teleport-Sprünge zwischen Positionen.
6. **Echte Katzenphysik:** Gewicht, langsames Blinzeln, Ohren drehen, Schwanz zuckt – keine menschlichen Bewegungen,
   kein Sprechen mit Lippen (außer bewusst als Lipsync-Gag).
7. **Ein Kamerastil:** Handy-Look, leichte natürliche Handbewegung, natürliches Tageslicht oder Wohnungslicht.
   Kein Hochglanz-Filmlook, keine Studio-Beleuchtung.
8. **Keine Texte/Wasserzeichen im generierten Video** – Text-Overlays werden später im Schnitt (CapCut/Instagram) gesetzt.
9. **Keine persönlichen Daten im Bild** (Handy-Displays, Namen, Benachrichtigungen).
10. Zu Beginn des Prompts immer den **Identitätsblock** (Abschnitt 4) einfügen und **Referenzbilder** mitgeben.

---

## 3. Die Wohnung (Sets für Alltagssituationen)
- Bett mit **grauer Bettwäsche** und **dunkelgrauer Kuscheldecke**, rosa Plüschdecke.
- **Grauer Plüsch-Kratzbaum** mit Sisal-Säulen, Liegemulde oben (Lieblingsplatz beider).
- Weiße Wände, helle Holzdielen, weiße Schränke.
- **Weißes Haubenklo mit Einstieg oben** (Katzen sitzen gern drin und schauen raus).
- Abends: **blaue LED-Beleuchtung** hinter dem TV, **lila Ambientelicht**.
- Gaming-Schreibtisch mit Stuhl im Hintergrund.

---

## 4. Prompt-Bausteine (Englisch, zum Kopieren)

**Identität Maxim:**
> MAXIM: a chunky short-haired male cat, mostly white (chest, belly, muzzle, chin, all four legs and paws white) with pale
> cream-orange tabby patches on the forehead, around the eyes and ears and large cream-orange patches on the back;
> cream-orange ringed tail, pink nose, pink paw pads, amber-green eyes, round face, large pink ears, grumpy unimpressed expression.

**Identität Mira:**
> MIRA: a slim short-haired female silver-grey tabby cat with dark stripes, a clear tabby "M" on the forehead, warm
> peach-cream chest and belly with a light rust tint, strongly striped legs, ringed tail with a dark tip, large light
> green eyes, brick-pink nose with dark outline, dramatic skeptical expression.

**Stil (immer anhängen):**
> Realistic vertical smartphone footage, 9:16, filmed handheld in a real bright apartment, natural daylight, subtle
> natural camera shake, true-to-life cat anatomy and motion, consistent fur pattern in every frame, exactly [N] cats,
> no extra animals, no morphing, no text, no watermark.

**Negative (wo möglich):**
> extra cat, duplicate cat, extra legs, extra tail, fused bodies, color shift, fur pattern change, swapped cats,
> morphing, human hands deformed, text, subtitles, watermark, cartoon, CGI look, oversaturated.

---

## 5. Higgsfield-Setup (Stand Dez. 2026)
- **Standardmodell:** `Seedance 2.5`, Modus `omni_reference`, Referenzbilder als `image_references`
  (2–4 Bilder pro Katze, die im Clip vorkommt), `9:16`, `1080p`, 5–10 s.
  Erst als **Draft (480p)** testen, dann den guten Draft finalisieren → spart Credits.
- **Alternative für Startbild-Animation:** `Seedance 2.5` / `Grok Video 1.5` mit `start_image` = echtes Foto
  → maximal realistisch, weil das erste Bild echt ist.
- **Trend-Bewegung nachmachen:** `Genjutsu` (Motion-Transfer: Referenzvideo gibt Bewegung vor, Fotos liefern die Katzen).
- **Audio:** `generate_audio` an für Umgebungsgeräusche (Miauen, Schnurren); Trend-Sound kommt im Schnitt drüber.
- Der Higgsfield-Connector in Claude ist aktuell **nur lesend**. Zum Generieren muss der volle Connector
  hinzugefügt werden: https://higgsfield.ai/mcp?tab=claude
  Bis dahin liefert Claude fertige Prompts + Einstellungen zum Einfügen in Higgsfield.

---

## 6. Wirtschaftliche Strategie (Views & Abos)
- **Hook in den ersten 1–2 Sekunden** (Blick in die Kamera, Bewegung, überraschender Moment). Kein langsamer Einstieg.
- **Länge:** 6–12 s für Reichweite (Loop-fähig: Ende geht nahtlos in den Anfang über → mehr Watchtime).
- **Wiedererkennbare Personas & Serien** statt Einzelvideos – das bringt Abonnenten:
  - „Maxim bewertet …“ (Chef-Blick, Daumen hoch/runter per Text-Overlay)
  - „Die Hungrigen“ (beide starren, je länger desto dramatischer)
  - „POV: Du bist zu spät mit dem Futter“
  - „Maxim vs. Mira“ (wer gewinnt den Kratzbaum-Platz)
  - „Mira's Drama des Tages“
  - „Nachtschicht“ (lila Licht, Katzen um 3 Uhr nachts)
- **Text-Overlay** oben, kurz, POV-Format; Sprache Deutsch (optional englischer Zweitsatz für internationale Reichweite).
- **CTA dezent** am Ende/Caption: „Folg Maxim & Mira für täglich Drama“.
- **Frequenz:** 1 Reel/Tag, gleiche Uhrzeit (18–21 Uhr); Trend-Sounds der Woche nutzen.
- **Caption:** 1 Zeile + Frage für Kommentare („Wer ist schlimmer: Maxim oder Mira?“) + 3–5 Hashtags
  (#katzen #katzenvideo #catsofinstagram #funnycats #katzenliebe).

---

## 7. Ablauf bei „GO“

Wenn Daniel ein Reel anfordert („GO“ + Idee, oder nur „GO“ → Claude schlägt die beste Idee vor):
1. Idee in 1 Satz + Hook + Serie zuordnen.
2. Shotlist (1–3 Clips à 5–10 s), wer ist im Bild, wo (Set aus Abschnitt 3).
3. Fertiger Higgsfield-Prompt je Clip: Identitätsblock(e) + Aktion + Stil + Negative.
4. Einstellungen: Modell, Modus, Referenzbilder (Dateinamen aus `referenzen/`), Dauer, Seitenverhältnis.
5. Text-Overlay, Trend-Sound-Vorschlag, Caption, Hashtags.
6. Checkliste Abschnitt 2 durchgehen, bevor generiert/abgegeben wird.
