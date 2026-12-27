# OkuTakip – Reading tracker and student progress platform

OkuTakip helps teachers follow how primary-school children develop in reading, and lets
families see their own child's progress at home.

**Live:** https://bircanbektas.github.io/okuma-takibi/

![Teacher overview: students, reading speed and topics](screenshots/overview.png)

![A student's reading history with the class target range](screenshots/student-progress.png)

*The screenshots use made-up sample students, not real data.*

It is also my graduation project at Okan University (CENG/SWE 497). The goal is
educational equity: more reading practice for children who have less support at home,
with attention to both reading fluency and comprehension.

## Features

**For teachers**
- Student list with class, school and an optional family e-mail
- One-minute reading test with a timer; with a chosen text, the words read and the
  mistakes are counted on the text itself
- Reading text library, including your own texts
- Enter past results one by one, or paste notes from a phone in bulk
- Topic tracking per lesson
- Overview of every student's latest results and progress charts

**For families**
- A family member signs up with the e-mail the teacher entered and, after verifying it,
  sees only their own child's progress

## Speech recognition experiment

[`experiments/asr`](experiments/asr) is a feasibility test page for the next step: Turkish
read-aloud speech is turned into text in the browser with Whisper and compared with the
text, marking words as correct, unsure, wrong, skipped or added. The audio is never sent
to a server. Results can be downloaded as CSV.

## Built with

- HTML, CSS and JavaScript in a single `index.html`, no framework
- Firebase Authentication (e-mail and password, e-mail verification) and Cloud Firestore
- Firestore security rules in [`firestore.rules`](firestore.rules): a family sees a
  child only when the e-mail matches its verified account
- Progress charts drawn as SVG, without a chart library
- Hosted on GitHub Pages

The interface is in Turkish.

## Status

The site is a working prototype. As part of the graduation project, the design was
completed in the fall 2026 term; the implementation (leveled text library, speech
feedback) follows in the next term.
