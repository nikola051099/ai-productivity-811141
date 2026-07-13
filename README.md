# AI Productivity & Business Value

Task-level analysis of 3,248 digital-agency records exploring how AI usage relates to time, quality, rework, revenue, and margin. The project asks a practical business question: when work becomes faster, who captures the value - the agency or the client?

[Open the notebook](main.ipynb) | [Browse generated results](results/) | [View the presentation](Presentation.pptx)

![Project workflow](images/project_workflow.png)

## Executive Summary

Higher AI usage was associated with fewer hours in this sample, but the commercial outcome differed materially by pricing model. Fixed and value-based work was better positioned to convert time savings into margin, while hourly work risked passing the efficiency benefit to clients through lower billable revenue. Quality and rework also suggested a practical boundary: the 40-60% AI band showed the best observed balance in this dataset, while rework risk increased above 60%.

These are observational associations, not causal estimates.

## Key Findings

| Finding | Observed result |
|---|---:|
| Raw task records | 3,248 |
| Unique tasks after cleaning | 3,200 |
| Analysis rows with AI usage | 3,057 |
| Average hours, 0-20% AI | 13.3 |
| Average hours, 80-100% AI | 10.9 |
| Outcome score, 40-60% AI | 69.5 |
| Outcome score, 80-100% AI | 64.4 |
| Tasks with rework above 30%, 0-20% AI | 14.5% |
| Tasks with rework above 30%, 60-80% AI | 39.4% |
| Hourly revenue, 0-20% AI | EUR 988 |
| Hourly revenue, 60-80% AI | EUR 778 |
| Controlled coefficient for +20pp AI usage | -0.6 hours |
| Controlled coefficient for +20pp AI usage | +2.5pp capped margin |

The controlled coefficients are exploratory association checks. The model does not report confidence intervals, standard errors, or causal identification.

## Main Analysis

### Time, quality, and rework

Average hours declined across the AI bands, from 13.3 hours in the 0-20% band to 10.9 in the 80-100% band. The highest observed outcome score was in the 40-60% band, while rework became much more common above 60% AI usage.

![Quality and rework tradeoff](images/quality_tradeoff.png)

![Rework thresholds](images/rework_thresholds.png)

### Pricing model and value capture

The relationship between AI usage and financial performance differed by contract type. Under hourly pricing, fewer hours could mean less billable revenue. Under fixed and value-based pricing, the same time saving was more likely to appear as margin.

![Pricing model comparison](images/pricing_model_mechanism.png)

### Robustness checks

The notebook compares raw, median, and capped margins; examines loss rates within pricing models; reweights pricing mix; and estimates a dependency-light OLS model with controls for pricing model, task type, seniority, complexity, brief quality, and rework.

![Controlled AI coefficients](images/controlled_ai_effects.png)

## Method

1. Parse dates and categories and keep the latest version of each duplicated `task_id`.
2. Exclude rows without `ai_usage_pct` from AI-band comparisons.
3. Engineer margin, capped margin, rework ratio, loss flag, and five AI-usage bands.
4. Compare time, quality, rework, revenue, margin, and loss rate across AI bands.
5. Split results by pricing model, seniority, and task type.
6. Run outlier, threshold, pricing-mix, and controlled-coefficient checks.

The task is the unit of analysis. The 80-100% band contains only 48 observations and is treated as directional evidence rather than a stable forecast.

## Business Implication

The analysis does not support a blanket recommendation to maximize AI usage. A more defensible next step is a controlled commercial pilot:

- Test fixed-price conversion for selected high-AI hourly accounts.
- Use the 40-60% band as an observed benchmark, not a guaranteed optimum.
- Track first-pass approval, AI-attributed rework, outcome score, and margin.
- Stop or redesign the pilot if quality falls or rework offsets the time saving.

## Reproduce the Analysis

```powershell
git clone https://github.com/nikola051099/ai-productivity-business-value.git
cd ai-productivity-business-value
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter notebook main.ipynb
```

On macOS or Linux, activate the environment with `source .venv/bin/activate`. Run the notebook from top to bottom to regenerate the figures and CSV tables.

## Repository Structure

```text
main.ipynb                         Complete analysis and figure generation
ai_productivity_dataset_final.csv Project dataset used by the notebook
images/                            Generated charts used in this README
results/                           Generated result tables and manifest
Presentation.pptx                  Business presentation
requirements.txt                  Python dependencies
```

## Limitations

- The dataset is observational, so the analysis cannot show that AI caused the differences.
- AI usage may be correlated with unobserved task, worker, or client characteristics.
- The controlled OLS check does not include inferential statistics.
- The highest AI band is small and should not drive policy on its own.
- The data do not identify the tool used, prompt quality, AI-caused rework, or first-pass client approval.
- The repository does not currently document an external redistribution license for the dataset; confirm reuse rights before using it outside this project.

## Team

- Nikola Djordjevic
- Temirlan Kuralov
- ChenHao Chen

This academic portfolio project does not currently include an open-source license.
