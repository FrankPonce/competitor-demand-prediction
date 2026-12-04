# Frozen Forecast Scorecard (generated)

Forecasts are frozen in `data/forecasts/frozen/` (committed, never edited) and scored here as actuals arrive. See [Sprint 7](../../docs/sprints/sprint-07-demand-forecasting.md).

**47 of 128 targets resolved** · overall 80%-interval coverage **60%** (target 80%) · realized skill vs naive **+32%**

| series                   |   targets |    mae |   naive_mae |   coverage80 |   skill_vs_naive |
|:-------------------------|----------:|-------:|------------:|-------------:|-----------------:|
| anthropic_new            |         3 | 21.467 |      28.667 |        0.667 |            0.251 |
| anthropic_open           |         3 | 21.033 |      21.467 |        1     |            0.02  |
| anthropic_open_compute   |         3 | 17.833 |      15.367 |        0     |           -0.161 |
| anthropic_open_corporate |         3 | 14.4   |      10.167 |        0.333 |           -0.416 |
| anthropic_open_gtm       |         3 |  6.467 |       5.467 |        1     |           -0.183 |
| anthropic_open_product   |         3 |  0.5   |       1.133 |        1     |            0.559 |
| anthropic_open_research  |         3 |  6.967 |       6.967 |        0     |            0     |
| google_open              |         4 | 75.075 |     170.925 |        1     |            0.561 |
| nvidia_reqs              |         1 | 55.7   |      50.2   |        0     |           -0.11  |
| openai_new               |         3 | 30.367 |      26.667 |        0     |           -0.139 |
| openai_open              |         3 | 18.067 |      30.1   |        1     |            0.4   |
| openai_open_compute      |         3 | 16.433 |      15.233 |        0     |           -0.079 |
| openai_open_corporate    |         3 |  1.333 |       1.567 |        1     |            0.149 |
| openai_open_gtm          |         3 | 32.767 |      38.133 |        0     |            0.141 |
| openai_open_product      |         3 |  3.067 |       6.867 |        1     |            0.553 |
| openai_open_research     |         3 |  2.267 |       2.567 |        1     |            0.117 |
