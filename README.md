# CET-6 Vocab Quiz · 六级形近词小测

A tiny, zero-dependency web app that drills the English words CET-6 learners
confuse most: the ones that *look* alike.

一个零依赖的小网页应用，专练六级考生最容易记混的形近词。

## Features 功能

- **Look-alike distractors 形近词干扰项** — wrong options are preferentially
  the word's known confusables (`adapt` vs `adopt` vs `adept`), not random words.
- **Two directions 两种题型** — 看词选义 (word → meaning) and 看义选词
  (meaning → word, ~45% of questions).
- **Auto pronunciation 自动读音** — each new word is spoken aloud via the
  Web Speech API; tap 🔊 to replay. Reverse questions stay silent until you
  answer, so the audio never gives the answer away.
- **Sound feedback 音效** — a rising tone for correct, a low tone for wrong.
  Correct answers advance automatically after ~1s; wrong answers stay on
  screen with the correct meaning shown.
- **Wrong-word drill 错词反复练** — missed words loop until you answer each
  one correctly **twice in a row**.
- **Daily set + progress memory 每日一组、断点续练** — the daily set is
  fixed by date (same set all day, new set tomorrow), and your progress is
  kept in `localStorage`, so you resume exactly where you stopped.
- **No build step** — plain HTML/CSS/JS. Open `index.html` or host it on
  GitHub Pages as-is.

## Usage 使用

```bash
git clone https://github.com/<your-name>/cet6-vocab-quiz.git
cd cet6-vocab-quiz
# open index.html in a browser, or serve it:
python3 -m http.server 8000
```

To use your own word list, edit `words.js`: each entry is
`{ w: "word", m: "中文释义", c: ["look", "alikes"] }`.

## Word bank 词库

The bundled sample bank in `words.js` contains 40 commonly confused words
with short original glosses, meant as a starter set you can extend.

## License

MIT — see [LICENSE](LICENSE).
