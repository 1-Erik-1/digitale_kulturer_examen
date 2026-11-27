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
| `references.bib` | BibTeX file for the syllabus and news sources. Empty so far. |
| `Sections/00_Title.tex` | Front page: NTNU logo, course, title (still the placeholder "Examen"), author, date. |
| `Sections/00_TikTok_references.tex` | Intended for the data overview (*Oversikt over datagrunnlag*): the 20 TikToks and their links. Empty so far. |
| `Sections/01_Text.tex` | The essay text, sections 1–7. Empty so far. |
| `Sections/00_Notes.tex` | Not imported. The brief for the earlier *arbeidskrav* (NTNU's TikTok account, "TikTok-ifisering", 1,600–1,800 words). Background only: the home exam has different requirements (see below). |
| `Images/` | `NTNU_logo.png` for the front page, plus TikTok screenshots from the arbeidskrav: `dayinalife1–2`, `intervju1–2`, `ntnuprosjekt1–2`. |

When writing the essay: put syllabus sources in `references.bib` and cite with `\textcite`/`\parencite`. Screenshots go in `Images/` with lower-case, underscored names.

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

**Dataset:** the 20 most popular TikToks on @mercedesamgf1 (organisation account, ~10 million followers), taken from the profile's «Populære» tab on 26.11.2026. Listed as T1–T20 with date, short description, likes and link in `Sections/00_TikTok_references.tex`; the analysis refers to videos by these numbers. 13 videos are from the Hamilton years (to 2024), 7 from 2025–2026 (Russell and Antonelli).

**Research question**
> Hvordan bruker Mercedes-AMG F1 memer, lyd og fanreferanser for å skape fellesskap og nærhet rundt laget, og hvilken rolle spiller TikToks lyd- og anbefalingsfunksjoner i dette?

**Sub-questions**
1. Hvilke lyder går igjen, og hvordan fungerer de som maler andre kan bruke?
2. Hvilke referanser krever F1-kunnskap for å forstås, og hvem inkluderes og ekskluderes av dem?
3. Hvordan omtaler laget seg selv og fansen, og hva slags fellesskap inviteres det til?

**Data notes**
- For each video, note sound type (team radio, the team's own sound, trending music, voiceover) and the number of videos using the sound on its sound page, with the date the numbers were read.
- Excluded: Hamilton's activism or experiences of racism, children in the foreground, injuries or health, drivers or juniors under 18 when the video was posted. Record each exclusion with its reason in the data overview; do not link to excluded videos.
- Comments are extra material: summarise patterns, never quote anything that identifies a user.

**Section plan** (sub-themes are tentative and must be checked against the data)

| Section | Words | Content | Sources |
|---|---|---|---|
| 1. Innledning | ~300 | F1's growth on social media and among young audiences, *Drive to Survive*, the *F1* film (2025); Hamilton's move to Ferrari (2025) as a test of team versus driver loyalty. Every news claim needs a source. | News stories and reports |
| 2. Faglig bakteppe | ~400 | TikTok as a platform built on sound and remix; F1 teams as media producers on the platform's terms; short introduction to the account | Feldkamp, *Digitaliseringsboka* ("Digitalisering av kultur"), Poell et al. |
| 3. Undertema 1: Lyd som mal | ~650 | Team radio and the team's own sounds as templates others copy; sound-page numbers show the spread; "use this sound" links a video into a collection | **Bösch & Divon**, **Zulli & Zulli**, Rogers & Giorgi |
| 4. Undertema 2: Insiderreferanser | ~650 | References that need F1 knowledge (radio messages, past seasons, rivalries); getting the reference marks you as part of the community, the rest are kept out | **Maddox & Gill**, Zulli & Zulli |
| 5. Undertema 3: Laget som medfan | ~650 | The team writes in a fan voice ("we", self-irony, digs at rivals); the company presents itself as part of the community | **Şot**, **Darvin**, Wyatt (only if the data has metaphors like "family") |
| 6a. Drøfting: på tvers | ~300 | Community produced top-down by a brand, compared with bottom-up BookTok (Maddox & Gill); Darvin's Hong Kong users resist the memetic logic, Mercedes uses it | Maddox & Gill, Darvin, Zulli & Zulli, Scharlach (only if losses and conflicts are absent) |
| 6b. Drøfting: teknologiens rolle | ~300 | Sound features and the For You page set the terms; the team's algorithm awareness as an institution; the community as a commercial asset that depends on TikTok | **Siles et al.**, **Grandinetti**, **Poell et al.** |
| 7. Oppsummering | ~200 | | |

**Sources:** 10–12 from `research_papers/` plus *Digitaliseringsboka*. Main sources: Bösch & Divon, Zulli & Zulli, Maddox & Gill, Darvin. Each sub-theme rests on 2–3 sources; the rest come in briefly in the discussion.

**Risks and plan B**
- Few reused sounds (mostly licensed music or race clips): widen sub-theme 1 to "trend formats and templates" (Zulli & Zulli, Rogers & Giorgi) and move Bösch & Divon to the discussion.
- Top list dominated by Hamilton: make sub-theme 3 "fans of the driver versus fans of the team" (Darvin, Şot), with the Ferrari move as the main angle in the introduction. Write about how the account presents him, not about his political views.
- A team account shows how the team addresses fans, not how fans build the community themselves; use the comments and say so in the discussion.
