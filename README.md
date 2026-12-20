# CadenceLock — Keystroke Rhythm Authenticator

**Script Wars 2026 · Task 01 (`cadence-lock`)**  
Pure Vanilla HTML, CSS, and JavaScript implementation of a biometric-style keystroke dynamics authenticator that verifies users by both **what** passphrase they type and the **exact inter-keystroke timing rhythm**.

> **Live Demo:** Enable GitHub Pages (`Settings → Pages → Deploy from branch: main / (root)`) or import this repository into Vercel.

---

## Screenshots

### Enrollment Mode
![CadenceLock Enrollment View](screenshots/enroll.png)

### Verification Mode — Unlocked
![CadenceLock Verification Unlocked View](screenshots/verify-unlocked.png)

### Verification Mode — Denied
![CadenceLock Verification Denied View](screenshots/verify-denied.png)

---

## Features

- **3-Repetition Enrollment**: Type any passphrase (minimum 4 characters) three consecutive times to build an element-wise average inter-keystroke latency profile persisted in `localStorage` (`cadencelock_profile_v1`).
- **High-Resolution Timing**: Uses `performance.now()` (never `Date.now()`) inside `keydown` handlers to capture sub-millisecond flight times while ignoring `event.repeat`.
- **Strict Input Hygiene**: Blocks `paste` and `drop` (plus `beforeinput` `insertFromPaste` / `insertFromDrop`) on both enrollment and verification inputs, handles `Backspace` / `Delete` / range selections, and reconciles modifier word-deletes (`Ctrl`/`Alt`/`Meta`+`Backspace`) and `Cut` (`Ctrl+X`) via an exact prefix/suffix diff in `handleInputSync`.
- **Configurable Tolerance Slider**: Range `10%–60%` (default `30%`, requiring `70%` similarity) that live-re-evaluates the most recent attempt and updates verdict and bar colors immediately without retyping.
- **Dual Scoring Modes**: Switch live between **Strict milliseconds** (absolute flight-time comparison) and **Normalized rhythm** (proportion-based, speed-invariant comparison).
- **Live Visual Cadence Bars**: Paired expected vs. actual horizontal bars for every character transition, color-coded green (within tolerance) or red (outside tolerance).
- **Attempt History Log**: Stores and renders the last 5 verification attempts (`cadencelock_history_v1`) with time, mode, similarity %, threshold %, and outcome.
- **Accessible & Responsive UI**: Semantic `<main>`, `<section>`, `<form>`, and `<output>` elements, ARIA live feedback (`role="status"`, `aria-live="polite"`), `:focus-visible` outlines, keyboard navigation, and `prefers-reduced-motion` support.

---

## How the Similarity Algorithm Works

1. **Inter-keystroke interval extraction (`getIntervals`, `index.html:1016`)**  
   Converts captured `performance.now()` timestamps `[t_0, t_1, ..., t_{n-1}]` into `n - 1` flight-time deltas:
   ```js
   deltas.push(timestamps[i] - timestamps[i - 1]);
   ```
2. **Profile averaging (`handleEnrollSubmit`)**  
   Across 3 valid repetitions of the exact same passphrase, each interval position `i` is averaged element-wise to produce `meanIntervals`.
3. **Strict Millisecond Mode (`computeSimilarityScore`, `index.html:1051`)**  
   For each interval `i`:
   ```js
   const denom = Math.max(exp[i], 1);
   const error = Math.abs(act[i] - exp[i]) / denom;
   const intervalScore = Math.max(0, 1 - error);
   ```
   The overall similarity percentage is:
   ```js
   score = (sum(intervalScores) / exp.length) * 100;
   ```
4. **Normalized Rhythm Mode (`normalizeIntervals`, `index.html:1030`)**  
   Divides both expected and actual interval arrays by their respective total durations so each entry represents its relative fraction of the total passphrase duration, then applies the same error formula (with `Math.max(exp[i], 1e-6)` to avoid division by zero). Typing the same rhythm at 2× slower speed scores `100.0%` in Normalized mode vs. `0.0%` in Strict mode.
5. **Decision rule (`evaluateAttempt`, `index.html:1471`)**  
   Requires an exact passphrase match and `score >= (100 - appState.tolerance)`.

---

## `05_README_QUESTIONS.MD` Answers

### Question 01
> *If I type 5 letters, hit Backspace twice, and then hold Shift for a capital letter, how does your keydown handler keep the timestamps synced with the actual text? Show me where you handle that in your code.*

In [`handleKeyDown`](index.html#L1087-L1137) (backed up by [`handleInputSync`](index.html#L1144-L1184)):

1. **Typing 5 letters** (e.g., `abcde`): Each keystroke has `event.key.length === 1` with `ctrlKey`, `metaKey`, and `altKey` all `false`, so `performance.now()` is recorded into the `timestamps` array (length becomes `5`). Held-down auto-repeats are immediately dropped by `if (event.repeat) return;`.
2. **Hitting Backspace twice**: Each `Backspace` event splices out the exact timestamp matching the cursor/selection (`timestamps.splice(start - 1, 1)` when nothing is selected, or `timestamps.splice(start, end - start)` for a range selection). After two Backspaces, `timestamps.length` drops from `5` to `3`, matching the remaining 3 characters.
3. **Holding Shift for a capital letter** (e.g., `A`): The initial `Shift` keydown has `event.key === 'Shift'` (length `5`, not `1`), so it is ignored; any repeated `Shift` events while held are ignored by both `if (event.repeat) return;` and the `event.key.length === 1` guard. When the capital letter `A` is pressed, `event.key` is `'A'` (length `1`, and `shiftKey` is intentionally allowed), so its timestamp is pushed at index `3`. The text is now 4 characters (`abcA`) and `timestamps` has 4 aligned entries.
4. **Safety net (`handleInputSync`)**: If a modifier word-delete (`Ctrl+Backspace`) or `Cut` (`Ctrl+X`) removes multiple characters at once, `handleKeyDown` skips single-character splicing and `handleInputSync` runs a prefix/suffix diff between the previous and current input values to splice out the exact removed timestamp range.

```js
function handleKeyDown(event, target) {
  if (event.repeat) {
    return;
  }

  const inputEl = target === 'enroll' ? dom.enrollInput : dom.verifyInput;
  const timestamps = target === 'enroll' ? appState.enrollTimestamps : appState.verifyTimestamps;
  const start = inputEl.selectionStart ?? inputEl.value.length;
  const end = inputEl.selectionEnd ?? inputEl.value.length;

  if (event.key === 'Backspace') {
    if (event.ctrlKey || event.metaKey || event.altKey) {
      return;
    }
    if (start !== end) {
      timestamps.splice(start, end - start);
    } else if (start > 0) {
      timestamps.splice(start - 1, 1);
    }
    return;
  }

  if (event.key.length === 1 && !event.ctrlKey && !event.metaKey && !event.altKey) {
    const now = performance.now();
    if (start !== end) {
      timestamps.splice(start, end - start, now);
    } else if (start < timestamps.length) {
      timestamps.splice(start, 0, now);
    } else {
      timestamps.push(now);
    }
  }
}
```

### Question 02
> *Open your scoring function. If the saved gap between two keys is 200ms and I type it in 300ms, what exact score does your code give me, and what changes when I drag the tolerance slider?*

In [`computeSimilarityScore`](index.html#L1051-L1072) under **Strict milliseconds** mode:

- `expected = 200`, `actual = 300`
- `denom = Math.max(200, 1) = 200`
- `error = Math.abs(300 - 200) / 200 = 100 / 200 = 0.5`
- `intervalScore = Math.max(0, 1 - 0.5) = 0.5`
- For that single interval (or if every interval had that ratio): `score = 0.5 * 100 = 50.0%`.

When you drag the **tolerance slider** (`handleToleranceChange`, `index.html:1728`):

- The **similarity score itself (`50.0%`) does not change**.
- What changes is the **required similarity threshold**: `requiredThreshold = 100 - appState.tolerance` (slider range `10%–60%`, so required similarity ranges from `90%` down to `40%`).
- `handleToleranceChange` immediately re-calls `evaluateAttempt(appState.lastAttempt)`, `renderVerifyOutput(evaluation)`, and `renderLiveCadenceChart(appState.lastAttempt)` without needing to retype:
  - At the default `30%` tolerance → required similarity is `70%` → `50.0% < 70%` → **Denied** (bar is red).
  - At `50%` tolerance or higher → required similarity is `50%` or lower → `50.0% >= 50%` → **Unlocked** (bar flips to green).

---

## `USER_STORIES.CHK` Status

- [x] Enroll a custom passphrase across 3 successful repetitions and persist the profile in `localStorage`.
- [x] Capture inter-keystroke latencies using `performance.now()` while ignoring `event.repeat`.
- [x] Block pasting into both enrollment and verification inputs.
- [x] Handle `Backspace`, `Delete`, word-delete, cut, and clearing without corrupting timestamps or off-by-one errors.
- [x] Provide a configurable tolerance/threshold slider that updates verification strictness live.
- [x] Display visual cadence comparison bars (expected vs. actual) in real time and after each attempt.
- [x] Display clear, accessible unlocked/denied feedback with a numeric similarity percentage.
- [x] Responsive, keyboard-accessible layout across desktop and smaller viewports.
- [x] *(Optional)* Toggle between Normalized Rhythm Mode and Strict Millisecond Mode.
- [x] *(Optional)* Attempt History log showing the last 5 verification attempts.
- [x] Valid HTML, CSS, and JS with zero console errors.
- [x] Algorithm documentation, README question answers, and screenshots included (deploy URL can be added once published via GitHub Pages or Vercel).

---

## Running Locally

Open `index.html` directly in any modern browser — no build step, bundler, or external dependencies required.
