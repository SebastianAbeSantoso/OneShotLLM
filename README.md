# One-Shot LLM Task Reliability

How much does it cost to get a usable answer from an LLM? This project sends the same 50 one-shot prompts to 12 LLMs through OpenRouter, twice each, and measures completion, quality, latency, token usage and cost in rupiah.

- **Dataset:** [Kaggle: One-Shot LLM Task Reliability](https://www.kaggle.com/datasets/sebastianabe/one-shot-llm-task-reliability)
- **Dashboard:** [Tableau Public](https://public.tableau.com/app/profile/sebastian.abe.santoso/viz/VisualisasiOne-ShotLLMTaskReliabilityDB1/Dashboard1Murahdandiandalkan)
- **Course:** Visualisasi Data (UAS), Sistem dan Teknologi Informasi, Universitas Lambung Mangkurat, 2026

![Poster](documents/poster.png)

## Key findings

1. **Cost per request is the wrong number to compare.** Measured per usable answer, the ranking flips. Qwen3.8 27B costs Rp 128.07 per usable answer, 27.5x more than Xiaomi MiMo-V2.6-Flash (Rp 4.66). The models that are cheapest per request rejected 40-41% of their answers.
2. **The highest score is not the most reliable model.** GPT-6 Luna scored 90.11 on the answers it returned, but 54 of its 100 requests came back empty while the API reported success.
3. **A 2,048-token limit hurts reasoning models.** 72 responses hit the limit: 36 were cut off and 36 were empty because the model spent its budget on reasoning (DeepSeek V4 Flash 21, Qwen3.8 27B 15).
4. **No model wins every task type.** Five different models had the top score across the six task categories.
5. **Averages hide instability.** Qwen3.8 27B had the same average score in both runs (74.12), yet its score on individual prompts moved by 10.92 points on average, up to 95.

**Best overall:** Xiaomi MiMo-V2.6-Flash, defined as the lowest cost per usable answer among models with at least 85% usable answers (88%, Rp 4.66). Runner-up: Gemma 4 26B A4B (86%, Rp 5.21).

## Dataset

1,200 records and 43 columns. Each record is one model's response to one prompt in one run.

| | |
|---|---|
| Prompts | 50, across 6 task categories |
| Models | 12 (6 open-weight, 6 closed) |
| Runs | 2 per prompt-model pair |
| Records | 50 x 12 x 2 = 1,200 |
| Collected | 25 September 2026, via OpenRouter |
| Prices | OpenRouter rates as of 24 September 2026, converted at Rp 17,874 / USD |

Every model received the same standardized prompt with no conversation history or follow-up. The goal is to see how models behave in practical one-shot use: whether they finish, how long they take, how many tokens they use, how requests are routed and what they cost.

**Task categories:** Software & Technical (12 prompts), Everyday & Practical (10), Creative (8), Research & Comparison (8), AI & ML (6), Academic & Problem Solving (6).

**Models:** Amazon Nova Micro 1.0, DeepSeek V4 Flash 0731, Gemma 4 26B A4B, Google Gemini 2.5 Flash, Google Gemini 3.1 Flash Lite, GPT-6 Luna, Grok 4.3, Llama 4 Maverick, Perplexity Sonar, Qwen3-Coder-30B-A3B-Instruct, Qwen3.8 27B, Xiaomi MiMo-V2.6-Flash.

## Method

**Request settings:** temperature 0.2, top-p 1.0, max output tokens 2,048, streaming on, 60 s timeout, at most one technical retry, Zero Data Retention requested and provider data collection set to deny.

**Evaluation:**
- Each prompt has a reference answer, acceptance criteria and a list of critical errors, written with Claude Sonnet 5.5.
- Xiaomi MiMo-V2.6-Pro, used as an LLM judge, gave every response a 0-100 quality score and a usable / not usable label. Empty responses score 0.
- 34 records were checked by hand. On a stratified sample, the manual verdict matched the judge in 12 of 14 cases.
- Because the judge comes from the same model family as the winner, a subset of responses was re-judged with Claude Opus 5.5. The two judges mostly agreed, with a few disagreements on borderline cases and no sign of bias.

**Main metric:** cost per usable answer = total cost ÷ number of usable answers.

## Repository contents

```
data/
  prompts.xlsx              50 prompts with task category
  ground_truths.xlsx        Reference answer, acceptance criteria and critical errors per prompt
  results.xlsx              1,200 responses with status, tokens, latency, routing and cost
  full_evaluation.csv/.xlsx Judge score, usable label and reasoning for every response
  pilot_evaluation.csv      30-record pilot run used to test the judge prompt
python/
  pilot_evaluation.py       Runs the judge on the 30-record pilot
  pilot_eval_result.py      Prints the pilot verdicts for manual review
  full_eval.py              Runs the judge on all 1,200 responses
documents/
  UAS_2410817210002_SebastianAbeSantoso.docx   Full report (.docx)
  UAS_2410817210002_SebastianAbeSantoso.pdf    Full report (.pdf)
  Poster.pdf, poster.png                       A3 poster
  ppt.pptx                                     Full 10-page presentation slide
  lembar_konsultasi.png                        Consultation sheet
VisualisasiOne-ShotLLMTaskReliability.twbx  Tableau workbook behind the dashboard
```

The script that collected the 1,200 responses from the 12 models is not included, `results.xlsx` is its output.

## Running the evaluation

Requires Python 3 with `pandas`, `requests` and `openpyxl`, and an OpenRouter API key.

```bash
pip install pandas requests openpyxl
```

Set the key as an environment variable. The scripts read `OPENROUTER_API_KEY` and stop if it is missing.

```powershell
# Windows PowerShell
$env:OPENROUTER_API_KEY="your-key"
```

```bash
# macOS / Linux
export OPENROUTER_API_KEY="your-key"
```

Then run the pilot first, check its verdicts, and run the full evaluation:

```bash
python python/pilot_evaluation.py
python python/pilot_eval_result.py
python python/full_eval.py
```

`full_eval.py` writes each result to `full_evaluation.csv` as it goes and skips records that already have a score, so an interrupted run picks up where it stopped. Empty responses are scored 0 without a judge call, so a full run makes about 1,100 paid API calls.

## Limitations

- One LLM judge for the full set, the cross-family re-check covers only a subset.
- Reference answers come from a single model and may reflect its style.
- Two runs per prompt are enough to show instability, not to measure it precisely.
- 613 responses contain UTF-8 encoding artifacts from the collection script. Most do not affect the judgment.
- Prices and model versions are a snapshot from September 2026.

## Author

Sebastian Abe Santoso (2410817210002), Universitas Lambung Mangkurat. Lecturer: Erika Maulidiya, S.Kom., M.Kom.

## License

- **Code** (`python/`): [MIT](LICENSE)
- **Data** (`data/`): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), the same license as the [Kaggle dataset](https://www.kaggle.com/datasets/sebastianabe/one-shot-llm-task-reliability). You may share and adapt it for non-commercial use, with credit, under the same license.