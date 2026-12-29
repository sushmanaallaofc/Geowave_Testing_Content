# Geowave_Testing_Content

Public test fixture for Studio's GitHub import, in three branches, each laying out the
same placeholder course differently so every import code path gets exercised:

- `main` - structured `course.json` + `modules/*.json` + `labs/*.json` + `quizzes/*.json`
- `auto-import-style` - no `course.json`; README + per-topic markdown + `Labs/`/`Projects/`/`Readings/`/`Quizzes/`, the shape Studio's auto-import reads
- `unrecognized-layout` - a shape neither importer recognises, to check Studio fails gracefully

**All content here is placeholder/dummy text, not a real course.** The real course this
was modelled on is kept private.
