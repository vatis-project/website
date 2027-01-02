---
layout: home
title: Trend Forecast
parent: Formatting
nav_order: 8.4
---

# Trend Forecast

The Trend Forecast element represents the TREND forecast at the end of the METAR. To include this element in the Preset ATIS template, use the `[TREND]` variable. This component is only available for non-FAA ATIS stations.

Under **Change Indicator**, set the text and voice values used for each trend change indicator:

| Indicator | Default text | Default voice |
|-|-|-|
| **NOSIG** | `NOSIG` | No Significant Changes |
| **BECMG** | `BECMG` | Becoming |
| **TEMPO** | `TEMPO` | Temporary |

**Not Available** is the text to print and/or say when the TREND is not available in the METAR. It is empty by default.

Under **Template**, set the text and voice templates that wrap the trend forecast. The defaults are:

* **Text**: `{Trend}`
* **Voice**: `TREND, {Trend}`

`{Trend}` is replaced by the trend forecast (e.g. NOSIG). The template is only applied when the METAR has a trend forecast, so it does not wrap the **Not Available** text.

## Section formats

The wind, visibility, present weather and cloud formats of the trend groups can be customised. TEMPO and BECMG groups share these formats: the settings apply to both kinds of trend group, so one edit changes how every trend group is rendered.

The Trend Forecast settings have a tab per section:

* **Wind**: the wind line of the trend group, for example `270/16KT MAX 27`.
* **Visibility**: the visibility line of the trend group.
* **Present Weather**: the weather line of the trend group.
* **Clouds**: the cloud layers, with their own type and unit formats and the layer separator dropdown.

Each tab starts as a copy of the prevailing format for that section. Editing any value makes the trend groups use their own format for that section instead of the prevailing one; setting the values back to the prevailing ones drops the custom format again and the section follows the prevailing format.

![Trend Forecast Wind](/assets/images/Formatting_TrendForecast_Wind.png)
![Trend Forecast Clouds](/assets/images/Formatting_TrendForecast_Clouds.png)

![Trend Forecast](/assets/images/Formatting_TrendForecast.png)
