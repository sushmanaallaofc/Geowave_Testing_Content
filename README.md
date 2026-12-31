# DEMO1: Sample Course for Import Testing

Placeholder course used to test Studio's GitHub import (auto-import, no course.json).
Assessment: Labs 40% · Quizzes 20% · Final project 30% · Checks 10%.

## Labs

- [Lab 1](Labs/Lab01/Lab01.md): Lab 1.
- [Lab 2](Labs/Lab02/Lab02.md): Lab 2.
- [Lab 3](Labs/Lab03/Lab03.md): Lab 3.
- [Lab 4](Labs/Lab04/Lab04.md): Lab 4.
- [Lab 5](Labs/Lab05/Lab05.md): Lab 5.
- [Lab 6](Labs/Lab06/Lab06.md): Lab 6.
- [Lab 7](Labs/Lab07/Lab07.md): Lab 7.
- [Lab 8](Labs/Lab08/Lab08.md): Lab 8.
- [Lab 9](Labs/Lab09/Lab09.md): Lab 9.
- [Lab 10](Labs/Lab10/Lab10.md): Lab 10.

## Readings and quizzes

Readings are in `Readings/`. Quizzes are in `Quizzes/` (plain question lists - this
format has no interactive quiz support).

## File formats (added 31 Dec 2026, for testing the PPTX fix)

To exercise every file type the auto-import reads (or deliberately doesn't), on top of the
existing `.md` files:

- `Lecture-Intro.pptx` (root) - a dummy PowerPoint, same place as `README.md`/`grading.md`.
- `Readings/m11-module-11.pptx` - a PowerPoint version of the same placeholder style as
  `Readings/m01-module-1.md`, for a direct side-by-side with a Markdown reading.
- `Week1-SectionA-B/t31-topic-11-1.pptx` - a PowerPoint with a table and two slides, in a
  normal topic folder, alongside the `.md` topics already there.
- `Readings/m12-module-12.html` - **deliberately not read by this importer.** Studio's
  GitHub auto-import only reads `.md` and (as of 31 Dec 2026) `.pptx` here; `.html` files are
  only picked up by Studio's other GitHub import screen (browse and pick files one at a time).
  This file is a negative test: it should not show up in the auto-import's item list.

All of it is still placeholder/dummy text, not a real course.
