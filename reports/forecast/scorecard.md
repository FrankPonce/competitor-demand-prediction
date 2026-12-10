# Frozen Forecast Scorecard (generated)

Forecasts are frozen in `data/forecasts/frozen/` (committed, never edited) and scored here as actuals arrive. See [Sprint 7](../../docs/sprints/sprint-07-demand-forecasting.md).

**62 of 128 targets resolved** · overall 80%-interval coverage **60%** (target 80%) · realized skill vs naive **+36%**

| series                   |   targets |    mae |   naive_mae |   coverage80 |   skill_vs_naive |
|:-------------------------|----------:|-------:|------------:|-------------:|-----------------:|
| anthropic_new            |         4 | 25.8   |      33     |         0.5  |            0.218 |
| anthropic_open           |         4 | 25.7   |      26.325 |         1    |            0.024 |
| anthropic_open_compute   |         4 | 19.375 |      16.275 |         0    |           -0.19  |
| anthropic_open_corporate |         4 | 21     |      14.65  |         0.5  |           -0.433 |
| anthropic_open_gtm       |         4 |  8.45  |       7.425 |         1    |           -0.138 |
| anthropic_open_product   |         4 |  0.25  |       1.6   |         1    |            0.844 |
| anthropic_open_research  |         4 |  7.975 |       7.975 |         0    |            0     |
| google_open              |         5 | 76.46  |     211.94  |         1    |            0.639 |
| nvidia_reqs              |         1 | 55.7   |      50.2   |         0    |           -0.11  |
| openai_new               |         4 | 24.5   |      24.5   |         0.25 |            0     |
| openai_open              |         4 | 28.25  |      43.3   |         0.75 |            0.348 |
| openai_open_compute      |         4 | 18.1   |      16.6   |         0    |           -0.09  |
| openai_open_corporate    |         4 |  1.125 |       2.325 |         1    |            0.516 |
| openai_open_gtm          |         4 | 40.075 |      46.775 |         0    |            0.143 |
| openai_open_product      |         4 |  6.325 |      11.225 |         1    |            0.437 |
| openai_open_research     |         4 |  2.425 |       2.425 |         1    |            0     |
