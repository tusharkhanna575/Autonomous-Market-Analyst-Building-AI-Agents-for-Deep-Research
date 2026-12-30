# A market research agent that must show its evidence

An agent that plans its own research on historical share prices, with every number in its report checked against its own records. No agent framework.

![Share prices of the three companies the agent compared](assets/result.png)

## Results

- The critic caught every planted wrong number, bad source, lost minus sign and piece of advice, with no false alarms on the true report
- It caught **0%** of wrong conclusions built on correct numbers
- Unknown tickers are reported as missing and never invented

## What is inside

- Decide, act, observe loop
- Five narrow tools with helpful error messages
- Evidence log with IDs
- Critic in plain code, tested by planting errors

## Run it

```bash
git clone https://github.com/tusharkhanna575/Autonomous-Market-Analyst-Building-AI-Agents-for-Deep-Research.git
cd Autonomous-Market-Analyst-Building-AI-Agents-for-Deep-Research
pip install -r requirements.txt
jupyter notebook main.ipynb
```

Set `GEMINI_API_KEY` as an environment variable to use Gemini. Without it, the notebook runs offline on a rule-based fallback. **The saved results come from the offline run.** Data and model weights download on the first run and are cached in `~/.cache/genai21`.

| File | What it is |
|---|---|
| `main.ipynb` | The full project |

## Data

Daily S&P 500 prices, February 2013 to February 2018.

## Limits

**Not investment advice.** Old data, prices only. The agent cannot say why a price moved.

---

Day 19 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
