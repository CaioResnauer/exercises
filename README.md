My personal exercises

## Fluxo — the course site (`docs/`)

`docs/` holds **Fluxo**, a static course site published with GitHub Pages
(branch `main`, folder `/docs`). Phase 1 is seventeen lessons covering advanced
Python, advanced SQL and the software-engineering practices around them. A
separate track, **Redes** (lessons R01 to R03), covers IPv4, IPv6 and DNS from
the point of view of network inventory data. A second one, **Dados em escala**
(lessons D01 to D06), works through one month of NYC taxi trips with pandas
and Polars, on the way to SQL on a data lake and Spark. The
lesson prose is in Portuguese; everything else — file names, folders, code
comments and this README — is in English.

The Dados em escala lessons are the first to need packages outside the standard
library. Their exercises live in `exercises/data-at-scale/`, with pandas, pyarrow
and polars pinned in that folder's `requirements.txt`; the data files are
downloaded into `exercises/data-at-scale/data/` and never committed.

Every measurement printed in a lesson was executed: the timings, the
`tracemalloc` peaks, the `EXPLAIN QUERY PLAN` output and the git command
output are all real, not illustrative.

```
docs/
├── .nojekyll                 # serve the files as-is, no Jekyll processing
├── check.py                  # renders every page in a browser and fails on layout bugs
├── index.html                # the track: course progress and one card per lesson
├── assets/
│   ├── course-data.js        # the manifest: every lesson, its state, the storage contract
│   ├── course.css            # shared stylesheet for every page
│   └── course.js             # shared behaviour: track tree, progress, stepper, keyboard
├── lessons/                  # one folder per track
│   ├── phase-1/              # lessons 01 to 17
│   │   ├── 01-protocolo-de-iteracao.html
│   │   ├── 04-itertools-e-batching.html
│   │   ├── 05-memoria-na-pratica.html
│   │   ├── 06-git-e-o-repositorio.html
│   │   ├── 07-estruturas-de-dados.html
│   │   ├── 08-decorators-e-context-managers.html
│   │   ├── 09-poo-para-pipelines.html
│   │   ├── 10-testes-com-pytest.html
│   │   ├── 11-ambiente-e-dependencias.html
│   │   ├── 12-logging-estruturado.html
│   │   ├── 13-sql-window-functions.html
│   │   ├── 14-sql-ctes-recursivas.html
│   │   ├── 15-sql-explain-e-indices.html
│   │   ├── 16-git-em-equipe.html
│   │   └── 17-projeto-da-fase-1.html
│   ├── networks/             # Redes track, R01 to R03
│   │   ├── r01-ipv4-cidr-e-sub-redes.html
│   │   ├── r02-ipv6-e-ip-como-dado.html
│   │   └── r03-dns-e-zonas-reversas.html
│   └── data-at-scale/        # Dados em escala track, D01 to D06
│       ├── d01-do-disco-para-a-memoria.html
│       ├── d02-ler-menos-e-escolher-tipos.html
│       ├── d03-agregar.html
│       ├── d04-juntar-sem-perder-linhas.html
│       ├── d05-polars-expressoes-e-join.html
│       └── d06-polars-lazy.html
└── reviews/                  # one page per graded delivery
    └── 04-revisao.html
```

Lessons 02 and 03 (generators, pipelines) are not written; the index and
lesson 04 say so and name what a reader needs to carry in from them.

Each track has its own folder under `lessons/`, so a lesson page is two
directories deep and reaches the shared assets as `../../assets/course.css`.
Reviews stay one level deep (`../assets/course.css`).

### The manifest

`assets/course-data.js` is the single source of truth for the track: each
lesson's title, activity count, whether it is published, and its delivery state
(`pending` / `delivered` / `reviewed`). The sidebar tree, the index cards and
the delivery badges are all generated from it, so those facts are written once.

A lesson page repeats two of them on `<body>` — `data-lesson` and
`data-delivery` — because the page needs them before any script runs.
`check.py` fails if the two ever disagree.

### Tracks

A lesson with no `track` field belongs to phase 1; the Redes lessons carry
`track: "redes"` and ids `R01` to `R03`, and the Dados em escala lessons carry
`track: "escala"` and ids `D01` to `D06`. `tracks` in the manifest names each
track. The sidebar tree and the previous/next links only show lessons from the
current page's track, so finishing lesson 17 never lands in R01 and the other
way round. The index shows phase 1 progress in the hero and each extra track as
its own section.

To add a lesson to an existing track, set its `track` and give it an id that
does not contain `-` (a `-` in `data-lesson` marks a review page).

Each page also declares its depth in `data-base` (`.` at the root, `../..`
inside `lessons/<track>/`, `..` inside `reviews/`), which is how links built
from the manifest resolve from any directory. A new track gets its own folder
under `lessons/` and an entry in `tracks`.

### Progress

One number per scope. A lesson page shows only its own progress, in the sidebar
ring; the index shows the course total, summed across every published lesson.

Progress lives in `localStorage` under one key per lesson,
`curso-de:<NN>:v1`, derived from `<body data-lesson>`. Reviews use a suffixed id
(`data-lesson="04-revisao"`), so a review's checklist never collides with its
lesson's. Every read goes through `COURSE.progressOf()`, which returns zero for
a missing key, unparseable JSON, or a `localStorage` accessor that throws —
an anonymous window renders the same page as a normal one.

### The trace stepper

Opt-in: it runs only on pages that contain a `#trace` element. Such a page may
define its own walkthrough in a `<script type="application/json">` inside that
element, holding `lines` (the source lines) and `steps` (`l` = index into
`lines`, plus the state to show). Without that config the stepper falls back to
the lesson 01 walkthrough. The state values keep line breaks (`white-space:
pre-line`), so a step can list several outputs separated by `\n`, as lesson 04
and D04 do. A page has at most one stepper.

### Components for teaching slowly

The shared stylesheet has a few components built for lessons that introduce a
concept from scratch. They exist because the first versions of D01 and D02 were
too dense to follow, and the rewrite leaned on them:

- `.figure` holds an inline `<svg>` diagram and a `<figcaption>`. Inside the
  SVG, use the `fig-*` classes (`fig-box`, `fig-box-hl`, `fig-box-ok`,
  `fig-box-warn`, `fig-box-bad`, `fig-t` with `sm`/`mut`/`dim`/`acc`/`bad`,
  `fig-line`, `fig-head`) instead of inline colours, so diagrams follow the
  theme. The SVG has a minimum width and scrolls sideways on a phone.
- `.takeaway` with a `.takeaway-title` is the "Em uma frase" box that closes a
  concept: one sentence the reader should be able to repeat.
- `.predict` is also used for retrieval questions ("Relembrando" at the start
  of a lesson, "Pare e confira" after a concept, "Teste-se" at the end). Its
  reveal button accepts `data-revealed-label`, the text the button shows once
  the answer is open (the default is "Saída revelada").

A lesson in this style opens with a glossary activity, explains each concept on
a toy table small enough to check by hand before touching the real file, marks
analogies with where they stop working, and writes common mistakes as "Parece
que / Na verdade / Por quê". Exercises climb from modifying shown code, to
writing from a commented outline, to writing alone; the solutions stay inside
`<details class="solution">` and show outputs and reasoning, not full code.

### Running it locally

```
cd docs
python -m http.server
```

Then open <http://localhost:8000>. A plain `file://` open also mostly works, but
the server matches how GitHub Pages resolves the relative paths.

### Checking the pages

```
cd docs
python check.py                 # every page
python check.py lessons/phase-1/05-memoria-na-pratica.html
```

`check.py` serves `docs/`, opens each page in headless Chromium at 1440px and
390px, and exits non-zero on: text narrower than 120px inside the reading
column, horizontal overflow, a console error, a dead internal link, a missing
`<title>` or `data-lesson`, or a page that disagrees with the manifest.

It reveals one `<article class="act">` at a time before measuring. Activities
ship `hidden`, and a hidden element measures zero wide, so measuring the page as
it loads flags every hidden paragraph and misses the visible bug.

First run needs the browser:

```
pip install playwright && python -m playwright install --with-deps chromium
```

### Adding a lesson

1. Create `docs/lessons/<track>/NN-slug.html`. Copy the skeleton from lesson 05: same
   `<head>` (charset, viewport, Google Fonts, `../../assets/course.css`), a
   `<body data-lesson="NN" data-base="../.." data-delivery="pending">`, and at the
   end of `<body>` the three Prism scripts, then `../../assets/course-data.js`,
   then `../../assets/course.js` — in that order and without `defer`, since the
   shared script calls `Prism.highlightAll()` on its last line.
2. Write the lesson body as a sequence of `<article class="act">` elements. The
   shared script builds the sidebar from their `data-kind`, `data-title` and
   `data-min` attributes, so no per-lesson JavaScript is needed. Leave
   `<ul class="tree" id="tree"></ul>` empty in the rail — it is generated.
3. Add the lesson to `assets/course-data.js`: set `published: true`, the `slug`,
   and `acts` equal to the number of `<article class="act">` elements. Nothing
   in `index.html` needs editing — the cards come from the manifest.
4. Keep `<span id="ringTxt">0/N</span>` in the rail equal to that same count.
5. Run `python check.py`.

### Adding a review

Delivered exercises get graded, and the grade is published as its own page
rather than sent as a message. The flow is:

1. Read the committed `exercises/python/lessonNN.py` and **run it** — every
   claim in a review should come from an execution, not from reading.
2. Write `docs/reviews/NN-revisao.html` using the same skeleton as a lesson,
   with `<body data-lesson="NN-revisao" data-base=".." data-delivery="reviewed">`.
   Open with a verdict and a per-exercise table, then one
   `<article class="act">` per finding.
3. Where an answer was wrong, do not stop at the fix: add an article that
   re-teaches the underlying concept slowly, with the real output alongside.
   That is the point of the page.
4. In `assets/course-data.js`, set the lesson's `delivery` to `"reviewed"` and
   its `review` to the new path. The badge on the lesson, in the tree and on the
   index card becomes the link to it.
