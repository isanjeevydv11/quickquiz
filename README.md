# QuickQuiz — Offline CSV MCQ Trainer

A lightweight, zero-dependency, offline-first Progressive Web App (PWA) for practicing multiple-choice questions from your own CSV files on your phone.

## Install on Your Phone

Open the live GitHub Pages link once: **`https://isanjeevydv11.github.io/quickquiz/`**

- **Android (Chrome / Edge / Brave):** Tap the **Install** button inside the app, or open the browser menu (`⋮`) → **Install app** / **Add to Home screen**.
- **iPhone (Safari):** Tap the **Share** button → **Add to Home Screen**.

After installing once, QuickQuiz opens like a standalone app and works **100% offline**.

## Features

- Upload `.csv` / `.tsv` / `.txt` files or paste CSV text directly
- Auto-detects delimiters (`,`, `;`, tab), headers, quoted commas/newlines, and up to 6 options (`A–F`)
- Interactive column mapping preview before saving
- Saves decks and raw CSV locally in **IndexedDB** (`localStorage` fallback) so you can practice repeatedly
- **Full Deck**, **Retry Wrong Only**, and **Random Subset** modes
- **Instant Feedback** (Study mode with explanations) or **Exam Mode** (reveal at end)
- Shuffle questions/options, bookmark questions, pause & resume mid-quiz, attempt history, and **Backup/Restore All** as JSON
- Automatic light and dark theme

## CSV Format

Any column order works—you can map columns during import. Example:

```csv
question,option_a,option_b,option_c,option_d,answer,explanation,topic
"Which planet is known as the Red Planet?",Venus,Mars,Jupiter,Mercury,B,"Iron oxide gives Mars its reddish color.",Astronomy
```

Answers can be letters (`A–F`), 1-based numbers (`1–6`), or exact option text. See [`sample_mcq.csv`](./sample_mcq.csv) for a complete example.
