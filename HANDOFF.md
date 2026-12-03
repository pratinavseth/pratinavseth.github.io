# Handoff: pratinavseth.github.io

State as of 4 Dec 2026 (first written 19 Oct 2026). Live at https://pratinavseth.github.io, built from `dev-stable` by GitHub Actions.

## Current state

- The site is an **Astro 7 + TypeScript** rebuild of the old Jekyll site, live since 19 Oct 2026.
- `astro` and `dev-stable` point at the same commit and are what is live. `dev-stable` is now the repository's **default branch** (changed 24 Nov 2026), so the daily Scholar crawler and site rebuild run. `main` is the stale February 2025 Jekyll version.
- 24 Nov 2026 (update 4 Dec 2026: this work is already merged into `astro`/`dev-stable` and live; `polish-local` has no commits beyond `astro`): branch `polish-local` held work that was local until the owner approved. It contained: the brick-wall headshot on the home page and share card; shorter paper `<title>` tags; a font preload (home layout shift on phone 0.23 to 0); smaller Talks photos; the Collaborators & mentees section restructured (stats strip, repeat co-authors, one-paper co-authors) with six more mentees tagged on the owner's say-so (Abhivansh Gupta, Areeb Ahmad, Aryan Sood, Deeraj S K, Ashim Dhor, Shreeyans Arora); a Speaking page (`/speaking/`: topics, bios, headshot download), a paper-notes feed (`/papers.xml`), schema.org Dataset markup for Alberta Wells and a software list on Experience, a Writing page with topic filters that now always shows in the menu, the profile photo is IMG_1974 (eyes open), chosen by scoring every 2025-2026 photo on face size, blink, gaze, pose, sharpness, exposure and background, with a measured exposure correction (the old brick-wall photo was rejected as dated, the first Vienna DP had closed eyes; scoring script `dpscore.py` was in the session scratchpad and is not saved); a "Student communities" photo section on Talks (Research Society MIT Manipal and The Data Alchemists, plus two more AAAI and Bosch photos); and one published-ready post written from the owner's AI Safety India slides (`how-i-got-into-ai-safety`, `draft: false`, eight slide images in `src/assets/images/talks/`; every number checked against the deck; the slides PDF is NOT hosted: the owner first approved it, then asked for Paris and the WWW 2027 submissions to be left off the site, and the deck mentions both (slides 2, 33, 44 and 49) plus an internal tool name (slide 50), so a compressed copy is held at `claude-resume-kit/ai-safety-india-slides-compressed-HELD.pdf` until he re-exports an updated deck), and three draft posts (`running-the-lexsi-hackathon`, `do-compliance-checkers-read-the-rule`, `what-we-learned-about-tabular-foundation-models`; the last two are built only from paper abstracts with every number checked, the first two facts only, with YOUR VOICE comments where the owner must add the why; both `draft: true`, so hidden in the live build and visible only in `astro dev`); an "In plain words" summary on 42 paper pages and a "Paper notes" feed on the Writing page, from `src/data/plain.yaml` (each restates only its abstract; the other 20 papers have no abstract on file, so no summary: add one only from the paper's own text); `llms.txt` with a current-role section and per-paper role labels; the draft post labelling under-review papers; arXiv ids for eight papers (CoReFusion, Orion-BiX, SafeTune, Provenance-Grounded Gating, LapGSR, SELF-PERCEPT, SSS at SemEval, RSM-NLP at BLP) with their abstracts; and a fix so `scripts/fetch-abstracts.mjs` no longer sends the owner's email address to arXiv. When the owner approves and it is pushed, change this bullet to say it is live.
- GitHub Pages source is **GitHub Actions** (`.github/workflows/deploy.yml`). Every push to `dev-stable` or `main` deploys in about 2 minutes.
- **4 Dec 2026 CV-sync edits are uncommitted on `astro` and were never built** (Node 22 is not installed; checked only by a Python script for YAML, schema fields, paper-id references and counts). Run `OFFLINE=1 npm run build` and look at the home and Experience pages before committing or pushing.
- Last full check (24 Nov 2026): 0 type errors, 69 pages built, 22 rendered checks clean, no layout overflow at 1366px or 390px, 0 axe (WCAG A/AA) violations, every meta description 160 characters or fewer.

## How it works

Everything on the site is generated from data files. Pages never hand-type a number.

| To change | Edit |
|---|---|
| Papers | `src/data/publications.yaml` (validated by `src/content.config.ts`; a bad field fails the build) |
| Abstracts | `src/data/abstracts.json` (`npm run fetch:abstracts`) |
| Experience roles | `src/data/experience.yaml` (`theme` = bold one-liner; text may use `{stars}`, `{libraryCount}`) |
| Stack diagram on Experience | `src/data/systems.yaml` |
| Libraries (logo, role, repo) | `src/data/libraries.yaml` |
| News, talks, education | `news.yaml`, `talks.yaml`, `education.yaml` |
| Collaborator roles | `src/data/collaborators.yaml` (counts come from papers) |
| Bios | `src/data/bio/*.md` (`{peerReviewed}`, `{citations}`, `{stars}` filled at build) |
| Name, links, analytics | `src/config/site.ts` |
| Blog | `src/content/posts/*.md` (`draft: true` hides it from the live site and the menu) |
| Figures and logos | `src/assets/images/` (Astro resizes them to WebP) |

At build time:
- **Citations** come from the `google-scholar-stats` branch, falling back to `src/data/scholar-snapshot.json`.
- **GitHub stars** come from the API, falling back to the numbers in `libraries.yaml`.
- `OFFLINE=1 npm run build` skips both fetches.

Every paper gets its own page with Google Scholar `citation_*` tags, ScholarlyArticle JSON-LD, BibTeX and a 1200×630 share image. `llms.txt` and the sitemap are generated too.

## Running locally

The system Node is 16, but Astro needs 22.22 or newer. **Install Node 22 LTS** (nodejs.org). Portable copies in temp folders get cleaned up: the one in the original handoff disappeared within a month.

```bash
npm install
npm run dev      # drafts visible
npm run build    # astro check + build
```

## Paper data and the CV

The Overleaf CV project (`bib/*.bib`, `notes/papers-status.md`, `notes/website-update.md`) is the source of truth for paper statuses, venues and authorship. `publications.yaml` was synced to it again on 4 Dec 2026 (titles, author order, equal-contribution marks, venues, years, links): 61 papers with the owner as author, 41 peer-reviewed (the CV bib still lists Faithfulness Is Not Actionability as Under Review; the owner reported its XAI4science acceptance on 4 Dec, so the site is one ahead until the bib is updated). Deliberate differences: InterpSuite is not listed (internal name), and the Gemma 4 team report is listed as a team release (its link now points to the lexsi.ai technical report; the OpenReview link belongs to The Last Mile of Model Safety). Kept as on the site, not as in the bib: C-ΔΘ (bib C-Δθ), Orion-BiX (bib Orion-Bix), no senior-author marks (the bib's `**`), and DLBacktrace (IJCNN) without the bib's "all authors contributed equally" note.

## Decisions the owner made (keep them)

- **Design:** keep the original identity (paper `#f4f4f0`, ink, hazard red `#e61919`, square corners, Archivo Black / IBM Plex Sans / JetBrains Mono) with an editorial hero and data-led sections.
- **Pitch:** "Trustworthy AI, from the data to the deployed agent". Current focus is safety, alignment, interpretability and agents. Tabular foundation models and the climate, medical, NLP and vision work sit under "earlier research".
- **Calls to action:** "research collaborations" and "talks" are stated openly. Jobs and advising are only implied. Contact is email plus LinkedIn.
- **Never name internal tools.** Write "pruning library", "quantization library" and "post-hoc interpretability library". No client or regulator names; describe domains only. Exception since 4 Dec 2026: **Lexsi Mason** is public (first public release v2.0.0, 30 Nov 2026, https://lexsi-labs.github.io/Mason/) and is named; it is proprietary, so never call it open source.
- **`myRole` on papers:** `lead` = first author or main hands-on contributor; `senior` = mentored the first author or led the design. The owner confirmed every value.
- **Library roles** were confirmed by the owner and are listed in `libraries.yaml`. They must match `systems.yaml` and `experience.yaml`.
- **Writing:** US spelling (paper titles stay as published), no em-dashes, no filler words, no invented claims about the owner.
- **Process:** the owner prefers decisions asked one question at a time, with a recommended option.

## Owner instructions applied on 24 Nov 2026 (keep them)

- AryaXAI and Lexsi Labs are the same organisation: never present them as two employers. Write "Lexsi Labs (then AryaXAI Alignment Labs)" for 2024-25 (affiliation labels all say Lexsi Labs).
- Profile photo: the whole of IMG_1974 at 3:4 (`public/images/profile.jpg`, 720x960), not a crop; favicons and app icons are a tight face crop of the same photo. The owner dislikes close-ups.
- Thank-you list on the journey post is the owner's own list (students and mentors: Ujjwal Verma, David Rolnick, Abhilash Pai, Rakshith Satish, Koustav Mullick, Amit Kale, Vidya Rao, Poornima P.K., Ananta Mahapatra, Vijay Kumar B.R.; then Mars Rover Manipal, the Research Society, The Data Alchemists, Vinay Kumar Sankarapu and everyone at Lexsi Labs). Do not add names.
- Paper count is said as "60+" in all public wording (`stats.papersLabel` in `src/lib/pubs.ts`, the CV PDFs, `llms.txt`, the master profile); exact counts remain only on the Publications filter chips and result counter. The owner's deck says 60; the data holds 61.
- The email address is not printed as `user@host` anywhere in the site HTML, structured data or `llms.txt` (spam from SEO and website-maker senders). It shows as "seth.pratinav [at] gmail [dot] com" (`emailText` in `src/config/site.ts`), and the Email link and button build the real `mailto:` in the browser on hover, focus or tap. The Person JSON-LD has a `contactPoint` pointing to `/#contact` instead of `email`. The CV PDFs still print the address (recruiters and applicant-tracking systems need it), as do GitHub, Scholar and arXiv, so spam can still arrive from those. A separate alias for the site would be the stronger fix; the owner has not chosen one yet.
- No mention of Paris anywhere (his location is "India (remote)"; co-author affiliations no longer say Paris).
- Group size: superseded on 4 Dec 2026, see below.
- Under-review venues: superseded on 4 Dec 2026, see below.
- CircuitKIT is accepted to the AAAI-27 Demonstrations track (venue and news updated).
- Public note, worded neutrally on purpose (do not mention the employer or the reason): he will not attend NeurIPS 2026 in person, although several papers were accepted to its workshops (Talks page and News).
- (Resolved 4 Dec 2026: the Overleaf CV was updated by the owner; see the next section.)

## Owner decisions applied on 4 Dec 2026 (keep them)

- **CV sync.** Papers follow the Overleaf CV bibs (clone of 4 Dec 2026). Removed at the owner's request: "Evaluating Rule Adherence in Language Model Compliance Detection" and "Synthetic, Verifiable Environment for Training and Evaluating Policy-Grounded Insurance Agents". LegalSearchGym is now "Mask the Passages: Distilling Small Search Agents for Multi-Hop Contract Questions" (id `mask-the-passages`). Added: "The Last Mile of Model Safety: Targeted Model Repair" (first author, OpenReview preprint) and "Agentic Weight-Space Editing" (co-first with Ashim Dhor). Faithfulness Is Not Actionability lists Hem Gosalia first (owner role: senior) and is accepted as a poster at the XAI4science Workshop, NeurIPS 2026. DLBacktrace v2 is dated 2025 as in the bib.
- **Never name ICLR 2027 or WWW 2027 for submissions.** Venues read "Under Review"; notes read "Extended version under review". Reviewer service (ICLR 2027 reviewer) stays.
- **Counts.** Public wording stays "60+ papers". 2026: first author on 7 papers (one sole-authored), co-first on 3. Group output in 2026: 36 papers, 19 accepted so far (18 in the CV of 4 Dec plus the XAI4science acceptance).
- **Group size:** the Model Science group is "about 30 people". The AI Safety & Alignment team line "8 full-time researchers and 16 interns so far" stays. Do not write "15+" or "30+".
- **Hackathon** (official wrap-up numbers): 2,023 participants from 83 countries, 1,745 registrations, 369 submissions (all released openly), 43 full papers, 20 finalists, 5 winners, about 7,000 GPU-hours, 369 open model and dataset collections on Hugging Face. Never write "400+".
- **Mason:** the owner leads Mason and its R&D and product team (10+ members), is release owner, and wrote most of the agent backend and control plane, the terminal client and the benchmark harness.
- **Licenses:** SafeTune, CircuitKIT, CuratorKIT, AuditKIT and AgentTune are source-available (Lexsi Labs Source Available License); AlignTune and TabTune are MIT. Say "public" or "source-available" for the safety libraries, never "open-source".
- **Mars Rover Manipal:** Senior Researcher, co-led the AI Research Wing, Jun 2021 to Dec 2023. Wells Fargo (Dr. Amit Agarwal) and NEC Labs & IIT Roorkee (Dr. Vijay Kumar B.R.) are collaborations, not positions. Workshop reviewing range is 2022-25.
- **Journal name** is "Scientific Reports", not "Nature Scientific Reports".
- **CV PDFs not replaced.** The 4 Dec builds (`Desktop/goal-switch-notes/CVs/latex_dec2026/resume.pdf` and `resume-condensed.pdf`) contain no internal tool names, but they mention Paris (full CV: the Leadership & Scope line, the Jul 2025 to Mar 2026 team line and the 2024-25 hiring line; condensed: the leadership line). `public/files/` still serves the 24 Nov PDFs, which are stale (old counts, 400+, 15+ people). Re-export without Paris, then copy them over the same filenames.

## Open items

1. **Papers without figures** (text tiles): the-off-switch-failure, document-as-function, brief, sailing-through-spectra, mask-the-passages, wording-risk-underwriting, directional-heterogeneity-multilingual-safety, mechanistic-flinch, three-steps-to-no, the-last-mile-of-model-safety, agentic-weight-space-editing. Needs the PDFs (none are on arXiv, and OpenReview blocks automation). Crop the main figure to `src/assets/images/<id>-fig.png` and set `image` and `imageAlt`. A figure-less paper can set `short:` for its tile label.
   **Plain-words summaries still missing for 19 papers** that have no public abstract the assistant could read (CVF returned 403, AAAI is behind bot protection, OpenReview blocks automation): paste the abstracts and add entries to `src/data/plain.yaml`.
2. **Draft posts** (`what-survives-post-training`, `how-i-got-into-ai-safety`, `running-the-lexsi-hackathon`, `do-compliance-checkers-read-the-rule`, `what-we-learned-about-tabular-foundation-models`) need the owner's voice before setting `draft: false`. The slides for the AI Safety India talk are promised by the owner: build a talk page and recap post from them (the decks listed in the media kit README are not readable from the assistant's account).
3. **GoatCounter:** set `goatcounter` in `site.ts` once the owner signs up.
4. **Paper coverage was checked on 24 Nov 2026** against alphaXiv (52 papers: 41 arXiv, 11 other) and Hugging Face (15): nothing is missing from the site. The eight arXiv ids above are not in the Overleaf `.bib` files yet, so add them at the next CV sync. arXiv's API rate-limits (HTTP 429); use the alphaXiv profile page instead.
5. **Search consoles:** verify in Google Search Console, submit `sitemap-index.xml`. Bing was pinged through IndexNow on 24 Nov (key file `public/da6fc9e7656707d8213521d90c4cb207.txt`); Bing Webmaster Tools verification is still open. Older profiles (ResearchGate, Linktree, alphaXiv, Stackforce, Scholar affiliation) still show old numbers and titles.
6. **Scholar crawler:** fixed on 15 Nov (`bibtexparser` pinned below 2, Python 3.12, 20-minute cap), but Google blocks GitHub's runners, so it mostly times out. Refresh `src/data/scholar-snapshot.json` from a local machine every month or so (`scholarly`, see `google_scholar_crawler/main.py`).
7. **Overleaf CV:** resolved on 4 Dec 2026. The CV now uses the official hackathon numbers and the site was synced to it. Still to do in the bib: mark Faithfulness Is Not Actionability as accepted (XAI4science, NeurIPS 2026), then re-export the PDFs without Paris (see above).
8. **Not used from the media kit on purpose:** hiring and promo posters, QR codes, alternate logo crops, near-duplicate event photos, and the alignment-and-safety-stack diagram (it labels AlignTune "ICLR 2026 SPOT workshop", which is wrong; fix the label, then it can go on Experience).

## Outside this repo

- `Downloads\claude-resume-kit\MASTER-PROFILE.md` is the resume source of truth, generated from this repo's data. Regenerate it after data changes: `python regen_master_profile.py <repo path>` (in the same folder; regenerated 24 Nov 2026).
- `Downloads\claude-resume-kit\output\` holds `pratinav_seth_cv_full.pdf` (9 pages) and `pratinav_seth_cv_condensed.pdf` (2 pages), built from the Overleaf CV of 15 Nov 2026 (sources in `overleaf-2026-11-15\`). `website-copy\` is the same CV with the internal interpretability-library name replaced, and is what `public/files/` serves. The October resumes and `CRITIQUE.md` are in `archive-2026-10-19\`.
- Skills installed in `~/.claude/skills`: resume-tailoring, resume-tailoring-rs, resume-tailor-master-profile, humanizer, detect/remove/score-ai-slop, scientific-deslop, write-content, plus the earlier resume, SEO and GEO sets. `Downloads\resume-toolkit` and `Downloads\claude-resume-kit` are workspace kits; open Claude Code inside them to use their skills.

## Gotchas

- **Heredocs in this Windows shell drop backslashes** (for example `\t` in `\textbf`). Write Python or LaTeX edits to a file and run the file.
- **arXiv API rate-limits bursts.** `fetch-abstracts` falls back to reading individual pages 3 seconds apart.
- **OpenReview requires a human browser check**, even in a headed Playwright browser.
- **Port 4321 may be taken** by another local Astro preview (the banquet site), so preview may land on 4322.
- **The antislop skills** need `skills/remove-ai-slop/references/` inside each installed skill folder, or the counter silently finds nothing.
- **The portable Node folder in a session scratchpad can be cleaned mid-session** (npm's files disappear, `node.exe` stays). `node node_modules/astro/bin/astro.mjs build` still works without npm.
- **`bibtex` must run on every multibib group** (`for a in $(grep -l bibdata *.aux)`), not just `resume.aux`, or the full CV builds with 60+ undefined citations.

- 4 Dec 2026: favicons and app icons are now a PS monogram (white Archivo Black on hazard red #e61919, square), not the face crop, at the owner's request (generator: make_icons.py in the session scratchpad; 16/32/48 ico, 16/32 png, 180 apple-touch, 192/512 android).
