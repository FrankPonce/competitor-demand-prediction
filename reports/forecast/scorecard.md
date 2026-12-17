# Frozen Forecast Scorecard (generated)

Forecasts are frozen in `data/forecasts/frozen/` (committed, never edited) and scored here as actuals arrive. See [Sprint 7](../../docs/sprints/sprint-07-demand-forecasting.md).

**77 of 128 targets resolved** · overall 80%-interval coverage **62%** (target 80%) · realized skill vs naive **+35%**

| series                   |   targets |     mae |   naive_mae |   coverage80 |   skill_vs_naive |
|:-------------------------|----------:|--------:|------------:|-------------:|-----------------:|
| anthropic_new            |         5 |  24.28  |       28.6  |          0.6 |            0.151 |
| anthropic_open           |         5 |  19.14  |       19.92 |          1   |            0.039 |
| anthropic_open_compute   |         5 |  19.68  |       15.96 |          0.2 |           -0.233 |
| anthropic_open_corporate |         5 |  20.52  |       12.26 |          0.6 |           -0.674 |
| anthropic_open_gtm       |         5 |  13.64  |       12.6  |          1   |           -0.083 |
| anthropic_open_product   |         5 |   2.34  |        2.06 |          1   |           -0.136 |
| anthropic_open_research  |         5 |   7.04  |        7.04 |          0.2 |            0     |
| google_open              |         6 | 100.633 |      247.7  |          1   |            0.594 |
| nvidia_reqs              |         1 |  55.7   |       50.2  |          0   |           -0.11  |
| openai_new               |         5 |  23.82  |       21.6  |          0.2 |           -0.103 |
| openai_open              |         5 |  31.04  |       49.1  |          0.8 |            0.368 |
| openai_open_compute      |         5 |  19.36  |       17.56 |          0   |           -0.103 |
| openai_open_corporate    |         5 |   2.18  |        3.72 |          1   |            0.414 |
| openai_open_gtm          |         5 |  39.04  |       47.08 |          0   |            0.171 |
| openai_open_product      |         5 |   7.34  |       13.3  |          1   |            0.448 |
| openai_open_research     |         5 |   5.04  |        4.86 |          0.8 |           -0.037 |
