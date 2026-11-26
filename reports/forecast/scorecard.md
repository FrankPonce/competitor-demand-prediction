# Frozen Forecast Scorecard (generated)

Forecasts are frozen in `data/forecasts/frozen/` (committed, never edited) and scored here as actuals arrive. See [Sprint 7](../../docs/sprints/sprint-07-demand-forecasting.md).

**32 of 128 targets resolved** · overall 80%-interval coverage **62%** (target 80%) · realized skill vs naive **+26%**

| series                   |   targets |    mae |   naive_mae |   coverage80 |   skill_vs_naive |
|:-------------------------|----------:|-------:|------------:|-------------:|-----------------:|
| anthropic_new            |         2 | 29.3   |      36.5   |          0.5 |            0.197 |
| anthropic_open           |         2 |  6.05  |       6.2   |          1   |            0.024 |
| anthropic_open_compute   |         2 | 13.7   |      11.85  |          0   |           -0.156 |
| anthropic_open_corporate |         2 |  4.05  |       3.45  |          1   |           -0.174 |
| anthropic_open_gtm       |         2 |  7.5   |       6.55  |          1   |           -0.145 |
| anthropic_open_product   |         2 |  0.45  |       0.85  |          1   |            0.471 |
| anthropic_open_research  |         2 |  5.45  |       5.45  |          0   |            0     |
| google_open              |         3 | 60.833 |     116.167 |          1   |            0.476 |
| nvidia_reqs              |         1 | 55.7   |      50.2   |          0   |           -0.11  |
| openai_new               |         2 | 35     |      35     |          0   |            0     |
| openai_open              |         2 | 12.8   |      21.8   |          1   |            0.413 |
| openai_open_compute      |         2 | 12.7   |      11.8   |          0   |           -0.076 |
| openai_open_corporate    |         2 |  1.7   |       1.2   |          1   |           -0.417 |
| openai_open_gtm          |         2 | 26     |      30.05  |          0   |            0.135 |
| openai_open_product      |         2 |  3.15  |       5.8   |          1   |            0.457 |
| openai_open_research     |         2 |  2.6   |       3.5   |          1   |            0.257 |
