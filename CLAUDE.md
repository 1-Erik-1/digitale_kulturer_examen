# KULT1101 Digitale kulturer – studie- og eksamensmappe

Course material for KULT1101 *Digitale kulturer* (NTNU, autumn 2026), collected to prepare for the home exam. Not a code project. The course language is Norwegian (bokmål): write course-facing content in Norwegian, keep English titles of English-language sources as they are.

## Folder layout

| Path | Contents |
|---|---|
| `KULT1101_digitale_kulturer_examen_tekst.pdf` | The home exam assignment (6 pages): a small research project on a self-collected dataset of 20 TikToks, analysed with syllabus concepts and texts. |
| `h5p_modules/` | The 12 original course modules as H5P Interactive Books (`1_1_…` to `3_4_…`). Source of truth – never modify. |
| `pensum/` | Markdown extracted from the H5P modules (see below). |
| `research_papers/` | PDFs of the 14 research papers on the syllabus. |

### `pensum/`

- `00_oversikt.md` – overview of all modules: learning goals, reading list, videos.
- `1_1_….md` … `3_4_….md` – one file per module, sections: *Innhold og læringsmål*, *Pensum (lesestoff)*, *Se og lytt*, *Fagstoff*, *Oppgaver og refleksjon*.
- `forskningsartikler.md` – all research papers by module, with full reference, DOI/arXiv link and a relative link to the PDF in `../research_papers/`.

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


