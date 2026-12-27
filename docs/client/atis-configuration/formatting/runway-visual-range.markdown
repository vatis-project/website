---
layout: home
title: Runway Visual Range
parent: Formatting
nav_order: 3.5
---

# Runway Visual Range

The Runway Visual Range (RVR) element represents the RVR groups from the METAR report. To include this element in the Preset ATIS template, use the `[RVR]` variable.

## Template
The Template tab controls the wording used to state the runway visual range in the text and voice ATIS. Each template may contain the `{rvr}` variable, which is replaced with the runway visual range. Both templates default to `{rvr}`, which produces the default output.

| Template | `{rvr}` expands to |
|---|---|
| Text | The RVR groups from the METAR, for example `R25L/1800V3000FT`. |
| Voice | The spoken sentences defined on the Voice and Text tabs, for example "Runway two five left R-V-R one eight zero zero". |

A template is applied only when the METAR reports an RVR group; when no RVR is reported the element remains empty. Stations that omit the RVR, or read a fixed phrase such as "FOR RVR CONTACT ATC", can therefore add their own wording for when the value is available, for example `VIS {rvr}` in the text template and `visibility {rvr}` in the voice template.

![RVR Template](/assets/images/Formatting_RunwayVisualRange_Template.png)

## Voice
The Voice tab sets how runway visual range is spoken in the voice ATIS.

![RVR Voice](/assets/images/Formatting_RunwayVisualRange_Phrases.png)

**Runway Visual Range**<br/>
The text spoken to announce runway visual range (default "R-V-R"). Leave blank to omit the label.

**Tendencies**<br/>
The text spoken for the neutral (N), going up (U) and going down (D) tendencies.

**Phrases**<br/>
Edit the phrases used to read RVR values. Use `{value}` for a single distance and `{min}` and `{max}` for variable ranges. The defaults match the previous wording.

|Phrase|Default|
|---|---|
|Less than|`less than {value}`|
|More than|`more than {value}`|
|Variable|`variable between {min} and {max}`|
|Variable, less than|`variable from less than {min} to {max}`|
|Variable to greater than|`{min} variable to greater than {max}`|
|Variable, less than to greater than|`variable from less than {min} to greater than {max}`|

## Text
The Text tab sets what is shown in the text ATIS.

![RVR Text](/assets/images/Formatting_RunwayVisualRange_Text.png)

**Tendencies**<br/>
The text shown for each tendency code (N, U, D), independent of the spoken text on the Voice tab. By default the METAR code is shown.
