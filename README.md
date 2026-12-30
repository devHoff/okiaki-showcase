# okiaki

**An AI teacher that explains out loud while drawing on a whiteboard, live. Interrupt whenever you get lost.**

[Website](https://okiaki.com) · [Join the free waitlist](https://okiaki.com/#lista)

> **This is a showcase repository.** It describes the product and contains no source code. The okiaki codebase is private.

<!-- PLACEHOLDER 1: HERO. Replace the block below with: <img src="media/hero.png" alt="okiaki whiteboard during a lesson" width="100%"> -->
> 🖼️ **[PLACEHOLDER 1: hero screenshot]** The whiteboard mid-lesson, with the teacher visible. File: `media/hero.png`

## The problem

Millions of Brazilians study for highly competitive exams: ENEM and ITA for university, OAB for law, and selection exams for banking and medicine. Much of that study happens alone, with recorded classes and PDFs.

A recorded class can't answer a question. A chatbot can, but usually with a wall of text, which is a poor way to understand a force diagram, a circuit or the area between two curves.

okiaki is built around the moment a student says *"I didn't get it."* It answers the way a good teacher would: by talking, drawing, and trying a different drawing if the first one didn't work.

## What it does

A student brings a topic or an exam question. The teacher starts explaining aloud and builds the drawing on the board as the explanation unfolds. The student can cut in at any point, by voice or by typing, and the lesson continues from that question.

<!-- PLACEHOLDER 2: DEMO VIDEO. Replace the block below with a link or an uploaded video, 30 to 60 seconds. -->
> 🎬 **[PLACEHOLDER 2: short demo video]** One question, start to finish, with sound, including one interruption. 30 to 60 seconds.

## Features

**The lesson**
- Spoken, step-by-step explanations drawn in real time
- Interruptions at any moment
- An animated teacher who is present on the board

**The whiteboard**
- Infinite canvas, so a lesson can grow in any direction
- Visual styles that change with the subject
- Geometry, charts and maps
- Physics: forces, circuits and optics
- Chemistry: molecules
- Code for technology subjects
- 3D solids controlled by voice

**Studying over time**
- A personal student area
- Spaced repetition, with reviews after 1, 3, 7 and 14 days

<!-- PLACEHOLDER 3: GIFS. Replace each cell with: <img src="media/NAME.gif" alt="..." width="100%"> -->
| Drawing in real time | Student interrupts | 3D solid by voice |
| :---: | :---: | :---: |
| 🎞️ **[PLACEHOLDER 3a]** `media/drawing.gif` | 🎞️ **[PLACEHOLDER 3b]** `media/interruption.gif` | 🎞️ **[PLACEHOLDER 3c]** `media/solid-3d.gif` |

## How it works

This is a deliberately simplified view.

```mermaid
flowchart LR
    S([Student]) <-->|voice, text, drawings| B[Browser<br/>whiteboard, audio, teacher]
    B <-->|real-time connection| V[Server]
    V <--> A[AI models]
    V <--> D[(Database<br/>accounts and progress)]
```

1. The student speaks or types a question.
2. The server handles the session and talks to the AI models.
3. The browser plays the voice, draws on the board and animates the teacher.
4. Progress is saved so topics can come back for review.

### Stack

| Area | Technology |
| --- | --- |
| Front end | JavaScript, HTML and CSS, with no UI framework |
| Drawing | SVG and Canvas |
| Audio | Web Audio API |
| Real time | WebSockets |
| Back end | Node.js |
| Data | PostgreSQL |
| Hosting | Vercel |

### What makes it hard

- **Voice and drawing share one timeline.** A diagram that appears too early or too late makes the explanation harder to follow.
- **A lesson has to survive interruptions.** The teacher must stop, answer and carry on without losing the thread.
- **Drawings have to be right.** A slightly wrong triangle or circuit teaches the wrong thing.
- **Every subject draws differently.** A molecule, a map and a block of code each need their own visual language on the same board.

## Status

| | |
| --- | --- |
| Website | Live at [okiaki.com](https://okiaki.com) |
| Waitlist | Open and free: [join here](https://okiaki.com/#lista) |
| App | In development, not yet open to the public |

The product and website are in Brazilian Portuguese.

<!-- PLACEHOLDER 4: SCREENSHOTS. Replace each cell with: <img src="media/NAME.png" alt="..." width="100%"> -->
| Subject styles | Student area |
| :---: | :---: |
| 🖼️ **[PLACEHOLDER 4a]** `media/subject-styles.png` | 🖼️ **[PLACEHOLDER 4b]** `media/student-area.png` |

## About

okiaki is built by **Arthur Hoffmann** ([@devHoff](https://github.com/devHoff)).

If you are a recruiter or a technical founder and want to know more, I'm happy to walk you through the product.

<!-- PLACEHOLDER 5: CONTACT. Replace the line below with a LinkedIn link or a public email address. -->
> ✉️ **[PLACEHOLDER 5: contact link]**

## Copyright

© 2026 Arthur Hoffmann. **All rights reserved.**

This repository is not open source and no license is granted. See [COPYRIGHT.md](COPYRIGHT.md).
