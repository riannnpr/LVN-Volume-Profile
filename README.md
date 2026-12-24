<p align="center">
  <img src="images/banner.png" alt="Volume Profile LVN by @riannnpr" width="100%">
</p>

<p align="center">
  <a href="https://www.tradingview.com/script/FI55pJzg-Volume-Profile-LVN/"><img src="https://img.shields.io/badge/TradingView-Use%20on%20chart-2962FF?logo=tradingview&logoColor=white" alt="Use on chart in TradingView"></a>
  <a href="Volume_Profile_LVN.pine"><img src="https://img.shields.io/badge/Pine%20Script-v6-00BCD4" alt="Pine Script v6"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-1.0.0-0097A7" alt="Version 1.0.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY--NC%204.0-F23645" alt="License CC BY-NC 4.0"></a>
  <a href="https://x.com/riannnpr"><img src="https://img.shields.io/badge/X-@riannnpr-000000?logo=x" alt="X @riannnpr"></a>
</p>

<p align="center"><b>English</b> · <a href="README.id.md">Bahasa Indonesia</a></p>

Volume Profile LVN is a TradingView indicator that finds the swings in a trend, draws a volume profile on each leg, and marks the **Low Volume Nodes (LVN)** closest to the point of control. An LVN is a price area where little volume traded compared with the prices around it.

[Features](#features) · [Installation](#installation) · [Reading the chart](#reading-the-chart) · [Settings](#settings) · [How it works](#how-it-works) · [Examples](#examples) · [FAQ](#faq) · [License](#license)

## Features

- **Automatic profiles.** Swings are detected for you, so there is no range to draw by hand.
- **Follows the trend.** Profiles run from swing high to swing low in a downtrend, and from swing low to swing high in an uptrend.
- **LVN zones that track price.** Each zone extends to the right until a candle breaks it with its full body.
- **POC, VAH and VAL** on every profile.
- **Live leg.** See the profile of the move in progress before its swing is confirmed.
- **Lower timeframe data.** Profiles are built from smaller candles, chosen automatically for your chart.

## Installation

**From TradingView (easiest)**

1. Open [Volume Profile LVN on TradingView](https://www.tradingview.com/script/FI55pJzg-Volume-Profile-LVN/), published by ryanpradiatma, the author's TradingView account.
2. Click **Use on chart**. You can also click **Add to favorites** to find it again later.

**From the source code**

Use this if you want to edit the script.

1. Open [`Volume_Profile_LVN.pine`](Volume_Profile_LVN.pine) and click **Copy raw file**.
2. In TradingView, open a chart and then the **Pine Editor**.
3. Create a new indicator, delete the sample code and paste this one.
4. Click **Save**, then **Add to chart**.

## Reading the chart

![Labelled chart showing active LVN, broken LVN, VAH, POC, VAL and the live leg](images/anatomy.png)

| Element | Look | Meaning |
| --- | --- | --- |
| Profile | Cyan histogram | Volume traded at each price within the leg |
| POC | Yellow line | Price row with the most volume |
| VAH / VAL | White lines | Upper and lower edge of the value area, 70% of volume by default |
| Bearish LVN | Red zone | Low volume area from a down leg |
| Bullish LVN | Teal zone | Low volume area from an up leg |
| Broken LVN | Dashed, faded zone | A candle closed with its full body beyond the zone |
| Live leg | Dashed POC, VAH and VAL | The leg is not confirmed yet and can still change |

## Settings

<details open>
<summary><b>Swing &amp; Trend</b></summary>

| Setting | Default | Description |
| --- | --- | --- |
| Swing Lookback | `15` | Bars needed on each side to confirm a swing. Higher means fewer swings. |
| Legs to profile | `With trend` | `With trend` profiles only legs in the trend direction. `All legs` profiles every leg. |
| Profiles to keep | `5` | Number of recent confirmed profiles kept on the chart. |
| Show live (unconfirmed) leg | On | Draws the leg that is still forming. |
| Bars to calculate | `5000` | How far back the indicator looks. |

</details>

<details>
<summary><b>Volume Profile</b></summary>

| Setting | Default | Description |
| --- | --- | --- |
| Rows | `100` | Number of price rows in each profile. |
| Value Area % | `70` | Share of volume between VAH and VAL. |
| Width % of leg | `35` | Width of the longest row, relative to the leg. |
| Auto lower timeframe | On | Picks the data timeframe for you, see [How it works](#how-it-works). |
| Manual lower timeframe | `1` minute | Used when the automatic choice is off. |
| Colors | | Profile, background, POC and VAH / VAL. |

</details>

<details>
<summary><b>LVN</b></summary>

| Setting | Default | Description |
| --- | --- | --- |
| Show LVN | On | Shows or hides all LVN zones. |
| Side of POC | `Both sides` | `Premium / discount only` keeps LVN above the POC on bearish legs and below it on bullish legs. |
| Max LVN per side | `1` | Counted from the LVN closest to the POC. |
| Min valley depth (% of POC) | `10` | Higher values keep only the clearer valleys. |
| Max zone height (% of leg) | `4` | Limits how tall a zone can be. |
| Smoothing (rows) | `1` | Smooths the profile before looking for valleys. |
| Show broken LVN | On | Shows broken zones as dashed, or hides them. |
| Colors | | Bearish and bullish LVN. |

</details>

## How it works

1. **Swings.** A swing high or low is confirmed when no bar within the lookback on either side goes beyond it.
2. **Trend.** The trend changes only when a candle closes beyond the swing that started the last opposing move, so small pullbacks do not flip it.
3. **Profile.** The volume of each lower timeframe candle is spread evenly over the prices it covered.
4. **LVN.** Starting at the POC and moving outward, the script looks for a dip in volume that rises again by at least the minimum valley depth.
5. **Break.** A bearish LVN breaks when a candle closes with its full body above it, a bullish LVN when the full body is below it.

| Chart timeframe | Data used in automatic mode |
| --- | --- |
| Up to 15 minutes | 1 minute |
| Up to 1 hour | 3 minutes |
| Up to 4 hours | 15 minutes |
| Up to 1 day | 1 hour |
| Above 1 day | 4 hours |

If that timeframe is larger than your chart's own, the chart's timeframe is used.

## Examples

**Gold, 30 minutes**

![Volume Profile LVN on gold, 30 minutes](images/gold-30m.png)

**BTCUSD, 30 minutes**

![Volume Profile LVN on BTCUSD, 30 minutes](images/btcusd-30m.png)

**Hyperliquid (HYPE), 15 minutes**

![Volume Profile LVN on HYPE, 15 minutes](images/hype-15m.png)

## FAQ

**Does it repaint?**
The live leg can change until its swing is confirmed, and you can turn it off. A swing is confirmed only after the lookback has passed (15 bars by default), so confirmed profiles appear after the move. If price then goes beyond a confirmed swing before an opposite one forms, that leg is redrawn to the new extreme.

**My symbol has no volume. Does it still work?**
Yes. The profile then counts candles at each price instead of volume.

**I see too few or too many profiles.**
Lower Swing Lookback for more swings, raise it for fewer. `All legs` also adds the moves against the trend.

**Does it have alerts?**
No, this version has no alerts.

## Feedback

Found a bug or have an idea? [Open an issue](../../issues) with your symbol, timeframe and a screenshot, or reach out to [@riannnpr on X](https://x.com/riannnpr). Changes are listed in the [changelog](CHANGELOG.md).

## License

© 2026 **riannnpr**. Licensed under [Creative Commons Attribution-NonCommercial 4.0 International](LICENSE) (CC BY-NC 4.0).

| You may | You must | You may not |
| --- | --- | --- |
| Copy, edit and share it | Credit **riannnpr** and [@riannnpr](https://x.com/riannnpr), link the license and state your changes | Sell it or use it commercially |

Credit you can copy:

```text
Volume Profile LVN © riannnpr (X: @riannnpr), licensed under CC BY-NC 4.0
https://github.com/riannnpr/LVN-Volume-Profile
```

## Disclaimer

This indicator is for analysis and education only and is not financial advice. Trading carries risk, and you are responsible for your own decisions.
