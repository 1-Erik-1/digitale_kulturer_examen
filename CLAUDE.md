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
| `packages.sty` | All packages and settings: `babel` (norsk), biblatex, geometry (A4), fancyhdr, `\source{}` for figure sources. |
| `references.bib` | BibTeX file for the syllabus and news sources. Holds the sources cited in sections 1–7: twelve syllabus sources (Feldkamp, Poell et al., Ask & Søraa (*Digitaliseringsboka*), Zulli & Zulli, Rogers & Giorgi, Bösch & Divon, Şot, Darvin, Maddox & Gill, Scharlach, Siles et al., Grandinetti) and nine news articles, each checked against the article on 27.11.2026. Klincewicz et al. is left out on purpose: "slopaganda" is about propaganda and does not fit T11's AI voice. |
| `Sections/00_Title.tex` | Front page: NTNU logo, course, title (still the placeholder "Examen"), author, date. |
| `Sections/00_TikTok_references.tex` | The data overview (*Oversikt over datagrunnlag*): the 20 TikToks and their links, plus video descriptions, screenshots and sound notes. **This is a working draft for writing the essay, not the final version.** Before hand-in it will be replaced by a data overview that meets the exam's criteria (collection, visibility check, exclusions with reasons, list of links, 1–2 pages). |
| `Sections/01_Text.tex` | The essay text: headings for sections 1–7 and the AI reflection, with planning notes as `%` comments. Sections 1–7 have a first draft (27.11.2026, written with AI); the AI reflection is still notes only. |
| `Sections/00_Notes.tex` | Not imported. The brief for the earlier *arbeidskrav* (NTNU's TikTok account, "TikTok-ifisering", 1,600–1,800 words). Background only: the home exam has different requirements (see below). |
| `Images/` | `NTNU_logo.png` for the front page, plus TikTok screenshots from the arbeidskrav: `dayinalife1–2`, `intervju1–2`, `ntnuprosjekt1–2`. |

When writing the essay: put syllabus sources in `references.bib` and cite with `\textcite`/`\parencite`. Screenshots go in `Images/` with lower-case, underscored names.

**Drafts vs. final version:** the essay text in this folder is the student's initial AI-written draft. The student writes the final version in their own words in Overleaf, together with the updated data overview (TikTok reference page). This local project is for drafting, planning and checking sources, not the version that is handed in. The AI reflection must describe this way of working.

**Building:** an editor auto-build (latexmk) may start when `.tex` files are saved. If a manual build fails with "File ended while scanning use of \@writefile", another build is running at the same time: wait for it to finish and rebuild. Don't check builds with `-outdir`, because TeX then reads `main.bbl` from this folder first and shows stale citations.

## Conventions

- **File names:** lower case, underscores, no spaces or dots except before the extension; æøå/ö/ş transliterated to plain ASCII.
  - Modules: `<modul>_<del>_<tittel>`, e.g. `2_3_algoritmer.h5p`.
  - Papers: `<short_title>_<author>_<year>.pdf`. Short title = part before the colon. 1–2 authors by surname (`rogers_giorgi`), 3+ as `<first>_et_al`.
- When a paper is added to `research_papers/`, also add it to `pensum/forskningsartikler.md` under the right module, with a `📄 PDF:` link.
- References are copied from the course material as written; do not fill in missing journal details from memory.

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

**Dataset:** the 20 most popular TikToks on @mercedesamgf1 (organisation account, ~10 million followers), taken from the profile's «Populære» tab on 26.11.2026. Listed as T1–T20 with date, short description, likes and link in `Sections/00_TikTok_references.tex`; the analysis refers to videos by these numbers. The same file has a description of each video and its sound (draft only, with screenshots; the student's raw sound notes are kept there as `%` comments). 13 videos are from the Hamilton years (to 2024), 7 from 2025–2026 (Russell and Antonelli).

**What the data shows** (from screenshots and sound notes, 27.11.2026)
- **People:** Hamilton is in only 3 videos (T1, T2, T20, plus a photo in T8). Antonelli is in 7 (T3, T4, T6, T14, T15, T18, T19), Russell in 6 (T4, T6, T12, T13, T15, T19), Toto Wolff in 6 (T5, T7, T8, T9, T17, T20). Several have no driver at all (T10, T11, T16).
- **Sound:** no real team radio anywhere. T10 is the only radio reference, and it swaps the radio for a meme sound.
  - Borrowed meme or trend sounds from other users: T3, T5, T7, T10, T12, T16, T17, T18, T20.
  - Licensed or well-known music: T2, T6, T9 (as a bass-boosted edit), T11 (as an edit), T15 (*Jurassic Park*).
  - Original sound with dialogue from the team's own footage: T1, T4, T6, T15, T19, plus Wolff's speech in T8.
  - TikTok's own features: an effect game (T14) and an AI voice (T11).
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

**Research question**
> Hvordan bruker Mercedes-AMG F1 memer, lyd og fanreferanser for å skape fellesskap og nærhet rundt laget, og hvilken rolle spiller TikToks lyd- og anbefalingsfunksjoner i dette?

**Sub-questions**
1. Hvilke lyder bruker laget, og hva betyr det at de fleste er lånt fra andre brukere og trender?
2. Hvordan skaper videoene med førerne nærhet gjennom originallyd, dialog og selvironi?
3. Hvilke videoer krever F1-kunnskap, og hvem inkluderes og ekskluderes av dem?

**Data notes**
- Still to collect:
  - The number of videos using each sound, read from its sound page, with the date the numbers were read. For borrowed sounds this shows how large the imitation public is. For the original sounds (T1, T4, T15, T19) it shows whether fans reuse them.
  - Captions and hashtags for all 20 videos. These are needed for the "we" voice and any "family"-type metaphors.
  - Patterns in the comments.
- Excluded: Hamilton's activism or experiences of racism, children in the foreground, injuries or health, drivers or juniors under 18 when the video was posted. Record each exclusion with its reason in the data overview; do not link to excluded videos. Antonelli was 18 in T6 (May 2025) and older in the rest, so state this in the data overview.
- Sound creators: several borrowed sounds come from private users' "original sound". Do not name these accounts in the essay; write "en originallyd fra en annen bruker". Name professional artists only (Dean Lewis, Earth, Wind & Fire, JSMN).
- Comments are extra material: summarise patterns, never quote anything that identifies a user.

**Section plan**

| Section | Words | Content | Sources |
|---|---|---|---|
| 1. Innledning | ~300 | F1's growth on social media and among young audiences, *Drive to Survive*, the *F1* film (2025); Hamilton's move to Ferrari (2025). Hook: 13 of the 20 videos are from the Hamilton years, but he is in only 3 of them, so the account is built around the team rather than its star. Every news claim needs a source. | News stories and reports |
| 2. Faglig bakteppe | ~400 | TikTok as a platform built on sound and remix; F1 teams as media producers on the platform's terms; short introduction to the account and the change from Hamilton to Russell and Antonelli | Feldkamp, *Digitaliseringsboka* ("Digitalisering av kultur"), Poell et al. |
| 3. Undertema 1: Lånte lyder (group A) | ~650 | Mercedes uses templates instead of making them. Each borrowed sound links the video to an imitation public through the sound page. T10 swaps the team radio, F1's most typical sound, for a TikTok meme sound. Bass boosting (T7, T9) as remix. | **Bösch & Divon**, **Zulli & Zulli**, Rogers & Giorgi |
| 4. Undertema 2: Førerne som karakterer (group B, plus Wolff in T5, T17) | ~650 | Closeness through backstage footage, blunders and banter, with original sound and dialogue instead of music. The TikTok producer is visible. The drivers perform identities (the young one, the "old" one). | **Şot** (intimacy), **Darvin**, Syvertsen & Enli (authenticity, optional) |
| 5. Undertema 3: Felles minner (group C) | ~650 | Sentimental register: farewells and a memorial carried by music. These are the only videos that need F1 knowledge (Hamilton's 12 years, Lauda, 2021), so they speak to the core fans. Contrast with the low threshold in A and B. | **Maddox & Gill**, Zulli & Zulli; Wyatt only if captions or comments use metaphors like "family" |
| 6a. Drøfting: på tvers | ~300 | Two audiences: general meme-TikTok (A, B) and F1-TikTok (C), as "sides" (Maddox & Gill). The change over time from meme edits to driver personalities. A community produced top-down by a brand, compared with bottom-up BookTok. Darvin's users resist the memetic logic; Mercedes uses it. | Maddox & Gill, Darvin, Zulli & Zulli, Scharlach (depoliticisation; note that political content was also excluded by the data rules) |
| 6b. Drøfting: teknologiens rolle | ~300 | The sound page and "use this sound" and the For You page set the terms. The team's algorithm awareness is spelled out in the videos (T5 «take TikTok more seriously», T17). Built-in effects and AI (T14 effect game, T11 AI voice). The community is a commercial asset that depends on TikTok. | **Siles et al.**, **Grandinetti**, **Poell et al.**, Klincewicz et al. (only briefly, for the AI voice) |
| 7. Oppsummering | ~200 | | |

**Sources:** 10–12 from `research_papers/` plus *Digitaliseringsboka*. Main sources: Bösch & Divon, Zulli & Zulli, Şot, Maddox & Gill. Each sub-theme rests on 2–3 sources; the rest come in briefly in the discussion.

**Risks and plan B**
- The team's original sounds are probably not reused by others. That supports sub-theme 1 (the team borrows rather than makes templates), so state it as a finding.
- Group C has only 5 videos. If it is too thin for 650 words, widen it to "fanreferanser" and add the F1-specific elements in T10 (team radio) and T16 (pit stop).
- T7 and T11 are confirmed as part of the 2021 title fight between Hamilton and Verstappen. The essay still needs a news source for the background (the title fight and the Abu Dhabi final), as with every news claim.
- A team account shows how the team addresses fans, not how fans build the community themselves; use the comments and say so in the discussion.
