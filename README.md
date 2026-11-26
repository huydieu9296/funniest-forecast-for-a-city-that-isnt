# Funniest Forecast for a City That Isn't

[![make.fun · u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf](https://make.fun/badge/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/huydieu9296/funniest-forecast-for-a-city-that-isnt/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf/huydieu9296/funniest-forecast-for-a-city-that-isnt/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf)

A one-line weather forecast for Nowhere, the city the map forgot.

## Entry

> Tomorrow in Nowhere: 90% rain, 100% chance nobody checks, high of whatever the map forgot. Pack sunscreen anyway.

The forecast is 113 characters, within the 120-character limit.

## Why it works

A forecast is only useful if somebody checks it, and Nowhere has no
audience at all — so the percentages are perfectly precise and perfectly
pointless. The "high of whatever the map forgot" keeps the weather report
in the voice of a weatherman reading a blank map, and the sunscreen advice
lands because it is the one confident recommendation in a forecast that
admits it knows nothing.

## Run

```sh
node main.ts
```

`main.ts` reads `entry.txt`, validates it (exactly one non-empty line, at
most 120 characters), and writes it byte-identical to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`).

## Bounty

https://make.fun/bounty/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf
