<img src="Code_Generated_Image.png" alt="ClassLingua" width="100%">
# ClassLingua — Classroom Language Learning Platform

**ClassLingua** by **EXstudio** is a mobile-first EdTech web application built for school classes, language teachers, and private tutors. Unlike generic language apps with fixed curricula, ClassLingua lets any teacher upload their exact classroom vocabulary and grammar curriculum in seconds—and syncs it instantly to every student's smartphone with personal progress tracking.

**[Launch Live Demo](https://exstudio-era.github.io/classlingua/)**

> **Quick Demo Access:** Class Login `5А` · Password `1234` (or click the one-tap demo button on the login screen)

---

## Why ClassLingua?

- **Built for real classrooms:** Teachers spend hours preparing flashcards, matching sheets, and grammar drills manually—while apps like Duolingo cannot follow a specific school textbook or lesson plan.
- **Zero-friction onboarding:** Students open a single URL on any smartphone or desktop browser—no app store downloads, no email verification barriers.
- **Universal across 14 languages:** Supports any language pair across Bulgarian, English, Spanish, German, Portuguese, French, Italian, Ukrainian, Russian, Polish, Turkish, Greek, Dutch, and Czech, with automatic Web Speech API pronunciation.

## Key Features

### Classroom & Role Management
- **Teacher (Administrator) & Student Roles:** The class creator automatically becomes the class Administrator, with an optional Student role toggle to test lessons and track their own stats.
- **Guest Mode + Personal Student Accounts:** Anyone joining a class can practice immediately in Guest Mode (no stats saved), or create a personal Name + Password profile inside the class via the Settings menu to save individual stars, accuracy, and completion progress.
- **Real-Time Cloud Sync:** Powered by Supabase so newly added topics, words, grammar drills, and student accounts sync across all devices automatically.

### Vocabulary Trainer (6 Interactive Sub-Lessons + Full Run)
Each classroom topic is broken into 6 standalone, repeatable sub-lessons (or playable end-to-end):
1. **Flashcards (2 rounds)** with native target-language audio pronunciation.
2. **Multiple-Choice Quiz** (Source → Target).
3. **Reverse Quiz** (Target → Source with audio).
4. **Match Pairs** (batches of 5 pairs with haptic-style error shake feedback).
5. **Written Translation** (Target → Source, forgiving case/punctuation check).
6. **Active Recall Writing** (Source → Target, automatically re-queuing mistakes for reinforcement).

### Grammar Trainer (12 Tenses & 540+ Built-In Exercises)
- **Complete 12-Tense Curriculum:** Child-friendly cheat sheets (usage, formula, audio example) and 3 sub-lessons per tense (Sentence Assembly Target → Source, Sentence Assembly Source → Target, and Flexible Written Translation supporting contractions).
- **All-12-Tenses Mix Mode:** Randomized review combining word-bank assembly and written input with on-demand tense/formula hints.
- **Bulk Import for Teachers:** Paste lists of vocabulary pairs or grammar sentences (`Source — Target`) to populate lessons in seconds.

### Engagement & Mobile UX
- **Interactive Sloth Mascot:** Animated 4-state companion that cheers and waves on correct answers/completed lessons and reacts gently when mistakes happen.
- **Multilingual Interface:** Instant UI switching between Russian (`RU`), Bulgarian (`BG`), and Ukrainian (`UK`).
- **Native-Like Mobile Navigation:** Full Android/browser Back button support and exit confirmation dialogs during active lessons.

## Tech Stack

- **Frontend:** Self-contained single-file HTML5, Vanilla ES6 JavaScript, Tailwind CSS, Lucide Icons, Web Speech API.
- **Backend & Sync:** Supabase (PostgreSQL + REST API with Row Level Security) with seamless `localStorage` offline fallback and JSON backup/export.
- **Hosting:** Static zero-build deployment on GitHub Pages (compatible with Cloudflare Pages, Netlify, and Vercel).

## Roadmap

- [ ] Teacher analytics dashboard (class-wide leaderboard & weak-word heatmap)
- [ ] Audio listening comprehension drills & spaced repetition (SRS) scheduling
- [ ] Custom grammar topic builder for non-English curricula (Spanish, German, Portuguese)
- [ ] B2B school plans & multi-class teacher workspaces

---

[Live App](https://exstudio-era.github.io/classlingua/)

## Contact & Partnerships

Interested in piloting ClassLingua at your school, collaborating, or discussing investment opportunities?

- **Email:** [mypsyhoua@gmail.com](mailto:mypsyhoua@gmail.com)
- **Telegram:** [@Animahelper](https://t.me/Animahelper)
- **Live Demo:** [https://exstudio-era.github.io/classlingua/](https://exstudio-era.github.io/classlingua/)
