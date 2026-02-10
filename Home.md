

## Phase 0: Understand the Domain

Before any code, you need to deeply understand what you're building:

**Research these:**
- **Tajweed rules** — learn the main categories (Noon Sakinah rules, Meem Sakinah, Madd, Qalqalah, etc.)
- **Makhaarij al-Huroof** — the 17 articulation points of Arabic letters. This is the core of what you're evaluating
- **How human Tajweed teachers evaluate students** — what do they listen for? What mistakes are most common? Talk to actual Quran teachers if you can

**Output:** A list of the specific pronunciation features you want to detect and evaluate

---

## Phase 1: Audio Fundamentals

You need to understand how voice works as a signal.

**Research these:**
- What is a waveform, sample rate, bit depth
- What are spectrograms and mel-spectrograms
- What are **MFCCs** and why they matter for speech
- What are **formants** and how they differ between Arabic letters
- Basic audio recording from a mic (Web Audio API or PyAudio)

**Tools to experiment with:**
- `librosa` (Python) — load, visualize, extract features from audio
- `Praat` or `Parselmouth` — acoustic analysis
- Audacity — manually inspect recordings

**Milestone:** Record yourself saying Arabic letters, visualize them as spectrograms, and see how ص differs from س visually

---

## Phase 2: Get Reference Data

This is critical. You need "ground truth" correct recitation to compare against.

**Find these:**
- High-quality word-by-word Quran recitations (look at **EveryAyah.com**, **QuranicAudio.com**)
- Word-level or phoneme-level segmented audio if possible
- Text of the Quran with Tajweed markup (look at **Tanzil.net** for text data)
- Study **Tarteel.ai's open-source dataset** — they've done a lot of data collection

**Build this:**
- A small dataset: pick 5-10 short surahs
- For each ayah, have the reference audio + the text
- Segment the audio into words (manually at first, then automate)

**Milestone:** A folder structure like:
```
/data/surah_114/
    ayah_1_reference.wav
    ayah_1_text.txt
    word_1.wav
    word_2.wav
    ...
```

---

## Phase 3: Audio Comparison (Your First Prototype)

Start simple. Don't jump to ML yet.

**Research these:**
- **DTW (Dynamic Time Warping)** — compares two audio signals accounting for speed differences
- How to extract MFCCs from two audio clips and compute DTW distance between them
- `dtw-python` or `fastdtw` libraries

**Build this:**
1. Record yourself saying a word
2. Load the reference audio of the same word
3. Extract MFCCs from both
4. Run DTW to get a similarity score
5. Set a threshold: above = good, below = needs work

**Milestone:** A script that says "Your pronunciation of بسم scored 82/100"

---

## Phase 4: Phoneme-Level Analysis

This is where it gets powerful. Instead of comparing whole words, compare individual sounds.

**Research these:**
- **Forced Alignment** — mapping audio to text at the phoneme level
- **Montreal Forced Aligner (MFA)** — can it work with Arabic?
- **Kaldi** — speech recognition toolkit, has Arabic recipes
- **wav2vec 2.0 / HuBERT** — pretrained speech models you can fine-tune
- Arabic phoneme sets (IPA for Arabic)

**Find these:**
- A pretrained Arabic acoustic model (check Hugging Face for `wav2vec2-arabic` models)
- An Arabic pronunciation dictionary mapping words to phonemes

**Milestone:** Given an audio clip of someone saying "بسم الله", output the detected phonemes like `b-i-s-m-i l-l-aa-h`

---

## Phase 5: Tajweed Rule Detection

Now combine phoneme detection with Tajweed knowledge.

**Research these:**
- How to encode Tajweed rules as logic on top of phoneme sequences
- Example: if noon sakinah is followed by ب, check if the user applied **Iqlab** (converting noon to meem sound)
- Duration analysis — some rules require holding a sound for specific counts

**Build this:**
- A rule engine that takes detected phonemes + timing and checks against expected Tajweed rules
- Start with just 3-4 common rules

---

## Phase 6: User Interface

**Choose your platform:**
- **Web (easiest to start):** HTML + JavaScript + Web Audio API for recording, Python backend via Flask/FastAPI for processing
- **Mobile (better UX):** React Native or Flutter

**Key UI elements:**
- Show the ayah text with Tajweed color coding
- Record button
- Word-by-word playback of reference vs user
- Visual feedback (green/yellow/red per word)
- Option to hear the correct pronunciation

---

## Suggested Learning Order

```
1. Tajweed basics (1-2 weeks)
2. Audio/signal processing fundamentals (1-2 weeks)  
3. Python + librosa experiments (1 week)
4. Collect reference data (ongoing)
5. DTW prototype (1-2 weeks)  ← first working demo
6. Forced alignment + phoneme detection (2-4 weeks)
7. Tajweed rule engine (2-4 weeks)
8. UI/UX (parallel with above)
```

---

## Key Resources to Bookmark

- **Tarteel.ai** — study their approach, they have a GitHub
- **EveryAyah.com** — word-by-word recitation audio
- **Tanzil.net** — Quran text with metadata
- **librosa docs** — audio feature extraction
- **fastdtw** — simple DTW implementation
- **Montreal Forced Aligner** — phoneme alignment
- **Hugging Face Arabic speech models** — pretrained models
- **Kaldi** — if you want to go deep into speech recognition

---
