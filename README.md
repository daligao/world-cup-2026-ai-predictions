# 2026 World Cup — AI Predictions vs Reality

**Did Chinese AI or American AI predict the World Cup better?**

I ran 3 Chinese AI models (Kimi, Doubao, Qianwen) against 3 American ones (ChatGPT, Claude, Gemini) on 14 World Cup group stage matches — then bought real lottery tickets based on their predictions.

📖 **Read the full story:** [Part 1 — The Experiment](https://ordinarymantrying.com/6-ai-models-predict-world-cup-china-vs-us/)

---

## The Setup

- **6 models.** Same 14 matches. Same prompt. Different languages (Chinese vs English).
- **2 tickets.** ¥4 each × 2x multiplier = ¥8 total. One ticket per AI camp.
- **The twist:** All 6 models agreed on 12 of 14 matches — split only on one.

## The Key Split: Norway vs Senegal

| Camp | Prediction |
|------|-----------|
| 🇨🇳 China AI (Kimi + Doubao + Claude) | **Norway win** |
| 🇺🇸 US AI (ChatGPT + Gemini + Qianwen) | **Draw** |

This was the only match that divided the camps. Every other prediction was unanimous.

---

## Results (updating as matches finish)

| # | Match | AI Consensus | Actual | ✓/✗ |
|---|-------|-------------|--------|------|
| 1 | Netherlands vs Sweden | Netherlands win (5 models) / Draw (ChatGPT alone) | **Netherlands 5-1** | ✅ 5 right, ChatGPT ✗ |
| 2 | France vs Iraq | All: France win | **France 1-0** (Mbappé 14') | ✅ All 6 |
| 3 | Argentina vs Austria | All: Argentina win | **Argentina 2-0** (Messi ×2 🏆) | ✅ All 6 |
| 4 | Germany vs Ivory Coast | All: Germany win | **Germany 2-1** | ✅ All 6 |
| 5 | Japan vs Tunisia | All: Japan win | **Japan 4-0** | ✅ All 6 |
| 6 | Spain vs Saudi Arabia | All: Spain win | **Spain 4-0** | ✅ All 6 |
| 9 | **Norway vs Senegal** | 🇨🇳 Norway win / 🇺🇸 Draw | **⏳ TBD** | ❓ |
| 13 | Portugal vs Uzbekistan | All: Portugal win | **⏳ TBD** | ❓ |

> Full 14-match table in [predictions.json](./predictions.json) — updating after all results are in.

---

## Scoreboard (partial)

| Model | Correct so far |
|-------|---------------|
| Kimi (China) | 6+/14 |
| Doubao (China) | 6+/14 |
| Qianwen (China) | 6+/14 |
| ChatGPT (US) | 5+/14 ← wrong on Netherlands |
| Gemini (US) | 6+/14 |
| Claude (US) | 6+/14 |

---

## The Observation

When 6 independent AI systems trained by different teams in different countries all arrive at the same answer, they're not agreeing with each other — they can't, they don't communicate. They're all reading the same underlying reality.

For 12 of 14 matches, the signal was clear enough that every competent analysis reached the same conclusion. The disagreements are where the real uncertainty lives.

---

## Files

- `predictions.json` — raw prediction data for all 14 matches
- Results updated after Period 26087 is announced (~June 24, 2026)

---

## Author

**Tim** — [ordinarymantrying.com](https://ordinarymantrying.com)

An ordinary Chinese guy running AI experiments and writing about what actually happens.

[Part 1: The Setup](https://ordinarymantrying.com/6-ai-models-predict-world-cup-china-vs-us/) · Part 2: The Results (coming soon)
