# Does Hong Kong's Weather Clean the Air?

A statistical analysis of meteorological factors and the Air Quality Health Index (AQHI), using six
years of daily observations (2020–2025) from the Hong Kong Environmental Protection Department and
the Hong Kong Observatory.

Two hypotheses, both grounded in ordinary intuition about weather:

1. **Rain washes pollutants out of the air.** Rainy days should show lower AQHI than dry days.
2. **Wind disperses pollutants.** Higher wind speed should correlate with lower AQHI.

One held up emphatically. The other was contradicted by the data — and working out why turned out to
be the more interesting half of the project.

## The data

Five raw files, 2,192 daily records after joining:

| Source | Variable |
| --- | --- |
| EPD | City-wide mean AQHI |
| HKO | Mean temperature (°C) |
| HKO | Total rainfall (mm) |
| HKO | Mean wind speed (km/h) |
| HKO | Mean relative humidity (%) |

![Data pipeline](figures/fig_pipeline.png)

Preprocessing had to handle three real-world nuisances: the five files use different date layouts,
rainfall records use a `Trace` marker rather than a number for sub-0.05 mm days, and a seven-day gap
during Typhoon Saola (August 2023) needed interpolation. Wind speed is missing on 24 days, which are
excluded from the wind analysis only.

![Distributions](figures/fig_distributions.png)

## Hypothesis 1 — the rain washout effect

Rainy days are defined as ≥ 1 mm, the standard meteorological convention.

| Group | n | Mean AQHI | SD |
| --- | ---: | ---: | ---: |
| Rainy (≥ 1 mm) | 622 | 2.735 | 0.769 |
| Dry (< 1 mm) | 1,570 | 3.602 | 1.014 |

Levene's test rejected equal variances (p ≈ 0), so Welch's t-test was used rather than the standard
Student's version. One-tailed, testing whether the rainy mean is lower:

**t = −21.66, p ≈ 5.25 × 10⁻⁹¹, Cohen's d = −0.91**

![Rain effect](figures/fig_rain_effect.png)

Rain moves the typical AQHI down by 0.87 units — close to a full band on the EPD scale. The effect
is not merely detectable, it is large enough to matter to someone deciding whether to go outside.

## Hypothesis 2 — the wind dispersal effect

This one failed, and in the opposite direction to the prediction. Wind speed correlates *positively*
with AQHI:

**r = +0.101, R² = 0.010, AQHI = 0.034 × WindSpeed + 3.028**

![Wind regression](figures/fig_wind_regression.png)

The one-tailed p-value for "wind reduces AQHI" is effectively 1.0. Wind speed alone explains about
1% of the variance in air quality.

The likely explanation is trans-boundary pollution. Hong Kong's worst air arrives on the northerly
and north-easterly winter monsoon, which carries industrial emissions from the Pearl River Delta
into the city. A wind *speed* measurement cannot distinguish air that is dispersing local emissions
from air that is importing someone else's, so the dispersal signal is buried under the importation
effect. Testing this properly would need wind direction data.

## Further analysis

**Correlation matrix.** Humidity turns out to be the strongest single correlate of AQHI (r = −0.472),
ahead of temperature (−0.345) and rainfall (−0.192).

![Correlation matrix](figures/fig_correlation_matrix.png)

**Conditional probability.** The chance of a Moderate-or-worse day (AQHI ≥ 4) is 30.8% overall, but
splits sharply on humidity: **5.5%** when humidity exceeds 85%, against **35.9%** when it does not.

**Seasonality.** Summer is by far the cleanest season (mean 2.50) and winter the worst (3.76),
consistent with the monsoon explanation for the wind result.

![Seasonal pattern](figures/fig_seasonal.png)

**Multiple regression.** All four weather variables together explain **27.2%** of AQHI variance,
against 1.0% for wind speed alone — a reminder of how much single-variable analysis leaves on the
table, and a natural starting point for a predictive model.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook hk_air_quality_weather.ipynb
```

All five CSVs are in the repository, so the notebook runs top to bottom with no setup.

## Repository contents

```
hk_air_quality_weather.ipynb      The full analysis, executed with outputs saved
aqhi_daily_2020_2025.csv          EPD daily AQHI by station
hko_temperature_2020_2025.csv     HKO daily mean temperature
hko_rainfall_2020_2025.csv        HKO daily total rainfall
hko_windspeed_2020_2025.csv       HKO daily mean wind speed
hko_humidity_2020_2025.csv        HKO daily mean relative humidity
figures/                          Figures exported from the notebook for this README
requirements.txt                  Python dependencies
```

Data sources: [HKEPD Air Quality Health Index](https://www.aqhi.gov.hk/) and
[Hong Kong Observatory climatological data](https://www.hko.gov.hk/en/cis/climat.htm). Both are
published as open government data.

## Note

This is university coursework, published as a portfolio piece. All personal and institutional
identifiers have been removed. If you are taking a similar module, read it for the approach — do not
submit it as your own.
