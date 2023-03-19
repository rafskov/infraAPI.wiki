Power Outage Data

TLDR it doesn't really exist at the county level. Outage data is also really useful for Red Cross,etc...There's an outdated Kaggle file going back 15 years that mixes county level data, a 2022 only EIA file, the Generac website that doesn't cover the full population of California and lists by utility...and only some utilities provides outage maps. Reliability metrics are published by EIA at the state level.

So current strategy to produce a power outage score at the county level is to use the [SAIDI](https://www.eia.gov/electricity/annual/html/epa_11_04.html) rating.

Another approach that's been tried is using Twitter streams.


