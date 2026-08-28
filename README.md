# Juz 29 — Complete Learning System

A self-contained, single-file HTML application for studying **Juz 29** of the Quran (Surahs 67–77, Al-Mulk through Al-Mursalat) — comprehension, key vocabulary, guided recitation, memorization support, Tajweed rules, and Tafsir Ibn Kathir, all in one offline-capable app built on the same engine as the companion Juz 30 system.

No installation, no server, no build step. Open the HTML file in any modern browser, or host it as a static page.

---

## What's Inside

- **431 ayahs** across all 11 surahs of Juz 29, Tanzil-verified against the authoritative Uthmani text
- **865 keyword/vocabulary entries** — every one individually verified to match real text in its ayah, combining hand-authored root/grammar notes with corpus.quran.com frequency data, and specifically audited so that every meaningful English word in the translation has a corresponding Arabic entry (not just the words that happened to seem interesting)
- **63 pages of Tafsir Ibn Kathir**, in plain-English summary (not verbatim translation), spanning all 11 surahs — page count per surah is always odd (3–9 here) and driven by how much genuinely distinct commentary exists, not by how long the surah is
- **Full Tajweed tagging** on every ayah — Ghunnah, Idghaam, Iqlab, Ikhfa, Qalqalah, Madd, Tafkheem, and Waqf rules, each explained in a dedicated in-app guide with real examples
- **Continuous recitation audio** — Sheikh Ibrahim Akhdar, per-ayah and Play-All-Juz modes, with correct Bismillah handling before every surah except Al-Fatihah-style openers (not applicable here, but the same engine logic applies consistently across every surah)

## Surahs in This Juz

| # | Surah | Arabic | Type | Ayahs | Keywords | Tafsir Pages |
|---|---|---|---|---|---|---|
| 67 | Al-Mulk | الملك | Meccan | 30 | 192 | 9 |
| 68 | Al-Qalam | القلم | Meccan | 52 | 120 | 7 |
| 69 | Al-Haqqah | الحاقة | Meccan | 52 | 97 | 7 |
| 70 | Al-Ma'arij | المعارج | Meccan | 44 | 71 | 5 |
| 71 | Nuh | نوح | Meccan | 28 | 62 | 5 |
| 72 | Al-Jinn | الجن | Meccan | 28 | 62 | 5 |
| 73 | Al-Muzzammil | المزمل | Meccan | 20 | 51 | 3 |
| 74 | Al-Muddaththir | المدثر | Meccan | 56 | 65 | 5 |
| 75 | Al-Qiyamah | القيامة | Meccan | 40 | 40 | 7 |
| 76 | Al-Insan | الإنسان | Medinan | 31 | 54 | 5 |
| 77 | Al-Mursalat | المرسلات | Meccan | 50 | 51 | 5 |
| | **Total** | | | **431** | **865** | **63** |

## Learning Modes

Each surah offers four ways to engage with the text, switchable at any time:

- **Understand** — Arabic text, English translation, and highlighted keyword vocabulary side by side
- **Key Words** — focused vocabulary drilling, root meanings and grammatical notes for every tagged word
- **Recite** — guided listening with synchronized highlighting, per-ayah or continuous playback
- **Memorize** — progressive text-hiding to test recall

Each surah also has an **Overview** tab (key themes) and a **Tafsir of Surah** tab (paginated Ibn Kathir summary), alongside the four learning modes.

## Continuous Playback

- **Per-surah Play All** — plays every ayah of the current surah in sequence
- **Play All Juz 29** — plays straight through all 431 ayahs across all 11 surahs, automatically navigating between surahs, with the Bismillah recitation correctly inserted before each surah's first ayah
- **Pause / Resume**, separate from Stop — pausing keeps your position and keeps the screen awake; Stop resets fully
- Sticky progress bar, Screen Wake Lock (keeps the display on during playback), and Media Session integration (lock-screen and Bluetooth playback controls)

## Progressive Web App

Add to your home screen for an offline, full-screen experience. The manifest is generated dynamically at load time, so it works correctly regardless of where the file is hosted. iOS Safari has no automatic install prompt (a platform limitation, not something this app can work around), so a one-time dismissible banner guides iOS users through the manual "Share → Add to Home Screen" steps.

## Recitation Assessment ("Record & Rate")

The in-app UI for recording your own recitation and comparing it against the reference is present and functional, using the same backend as the Juz 30 system. **One limitation worth knowing**: that backend's cached reference profiles were built specifically for Juz 30's surahs. For Juz 29, assessment currently falls back to on-device comparison rather than the fuller backend-assisted scoring — extending the backend with Juz 29 reference profiles is a known next step, not yet done.

---

## Attribution & Sources

- **Arabic text**: [Tanzil.net](https://tanzil.net) Uthmani script, cross-checked against the authoritative source for every ayah in this Juz
- **Recitation audio**: [everyayah.com](https://everyayah.com), Sheikh Ibrahim Akhdar (32kbps)
- **Word frequency data**: derived from [corpus.quran.com](https://corpus.quran.com)
- **Tafsir**: Ibn Kathir, summarized here in plain English in our own words — not a verbatim translation of any specific published edition. Scholars and teachers should cross-check against the original for anything requiring precise citation.

## Notes on Accuracy

- Every ayah's Arabic text has been checked against Tanzil at the character-skeleton level; the process surfaced and fixed several real encoding edge cases in Arabic hamza representation along the way (documented in the project's build runsheet).
- Keyword coverage went through a dedicated **translation-completeness audit** for every surah — systematically checking that every meaningful word in the English translation has a matching Arabic entry, rather than relying on hand-selection or frequency data alone. This caught real, specific gaps (missing subjects, missing main verbs, inconsistent coverage of repeated verses) that earlier passes had missed.
- Tafsir page counts are **always odd, never more than 11**, and are sized to how much genuinely distinct commentary Ibn Kathir actually offers for that passage — not to the surah's length. A short surah with rich commentary can get more pages than a longer one with less to say.
- This file shares its engine with the companion **Juz 30 Complete Learning System** — the same learning modes, Tajweed system, keyword highlighting, and playback architecture, applied to a different eleven surahs.
