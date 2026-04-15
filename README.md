# 🏆 Math Contest Prep Hub

Single-page HTML app for math contest prep: Grade 9, Grade 10, Grade 11.

## 📁 Files
```
waterloo-math-contests.html   ← The app
README.md                     ← This file
vercel.md                     ← Hosting guide
```

## ✨ Features

| Tab | Description |
|-----|-------------|
| 📄 Papers | Contest papers 2015–2025 with difficulty badges |
| 🃏 Cards | 30 flip cards by grade/topic with hints |
| 📝 Mock Test | Grade-based: Grade 9 only, Grade 10 only, Grade 11 only, or Mixed. 30 random Qs, 60 min timer, pause/resume |
| 📋 Past Paper Tests | Year-wise mock tests for each grade (2015–2025). Pick grade + year, take full test |
| 💡 Solutions | Step-by-step worked problems with source refs |
| 📐 Cheat Sheet | 25+ formulas with "When to Use" and "Shortcut" columns |
| 📈 Progress | Full test history, per-grade ratings, wrong question re-practice list |

## 🆕 Key Features

- **Grade filtering** — Mock tests are grade-specific (Grade 9 only, Grade 10 only, etc.) or Mixed
- **Year-wise past paper tests** — Select any year (2015–2025) for any grade
- **Pause/Resume** — Navigate away mid-test, come back later. Progress auto-saves to localStorage
- **Step-by-step solutions** — Every question shows detailed solution + rationale after submission
- **Email results** — Prompt to email results after each test
- **Full test history** — Progress tab shows every test taken with date, score, rating
- **Wrong question re-practice** — Click any past test to see wrong questions with correct answers and explanations
- **Contest-style grading** — Distinction (90%+), Merit (70%+), Median (50%+), Developing (<50%)
- **Areas of improvement** — Weak topics identified with study advice after each test
- **Answer rationale** — Every question explains WHY the answer is correct

## 📊 Grading

| Rating | Score | Meaning |
|--------|-------|---------|
| Distinction | 90%+ | Top ~10% |
| Merit | 70%+ | Top ~25% |
| Median | 50%+ | Around median |
| Developing | <50% | Focus on fundamentals |

## 📖 Quick Start

1. Open `waterloo-math-contests.html` in any browser
2. **Mock Test** → Pick grade + difficulty → Start
3. **Past Paper Tests** → Pick grade + year → Start
4. After submission: review solutions, check improvements, email results
5. **Progress** → See all past tests, click to expand wrong questions

## 🚀 Hosting

See [vercel.md](vercel.md) for Vercel deployment (rename file to `index.html` first).
