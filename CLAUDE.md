# KULT1101 Digitale kulturer – studie- og eksamensmappe

Course material for KULT1101 *Digitale kulturer* (NTNU, autumn 2026), collected to prepare for the home exam. Not a code project. The course language is Norwegian (bokmål): write course-facing content in Norwegian, keep English titles of English-language sources as they are.

## Folder layout

| Path | Contents |
|---|---|
| `KULT1101_digitale_kulturer_examen_tekst.pdf` | The home exam assignment (6 pages): a small research project on a self-collected dataset of 20 TikToks, analysed with syllabus concepts and texts. |
| `h5p_modules/` | The 12 original course modules as H5P Interactive Books (`1_1_…` to `3_4_…`). Source of truth – never modify. |
| `pensum/` | Markdown extracted from the H5P modules (see below). |
| `research_papers/` | PDFs of the 14 research papers on the syllabus. |
| `digitale_kulturer_examen_latex/` | The LaTeX project for the exam essay itself (see below). |

### `pensum/`

- `0_0_oversikt.md` – overview of all modules: learning goals, reading list, videos.
- `1_1_….md` … `3_4_….md` – one file per module, sections: *Innhold og læringsmål*, *Pensum (lesestoff)*, *Se og lytt*, *Fagstoff*, *Oppgaver og refleksjon*.
- `forskningsartikler.md` – all research papers by module, with full reference, DOI/arXiv link and a relative link to the PDF in `../research_papers/`.

### `digitale_kulturer_examen_latex/`

Built from the NTNU IMT LaTeX template (Jon Arnt Kårstad). Compile `main.tex` with `pdflatex` + `biber` (biblatex, `authoryear-comp`). `minted` is loaded, so it needs `-shell-escape`.

| File | Contents |
|---|---|
| `main.tex` | Document skeleton. Imports `00_Title`, `00_TikTok_references` and `01_Text`, then prints the bibliography. |
| `packages.sty` | All packages and settings: `babel` (norsk), biblatex, geometry (A4), fancyhdr, `\source{}` for figure sources. Field formats for `@audio`/`@movie` print the song title in «» and the film title in italics, each followed by [Sang]/[Film], plus «(regi)» from `authortype` (this biblatex version has no `\titleaddonpunct`, so the label is part of the title format). |
| `references.bib` | BibTeX file for the syllabus and news sources: twelve syllabus sources (Feldkamp, Poell et al., Ask & Søraa (*Digitaliseringsboka*), Zulli & Zulli, Rogers & Giorgi, Bösch & Divon, Şot, Darvin, Maddox & Gill, Scharlach, Siles et al., Grandinetti) and thirteen news articles. Nine were checked against the article on 27.11.2026. Four were added and checked on 29.11.2026: `espada2023` (TIME, CapCut and ByteDance), `noble2024` (Autosport, Liberty Media), `blackstock2022` (Jalopnik, F1 "in a decline") and `formula1_russell2021` (Russell replacing Bottas for 2022). A comment above each entry records what it supports. The 29.11.2026 draft cites eleven of the syllabus sources (all except Scharlach) and twelve of the news articles (all except `formula1_hamilton2024`). Ask & Søraa's initials come from Fagbokforlaget's product page: Kristine Ask and Roger Andre Søraa are authors, not editors. `darvin2022` and `maddox2023` use `eid` for their article numbers, so they don't print as "s.". "F1 ble etablert i 1950" is left uncited as common knowledge. The Ask & Søraa sentence is a paraphrase of module 1.3's summary of the book chapter; the student does not have the book. biblatex prints only the entries that are cited. Klincewicz et al. is left out on purpose: "slopaganda" is about propaganda and does not fit T11's AI voice. A «Musikk og film» section (added 29.11.2026, details checked by web search) holds the songs and films named in the analysis: `earthwindfire1978` («September»), `postmalone2018` («Sunflower»), `lewis2022` («How Do I Say Goodbye») as `@audio`, and `persichetti2018` (*Spider-Man: Into the Spider-Verse*), `spielberg1993` (*Jurassic Park*) as `@movie`. When the artist is named in the sentence, the song is cited with `\parencite*` (year only). The student chose to keep `authoryear-comp` rather than switch to APA. *Drive to Survive* is `gayrees2019` (`@video`, printed as [TV-serie], open date range 2019–). An «Andre kilder» section holds `novak2020`, the source Feldkamp cites for TikTok's "anti-social approach". It is copied from Feldkamp's reference list, including Feldkamp's access date (1.7.2020). The student has not read it and listed it at their own request. |
| `Sections/00_Title.tex` | Front page: NTNU logo, faculty, course, title («Hvordan bruker Mercedes-AMG F1 TikTok for å skape nærhet og fellesskap rundt laget?»), candidate number (under the label «Forfatter»), date (`\today`). |
| `Sections/00_TikTok_references.tex` | The data overview (*Oversikt over datagrunnlag*, about 2 pages): a short description of the dataset, «Utvalg og innsamling», «Vurdering og utelatte videoer», and a table of T1–T20 with date, short description, likes and link. Placed in the front matter (roman page numbers). This is the student's own draft. The earlier working version, with per-video descriptions, screenshots and the raw sound notes, has been replaced and was never committed to git. |
| `Sections/01_Text.tex` | The essay: sections 1–7 (section 7 is «Oppsummering», label `sec:oppsummering`) and the AI reflection, all written out. There are no planning `%` comments any more. |
| `Images/` | `NTNU_logo.png` for the front page, plus TikTok screenshots in `TikToks/<name>/<name>N.png`. These are not used in the text yet. Folder → video: `hammertime` T1, `goodbye_hamilton` T2, `kimi` T3, `kimi_crash` T4, `take_tiktok_serious` T5, `lego_car` T6, `angrytoto` T7, `laudadrive` T8, `totosusie_escooter` T9, `radiobutton` T10, `yasmarina` T11, `pingpong` T12, `water_balloon` T13, `spinning_cat_kimi` T14, `dinosaur_george` T15, `cooold_transition` T16, `admin_toto` T17, `spider_kimi` T18, `kimis_towel` T19, `toto_goodbye_hamilton` T20. |

When writing the essay: put syllabus sources in `references.bib` and cite with `\textcite`/`\parencite`/`\autocite`. Screenshots go in `Images/TikToks/<name>/` with lower-case, underscored names.

**Drafts vs. final version:** the student writes the essay in their own words in Overleaf, which is the master copy. A first draft of sections 1–7 was written with AI on 27.11.2026 and used as a starting point. It was never committed and has been replaced. Commit `6c4076b` (29.11.2026) imported the student's own-words first draft from Overleaf, including the data overview, so this folder is a copy of Overleaf at that date. The AI reflection must describe this way of working, including the AI-written first draft that the student then rewrote. On 29.11.2026, at the student's request, AI also:
- checked sources and fixed factual errors in the local copy;
- added the ethics sentences to the data overview;
- did a proofreading pass on the data overview, sections 1–7 and the AI reflection (spelling, grammar, compounds, «» quote marks, surnames instead of first names, consistent terms). The content, citations and T-numbers were left unchanged.

**Building:** an editor auto-build (latexmk) may start when `.tex` files are saved. If a manual build fails with "File ended while scanning use of \@writefile", another build is running at the same time: wait for it to finish and rebuild. Don't check builds with `-outdir`, because TeX then reads `main.bbl` from this folder first and shows stale citations. To check a build without writing to this folder, copy the folder to the scratchpad and build the copy there.

**Word count:** `texcount main.tex` does not follow `\import`, so it counts almost nothing. Run it on the section file instead: `texcount -sub=section -utf8 Sections/01_Text.tex`. texcount leaves out in-text citations, so the rendered PDF has roughly 100 more words.

**Line spacing:** `packages.sty` loads `setspace`, and `main.tex` switches on `\onehalfspacing` after `\mainmatter` (since 29.11.2026). This gives 16.5pt baselines for the essay, the AI reflection and the reference list. The front page, table of contents and data overview come before `\mainmatter` and stay single-spaced, which keeps the overview within 2 pages. Don't go back to `\linespread{1.5}` without `\selectfont`: it never takes effect for the body text.

## Conventions

- **File names:** lower case, underscores, no spaces or dots except before the extension; æøå/ö/ş transliterated to plain ASCII.
  - Modules: `<modul>_<del>_<tittel>`, e.g. `2_3_algoritmer.h5p`.
  - Papers: `<short_title>_<author>_<year>.pdf`. Short title = part before the colon. 1–2 authors by surname (`rogers_giorgi`), 3+ as `<first>_et_al`.
- When a paper is added to `research_papers/`, also add it to `pensum/forskningsartikler.md` under the right module, with a `📄 PDF:` link.
- References are copied from the course material as written; do not fill in missing journal details from memory. Missing details may be added from a checked source (the PDF or the publisher's page), with a `.bib` comment saying where they came from.

## Known gaps in the material

- The H5P files contain only references and links to readings, not the texts themselves. Book chapters (e.g. from *Digitaliseringsboka*) are not in `research_papers/`.
- 34 videos exist only inside the H5P modules (marked "kun i H5P-modulen"); their content is not extracted.
- `the_rise_of_tiktok_feldkamp_2021.pdf` is the whole Springer book; the syllabus article is chapter 6.
- True/false and multiple-choice quizzes were deliberately left out. Fill-in/drag-text exercises were kept as filled-in summaries because they summarise syllabus articles.

## Re-extracting the H5P modules

`.h5p` files are zip archives; the content is in `content/content.json` (`chapters[]` of H5P sub-content: `H5P.Column`, `H5P.AdvancedText`, `H5P.Accordion`, `H5P.CoursePresentation`, `H5P.Link`, `H5P.Video`, etc.). The extraction script used to build `pensum/` was a one-off and is not stored in this folder; if `pensum/` needs rebuilding, write a new script that reads the zips directly and never modifies `h5p_modules/`.

## Essay structure (home exam)

The section order is set by the exam text; word budgets and source suggestions are planning aids.

**Hard requirements**
- Analysis and findings: 3,000–3,500 words. Front page, data overview, AI reflection and reference list do not count.
- At least 5 different syllabus sources; aim for 7–9. *Digitaliseringsboka* counts once; modules, lectures and slides do not count.
- Theory is introduced along the way during the analysis, not in a separate theory chapter.
- The analysis must be sociotechnical: both technological and cultural dimensions.

| Part | Words | Content | Fitting syllabus sources |
|---|---|---|---|
| **Forside** (front page) | – | Title and candidate number | |
| **Oversikt over datagrunnlag** (data overview) | 1–2 pages | How the 20 TikToks were collected, how visibility was checked, which videos were left out and why, list of links | The exam's rules on data collection |
| **1. Innledning** (introduction) | ~300 | Topic, why it matters now (news stories, reports, white papers), research question, short outline | News stories and reports; NOU 2022: 9 for a public-debate angle |
| **2. Faglig bakteppe** (background) | ~400 | Context for the topic and the account/hashtag; academic sources are important | Feldkamp, Poell et al., *Digitaliseringsboka* |
| **3. Undertema 1** (sub-theme 1) | ~650 | Describe the videos (screenshots allowed, not counted), analyse with syllabus concepts | Depends on topic |
| **4. Undertema 2** | ~650 | Same as above | |
| **5. Undertema 3** | ~650 | Same as above | |
| **6. Drøfting** (discussion) | ~600 | (a) Similarities and differences across sub-themes, compared with other research. (b) The role of technology (required by the assignment text) | Siles et al., Şot, Grandinetti, Poell et al. |
| **7. Oppsummering** (summary) | ~200 | Short summary of findings | |
| **Refleksjon over bruk av KI** (AI reflection) | 100–150 | What AI was used for, and whether that was appropriate for the result and for learning | |
| **Litteraturliste** (references) | – | One reference style used consistently | |

**Way of working:** let the three sub-themes come from patterns in the data, not from theory (e.g. sort the 20 TikToks by format, sound or way of speaking and see which three groups stand out). This gives the "self-contained story from the data" the marking criteria ask for.

**Concepts reusable in most topics**
- Affordances and multimodality (1.3)
- Remix culture (1.3)
- Memes, imitation publics and audio memes (Zulli & Zulli, Rogers & Giorgi, Bösch & Divon)
- Algorithm awareness and algorithmic folk theories (Siles et al., Şot)
- Platformisation (Poell et al.)
- Authenticity (Abidin)
- Identity performance on TikTok (Darvin)
- Communities and "sides" of TikTok (Maddox & Gill)



## Chosen topic: RQ3 – Memes, sound and the fan community on @mercedesamgf1

**Dataset:** the 20 most popular TikToks on @mercedesamgf1 (organisation account, ~10 million followers), taken from the profile's «Populære» tab on 26.11.2026. The claim that «Populære» does not sort by views is based on the student's own observation, and the essay says so. The student went through the first 100 videos in «Populære» by hand and picked the 20 with the most views. No videos were excluded. Listed as T1–T20 with date, short description, likes and link in `Sections/00_TikTok_references.tex`; the analysis refers to videos by these numbers. The per-video descriptions and the student's raw sound notes are no longer in the project; the summary below is the only record of them. 13 videos are from the Hamilton years (to 2024), 7 from 2025–2026 (Russell and Antonelli).

**What the data shows** (from screenshots and sound notes, 27.11.2026)
- **People:** Hamilton is in only 3 videos (T1, T2, T20, plus a photo in T8). Antonelli is in 7 (T3, T4, T6, T14, T15, T18, T19), Russell in 6 (T4, T6, T12, T13, T15, T19; in T13 only as a still photo edited in; in T12 the producer films but does not speak), Toto Wolff in 6 (T5, T7, T8, T9, T17, T20). Several have no driver at all (T10, T11, T16), so drivers or Wolff are in 17 of the 20 (confirmed by the student).
- **Sound:** no real team radio anywhere. T10 is the only radio reference, and it swaps the radio for a meme sound.
  - Borrowed meme or trend sounds from other users: T3, T5, T7, T10, T12, T16, T17, T18, T20.
  - Licensed or well-known music: T2, T6, T9 (a bass-boosted edit of «September» by Earth, Wind & Fire), T11 (a remix of Coldplay's «Hymn for the Weekend», uploaded to TikTok by the account JSMN), T15 (*Jurassic Park*).
  - T13: a song the student could not identify.
  - Original sound with dialogue from the team's own footage: T1, T4, T6, T15, T19, plus Wolff's speech in T8.
  - TikTok's own features: an effect game (T14) and an AI voice (T11).
- **CapCut:** four of the videos have «CapCut - Editing made easy» in the caption. Which four is not recorded here.
- **F1 knowledge:** most videos work without it (cats, Spider-Man, «let him cook», POV jokes, slow motion). The ones that need it are farewells, a memorial and moments from the 2021 title fight.
- **Self-irony:** crashes and blunders (T4, T6, T12) and jokes about not taking TikTok seriously (T5, T17).
- **The social media team as a voice:** "we/our" in the on-screen text (T5, T6, T10), a TikTok producer asking the questions (T15, T19), the «POV: social media admin» joke (T17).
- **Change over time:** 2021–2024 is mostly meme edits with borrowed sounds; 2025–2026 is mostly sketches with the drivers, using original sound and dialogue.

**Categories** (each video has one main group; sub-themes 1–3 follow these)

| Group | Videos | Period | Sound | What unites them |
|---|---|---|---|---|
| A. Lånte lyder og trendformater | T3, T5, T9, T10, T12, T13, T16, T17, T18 | Mostly 2022–2024 (T3, T18 from 2026) | Meme sounds and trend audio from other users, bass-boosted edits | The team joins existing imitation publics instead of making its own templates. The humour works without F1 knowledge. |
| B. Førerne som karakterer | T1, T4, T6, T14, T15, T19 | Mostly 2025–2026 (T1 from 2022) | Original sound: dialogue, laughter, ambient sound | Backstage sketches: blunders, teammate banter (young Antonelli vs "old" Russell), a visible TikTok producer. |
| C. Felles minner og avskjeder | T2, T7, T8, T11, T20 | 2021–2024 | Sentimental music, a speech, a remix of a known moment | Need F1 knowledge: Hamilton's farewell (T2, T20), Niki Lauda (T8), the 2021 title fight between Hamilton and Verstappen (confirmed: T7 was posted the day after the Saudi Arabian GP, T11 two days before the Abu Dhabi final). |

**Research question** (as worded in the 29.11.2026 draft; the essay title is shorter: «Hvordan bruker Mercedes-AMG F1 TikTok for å skape nærhet og fellesskap rundt laget?»)
> Hvordan bruker Mercedes-AMG F1 memer, lyd, humor og fanreferanser for å skape fellesskap og nærhet rundt laget, og hvilken rolle spiller TikToks lyd- og anbefalingsfunksjoner i dette?

**Sub-questions**
1. Hvilke lyder bruker laget, og hva betyr det at de fleste er lånt fra andre brukere og trender?
2. Hvordan skaper videoene med førerne nærhet gjennom originallyd, dialog og selvironi?
3. Hvilke videoer krever F1-kunnskap, og hvem inkluderes og ekskluderes av dem?

**Data notes**
- Still to collect (none of these is in the 29.11.2026 draft):
  - The number of videos using each sound, read from its sound page, with the date the numbers were read. For borrowed sounds this shows how large the imitation public is. For the original sounds (T1, T4, T15, T19) it shows whether fans reuse them.
  - Captions and hashtags for all 20 videos. These are needed for the "we" voice and any "family"-type metaphors.
  - Patterns in the comments.
- Exclusion rules: Hamilton's activism or experiences of racism, children in the foreground, injuries or health, drivers or juniors under 18 when the video was posted. If a video is ever excluded, record it with its reason in the data overview, without a link. No video was excluded (student, 29.11.2026).
- Since 29.11.2026 the data overview has a visibility sentence and a «Sårbare grupper og sensitive opplysninger» section. That section covers Antonelli's age (18 from August 2024; first video T6, May 2025), other vulnerable groups, sensitive information (Hamilton deliberately not named), T8/Lauda and the T15 birth year. The overview is still 2 pages.
- Sound creators: several borrowed sounds come from private users' "original sound". Do not name these accounts in the essay; write "en originallyd fra en annen bruker". Name professional artists only (Dean Lewis, Earth, Wind & Fire, Coldplay, Post Malone and Swae Lee). JSMN is only the account that uploaded T11's Coldplay remix, so credit Coldplay.
- Comments are extra material: summarise patterns, never quote anything that identifies a user.

**Section plan** (headings in the 29.11.2026 draft: 3 «Lånte lyder og trendformater», 4 «Førerne som karakterer», 5 «Felles minner og avskjeder», 6.1 «Likheter og forskjeller på tvers av undertemaene», 6.2 «Teknologiens rolle», 7 «Oppsummering»)

| Section | Words | Content | Sources |
|---|---|---|---|
| 1. Innledning | ~300 | F1's growth on social media and among young audiences, *Drive to Survive*, the *F1* film (2025); Hamilton's move to Ferrari (2025). Hook: 13 of the 20 videos are from the Hamilton years, but he is in only 3 of them, so the account is built around the team rather than its star. Every news claim needs a source. | News stories and reports |
| 2. Faglig bakteppe | ~400 | TikTok as a platform built on sound and remix; F1 teams as media producers on the platform's terms; short introduction to the account and the change from Hamilton to Russell and Antonelli | Feldkamp, *Digitaliseringsboka* ("Digitalisering av kultur"), Poell et al. |
| 3. Undertema 1: Lånte lyder (group A) | ~650 | Mercedes uses templates instead of making them. Each borrowed sound links the video to an imitation public through the sound page. T10 swaps the team radio, F1's most typical sound, for a TikTok meme sound. Bass boosting (T7, T9) as remix. | **Bösch & Divon**, **Zulli & Zulli**, Rogers & Giorgi |
| 4. Undertema 2: Førerne som karakterer (group B, plus Wolff in T5, T17) | ~650 | Closeness through backstage footage, blunders and banter, with original sound and dialogue instead of music. The TikTok producer is visible. The drivers perform identities (the young one, the "old" one). | **Şot** (intimacy), **Darvin**, Syvertsen & Enli (authenticity, optional) |
| 5. Undertema 3: Felles minner (group C) | ~650 | Sentimental register: farewells and a memorial carried by music. These are the only videos that need F1 knowledge (Hamilton's 12 years, Lauda, 2021), so they speak to the core fans. Contrast with the low threshold in A and B. | **Maddox & Gill**, Zulli & Zulli; Wyatt only if captions or comments use metaphors like "family" |
| 6a. Drøfting: på tvers | ~300 | Two audiences: general meme-TikTok (A, B) and F1-TikTok (C), as "sides" (Maddox & Gill). The change over time from meme edits to driver personalities. A community produced top-down by a brand, compared with bottom-up BookTok. Darvin's users resist the memetic logic; Mercedes uses it. | Maddox & Gill, Darvin, Zulli & Zulli, Scharlach (depoliticisation; note that political content was also excluded by the data rules) |
| 6b. Drøfting: teknologiens rolle | ~300 | The sound page and "use this sound" and the For You page set the terms. The team's algorithm awareness is spelled out in the videos (T5 «take TikTok more seriously», T17). Built-in effects and AI (T14 effect game, T11 AI voice). The community is a commercial asset that depends on TikTok. | **Siles et al.**, **Grandinetti**, **Poell et al.** |
| 7. Oppsummering | ~200 | | |

**Sources:** 10–12 from `research_papers/` plus *Digitaliseringsboka*. Main sources: Bösch & Divon, Zulli & Zulli, Şot, Maddox & Gill. Each sub-theme rests on 2–3 sources; the rest come in briefly in the discussion.

**Risks and plan B**
- The team's original sounds are probably not reused by others. That supports sub-theme 1 (the team borrows rather than makes templates), so state it as a finding.
- T7 and T11 are confirmed as part of the 2021 title fight between Hamilton and Verstappen. T7 was posted on 06.12.2021, before the Abu Dhabi final, so the essay ties it to the Saudi Arabian GP (05.12.2021). The two F1 race reports were re-read on 29.11.2026:
  - `formula1_saudi2021` supports the two red flags, Verstappen going off track and keeping the lead, the restart order Ocon–Hamilton–Verstappen after bargaining with Masi, Verstappen slowing so that Hamilton clipped his rear, a five-second penalty, "controversial", and level points (369.5). It does **not** mention the post-race ten-second penalty.
  - `formula1_abudhabi2021` supports Verstappen winning the race and the title after a late Safety Car, with lapped cars "allowed to clear out of the way". It does **not** describe a race-director decision or any controversy about it, so a claim about Masi's decision needs another source.
- A team account shows how the team addresses fans, not how fans build the community themselves; use the comments and say so in the discussion.
