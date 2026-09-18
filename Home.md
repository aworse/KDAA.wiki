<html><head></head><body><h1>KDAA Wiki</h1>
<p>Welcome to the <strong>Korean Dubeolsik Acoustic Attack (KDAA)</strong> wiki — a research project that
recovers Dubeolsik Hangul text from the <em>sound</em> of keystrokes.</p>
<blockquote>
<p>Keystroke audio → jamo classification (CNN) → <strong>Dubeolsik automaton-constrained decoding</strong> → Hangul text.</p>
</blockquote>
<hr>
<h2>What this project is</h2>
<p>Acoustic side-channel attacks (ASCA) on keyboards have been studied almost only on English
QWERTY, where a spell-checker cleans up the classifier's mistakes. Korean is different: the
Hangul composition rules (초성·중성·종성 / cho·jung·jong) form an almost <strong>deterministic</strong>
filter that throws out impossible jamo sequences outright.</p>
<p><strong>KDAA</strong> is, as far as we know, the first pipeline aimed at the <strong>Dubeolsik</strong> layout, and its
central question is simple:</p>
<blockquote>
<p><em>How much does the Hangul automaton constraint recover on top of a raw acoustic classifier?</em></p>
</blockquote>
<hr>
<h2>Start here</h2>
<ul>
<li><strong><a href="https://claude.ai/cowork/Getting-Started">Getting Started</a></strong> — install, run the pipeline on synthetic data in one command</li>
<li><strong><a href="https://claude.ai/cowork/Data-Collection-Protocol">Data Collection Protocol</a></strong> — how to record and organize real data end to end</li>
<li><strong><a href="https://claude.ai/cowork/Data-Format">Data Format</a></strong> — session format vs. clip format, the required CSV columns</li>
<li><strong><a href="https://claude.ai/cowork/Architecture">Architecture</a></strong> — how the four pipeline stages fit together</li>
<li><strong><a href="https://claude.ai/cowork/Results">Results &amp; Figures</a></strong> — what the evaluation figures mean</li>
<li><strong><a href="https://claude.ai/cowork/Ethics">Ethics</a></strong> — consent, no real passwords, responsible disclosure</li>
</ul>
<blockquote>
<p>These links point to other wiki pages. Create them as the project grows — this Home page is
the hub they all hang off.</p>
</blockquote>
<hr>
<h2>The pipeline at a glance</h2>
<pre><code>recording(.wav)  ─►  segmentation  ─►  log mel-spectrogram  ─►  CNN jamo classifier
   keylogger          (onsets)          (features)               (33-class)
     └─ onset+jamo labels auto                                        │
                                                                      ▼
              Hangul text  ◄─  Dubeolsik automaton-constrained beam  ◄─ jamo candidate probs
</code></pre>
<ol>
<li><strong>Segment</strong> — detect keystroke onsets, cut ~100 ms clips (press + release).</li>
<li><strong>Features</strong> — log mel-spectrogram, treated as an image.</li>
<li><strong>Classify</strong> — a CNN predicts one of 33 base jamo per keystroke.</li>
<li><strong>Decode</strong> — a constrained beam search re-ranks jamo candidates by the Dubeolsik
automaton, recovering valid syllables the classifier alone would miss.</li>
</ol>
<hr>
<h2>The core idea (why Korean is different)</h2>
<p>The physical keys are identical to QWERTY, so the <strong>acoustic stage is language-agnostic</strong>.
The Korean advantage lives in decoding:</p>
<ul>
<li>An English spell-checker corrects <em>probabilistically</em>.</li>
<li>The <strong>Dubeolsik composition rules are near-deterministic</strong> — a run of "orphan" letters that
can't form a syllable is discarded.</li>
<li>So when the classifier errs, the beam search pulls a valid syllable from a lower-ranked
candidate. The test suite verifies this concretely: <strong><code>ㄱㄱ → 가</code></strong>.</li>
</ul>
<hr>
<h2>Experiment design (one-minute version)</h2>
<ul>
<li><strong>Independent variable:</strong> attack scenario — <code>near</code> (close mic) / <code>far</code> (reverberant) /
<code>noise</code> (background noise).</li>
<li><strong>Participants:</strong> 3 (including the researcher), <strong>≥ 2 sessions each per scenario</strong>.</li>
<li><strong>Coverage target:</strong> ≥ 25 keystrokes per jamo (Harrison et al.).</li>
<li><strong>Split:</strong> <em>session-wise by default</em> — never split one recording session across train/test,
or accuracy is overstated. <code>participant</code> split measures cross-user generalization.</li>
<li><strong>Reporting:</strong> grayscale figures, not tables — top-1/top-5, per-scenario accuracy, confusion
matrix, and syllable recovery <strong>before vs. after</strong> the automaton.</li>
</ul>
<hr>
<h2>Repository map</h2>

Area | What's there
-- | --
src/hangul.py | ★ Dubeolsik keymap, jamo↔syllable compose/decompose, constrained beam
src/ | segmentation, features, dataset/split, model, train, evaluate, decode
scripts/ | record_session (measure), ingest + validate_dataset (reorganize), make_corpus
docs/ | RECORDING_PROTOCOL.md, DEVELOPMENT.md
tests/ | automaton round-trip, jong migration, beam correction


<hr>
<h2>Status</h2>
<ul>
<li>✅ Full pipeline implemented and validated end to end on synthetic data</li>
<li>✅ Recording + reorganization + validation tooling</li>
<li>✅ Unit tests passing (including <code>ㄱㄱ → 가</code> beam recovery)</li>
<li>⏳ Real-data collection (3 participants × 3 scenarios × 2 sessions)</li>
<li>⏳ Final results and defense discussion</li>
</ul>
<hr>
<h2>⚠️ Responsible research</h2>
<p>For <strong>defensive research and education only</strong>. Experiment with consenting participants,
never collect real passwords or personal information, and do not release the raw data or
weights needed to reproduce the attack. See <strong><a href="https://claude.ai/cowork/Ethics">Ethics</a></strong>.</p></body></html># KDAA Wiki

Welcome to the **Korean Dubeolsik Acoustic Attack (KDAA)** wiki — a research project that
recovers Dubeolsik Hangul text from the *sound* of keystrokes.

> Keystroke audio → jamo classification (CNN) → **Dubeolsik automaton-constrained decoding** → Hangul text.

---

## What this project is

Acoustic side-channel attacks (ASCA) on keyboards have been studied almost only on English
QWERTY, where a spell-checker cleans up the classifier's mistakes. Korean is different: the
Hangul composition rules (초성·중성·종성 / cho·jung·jong) form an almost **deterministic**
filter that throws out impossible jamo sequences outright.

**KDAA** is, as far as we know, the first pipeline aimed at the **Dubeolsik** layout, and its
central question is simple:

> *How much does the Hangul automaton constraint recover on top of a raw acoustic classifier?*

---

## Start here

- **[[Getting Started](https://claude.ai/cowork/Getting-Started)](Getting-Started)** — install, run the pipeline on synthetic data in one command
- **[[Data Collection Protocol](https://claude.ai/cowork/Data-Collection-Protocol)](Data-Collection-Protocol)** — how to record and organize real data end to end
- **[[Data Format](https://claude.ai/cowork/Data-Format)](Data-Format)** — session format vs. clip format, the required CSV columns
- **[[Architecture](https://claude.ai/cowork/Architecture)](Architecture)** — how the four pipeline stages fit together
- **[[Results & Figures](https://claude.ai/cowork/Results)](Results)** — what the evaluation figures mean
- **[[Ethics](https://claude.ai/cowork/Ethics)](Ethics)** — consent, no real passwords, responsible disclosure

> These links point to other wiki pages. Create them as the project grows — this Home page is
> the hub they all hang off.

---

## The pipeline at a glance

```
recording(.wav)  ─►  segmentation  ─►  log mel-spectrogram  ─►  CNN jamo classifier
   keylogger          (onsets)          (features)               (33-class)
     └─ onset+jamo labels auto                                        │
                                                                      ▼
              Hangul text  ◄─  Dubeolsik automaton-constrained beam  ◄─ jamo candidate probs
```

1. **Segment** — detect keystroke onsets, cut ~100 ms clips (press + release).
2. **Features** — log mel-spectrogram, treated as an image.
3. **Classify** — a CNN predicts one of 33 base jamo per keystroke.
4. **Decode** — a constrained beam search re-ranks jamo candidates by the Dubeolsik
   automaton, recovering valid syllables the classifier alone would miss.

---

## The core idea (why Korean is different)

The physical keys are identical to QWERTY, so the **acoustic stage is language-agnostic**.
The Korean advantage lives in decoding:

- An English spell-checker corrects *probabilistically*.
- The **Dubeolsik composition rules are near-deterministic** — a run of "orphan" letters that
  can't form a syllable is discarded.
- So when the classifier errs, the beam search pulls a valid syllable from a lower-ranked
  candidate. The test suite verifies this concretely: **`ㄱㄱ → 가`**.

---

## Experiment design (one-minute version)

- **Independent variable:** attack scenario — `near` (close mic) / `far` (reverberant) /
  `noise` (background noise).
- **Participants:** 3 (including the researcher), **≥ 2 sessions each per scenario**.
- **Coverage target:** ≥ 25 keystrokes per jamo (Harrison et al.).
- **Split:** *session-wise by default* — never split one recording session across train/test,
  or accuracy is overstated. `participant` split measures cross-user generalization.
- **Reporting:** grayscale figures, not tables — top-1/top-5, per-scenario accuracy, confusion
  matrix, and syllable recovery **before vs. after** the automaton.

---

## Repository map

| Area | What's there |
|------|--------------|
| `src/hangul.py` | ★ Dubeolsik keymap, jamo↔syllable compose/decompose, constrained beam |
| `src/` | segmentation, features, dataset/split, model, train, evaluate, decode |
| `scripts/` | `record_session` (measure), `ingest` + `validate_dataset` (reorganize), `make_corpus` |
| `docs/` | `RECORDING_PROTOCOL.md`, `DEVELOPMENT.md` |
| `tests/` | automaton round-trip, jong migration, beam correction |

---

## Status

- ✅ Full pipeline implemented and validated end to end on synthetic data
- ✅ Recording + reorganization + validation tooling
- ✅ Unit tests passing (including `ㄱㄱ → 가` beam recovery)
- ⏳ Real-data collection (3 participants × 3 scenarios × 2 sessions)
- ⏳ Final results and defense discussion

---

## ⚠️ Responsible research

For **defensive research and education only**. Experiment with consenting participants,
never collect real passwords or personal information, and do not release the raw data or
weights needed to reproduce the attack. See **[[Ethics](https://claude.ai/cowork/Ethics)](Ethics)**.