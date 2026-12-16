# Narration bake-off

A blind A/B tournament to choose the shipped narration for Bosom Friend's
public (Play Store) edition. The current LibriVox recording (Stewart Wills)
was rejected as poor quality; this experiment compares the human alternatives
and modern TTS engines on identical passages from the app's exact text
(`public/book.json`), then picks a winner by pairwise Elo.

## Eval excerpts (`build_excerpts.py` → `excerpts.json`)

Twelve bite-size excerpts (36–68 words, ~15–28 seconds each), cut at sentence
or clause boundaries from `public/book.json`. The tournament page shows the
passage text so pronunciation and dialect differences can be followed
word-by-word. Kinds: Narration, Pronunciation, Dialect, Dialogue,
Performance (Ahab), Rhetoric (Whiteness). Highlights: the "Call me Ishmael"
opening, Corlears Hook/Coenties Slip place names, Queequeg's pidgin
("Me sabbee plenty"), Bildad & Peleg dialogue, Tashtego/Daggoo/Queequeg in
one breath, and Ahab's *"It's a white whale, I say"* oath.

## Contenders

| ID | Engine | Licence | How clips are made |
|---|---|---|---|
| `wills` | Stewart Wills, LibriVox v1 | Public domain | `human_clips.py` cuts archive.org audio |
| `dann` | Peter Dann, LibriVox v2 (2025) | Public domain | `human_clips.py` cuts archive.org audio |
| `kokoro-m` | Kokoro-82M `am_michael` | Apache-2.0 | `gen_kokoro.py` (local) |
| `kokoro-f` | Kokoro-82M `af_heart` (local) | Apache-2.0 | `gen_kokoro.py` (local) |
| `openai` | OpenAI `gpt-4o-mini-tts` · `onyx` | OpenAI output terms | `gen_openai.py` — **needs `OPENAI_API_KEY`** |
| `elevenlabs` | ElevenLabs `eleven_multilingual_v2` | Paid-plan licence | `gen_elevenlabs.py` — **needs `ELEVENLABS_API_KEY`** |

Excluded on licence: F5-TTS (CC-BY-NC), XTTS-v2 (CPML), the Moby-Dick Big Read
(University of Plymouth permission required), all commercial narrators.

Every clip is cut/generated at the same paragraph boundaries, then
loudness-matched identically (`loudnorm I=-16 LUFS`, mono 96 kbps MP3) so
volume differences don't bias the vote. TTS engines get hand-set pronunciations
from `pronunciations.json` (Kokoro: IPA via misaki `[word](/ipa/)`; the APIs:
phonetic respellings) — each model puts its best foot forward.

## Run it

From this directory (Python 3.13 venv, already provisioned):

```sh
.venv/bin/python build_excerpts.py        # refresh excerpts.json (rarely needed)
.venv/bin/python human_clips.py --force   # Wills + Dann clips (ASR + align + cut)
.venv/bin/python gen_kokoro.py --force    # Kokoro clips (local)
OPENAI_API_KEY=... .venv/bin/python gen_openai.py --force
ELEVENLABS_API_KEY=... .venv/bin/python gen_elevenlabs.py --force
.venv/bin/python assemble.py              # clips -> site/ + manifest.json
python3 -m http.server 8000               # from THIS directory
# open http://localhost:8000/site/ — vote A/B, then Finish & reveal
```

Downloaded sources live in `cache/` (the two LibriVox archive.org items:
`moby_dick_librivox` and `mobydick2_2511_librivox`, plus the sherpa-onnx ASR
model). `human_clips.py` prints per-paragraph alignment coverage to
`cache/human-report.json`; low coverage flags where a narrator's edition text
diverges from Standard Ebooks.

The tournament page is blind (labels hidden, sides randomised, opaque clip
filenames) and persistently adaptive: pairings favour closely rated engines,
ordered by Elo (K=32). A skip exhausts that pair so you never loop. When you
finish, download `ratings.json` into this directory and record the result:

```sh
.venv/bin/python score.py ratings.json
```

Notes:

- Kokoro generation isolates its Hugging Face cache under `cache/hf/` inside
  the script — this machine's default HF token is expired and otherwise turns
  the public model download into a 401.
- API keys were not present on this machine when the harness was built; the
  OpenAI/ElevenLabs clips slot into the same tournament once keys are set.
  Whole-book generation costs at list rates: OpenAI ~$18–36, ElevenLabs
  ~$60–119 (see `gen_*.py` docstrings). This eval set costs cents.
- After picking a winner: run the same pipeline at book scale. For a human
  winner, `human_clips.py`'s align step becomes the read-along phrase-index
  builder for all 137 chapters; for a TTS winner, generate per paragraph from
  `book.json`, then verify by transcribing the generated audio and diffing
  against the text (the align coverage report flags skipped/repeated lines to
  regenerate).
