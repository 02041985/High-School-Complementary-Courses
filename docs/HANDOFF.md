# High School Complementary Courses: hand-off note

High School Complementary Courses (Alberta senior high option courses) was built from the High School English project chat on 23 Oct 2026, as the companion to Middle School Complementary Courses.

## Where it lives
- Teacher site: https://highcomplementary.millardmiddleschoolmaths.live/ (students: /student; /teacher goes to the shared portal)
- GitHub: 02041985/High-School-Complementary-Courses (push to main deploys)
- Vercel: project highschool-complementary, team MWIC
- Supabase: engine-crew-planner (shared). App key `complementary_hs`; classes have subject 'complementary_hs', grade 10–12 and the course key in `course`; lesson keys look like FSL20.A1_0; teacher documents use the hcc: prefix. In the portal the courses sit beside the middle school ones under Fine Arts, Career and Technology (CTF and CTS), Outdoor Education, Ethics and Social Sciences, and Languages.

## What's in it
- 27 courses: Art, Drama, General Music, Instrumental Music, CTS (introductory, intermediate, advanced), French 10-20-30 (nine-year), Spanish and Chinese (Mandarin) Language and Culture 10-20-30 (nine-year), General Psychology 20, Experimental Psychology 30 and Sociology 20.
- 108 outcomes (four units per course), paraphrased from the Alberta programs of study and tagged with program components. CTS outcomes are the shared CTS expectations (safety, design process, quality, careers); teachers pair them with the specific 1-credit CTS courses their school offers.
- 324 built-in lessons: all 3 lessons of every outcome. Lesson 1 of each outcome came from the original build and the 16 Nov 2026 additions (`source/src/*_more*.txt`); lessons 2 and 3 were added in December 2026 (`source/src/hs_<course>_rest.txt`). To rebuild or change lessons, run `python3 source/build_lessons.py . source/src/<file>.txt` from the repo root: it merges into `api/_lessons/<code>.json`, replacing only lessons with the same number, and regenerates `all.js`. (The older `source/parse.py` no longer covers every outcome.)
- Not included: three-year language programs (for example Spanish 10-3Y for beginners), Personal Psychology 20, Sociology 30, Social and Cultural Anthropology, Religious Studies, Knowledge and Employability and locally developed courses. Any of these can be added the same way.

## Source
`source/parts/*.js` are concatenated into `source/data.js`. Lesson sources are in `source/src/`.

## Still to do by the owner
- Vercel → highschool-complementary → Environment Variables: ANTHROPIC_API_KEY and GRADER_SECRET are set. If `/api/health` shows `"accepted":false`, the key has been revoked or mistyped: paste a new one and redeploy.
- Supabase → Authentication → URL Configuration: add https://highcomplementary.millardmiddleschoolmaths.live/** to Redirect URLs.

## Lessons 2 and 3 of each outcome (in progress, started 16 Nov 2026)
- Sources: `source/src/<course>_l2*.txt` (same format as the other source files; mc lines list the correct option first).
- Build: `python3 source/build_lessons.py . source/src/*_l2*.txt` merges lessons into `api/_lessons/<code>.json` and regenerates `all.js`. It prints `lessons N/324`.
- Done: Art 10 (all 12 lessons). Next: Art 20, Art 30, Drama, Music, Band, CTS, Psychology, Sociology, French, Spanish, Mandarin.
